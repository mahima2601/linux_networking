# Q1 — What Happens When You Open google.com?

> **This is the master question.** DNS (Q4), SSL/TLS (Q3), encryption (Q2) and HTTP/HTTPS (Q6)
> are all sub-stages of it. If you own this question, you have covered four of the seven.

---

## How to ANSWER this in the room

Ravi's complaint was depth. But the fix is **not** to recite everything at once. The fix is:

> **Give the layered map in 60 seconds. Then say: "which layer would you like me to go into?"**

That proves you hold the whole picture, and it makes *him* choose the depth — so you never guess
wrong. Your opening line:

> "I'd break it into eight stages: the browser resolves what you typed into a URL; DNS turns the
> hostname into an IP; the kernel makes a routing decision and ARPs for the next hop; TCP
> handshakes; TLS handshakes; the HTTP request goes out; the server responds; the browser renders
> it. Each has real depth — where would you like me to start?"

**Then, when he picks one, go three levels deep.** Everything below is the material for that.

---

# The 8 stages at a glance

| # | Stage | Layer | Key mechanism |
|---|-------|-------|---------------|
| 0 | Keystroke → browser | Hardware/OS | Interrupt, input subsystem |
| 1 | Browser parses the input | Application | URL parse, HTTPS upgrade / HSTS, process model |
| 2 | Cache checks | Application | Service worker, HTTP cache, existing connection, DNS cache |
| 3 | DNS resolution | Application (L7) | Recursive + iterative queries |
| 4 | Routing + ARP | L3 / L2 | Longest prefix match, ARP |
| 5 | TCP handshake | L4 | SYN / SYN-ACK / ACK |
| 6 | NAT | L3 + L4 | Conntrack table |
| 6.5 | Across the internet | L3 | BGP, AS path, anycast |
| 7 | TLS handshake | L5-6 | ECDHE, certificates |
| 8 | HTTP request/response | L7 | HTTP/2 or HTTP/3 |
| 9 | Server side | — | Edge → load balancer → backend |
| 10 | Rendering | Application | DOM → CSSOM → layout → paint |
| 11 | Connection teardown | L4 | FIN / ACK, TIME_WAIT |

> **The numbering is a teaching order, not a strict timeline.** NAT (6) and routing/ARP (4) are
> not one-time steps: they apply to **every packet**, starting with the DNS query in Stage 3 and
> the SYN in Stage 5.

---

# Stage 0 — The keystroke reaches the browser

Worth 20 seconds, because it shows you don't start your mental model at the application layer.

```
Key press
  → keyboard matrix scan
  → USB is host-polled: the host controller polls the keyboard's interrupt
    endpoint, and the keyboard answers with a HID report
  → xHCI host controller raises an interrupt to the CPU
  → kernel USB HID driver decodes it
  → kernel input subsystem → /dev/input/eventX        (Linux; macOS uses IOKit HID)
  → display server (Wayland/X11 on Linux, WindowServer on macOS)
  → routed to the focused window
  → browser process
```

**The key point:** the browser never touches hardware. It receives an *event* from the OS, because
the kernel owns the devices and userspace reaches them only through file descriptors and syscalls.

---

# Stage 1 — The browser decides what you meant

### 1.1 Is this a search or a URL?

The omnibox runs heuristics. `google.com` parses as a valid host with a known TLD → treated as
navigation. `google com` (with a space) → sent to the default search engine.
**This is a purely local decision. No network involved.**

### 1.2 URL parsing

```
https://www.google.com:443/search?q=tls#results
└─┬──┘   └──────┬──────┘└┬┘└──┬──┘└──┬──┘└──┬──┘
scheme      host       port path  query fragment
```

Two details worth knowing:

- **The fragment (`#results`) is NEVER sent to the server.** It is client-side only — the browser
  uses it to scroll to an anchor. A surprising number of engineers don't know this.
- **IDN → Punycode.** Non-ASCII hostnames are converted to ASCII (`münchen.de` →
  `xn--mnchen-3ya.de`) because hostnames are restricted to ASCII letters, digits and hyphens
  (IDNA keeps the existing DNS infrastructure working unchanged). Browsers also apply homograph-attack rules,
  refusing to display a Unicode form that mixes scripts (to stop `аpple.com` with a Cyrillic 'а').

### 1.3 HTTP or HTTPS? Decided BEFORE DNS

Two separate browser mechanisms can turn `http://` into `https://` **before any request is sent**:

