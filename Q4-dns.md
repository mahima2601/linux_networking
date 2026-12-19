# Q4 — DNS: How It Works, and Every Query Type

> **Ravi explicitly asked for "recursive query (all query)".** That means he wants the
> recursive-vs-iterative distinction stated precisely. **Part 3 is the highest-value section in this
> file — learn it word for word.**

---

## The opening answer (60 seconds)

> "DNS is a hierarchical, globally distributed database that maps names to records — most commonly
> hostname to IP.
>
> There are four roles: my machine's **stub resolver**, a **recursive resolver**, the **root and TLD
> servers**, and the **authoritative server** for the domain.
>
> The critical distinction is that **my machine sends exactly one recursive query** — 'go find this
> and bring me the answer' — and the resolver then performs a **series of iterative queries** on my
> behalf, walking down the hierarchy. Each server it asks returns either a referral to the next
> level or the final answer. The hierarchy servers never recurse themselves.
>
> The whole thing scales because every layer caches, governed by TTLs."

---

# Part 1 — The hierarchy

```
                        .  (root)
                        │
        ┌───────────────┼───────────────┬──────────────┐
       com             org             in            uk        ← TLDs
        │               │               │              │
   ┌────┴────┐          │          ┌────┴────┐     ┌────┴───┐
 google   kotak811   wikipedia   co.in    gov.in   co.uk   ac.uk
    │
  www.google.com.    ← FQDN (note the trailing dot = the root)
```

**Read a domain name right to left** — that is the direction of the hierarchy.

### TLD types

| Type | Examples |
|------|----------|
| **gTLD** (generic) | `.com`, `.org`, `.net`, `.info` |
| **ccTLD** (country code) | `.in`, `.uk`, `.de`, `.jp` |
| **New gTLD** | `.dev`, `.app`, `.bank`, `.cloud` |
| **Infrastructure** | `.arpa` (used for reverse DNS) |

**`.bank` is worth knowing for a banking interview** — it's a restricted TLD requiring verification
of a real banking charter, and it enforces DNSSEC and strong TLS.

### Zones and delegation

A **zone** is an administrative unit of the namespace. `google.com` is a zone; Google runs its own
authoritative servers for it.

**Delegation** is how the hierarchy is stitched together: the `.com` zone contains **NS records**
pointing at `google.com`'s nameservers. `.com` doesn't know Google's IP addresses — it only knows
who to ask.

---

# Part 2 — Record types

| Type | Purpose | Example |
|------|---------|---------|
| **A** | IPv4 address | `google.com. 300 IN A 142.250.194.78` |
| **AAAA** | IPv6 address | `google.com. IN AAAA 2404:6800:...` |
| **CNAME** | Alias to another **name** | `www.example.com. IN CNAME example.com.` |
| **MX** | Mail exchanger (has a priority) | `example.com. IN MX 10 mail.example.com.` |
| **NS** | Delegation — the authoritative nameservers | `example.com. IN NS ns1.example.com.` |
| **SOA** | Start of Authority — zone metadata | see below |
| **TXT** | Arbitrary text — SPF, DKIM, domain verification | `"v=spf1 include:_spf.google.com ~all"` |
| **PTR** | Reverse: IP → name | `78.194.250.142.in-addr.arpa. IN PTR ...` |
| **SRV** | Service location (port + host) | `_sip._tcp.example.com. IN SRV 10 60 5060 sip.example.com.` |
| **CAA** | Which CAs may issue certs for this domain | `example.com. IN CAA 0 issue "letsencrypt.org"` |
| **HTTPS / SVCB** | Modern: IP + ALPN + ECH keys in one lookup (RFC 9460) | enables HTTP/3 without an upgrade dance |
| **DNSKEY / RRSIG / DS / NSEC** | DNSSEC | see Part 6 |

### ⭐ CNAME rules — a classic interview question

1. **A CNAME cannot coexist with any other record for the same name.**
   If `www.example.com` is a CNAME, it cannot also have a TXT or MX record. RFC-forbidden.
2. **A CNAME cannot exist at the zone apex** (`example.com` itself), because the apex *must* have
   SOA and NS records — which would violate rule 1.
3. **This is why "ALIAS" / "ANAME" / "CNAME flattening" exists** — providers like Route 53
   (`ALIAS`), Cloudflare and DNSimple resolve the target server-side and return an A record,
   giving CNAME-like behaviour at the apex.
4. **A CNAME costs an extra lookup** — resolve the alias, then resolve the target.