**1. HSTS (HTTP Strict Transport Security).** If the browser knows a host is HSTS, it rewrites
`http://` to `https://` **internally** and shows it in DevTools as a **`307 Internal Redirect`**
(no packet is sent). It knows this in one of two ways:
- the site sent a `Strict-Transport-Security` header on an earlier HTTPS visit, or
- the host is on the **HSTS preload list compiled into the browser** (Chrome, Firefox, Safari
  and Edge all use it; sites opt in at https://hstspreload.org).

> ⚠️ **Correction to a common claim: `google.com` is NOT on the HSTS preload list.** I checked
> Chromium's list (`transport_security_state_static.json`, 19 Dec 2026). It has an entry for the
> `.google` TLD, but none for `google.com` or `www.google.com`. Also, `curl http://www.google.com`
> returns **200 over plain HTTP** with no HSTS header. Don't use google.com as your HSTS example;
> use a preloaded site such as `github.com`, or say "a site on the preload list".

**2. HTTPS-Upgrades (Chrome, rolled out to all users in 2023).** When you type `google.com`
without a scheme, Chrome **tries `https://` first** and falls back to HTTP only if that fails.
This is what actually gives you HTTPS for google.com.

Then the server redirects: `https://google.com` → **`301` → `https://www.google.com/`**. That is
a real extra round trip on the first visit (verified with `curl -sI https://google.com`).

> **Why HSTS preload exists:** without it, the *first* visit to a site can go over HTTP and be
> hijacked (an **SSL-stripping** attack). The `Strict-Transport-Security` header only protects you
> *after* a successful first HTTPS visit. The preload list closes that gap.
>
> **Volunteer this detail.** It shows you understand the security model, not just the mechanics.

### 1.4 Chrome's process model

Chrome is not one process:

| Process | Role |
|---------|------|
| **Browser process** | UI, omnibox, coordination. Privileged |
| **Renderer process** | Parses HTML/CSS, runs JS, does layout. **Sandboxed**, one per site-instance |
| **Network service** | Owns sockets, the HTTP cache, cookies |
| **GPU process** | Rasterization and compositing |

**Site Isolation** puts each site in its own renderer process so a compromised renderer cannot read
another site's memory. This was hardened significantly after Spectre/Meltdown.

**Crucially: the renderer has NO network access.** It asks the network service over IPC. So a
malicious page that achieves code execution inside the renderer still cannot open a socket or read
your disk.

---

# Stage 2 — Caches, checked in strict order

The fastest request is the one you never make. Before any DNS:

| # | Layer | Notes |
|---|-------|-------|
| 1 | **Service worker** | JS that can intercept the request and answer entirely offline |
| 2 | **Memory cache** | In the renderer, per-tab, dies with the tab |
| 3 | **HTTP disk cache** | Governed by `Cache-Control`, `Expires`, `ETag` |
| 4 | **An open connection** | If a usable connection to that origin is already open (keep-alive / HTTP/2), it is reused: **no DNS, no TCP, no TLS** |
| 5 | **Browser DNS cache** | Chrome keeps its own, separate from the OS |
| 6 | **`/etc/hosts`** | On Linux, glibc reads it **before** asking any DNS cache or server (`hosts: files ... dns` in nsswitch.conf) |
| 7 | **OS DNS cache** | `systemd-resolved`/`nscd` on Linux, `mDNSResponder` on macOS (which also handles `/etc/hosts` on a Mac) |

Rows 1–3 are about the *content*. Rows 4–7 come into play only once a network request is needed.

**Fresh vs stale is the distinction that matters:**

- **Fresh** (within `max-age`) → served straight from disk. **Zero network traffic.**
- **Stale** → the browser sends a *conditional* request: `If-None-Match: <etag>`.
  Server replies **`304 Not Modified`** with no body; the browser reuses the cached copy.

The 304 path still costs a round trip but saves the bytes.

---

# Stage 3 — DNS resolution

*(Full treatment in `Q4-dns.md` — this is the summary you need for Q1.)*

### 3.1 Application → OS

The classic path: the browser calls **`getaddrinfo()`**. This is a **libc function, not a
syscall**. DNS resolution happens in userspace.

> **Accuracy notes for the follow-up:**
> - Chrome can also use **its own built-in DNS client**, and with **Secure DNS (DoH)** turned on
>   it sends queries over HTTPS directly, bypassing `getaddrinfo()` and the OS resolver.
> - **macOS does not use `nsswitch.conf`.** `getaddrinfo()` asks `mDNSResponder` over IPC;
>   `scutil --dns` shows the resolver config. The `nsswitch.conf` and `resolv.conf` below are the
>   **Linux** path (and the path inside every Kubernetes pod).

libc consults `/etc/nsswitch.conf` to decide *where* to look:

```
hosts:  files  mdns4_minimal [NOTFOUND=return]  dns
        └─┬─┘                                   └┬┘
   /etc/hosts first                         then DNS
```

Then `/etc/resolv.conf` for *which resolver* to ask:

```
nameserver 8.8.8.8
nameserver 1.1.1.1
search      corp.example.com
options     ndots:5 timeout:2 attempts:2
```

> ### ⚠️ `ndots` — where Kubernetes DNS latency comes from
>
> With `ndots:5` (the Kubernetes default), any name containing **fewer than 5 dots** is first tried
> against every entry in the `search` list. So `google.com` (1 dot) becomes:
>
> ```
> google.com.default.svc.cluster.local  → NXDOMAIN
> google.com.svc.cluster.local          → NXDOMAIN
> google.com.cluster.local              → NXDOMAIN
> google.com                            → ✅
> ```
>
> **Four queries — and since A and AAAA are both requested, eight round trips — to resolve one
> external name.**
>
> Fix: a trailing dot (`google.com.` is an FQDN and skips the search list), or a per-pod
> `dnsConfig` with a lower `ndots`, or NodeLocal DNSCache.
>
> **This is a superb detail for a platform engineering interview** — it's a real production problem,
> not textbook material, and you have hit it in your own work.

### 3.2 Recursive vs iterative — GET THIS EXACTLY RIGHT

**This is the most commonly botched part of the DNS answer, and Ravi asked for it by name.**

```
YOUR LAPTOP (stub resolver)
    │
    │  ①  "What is google.com? Go find out and bring me the answer."
    │      ←── This is the RECURSIVE query.   RD (Recursion Desired) = 1
    ▼
RECURSIVE RESOLVER  (8.8.8.8 / your ISP)
    │
    │  ②  "Do you know google.com?"      → ROOT (.)
    │      ← "No. Ask the .com servers. Here they are."      [REFERRAL]
    │
    │  ③  "Do you know google.com?"      → .COM TLD (Verisign)
    │      ← "No. Ask ns1.google.com. Here is its address."  [REFERRAL]
    │
    │  ④  "Do you know google.com?"      → ns1.google.com (AUTHORITATIVE)
    │      ← "Yes. A = 142.250.194.78"                       [ANSWER, AA=1]
    │
    │      ② ③ ④ are ALL ITERATIVE queries.   RD = 0
    ▼
Returns the answer to your laptop, and caches it for the TTL.
```

> **The one-line version to say out loud:**
>
> *"My machine sends exactly one recursive query. The resolver then performs a sequence of iterative
> queries on my behalf. The hierarchy servers never recurse — they only ever return a referral or an
> answer."*

**Two real-world refinements (say these if he goes deeper):**
- **Caching shortcuts the walk.** A busy resolver already has the `.com` NS records cached (TTL
  2 days), so it usually skips the root and goes straight to `.com`, or even straight to
  `ns1.google.com`. The full root → TLD → authoritative walk happens only on a cold cache.
- **QNAME minimisation (RFC 9156).** The diagram shows the resolver asking the root for
  `google.com`. Modern resolvers instead ask the root only **"who serves `com`?"** and the TLD only
  for **`google.com`**, sending each server just the labels it needs. It's a privacy feature, and
  BIND and Unbound enable it by default.

**Why the root servers don't recurse:** they handle colossal query volume. Recursion would
require holding per-query state and doing the work. Returning a referral is stateless and cheap —
the same architectural instinct as a stateless service tier.

### 3.3 Details that show depth

**The 13 root servers.** There are 13 root server *names* (`a.root-servers.net` … `m.root-servers.net`)
because 13 NS records with IPv4 glue was the maximum that fit in a 512-byte UDP DNS response. But
there are **around 1,900+ instances** (check the live count at root-servers.org), reachable via **anycast** — the same IP announced from
many locations, with BGP routing you to the nearest. So *"13 root servers"* is true of names and
false of machines.

**Glue records solve a circular dependency.** `google.com`'s nameserver is `ns1.google.com`. To
resolve `google.com` you need `ns1.google.com`'s address — which lives *inside* `google.com`.
Unbreakable. So the `.com` TLD returns the **A record for `ns1.google.com` in the ADDITIONAL
section** alongside the referral. That is a glue record.

**Transport.** UDP port 53. Originally capped at 512 bytes; **EDNS(0)** (RFC 6891) raises this via
an OPT pseudo-record. If a response still doesn't fit, the server sets the **TC (truncated) bit**
and the client **retries over TCP/53**. So *"DNS is UDP"* is only mostly true — and firewalls that
block TCP/53 break DNSSEC and large zones.

**Caching / TTL.** Every record carries a TTL. **Negative caching** (RFC 2308) caches NXDOMAIN too.
The negative TTL is the **smaller of the SOA record's own TTL and its MINIMUM field**. This is why a newly created record can appear
"not to work" for a while — the *absence* was cached.

**DNSSEC** provides **authenticity and integrity, NOT confidentiality.** Responses stay plaintext.
Classic interview trap.

### 3.4 Happy Eyeballs

The browser requests **A (IPv4) and AAAA (IPv6) in parallel.** Under **RFC 8305 (Happy Eyeballs v2)**
it prefers IPv6 but starts an IPv4 attempt after a short delay, using whichever completes first.
This is why a broken IPv6 path causes a *slight* delay rather than total failure.

---

# Stage 4 — The kernel: routing decision and ARP

You now have `142.250.194.78`.

> **This stage is where most candidates fall apart, and it is the most "under the hood" part of the
> whole question. Learn this section best.**

### 4.1 Syscalls

```c
fd = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);   // get a file descriptor
connect(fd, &addr, sizeof(addr));                 // kernel builds and sends the SYN
```

`connect()` blocks (or returns `EINPROGRESS` on a non-blocking socket) until the handshake completes.

### 4.2 The routing decision

The kernel consults the routing table using **longest prefix match**:

```
$ ip route
default via 192.168.1.1 dev wlan0            # 0.0.0.0/0 — matches everything
192.168.1.0/24 dev wlan0 src 192.168.1.50    # /24 is more specific
```

`142.250.194.78` does not match `192.168.1.0/24`, so it falls through to the **default route**.
Two outputs:

1. **Egress interface** = `wlan0` → and therefore the **source IP** = `192.168.1.50`
2. **Next hop** = `192.168.1.1` (the gateway)

### 4.3 ARP — the detail that separates candidates

To build the Ethernet frame the kernel needs a **destination MAC address**. It checks the ARP cache
(`ip neigh`). On a miss:

```
BROADCAST → ff:ff:ff:ff:ff:ff
  "Who has 192.168.1.1? Tell 192.168.1.50"
UNICAST REPLY ←
  "192.168.1.1 is at aa:bb:cc:dd:ee:ff"
```

> ## 🎯 THE POINT RAVI IS MOST LIKELY PROBING
>
> **The destination MAC is the ROUTER's MAC. The destination IP is GOOGLE's IP.**
>
> Your laptop never learns Google's MAC address and never could — **ARP is confined to the local
> broadcast domain (L2). It cannot cross a router.**
>
> The frame that leaves your NIC:
>
> ```
> ┌────────────────────────────────────────────────────────┐
> │ ETHERNET   dst MAC = aa:bb:cc:dd:ee:ff   (the router)  │
> │            src MAC = your NIC                          │
> ├────────────────────────────────────────────────────────┤
> │ IP         dst IP  = 142.250.194.78      (Google)      │
> │            src IP  = 192.168.1.50                      │
> ├────────────────────────────────────────────────────────┤
> │ TCP        dst port 443, src port 54321, flags=SYN     │
> └────────────────────────────────────────────────────────┘
> ```
>
> **At every router hop across the internet:**
>
> | Layer | Behaviour |
> |-------|-----------|
> | **L2 — MAC addresses** | **Rewritten at EVERY hop.** Only ever locally meaningful |
> | **L3 — IP addresses** | **Unchanged end to end** (except at NAT) |
> | **TTL** | Decremented by 1 each hop; IPv4 header checksum recalculated (IPv6 calls it **Hop Limit** and has **no header checksum**) |
>
> **The sentence that answers this cleanly:**
> *"MAC addresses are local delivery. IP addresses are end-to-end delivery."*
>
> TTL reaching zero produces an **ICMP Time Exceeded**, which is exactly how `traceroute` works:
> send probes with TTL 1, 2, 3… and collect the ICMP errors to reveal each hop.
> Depth detail: Linux/macOS `traceroute` sends **UDP probes to high ports** by default, and the
> destination answers the last one with **ICMP Port Unreachable**. Windows `tracert` uses
> **ICMP Echo**. `traceroute -I` (ICMP) and `-T` (TCP, Linux) help when UDP is filtered.

### 4.4 What if it's IPv6? There is no ARP

> **A superb differentiator, because almost nobody mentions it.**

**ARP does not exist in IPv6.** It was replaced by **NDP (Neighbor Discovery Protocol)**, which runs
over **ICMPv6** rather than being its own EtherType.

| | IPv4 | IPv6 |
|---|------|------|
| Resolve IP → MAC | **ARP** (its own protocol, EtherType 0x0806) | **NDP** — Neighbor Solicitation / Advertisement over ICMPv6 |
| Delivery method | **Broadcast** to `ff:ff:ff:ff:ff:ff` | **Multicast** to the solicited-node group — only the relevant host is interrupted |
| Find the router | DHCP or static config | **Router Solicitation / Router Advertisement** |
| Address assignment | DHCP | **SLAAC** (stateless autoconfiguration) or DHCPv6 |
| Duplicate detection | ARP probe (optional) | **DAD** — Duplicate Address Detection, mandatory |

```bash
ip -6 neigh          # the IPv6 neighbour cache — the NDP equivalent of the ARP cache
ip -6 route
```

> **Why multicast is better than broadcast:** an ARP broadcast interrupts the CPU of **every host on
> the segment**, which is why very large L2 domains suffer "broadcast storms". NDP multicasts to a
> group derived from the last 24 bits of the target address, so typically only the intended host's
> NIC accepts the frame.
>
> ⚠️ **This is also why blocking all ICMP breaks IPv6 entirely.** ICMPv6 isn't optional diagnostics
> like ICMPv4 — address resolution, router discovery and PMTUD all depend on it.

---

### 4.5 Encapsulation

```
   HTTP request
 → TLS record
 → TCP segment    (+ src/dst ports, seq, flags)
 → IP packet      (+ src/dst IP, TTL, protocol)
 → Ethernet frame (+ src/dst MAC, EtherType, FCS)
 → bits on the wire / radio
```

Each layer treats the layer above as an opaque payload. That is the entire idea of layering.

### 4.6 MTU — how big can one packet be?

Ethernet's **MTU is 1500 bytes** (the IP packet, not counting the Ethernet header). A packet larger
than a link's MTU must be fragmented, or dropped if the **DF (Don't Fragment)** bit is set. TCP
sets DF and relies on **Path MTU Discovery**: the router that can't forward the packet sends back
**ICMP "Fragmentation Needed"** (IPv6: **"Packet Too Big"**; IPv6 routers never fragment). If a
firewall drops that ICMP message, you get a **PMTUD black hole** (see the follow-ups below).