> **Practical version:** *"You can't point `example.com` at an ELB with a CNAME, because the apex
> needs SOA and NS records. That's why Route 53 has ALIAS records."* That answer proves you've done
> this in production.

### The SOA record — know the fields

```
example.com. IN SOA ns1.example.com. admin.example.com. (
    2026090901  ; Serial   — increment on every change; secondaries compare it
    7200        ; Refresh  — how often a secondary checks the primary
    3600        ; Retry    — retry interval if refresh failed
    1209600     ; Expire   — secondary stops answering after this without contact
    3600 )      ; Minimum  — ⭐ TTL for NEGATIVE caching (NXDOMAIN)
```

> **The MINIMUM field is the exam question.** It is **not** the default record TTL (that was its
> original meaning, redefined by RFC 2308). It is the **negative cache TTL** — how long resolvers
> remember that a name does *not* exist. This is why a newly created record can appear broken for a
> while: the resolver cached the **absence**.

---

# Part 3 — ⭐ Recursive vs iterative (THE key section)

```
YOUR LAPTOP (stub resolver)
    │
    │  ①  "What is www.google.com? Go find out and bring me the answer."
    │      ═══ RECURSIVE QUERY.  RD (Recursion Desired) flag = 1 ═══
    ▼
RECURSIVE RESOLVER  (8.8.8.8, 1.1.1.1, or your ISP's)
    │
    │  ②  "www.google.com?"     ──► ROOT SERVER (.)
    │      ◄── "I don't know. Ask the .com servers: a.gtld-servers.net ..."
    │          [REFERRAL — NS records in AUTHORITY + glue in ADDITIONAL]
    │
    │  ③  "www.google.com?"     ──► .COM TLD SERVER (Verisign)
    │      ◄── "I don't know. Ask ns1.google.com (216.239.32.10)"
    │          [REFERRAL]
    │
    │  ④  "www.google.com?"     ──► ns1.google.com (AUTHORITATIVE)
    │      ◄── "A = 142.250.194.78"
    │          [ANSWER — AA (Authoritative Answer) flag = 1]
    │
    │      ═══ ② ③ ④ are ALL ITERATIVE QUERIES.  RD = 0 ═══
    ▼
Returns the answer to the laptop. Caches every record for its TTL.
```

## Say this out loud, exactly:

> **"My machine sends exactly ONE recursive query. The resolver then performs a SEQUENCE of
> iterative queries on my behalf. The hierarchy servers never recurse — they only ever return a
> referral to the next level down, or the final answer."**

### The distinction in one table

| | Recursive query | Iterative query |
|---|---|---|
| **Asked by** | Stub resolver (your OS) | Recursive resolver |
| **Asked of** | Recursive resolver | Root / TLD / authoritative |
| **RD flag** | 1 | 0 |
| **Means** | "Do the work, bring the answer" | "Tell me what you know" |
| **Response** | The final answer | A referral, or the answer |
| **Server holds state?** | Yes — it tracks the chain | No — stateless |

### Why the root servers refuse to recurse

They handle enormous query volume. Recursion would require holding per-query state and doing the
downstream work. Returning a referral is **stateless and cheap** — the same architectural instinct
as keeping a service tier stateless so it can scale horizontally.

### The four roles

| Role | Job |
|------|-----|
| **Stub resolver** | In your OS/libc. Knows nothing; forwards everything |
| **Recursive resolver** | Does the walking. Caches aggressively. This is `8.8.8.8` |
| **Root / TLD servers** | Return referrals only. Never the final answer for a normal domain |
| **Authoritative server** | Holds the actual zone data. Answers with `AA=1` |

### Forwarding resolvers

A fourth pattern: your home router or corporate DNS is often a **forwarder** — it doesn't do the
iterative walk itself, it just passes the recursive query upstream and caches the result. CoreDNS in
Kubernetes does this for external names (via the `forward` plugin).

---

# Part 4 — Caching and TTL

Caching happens at **every** layer:

```
Browser cache → OS cache → Router → ISP resolver → (authoritative)
```

**TTL** is set by the zone owner per record.

| TTL | Trade-off |
|-----|-----------|
| Low (60s) | Fast changes, more query load. **Set this before a planned migration** |
| High (86400s) | Fewer queries, faster average resolution. Changes take a day to take effect |

> ### ⭐ "DNS propagation" does not exist
>
> **There is no propagation.** Nothing is pushed anywhere. When you change a record it is live on
> the authoritative server **immediately**. What you're waiting for is **caches around the world
> expiring their old copies** — governed entirely by the TTL you set *before* the change.
>
> **This is why you lower TTL 24–48 hours ahead of a migration.** Saying this proves operational
> experience. It's also directly relevant to your DR work — **DNS TTL is a hard floor on RTO**.

### Negative caching (RFC 2308)

NXDOMAIN responses are cached too, using the **SOA MINIMUM** field. A typo'd lookup, or a query made
before you created the record, gets remembered as "doesn't exist" for that duration.

---

# Part 5 — The wire protocol

### Transport

- **UDP port 53** — the default. Connectionless, one packet each way, low overhead
- **Original limit: 512 bytes**
- **EDNS(0)** (RFC 6891) advertises a larger buffer (commonly 1232 or 4096 bytes) via an **OPT
  pseudo-record**
- If a response still doesn't fit: the server sets the **TC (truncated) bit**, and the client
  **retries the whole query over TCP/53**
- **TCP/53 is also used for zone transfers (AXFR/IXFR)** between primary and secondary servers

> **"Blocking TCP/53 breaks DNS"** — a great point to volunteer. Firewall rules that allow only
> UDP/53 silently break DNSSEC responses and any large answer. The server sets TC expecting a TCP
> retry that never succeeds, and the client just times out.

### Message format

```
┌─────────────────────────────────────────────────┐
│ HEADER                                          │
│  ID (16 bits)                                   │
│  Flags: QR OPCODE AA TC RD RA Z RCODE           │
│  QDCOUNT ANCOUNT NSCOUNT ARCOUNT                │
├─────────────────────────────────────────────────┤
│ QUESTION      www.google.com  IN  A             │
├─────────────────────────────────────────────────┤
│ ANSWER        www.google.com 300 IN A 142.250…  │
├─────────────────────────────────────────────────┤
│ AUTHORITY     NS records (referrals live here)  │
├─────────────────────────────────────────────────┤
│ ADDITIONAL    glue records, EDNS OPT            │
└─────────────────────────────────────────────────┘
```

### The flags

| Flag | Meaning |
|------|---------|
| **QR** | 0 = query, 1 = response |
| **AA** | **Authoritative Answer** — this server owns the zone |
| **TC** | **Truncated** — retry over TCP |
| **RD** | **Recursion Desired** — ⭐ set by the stub, cleared for iterative queries |
| **RA** | **Recursion Available** — the server is willing to recurse |
| **RCODE** | 0 NOERROR · 1 FORMERR · 2 **SERVFAIL** · 3 **NXDOMAIN** · 5 REFUSED |

**SERVFAIL vs NXDOMAIN** — a good distinction: NXDOMAIN means *authoritatively, this name does not
exist*. SERVFAIL means *something went wrong* — an upstream failure, or a **DNSSEC validation
failure**. Debugging a DNSSEC problem almost always starts with an unexplained SERVFAIL.

### Glue records

`google.com`'s nameserver is `ns1.google.com`. To resolve `google.com` you need `ns1.google.com`'s
address — which lives inside `google.com`. **Circular.**

So the `.com` TLD returns the **A record for `ns1.google.com` in the ADDITIONAL section** alongside
the NS referral. That is a **glue record**. Without it, resolution is impossible.

**Glue is only needed when the nameserver is inside the zone it serves** (in-bailiwick). If
`example.com` uses `ns1.cloudflare.com`, no glue is required — that name is resolvable
independently.

---

# Part 6 — DNSSEC

DNS has **no authentication by default** — any response that arrives with the right transaction ID
and port is accepted. This enables **cache poisoning** (the Kaminsky attack, 2008).

**DNSSEC** signs records so a resolver can verify authenticity.

### The records

| Record | Purpose |
|--------|---------|
| **DNSKEY** | The zone's public key (a ZSK for records, a KSK for the DNSKEY set) |
| **RRSIG** | The signature over a record set |
| **DS** | Delegation Signer — a **hash of the child's KSK, published in the PARENT zone** |
| **NSEC / NSEC3** | Authenticated denial of existence — proves a name genuinely doesn't exist |

### The chain of trust

```
Root zone KSK  ← the "trust anchor", shipped with resolver software
      │  signs
      ▼
Root's DS record for .com  →  validates .com's DNSKEY
      │  signs
      ▼
.com's DS record for example.com  →  validates example.com's DNSKEY
      │  signs
      ▼
example.com's RRSIG over its A record  →  the answer is authentic ✅
```

Each level vouches for the next, anchored at the root — **exactly the same trust model as an X.509
certificate chain.** Drawing that parallel out loud is a strong move.