### 4.7 Onto the wire

The kernel places the frame in the NIC's **TX ring buffer** (a DMA-mapped region), then writes a
doorbell register. The NIC DMAs the frame out of RAM and transmits. On receive it DMAs into an RX
ring and raises an interrupt; Linux then switches to **NAPI polling** to avoid an interrupt storm
under load.

**Offloads:** TSO/GSO lets the kernel hand the NIC a 64 KB buffer that the NIC segments into
MTU-sized packets in hardware. *This is why `tcpdump` can show packets far larger than the MTU*:
on the sender with TSO, they haven't been segmented yet; on the receiver, **GRO** has already merged
them. Good detail to volunteer.

---

# Stage 5 — TCP three-way handshake

```
CLIENT                                                  SERVER
                                                       [LISTEN]
  ──── SYN,  seq=x, MSS=1460, WS=7, SACK-perm ────►
[SYN_SENT]                                            [SYN_RCVD]
  ◄─── SYN-ACK, seq=y, ack=x+1, MSS, WS ─────────
  ──── ACK,  seq=x+1, ack=y+1 ───────────────────►
[ESTABLISHED]                                       [ESTABLISHED]
```

### What is actually being negotiated — it is not just "hello"

| Option | Purpose |
|--------|---------|
| **ISN** | Initial sequence number, **randomized** per RFC 6528 (hash of the 4-tuple + a secret + a clock) to prevent sequence-prediction spoofing |
| **MSS** | Max payload per segment. Typically MTU 1500 − 20 (IP) − 20 (TCP) = **1460**. Strictly, it is **announced**, not negotiated: each side tells the other the largest segment it can receive |
| **Window Scale** | The 16-bit window field caps at 64 KB; this shifts it left by up to 14, enabling large bandwidth-delay products |
| **SACK** | Lets the receiver acknowledge non-contiguous blocks, so one lost packet doesn't force retransmitting everything after it |
| **Timestamps** | RTT measurement and PAWS (protection against wrapped sequence numbers) |