> ### ⚠️ DNSSEC provides authenticity and integrity. It does NOT provide confidentiality.
> **Responses are still plaintext and fully visible on the wire.** This is a classic interview trap.
> For confidentiality you need **DoH / DoT / DoQ**.

**NSEC3 vs NSEC:** plain NSEC lets an attacker "walk" the zone and enumerate every name in it, by
following the sorted chain of "nothing exists between X and Y". NSEC3 hashes the names to prevent
that enumeration.

---

# Part 7 — Encrypted DNS

| Protocol | Port | Notes |
|----------|------|-------|
| **DoT** — DNS over TLS | 853 | Dedicated port → **easy for a network admin to see and block** |
| **DoH** — DNS over HTTPS | 443 | Indistinguishable from normal web traffic → **hard to block**, which is exactly why enterprises dislike it |
| **DoQ** — DNS over QUIC | 853/UDP | Newer; lower latency |

**All of these encrypt only the stub → recursive resolver hop.** The resolver's iterative queries to
root/TLD/authoritative are still plaintext.

**The trade-off worth naming:** DoH improves privacy from your ISP but **centralizes** DNS with a
handful of large providers, and it bypasses enterprise DNS-based filtering and split-horizon setups
— a genuine operational headache.

---

# Part 8 — DNS in Kubernetes (your strongest angle)

**CoreDNS** is the cluster DNS server (it replaced kube-dns).

### Service records

```
<service>.<namespace>.svc.cluster.local          → the Service ClusterIP
<pod-ip-dashed>.<namespace>.pod.cluster.local    → a pod
_<port>._<proto>.<service>.<ns>.svc.cluster.local → SRV record
```

**Headless services** (`clusterIP: None`) return the **individual pod IPs** instead of a single
ClusterIP — which is how StatefulSets give each pod a stable DNS name. Directly relevant to running
PostgreSQL or any clustered database in Kubernetes.

### The `ndots:5` problem

```
/etc/resolv.conf inside a pod:
  search   default.svc.cluster.local svc.cluster.local cluster.local
  options  ndots:5
```

Any name with **fewer than 5 dots** is tried against every search domain first:

```
google.com.default.svc.cluster.local   → NXDOMAIN
google.com.svc.cluster.local           → NXDOMAIN
google.com.cluster.local               → NXDOMAIN
google.com                             → ✅ finally
```

**Four lookups — eight round trips, since A and AAAA are queried in parallel — for one external
name.** At scale this is a meaningful share of CoreDNS load and adds real latency to every outbound
API call.

**Fixes:**
- Use a **trailing dot** (`google.com.`) — an FQDN skips the search list entirely
- Set a per-pod `dnsConfig` with `ndots: 2`
- Deploy **NodeLocal DNSCache** — a per-node caching DaemonSet that also converts to TCP upstream,
  avoiding the conntrack race
- Autopath in CoreDNS

> **Also worth mentioning:** the classic Kubernetes DNS intermittent-failure bug was a **conntrack
> race on parallel A/AAAA UDP queries** from the same socket (the `--single-request-reopen` /
> `use-vc` workarounds). It manifests as ~5-second DNS timeouts. If you've seen this, it's a great
> war story.

### Split-horizon DNS

The same name resolving differently depending on who asks — internal clients get a private IP,
external clients get a public one. Common in banks. CoreDNS does this with the `rewrite` or `view`
plugins; corporate networks do it with separate internal/external zones.

---

# Part 9 — DNS-based traffic management

| Technique | How | Limitation |
|-----------|-----|------------|
| **Round-robin** | Multiple A records, order rotated | No health checking — a dead server still gets returned |
| **Weighted** | Percentage split across records | Coarse; cache-dependent |
| **GeoDNS** | Answer based on the resolver's location | Sees the *resolver's* IP, not the client's (EDNS Client Subnet partially fixes this) |
| **Latency-based** | Route 53 uses measured latency | Provider-specific |
| **Failover** | Health check + swap the record | ⭐ **Bounded by TTL — this is your DR RTO floor** |
| **Anycast** | Same IP announced from many locations; BGP picks | Better than DNS for failover — sub-second, no cache dependency |

> **Connect this to your DR work:** DNS failover cannot be faster than the TTL, and some resolvers
> and Java clients ignore TTLs entirely and cache indefinitely. That is exactly why your DR
> reference architecture treats **DNS TTL as a hard floor on RTO**, and why anycast or a global
> load balancer is preferred where sub-minute failover is required.

---

# Part 10 — Tools

```bash
# The single best DNS learning command — watch the full iterative walk live
dig +trace google.com

# Basic
dig google.com                    # full response with all sections
dig google.com +short             # just the answer
dig google.com MX
dig google.com NS
dig google.com SOA
dig google.com ANY                # often refused now (RFC 8482, anti-amplification)

# Query a specific server — bypasses your local resolver entirely
dig @8.8.8.8 google.com
dig @1.1.1.1 google.com

# Ask the authoritative server directly (no cache in the way)
dig @ns1.google.com google.com +norecurse

# Timing — run twice; the second is cached
dig google.com +stats | grep "Query time"

# Reverse lookup
dig -x 8.8.8.8

# DNSSEC
dig google.com +dnssec
dig cloudflare.com +dnssec +multi
delv cloudflare.com               # performs full validation

# See the flags in the response header (look for: qr rd ra aa)
dig google.com | grep flags

# Local config
cat /etc/resolv.conf
cat /etc/nsswitch.conf
resolvectl status                 # systemd-resolved
scutil --dns                      # macOS

# In a Kubernetes pod
kubectl run -it --rm dnsutils --image=registry.k8s.io/e2e-test-images/jessie-dnsutils:1.3 -- bash
```

---

# Part 11 — Common failures and how to diagnose

| Symptom | Likely cause | Diagnosis |
|---------|--------------|-----------|
| "Changed the record, still old IP" | Cached — TTL not yet expired | `dig @authoritative-ns name` bypasses caches |
| NXDOMAIN for a record that exists | Negative cache from before creation | Wait out the SOA MINIMUM, or query authoritative |
| Works from one network, not another | Split-horizon, or a broken resolver | `dig @8.8.8.8` vs `dig @internal-ns` |
| Intermittent 5-second delays | ⭐ conntrack race on parallel A/AAAA in k8s | `use-vc` / NodeLocal DNSCache |
| SERVFAIL | Upstream failure, or **DNSSEC validation failure** | `dig +cd` (checking disabled) — if it works, it's DNSSEC |
| Slow external lookups in a pod | `ndots:5` search-list expansion | Trailing dot, or `dnsConfig` |
| Lame delegation | NS record points at a server not authoritative for the zone | `dig NS` at parent vs child, compare |
| Missing glue | In-bailiwick NS without an A record in the parent | `dig +trace` will stall |

---

# Interview follow-ups with answers

**Q. Explain recursive vs iterative.**
Use Part 3 verbatim. One recursive query from the stub; a sequence of iterative queries by the
resolver; hierarchy servers return referrals, never recurse.

**Q. How many root servers are there?**
13 *names* (a–m.root-servers.net), because 13 NS records with IPv4 glue was the maximum that fit in
a 512-byte UDP response. But **over 1,900 physical instances**, reachable by **anycast**.

**Q. Why can't you have a CNAME at the zone apex?**
The apex must carry SOA and NS records, and a CNAME cannot coexist with any other record for the
same name. Hence ALIAS/ANAME/flattening.

**Q. Is DNS UDP or TCP?**
Both. UDP/53 by default; TCP/53 when the response exceeds the buffer (TC bit set) and for zone
transfers. Blocking TCP/53 breaks DNSSEC and large responses.

**Q. What is a glue record?**
An A record for a nameserver, published in the parent zone, breaking the circular dependency when
the nameserver lives inside the zone it serves.

**Q. Does DNSSEC encrypt my queries?**
No — authenticity and integrity only. Responses stay plaintext. DoH/DoT/DoQ provide encryption.

**Q. What is DNS propagation and how long does it take?**
There's no propagation — changes are immediate on the authoritative server. You're waiting for
caches to expire, which is exactly the TTL you set beforehand. That's why you lower TTL before a
migration.

**Q. What does the SOA MINIMUM field control?**
Negative caching TTL — how long NXDOMAIN is remembered. Not the default record TTL (that was its
original 1987 meaning, redefined by RFC 2308).

**Q. How does DNS failover work and what's its limitation?**
Health check plus a record swap. Bounded by TTL, and some clients — notably older JVMs — cache
indefinitely regardless of TTL. Anycast or a global load balancer is better when you need
sub-minute failover.

**Q. What's the difference between NXDOMAIN and SERVFAIL?**
NXDOMAIN = authoritatively, this name does not exist. SERVFAIL = the resolver could not produce an
answer — upstream failure or DNSSEC validation failure.

---

## Hands-on for this question
See **`LABS.md` → Lab 2 (DNS deep dive)** — `dig +trace` annotated line by line, then run your own
authoritative server, create records, break DNSSEC, and watch negative caching happen.