**Why three messages and not two?** Give two reasons:

1. **The RFC's own reason (quote this).** RFC 9293 §3.5 (and RFC 793 before it): *"The principal
   reason for the three-way handshake is to prevent old duplicate connection initiations from
   causing confusion."* An old, delayed SYN from an earlier connection may arrive. With only two
   messages, the server would open a connection for it. With three, the client sees a SYN-ACK it
   doesn't recognise and answers with a **RST**, so the bogus connection never opens.
2. **Both ISNs must be acknowledged.** The client's SYN carries `x`, and the server's ACK proves it
   arrived. The server's SYN carries `y`, and the client's ACK proves it arrived. Two messages can
   only confirm one direction. (The server's ACK and its own SYN are combined into one SYN-ACK,
   which is why it's three messages and not four.)

**A SYN consumes one sequence number despite carrying no data**, which is why the ACK is `x+1`.
A FIN also consumes one.

### If he pushes on the handshake: what can go wrong

| Situation | What happens on the wire | What the app sees |
|-----------|--------------------------|-------------------|
| Port closed, host up | SYN → **RST/ACK** immediately | `ECONNREFUSED`, "connection refused", instant |
| Firewall silently drops the SYN | SYN, then retransmissions with exponential backoff (initial RTO **1 s**, RFC 6298: 1, 2, 4, 8 … s) | Hangs, then timeout. Linux `tcp_syn_retries` default **6** → about **2 minutes** in total |
| Firewall **REJECTs** | RST or ICMP unreachable from the firewall | Refused / "no route to host", instant |
| SYN flood | Many SYNs from spoofed IPs, server's SYN queue fills | Server falls back to **SYN cookies** |
| Accept queue full | See "Server-side queues" below | Hangs |

### The 4-tuple and ephemeral ports

**Before sending the SYN the kernel must choose a source port.** It picks one from:

```bash
sysctl net.ipv4.ip_local_port_range      # Linux default 32768 60999 → 28,232 ports
sysctl net.inet.ip.portrange.first net.inet.ip.portrange.last   # macOS: 49152–65535 (the IANA range)
```

(Linux default verified against the kernel's `Documentation/networking/ip-sysctl.rst`. Older
kernels used `32768 61000`. The macOS values come from this Mac.)

**A TCP connection is uniquely identified by a 4-tuple:**

```
(source IP, source port, destination IP, destination port)
```

> **The consequence people miss:** from **one source IP** to **one destination IP:port**, you can
> hold only about **28,000 simultaneous connections** — because only the source port varies. Change
> any element of the tuple and the limit resets.
>
> **Ephemeral port exhaustion** is the resulting failure: `connect()` starts returning
> `EADDRNOTAVAIL`, and it's made far worse by **TIME_WAIT** sockets, which hold their tuple for 60
> seconds after closing.
>
> **Where it bites in practice:** a busy reverse proxy with keep-alive disabled to its backend; a
> Kubernetes node doing SNAT for many pods to one external API (the node's single IP is the
> bottleneck); any service making high-rate outbound calls to one endpoint.
>
> **Fixes:** enable **connection pooling / keep-alive** (by far the best, because it removes the
> churn entirely), widen `ip_local_port_range`, set `net.ipv4.tcp_tw_reuse=1` (default is `2`,
> loopback only; it applies to **outgoing** connections and relies on TCP timestamps), or add more
> source IPs.

```bash
ss -s                              # socket summary by state
ss -tan state time-wait | wc -l    # count TIME_WAIT sockets
```

---

### Server-side queues (good depth if he pushes)

- **SYN queue** — half-open connections in SYN_RCVD
- **Accept queue** — completed handshakes waiting for the application to call `accept()`
- If the app is slow to `accept()`, the accept queue fills. By default (`tcp_abort_on_overflow=0`)
  Linux **silently drops the client's final ACK** and keeps retransmitting the SYN-ACK, hoping
  room appears. ⚠️ Subtle point: **the client already thinks it is ESTABLISHED**. Its
  `connect()` returned successfully, so it sends the request and then waits. Linux also starts
  dropping new SYNs. Result: the client sees a **hang or timeout, not a refusal**.
- `ss -lnt` on a **listening** socket: `Recv-Q` = connections currently in the accept queue,
  `Send-Q` = the queue's maximum (the backlog). `nstat -az TcpExtListenOverflows` counts drops.
- **SYN cookies** encode the connection state into the ISN itself, so the server holds no state —
  a SYN-flood defence.

### After ESTABLISHED

Slow start begins with an **initial congestion window of 10 MSS** (RFC 6928), roughly 14 KB. Linux
defaults to **CUBIC**; **BBR** is the alternative that models bandwidth and RTT rather than
treating packet loss as the congestion signal.

---

# Stage 6 — NAT (your home router)

`192.168.1.50` is RFC 1918 private space and is not routable on the internet.

```
LEAVING:  src 192.168.1.50:54321  →  src 203.0.113.7:61001
RETURN:   dst 203.0.113.7:61001   →  dst 192.168.1.50:54321
```

The router keeps a **connection tracking table** mapping the translated tuple back to the original.
This is why return traffic finds you, why **NAT is inherently stateful**, and why the table
filling up (**conntrack exhaustion**) is a real production failure mode on Kubernetes nodes.

- **When it happens:** to **every packet**, not after the handshake. The conntrack entry is
  created by the **first** packet of a flow (your DNS query, then the SYN), and the rest of the
  flow follows it.
- **It rewrites ports too** (strictly, this is **NAPT/PAT**), which is why it touches L4 and
  breaks protocols that put IPs inside the payload (classic FTP), unless there's a helper.
- **Often there are two layers.** Many ISPs, including Indian mobile and broadband carriers, run
  **Carrier-Grade NAT** (RFC 6598, `100.64.0.0/10`), so your router's "public" IP may not be public
  at all.

---

# Stage 6.5 — Across the internet: BGP

Your packet now leaves your ISP. **How does it find Google?**

**The internet is roughly 75,000 Autonomous Systems (AS)** — independently operated networks, each
with an AS number. Your ISP is one. Google is one (AS15169).

**BGP (Border Gateway Protocol)** is how they exchange reachability:

```
"I, AS15169, can reach 142.250.0.0/15"
  → announced to peers, who re-announce with their own AS prepended
  → AS_PATH builds up:  [ AS9498  AS6453  AS15169 ]     (illustrative path)
```

(In reality big ISPs usually **peer directly** with Google, so the path is often just
`[ your ISP, AS15169 ]`.)

### The three things worth saying about BGP

**1. It is a path-vector protocol, not shortest-path.**
Unlike an IGP such as OSPF (used *inside* one organisation's network), BGP doesn't compute a
shortest path. It selects by **policy**. The usual order is: highest **local preference** →
shortest **AS path** → lowest **origin** type → lowest **MED** → **eBGP over iBGP** → lowest IGP
cost to the next hop → tie-breakers. (Cisco puts a vendor-specific "weight" before all of these.) **Traffic follows the
commercially preferred route, not the geographically shortest one** — which is why a packet from
Mumbai to Mumbai can transit Singapore.

**2. Every router does a longest-prefix-match FIB lookup**, decrements TTL, recomputes the header
checksum, and **rewrites the L2 header for the next hop** — exactly as your laptop did in Stage 4,
repeated 10–20 times.

**3. BGP is built on trust, which is its weakness.**
Announce a prefix you don't own and traffic will flow to you — **BGP hijacking**. It has happened
repeatedly, sometimes accidentally (Pakistan Telecom blackholing YouTube in 2008) and sometimes
maliciously (to intercept cryptocurrency traffic). **RPKI** (Resource Public Key Infrastructure)
mitigates it by cryptographically signing "this AS is authorised to **originate** this prefix"
(a ROA). Limitation: it validates only the **origin** AS, not the rest of the path.

> **Anycast rests on BGP:** the *same* prefix is announced from many locations, and each router
> simply picks the best path by its own policy — so you reach the topologically nearest instance.
> This is how root DNS servers, Cloudflare, and Google's edge all work, and **it's why anycast
> failover is faster than DNS failover: no cache, no TTL, just BGP reconvergence.**

```bash
mtr -z google.com          # shows the AS number at each hop
whois -h whois.radb.net 142.250.194.78
traceroute -A google.com   # -A annotates with AS numbers
```

---

# Stage 7 — TLS handshake

*(Full treatment in `Q3-ssl-tls.md`.)* Assume **TLS 1.3** (RFC 8446).

```
CLIENT                                                      SERVER

ClientHello
  + supported_versions: TLS 1.3
  + cipher_suites: TLS_AES_128_GCM_SHA256, ...
  + supported_groups: X25519, secp256r1
  + key_share: <client ephemeral public key>   ◄── the 1-RTT trick
  + server_name: google.com                     (SNI)
  + ALPN: h2, http/1.1
  + signature_algorithms
  ────────────────────────────────────────────────────────►

                                                   ServerHello
                                       + selected cipher suite
                                       + key_share: <server ephemeral pubkey>
                       ─── both sides can now derive the shared secret ───
                       ─── everything below is ALREADY ENCRYPTED ───
                                           {EncryptedExtensions}
                                           {Certificate}
                                           {CertificateVerify}
                                           {Finished}
  ◄────────────────────────────────────────────────────────

  {Finished}
  [Application Data — can be sent in the SAME flight]
  ────────────────────────────────────────────────────────►
```

### Why 1-RTT, when TLS 1.2 was 2-RTT

In TLS 1.2 the client had to wait to learn the server's chosen cipher and parameters before it could
send key material. **TLS 1.3 has the client speculatively send a `key_share` in the very first
message**, guessing the group (almost always X25519). If the guess is right — and it nearly always
is — the shared secret exists after one round trip. If wrong, the server sends `HelloRetryRequest`
and you pay one extra RTT.

> **Current detail (2024 onward):** Chrome (since version 131) and other Chromium browsers send a
> **hybrid post-quantum key share, `X25519MLKEM768`** (classic X25519 combined with ML-KEM-768),
> alongside plain X25519. Google's servers accept it. Reason: **"harvest now, decrypt later"**.
> Traffic recorded today could be decrypted by a future quantum computer, so the key exchange is
> being made quantum-safe now. (Certificate signatures are still classical.)

### Certificate validation — what the browser actually checks

1. **Chain building** — leaf → intermediate → root, terminating in the OS/browser trust store
2. **Signature at each link** — each cert is signed by the one above; the root is self-signed and
   trusted *by policy*, not by proof
3. **Validity dates** — `notBefore` / `notAfter`
4. **Hostname match** against the **SAN (Subject Alternative Name)** extension.
   ⚠️ **Modern browsers ignore CN entirely** — Chrome has required SAN since Chrome 58.
   Saying *"it checks the Common Name"* dates you badly.
5. **Revocation**: the old approaches each had problems. CRLs are large. OCSP costs a round trip
   and **leaks browsing history to the CA**. **OCSP stapling** has the server present a signed,
   timestamped proof itself. **Where it stands now:** browsers don't do live OCSP checks by
   default. Chrome uses **CRLSets** (a curated list pushed to the browser) and Firefox uses
   **CRLite**, a compressed set of all revocations. **Let's Encrypt shut down its OCSP service on
   6 Aug 2025** and now publishes revocations only through CRLs. The industry is moving away from
   OCSP and towards **short-lived certificates**.
6. **Certificate Transparency** — Chrome requires **SCTs** proving the cert was logged in public
   append-only logs, making mis-issuance publicly detectable
7. **CertificateVerify** — the server signs a hash of the entire handshake transcript with its
   private key. **This is the step that proves it actually holds the private key** for the
   certificate it presented. Without it, anyone could replay a copied certificate.

### Forward secrecy — the one-line explanation

> **The key is ephemeral. Generated per session, then thrown away.** So if an attacker records your
> encrypted traffic today and steals the server's private key in five years, they *still* cannot
> decrypt it — the private key only ever **signs**; it never encrypts the session key.
>
> TLS 1.2 allowed **RSA key transport**, where the client encrypted the session key with the
> server's public key. That has **no forward secrecy**: one stolen key retroactively decrypts
> everything ever recorded. **TLS 1.3 removed RSA key transport entirely**, so every *full*
> TLS 1.3 handshake is forward-secret.
>
> Precise caveat (in case he knows it): TLS 1.3 **resumption** has a PSK-only mode (`psk_ke`)
> with no fresh (EC)DHE, which is not forward-secret with respect to the ticket key. **0-RTT early
> data** is not forward-secret either, and it can be **replayed**. Browsers use `psk_dhe_ke`
> (PSK + fresh ECDHE).

---

# Stage 8 — The HTTP request

ALPN chose `h2`, so this is HTTP/2 framing. Remember that the first request to `google.com` gets
a **`301` to `https://www.google.com/`** (Stage 1.3). The browser then requests `www.google.com`,
and the request looks like this:

```
:method: GET
:scheme: https
:authority: www.google.com
:path: /
user-agent: Mozilla/5.0 ...
accept-encoding: gzip, deflate, br, zstd
cookie: ...
```

**HTTP/2 vs HTTP/1.1:**

- **Binary framing** instead of text
- **Pseudo-headers** (`:method`, `:path`) replace the request line
- **Multiplexing**: many concurrent streams over one TCP connection. This ends the need for the
  ~6 parallel connections per host that browsers opened for HTTP/1.1 (a browser convention, not a
  protocol rule), and removes HTTP-level head-of-line blocking
- **HPACK** header compression with a shared dynamic table — hugely effective because headers repeat
  almost verbatim between requests

**But HTTP/2 still suffers TCP-level head-of-line blocking:** one lost packet stalls *every*
multiplexed stream, because TCP guarantees in-order delivery to the application.

**HTTP/3 fixes exactly that** by running over **QUIC on UDP**, implementing per-stream reliability in
userspace so a loss on stream 3 doesn't stall stream 7. QUIC also folds the transport and TLS
handshakes together and supports **connection migration** via connection IDs — your session survives
a WiFi→mobile-data switch, which a 4-tuple-identified TCP connection cannot.

**How does the browser know it can use HTTP/3?** It can't know from DNS A records alone. Two ways:
- The server advertises it in an **`Alt-Svc` header**. Google sends
  `alt-svc: h3=":443"; ma=2592000` (verified with `curl -sI https://www.google.com`). The browser
  remembers it (`ma` is the lifetime in seconds, here 30 days) and uses QUIC **next time**.
- A **DNS `HTTPS` record** (RFC 9460) can advertise `alpn=h3` before the first connection.

So the **very first visit is usually HTTP/2 over TCP+TLS**, and later visits use **HTTP/3**
(Chrome races QUIC against TCP, with TCP as the fallback). Google originated QUIC.

---

# Stage 9 — The server side

Your connection almost certainly does **not** go straight to a Google datacentre. It ends at a
nearby **Google edge location**. Two mechanisms get you there:

- **DNS-based steering (GeoDNS).** Google's authoritative servers return an IP close to **your
  resolver**, refined by **EDNS Client Subnet**, which tells the server part of your IP. That's
  why `dig +short google.com` returns different IPs in different cities.
- **Anycast**, used for services such as `8.8.8.8` and Google Cloud's global load balancer: one IP
  announced from many places, with BGP picking the nearest.

At the edge, a **Google Front End (GFE)** terminates TLS and forwards the request to backends over
Google's private backbone. (Separately, **Google Global Cache** nodes sit *inside* ISP networks,
but they serve cacheable content such as YouTube video, not your search request.)

Generically:

```
Anycast edge → L4 load balancer → L7 reverse proxy / ingress
  → application → cache → database
  → response assembled → back out through the same layers
```

---

# Stage 10 — Rendering

```
bytes → characters (per charset) → tokens → nodes → DOM tree
CSS   ──────────────────────────────────────────────→ CSSOM tree
                       ↓
                 RENDER TREE   (DOM + CSSOM, visible elements only)
                       ↓
                 LAYOUT / REFLOW   — compute geometry: position & size
                       ↓
                 PAINT             — rasterize into layers
                       ↓
                 COMPOSITE         — GPU assembles layers in order → pixels
```

**Details that matter:**

- **CSS is render-blocking.** The render tree needs both trees; an unstyled flash is worse than a
  brief delay, so the browser waits.
- **`<script>` is parser-blocking** — because `document.write()` could mutate the DOM at that point.
  `async` and `defer` release it.
- **The preload scanner** runs ahead of the blocked parser, scanning raw HTML for `src`/`href` and
  starting those fetches early. One of the largest real-world performance wins in modern browsers.
- **`display: none`** is excluded from the render tree entirely. **`visibility: hidden`** *is* in it
  — it still occupies layout space.
- **Reflow > repaint > composite** in cost. Animating `transform`/`opacity` stays on the compositor
  and can be GPU-only; animating `width`/`top` forces layout every frame.

---

# Stage 11 — Connection teardown

With keep-alive (HTTP/2 default) the connection stays open. When it closes:

```
FIN → ← ACK → ← FIN → ACK →     then TIME_WAIT (2×MSL; Linux hardcodes 60s)
```

**TIME_WAIT is held by whichever side closes first** (the "active closer"). It exists for two
reasons: a delayed duplicate packet must not be mis-delivered into a new connection that reuses
the same 4-tuple, and if the final ACK is lost, the peer's retransmitted FIN can still be answered.

⚠️ **Precise point about which side hurts:**
- **Client side (outbound connections):** TIME_WAIT sockets hold **ephemeral source ports**, so a
  client making many short connections to one destination **can exhaust ports** (`EADDRNOTAVAIL`).
  Fix: keep-alive/pooling, a wider `ip_local_port_range`, `tcp_tw_reuse`.
- **Server side:** its TIME_WAIT sockets all use the **listening port (443)** and differ only in
  the client's address, so they **do not use up ephemeral ports**. They cost some memory and
  socket-table entries, which is usually harmless (capped by `tcp_max_tw_buckets`).
  `tcp_tw_reuse` does **not** help servers. It applies only to outgoing connections.

---

# See it for yourself — run these

> **Reading this once will not stick. Running it will.**

> **You're on a Mac.** Linux-only commands are marked. Mac equivalents:
> `ip route get X` → `route -n get X` · `ip neigh` → `arp -an` (IPv6: `ndp -an`) ·
> `ip route` → `netstat -rn` · `strace` → not available (`dtruss` needs SIP off; skip it) ·
> `ss` → `netstat -an -p tcp` · `ping -M do -s 1472` → `ping -D -s 1472` ·
> resolver config → `scutil --dns`. Run the Linux ones inside a Linux VM or container, or on a
> cluster node.

```bash
# --- DNS ---
dig +trace google.com          # watch root → .com → authoritative, LIVE
dig google.com +short
dig @8.8.8.8 google.com +stats # note query time; run twice — cached is ~0ms
dig google.com +dnssec
cat /etc/resolv.conf /etc/nsswitch.conf

# --- Routing & ARP ---
ip route get 142.250.194.78    # chosen route, source IP, next hop
ip neigh                       # the ARP cache — find your gateway's MAC
traceroute google.com          # the TTL trick in action
mtr google.com

# --- TCP & TLS ---
sudo tcpdump -i any -n 'host google.com and tcp[tcpflags] & tcp-syn != 0'
curl -v https://google.com
openssl s_client -connect google.com:443 -servername google.com -tls1_3
curl -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" -o /dev/null -s https://google.com

# --- Sockets ---
ss -tanp                       # connection states: ESTABLISHED, TIME_WAIT...
ss -lnt                        # listeners with accept-queue depth
sudo strace -e trace=network -f curl -s https://google.com >/dev/null
```

> **Memorize that `curl -w` one-liner.** It breaks a single request into DNS / TCP / TLS / TTFB —
> it is how you distinguish "the site is slow" from "DNS is slow", and it is a legitimately
> impressive thing to mention in an interview.

---

# The follow-ups Ravi will drill

**Q. What is the destination MAC address in the frame that leaves your laptop?**
The default gateway's — not Google's. ARP cannot cross a router; it is confined to the local
broadcast domain. MAC = local delivery, IP = end-to-end delivery.

**Q. Is the DNS query your laptop sends recursive or iterative?**
Recursive — one query, RD=1, "bring me the answer." The resolver then performs iterative queries
against root, TLD and authoritative servers, each returning a referral rather than recursing.

**Q. Why three packets in the TCP handshake, not two?**
Each side must have its own ISN acknowledged. Two packets can only synchronize one direction.

**Q. TLS 1.3 is 1-RTT. How?**
The client speculatively includes its ECDHE `key_share` in the ClientHello instead of waiting to
learn the server's preference. Wrong guess → `HelloRetryRequest` → one extra RTT.

**Q. Why is SNI sent in plaintext, and why is that a problem?**
The server must know which certificate to present *before* it can encrypt anything. So the hostname
leaks to any observer even over HTTPS. **ECH (Encrypted Client Hello)** fixes it using a key
published in the DNS HTTPS record.

**Q. What is forward secrecy and what gives it to you?**
Ephemeral ECDHE keys, discarded after the session. Recorded traffic stays safe even if the server's
long-term key is later stolen. TLS 1.2's RSA key transport lacked it; TLS 1.3 removed that option.

**Q. The IP changes at each hop, right?**
**No.** IP stays the same end to end (barring NAT). **MAC is rewritten every hop.** TTL decrements
and the header checksum is recalculated.

**Q. How does traceroute work?**
Sends packets with TTL 1, 2, 3… Each router that decrements TTL to zero returns ICMP Time Exceeded,
revealing itself.

**Q. Does DNSSEC encrypt DNS?**
No. Authenticity and integrity only — responses remain plaintext. DoH/DoT provide confidentiality.

**Q. What breaks if you block TCP port 53?**
Any response too large for UDP. The server sets the TC bit expecting a TCP retry, which never
succeeds. DNSSEC and large zones break.

**Q. Where does TLS terminate — at Google's datacentre?**
No. At a nearby Google edge location, which you reach through DNS steering (and anycast for some
services). A **GFE** terminates TLS there and forwards over Google's private backbone.

**Q. The TCP handshake works and small requests are fine, but large uploads hang. What's wrong?**
⭐ A **PMTUD black hole**. A link on the path has a smaller MTU, the router drops the oversized
packet and sends ICMP "Fragmentation Needed", but a firewall is blocking ICMP. The sender never
learns, keeps retransmitting the same oversized packet, and eventually times out. Confirm with
`ping -M do -s 1472` (Linux) / `ping -D -s 1472` (macOS) and `tracepath`. 1472 + 8 (ICMP header)
+ 20 (IP header) = 1500. Common in
VPNs and Kubernetes overlay networks; fix with MSS clamping or a lower pod MTU.

**Q. Why is "block all ICMP" bad advice?**
ICMP isn't just `ping`. **PMTUD depends on it**, so blocking it causes silent black-holing of large
packets. And in IPv6, ICMPv6 carries address resolution and router discovery — blocking it breaks
the protocol entirely.

**Q. How does IPv6 resolve an IP to a MAC address? There's no ARP.**
**NDP (Neighbor Discovery Protocol)** over ICMPv6 — Neighbor Solicitation and Advertisement. It uses
**multicast** to the solicited-node group rather than broadcast, so only the relevant host's NIC is
interrupted. `ip -6 neigh` is the equivalent of the ARP cache.

**Q. How many connections can one machine make to one destination IP and port?**
About **28,000** from one source IP on Linux (28,232 = the default range 32768–60999), because a
connection is identified by the **4-tuple** and only the source port varies. On macOS it's
16,384 (49152–65535). TIME_WAIT makes it worse by holding tuples for 60
seconds. Fixes: connection pooling (best), a wider port range, `tcp_tw_reuse`, or more source IPs.

**Q. Connection refused versus connection timeout — what does each tell you?**
⭐ **Refused** = something actively answered with a **TCP RST**. Usually that's the host itself
because nothing is listening, which means the path works and the service is down. A firewall
configured to **REJECT** (instead of DROP) can also send it. **Timeout** = no response at all:
something silently dropped the packet, typically a firewall or routing problem. One question
splits the problem space in half.

**Q. How does the packet actually find Google across the internet?**
**BGP.** ~75,000 autonomous systems exchange reachability with an AS_PATH. Selection is
**policy-driven** — local preference, then AS path length — **not shortest-path**, which is why
traffic sometimes takes a geographically odd route. Each router does a longest-prefix-match FIB
lookup, decrements TTL and rewrites the L2 header.

**Q. What happens on the receiving machine when the packet arrives?**
NIC validates the FCS and DMAs into the RX ring → interrupt → **NAPI polling** (to avoid interrupt
livelock at high rates) → netfilter PREROUTING → routing decision → protocol demux to TCP → **socket
lookup by 4-tuple** → SYN queue → accept queue → the application's `accept()`.

**Q. Three round trips happen before any HTML moves. Which are they, and what would you do about it?**
DNS, TCP handshake, TLS handshake. **The first load is latency-bound, not bandwidth-bound** — so
more bandwidth doesn't help. A **CDN** cuts all three by moving the endpoint closer; **HTTP/3** saves
one by merging transport and TLS; **keep-alive** removes them entirely for subsequent requests.

---

---

# What breaks at each stage — the troubleshooting view

> **This table turns Q1 from theory into a debugging method.** If he pivots from "what happens?" to
> "so how would you debug it?", this is your answer — and that pivot is very likely.

| Stage | What breaks | What the user sees | How you confirm it |
|-------|-------------|--------------------|--------------------|
| **1 HSTS/URL** | Bad redirect loop, mixed content | `ERR_TOO_MANY_REDIRECTS` | `curl -IL` |
| **2 Cache** | Stale asset served | "It works in incognito" | Hard reload; check `Cache-Control` |
| **3 DNS** | NXDOMAIN, stale record, slow resolver | "Site not found", or slow first load | `dig`, `dig @8.8.8.8`, `dig +trace` |
| **4 Routing/ARP** | No route, wrong gateway, ARP cache poisoned | Total failure, all destinations | `ip route get`, `ip neigh` |
| **4.6 MTU** | ⭐ PMTUD black hole | **Handshake OK, large transfers hang** | `ping -M do -s 1472`, `tracepath` |
| **5 TCP** | Port closed, firewall drop, accept queue full | Connection refused vs **timeout** | `nc -zv`, `ss -lnt` |
| **6 NAT** | Conntrack table full, port exhaustion | Intermittent failures under load | `conntrack -C`, `ss -s` |
| **6.5 BGP** | Route leak, hijack, peering issue | Works from one network, not another | `mtr -z`, check from another ASN |
| **7 TLS** | Expired cert, wrong SAN, **missing intermediate** | Browser warning — or **works in Chrome, fails in curl** | `openssl s_client -showcerts` |
| **8 HTTP** | 4xx/5xx, keep-alive mismatch | Error page, or **intermittent 502s** | `curl -v`, check both idle timeouts |
| **9 Server** | Backend down, DB slow | 502 / 503 / 504 | Upstream logs, `pg_stat_activity` |
| **10 Render** | Render-blocking JS/CSS | Blank screen, slow paint | DevTools Performance panel |

### ⭐ Connection refused vs timeout — a distinction that matters

- **Connection refused** → something actively sent a **TCP RST**. Usually the host, because
  nothing is listening on that port: **the path works, the service is down.** (A firewall set to
  REJECT can also produce this.)
- **Timeout** → **no response at all.** A firewall silently dropped it, or the host is unreachable.
  **Look at the network/firewall first.** (Exception: a full accept queue also looks like a hang.
  See Stage 5.)

**One question — "refused or timeout?" — splits the entire problem space in half.** Very good to say.

---

# Where does the time actually go?

> If he asks *"where would you optimise?"*, don't guess — name the budget.

| Stage | Typical cost | Notes |
|-------|-------------|-------|
| DNS (uncached) | **20–120 ms** | 0 ms if cached. `ndots` can multiply it |
| TCP handshake | **1 × RTT** | ~30 ms domestic, ~200 ms intercontinental |
| TLS 1.3 handshake | **1 × RTT** | TLS 1.2 costs 2. Resumption is still 1 RTT (it skips certificate work); **0-RTT only with early data**, which is replayable |
| **Total before the request is even sent** | **DNS + 2 × RTT** (≈ 3 round trips) | ⭐ This is the number to quote. Strictly, the DNS round trip is to the resolver, not to Google |
| TTFB (server processing) | 50–500 ms | Usually the largest single component |
| Content transfer | Varies | Bandwidth × size |
| Render | 100 ms – seconds | Render-blocking resources dominate |

### What this tells you about optimisation

- **Latency, not bandwidth, dominates the first load.** Three round trips before a single byte of
  HTML moves. Doubling bandwidth changes nothing; halving RTT halves the setup cost.
- **That is the entire business case for a CDN** — it doesn't make the server faster, it **moves the
  endpoint closer**, cutting every one of those round trips.
- **HTTP/3 saves a full RTT** by merging the transport and TLS handshakes. **0-RTT resumption saves
  another.**
- **Connection reuse (keep-alive) eliminates the handshakes entirely** for subsequent requests —
  which is why connection pooling is usually the single biggest win in a service-to-service path.

---

# Don't say these

| ❌ | ✅ |
|---|---|
| "The IP changes at each hop" | **MAC** changes every hop; IP is end-to-end |
| "My laptop ARPs for Google's MAC" | ARP cannot cross a router. You ARP for the **gateway** |
| "DNS is UDP" | UDP **by default**; TCP on truncation (TC bit) and for zone transfers |
| "The browser sends a recursive query to the root server" | The stub queries **one resolver**; the resolver queries the hierarchy **iteratively** |
| "TLS encrypts the connection, so nothing leaks" | **SNI, destination IP, DNS, and traffic size/timing all leak** |
| "TCP handshake is just saying hello" | It negotiates **ISN, MSS, window scale, SACK, timestamps** |
| "Block all ICMP for security" | ⭐ Breaks **PMTUD** → black hole. Breaks IPv6 entirely |
| "google.com is on the HSTS preload list" | It isn't (checked 19 Dec 2026). Chrome's **HTTPS-Upgrades** tries HTTPS first; the server then 301s to `www` |
| "Server TIME_WAIT exhausts ephemeral ports" | Ephemeral-port exhaustion is a **client-side** (outbound) problem |
| "The browser always uses HTTP/3 with Google" | First visit is usually **h2**; **Alt-Svc** advertises h3 for later visits |
| "HTTPS means the site is safe" | It means the **transport** is protected and the **domain** is verified. Nothing about the site's intent |

---

# Sources

Verified against these while writing — RFCs are the authority where they conflict with tutorials.

**Primary (RFCs):**
[RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) ·
[RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) ·
[RFC 1035 — DNS](https://www.rfc-editor.org/rfc/rfc1035.html) ·
[RFC 2308 — Negative caching](https://www.rfc-editor.org/rfc/rfc2308.html) ·
[RFC 6891 — EDNS(0)](https://www.rfc-editor.org/rfc/rfc6891.html) ·
[RFC 9460 — SVCB/HTTPS records](https://www.rfc-editor.org/rfc/rfc9460.html) ·
[RFC 8305 — Happy Eyeballs v2](https://www.rfc-editor.org/rfc/rfc8305.html) ·
[RFC 6528 — ISN randomization](https://www.rfc-editor.org/rfc/rfc6528.html) ·
[RFC 6928 — Initial window of 10](https://www.rfc-editor.org/rfc/rfc6928.html) ·
[RFC 9000 — QUIC](https://www.rfc-editor.org/rfc/rfc9000.html) ·
[RFC 4861 — IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc4861.html)

**Secondary:**
[MDN — Critical rendering path](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Critical_rendering_path) ·
[MDN — Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security) ·
[Chromium — HSTS](https://www.chromium.org/hsts/) ·
[HSTS Preload List](https://hstspreload.org/) ·
[Cybersecify — TLS 1.3 / RFC 8446 walkthrough](https://cybersecify.com/blog/tls-1-3-modern-standard/) ·
[LogicMonitor — TLS 1.2 vs 1.3](https://www.logicmonitor.com/deep-dive/http3-vs-http2/tls1-2-vs-1-3) ·
[OneUptime — DNS resolution step by step](https://oneuptime.com/blog/post/2026-03-20-understand-dns-resolution-process/view) ·
[OneUptime — TCP three-way handshake](https://oneuptime.com/blog/post/2026-03-20-tcp-three-way-handshake/view) ·
[Microsoft Learn — Three-way handshake](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/three-way-handshake-via-tcpip) ·
[learncisco.net — IP routing process](https://www.learncisco.net/courses/icnd-1/lan-connections/packet-delivery-process-at-l3.html) ·
[Internet Society — DNS Privacy](https://www.internetsociety.org/resources/deploy360/dns-privacy/intro/)

**Books worth owning if you want to go further:**
- *TCP/IP Illustrated, Vol. 1* — Stevens & Fall (the definitive reference for Stages 4–6)
- *Computer Networking: A Top-Down Approach* — Kurose & Ross (best for building intuition)
- *High Performance Browser Networking* — Ilya Grigorik ([free online](https://hpbn.co/)) — ⭐ **this
  book is essentially Q1 in long form, and is the single best match for this question**

---

## Hands-on for this question
See **`LABS.md` → Lab 1 (Packet capture of a full page load)**. That single lab makes every stage
above visible in one screen.
