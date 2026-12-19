# DRILL — Self-Test Question Bank

> **This file exists because your failure was RECALL, not knowledge.**
>
> Reading produces *recognition* ("yes, I've seen that"). Interviews demand *recall* ("here is the
> answer, unprompted, under pressure"). They are different skills and only one of them is trained by
> reading.
>
> **How to use it:** cover the answers. Say your answer OUT LOUD — not in your head, out loud, in
> full sentences. Then check. Anything you can't say out loud, you don't know yet.

---

## Ravi's interview style — what these drills simulate

He goes **three levels deep**. He doesn't ask a question and move on; he asks, then asks *why*, then
asks *why* again. Most of the drills below are therefore written as **chains**:

```
LEVEL 1  → the question anyone would ask
LEVEL 2  → "why?" / "how does that work?"
LEVEL 3  → the one that separates people who read from people who understand
```

**Practise the chain, not the single answer.** Getting level 1 right and freezing at level 2 is
exactly what happened last time.

---
---

# 🔴 TIER 1 — MUST KNOW COLD
*If you can't answer these instantly, nothing else matters.*

---

### CHAIN 1 — The opener
**L1.** What happens when you open google.com?
**L2.** Which stage would you say is most likely to fail in production?
**L3.** Where does TLS actually terminate — at Google's datacentre?

---

### CHAIN 2 — ⭐ The one you must not miss
**L1.** After DNS resolves, your laptop builds a frame. What is the **destination MAC address**?
**L2.** Why isn't it Google's MAC?
**L3.** So what changes at each router hop, and what stays the same?
**L4.** How does `traceroute` exploit that?

---

### CHAIN 3 — ⭐ He asked for this by name
**L1.** Explain recursive vs iterative DNS queries.
**L2.** How many recursive queries does your laptop send to resolve one name?
**L3.** Why do the root servers refuse to recurse?
**L4.** What flag in the DNS header distinguishes the two?

---

### CHAIN 4 — ⭐ He asked for this by name
**L1.** What are the Linux process states?
**L2.** Why can't you `kill -9` a process in D state?
**L3.** What's the operational consequence for monitoring?
**L4.** Give me a real-world cause of processes stuck in D.

---

### CHAIN 5 — ⭐ He asked for this by name
**L1.** Explain Linux permissions.
**L2.** Can you delete a file you don't own and have no write permission on?
**L3.** So how does `/tmp` stay safe at 777?
**L4.** What are setuid and setgid, and give me a real example of each?

---

### CHAIN 6 — Zombies
**L1.** What is a zombie process?
**L2.** How do you kill one?
**L3.** What's the difference between a zombie and an orphan?
**L4.** Why does this matter inside a container?

---

### CHAIN 7 — TCP
**L1.** Walk me through the TCP three-way handshake.
**L2.** Why three messages and not two?
**L3.** What's actually negotiated besides "hello"?
**L4.** What happens server-side if the application is slow to call `accept()`?

---

### CHAIN 8 — TLS
**L1.** How does SSL/TLS work?
**L2.** TLS 1.3 is one round trip. How?
**L3.** What does `CertificateVerify` prove that the certificate alone doesn't?
**L4.** What is forward secrecy and what gives it to you?

---

### CHAIN 9 — Encryption
**L1.** How does encryption work?
**L2.** Symmetric or asymmetric — which does TLS use?
**L3.** Why not use asymmetric for everything?
**L4.** Is hashing a form of encryption?

---

### CHAIN 10 — Data stores
**L1.** How would you classify data stores?
**L2.** Explain ACID.
**L3.** Explain CAP.
**L4.** The C in ACID and the C in CAP — same thing?

---

### CHAIN 11 — HTTP
**L1.** Is HTTP stateful or stateless? How do logins work then?
**L2.** Difference between HTTP and HTTPS?
**L3.** What does HTTPS **not** hide?
**L4.** Why did we need HTTP/3 when HTTP/2 already had multiplexing?

---
---

# 🟡 TIER 2 — WILL DIFFERENTIATE YOU

**12.** Why is SNI sent in plaintext, and why is that a problem?
**13.** What is a glue record and what problem does it solve?
**14.** How many root DNS servers are there?
**15.** Why can't you have a CNAME at a zone apex?
**16.** What does `Cache-Control: no-cache` mean?
**17.** 401 vs 403?
**18.** 502 vs 503 vs 504?
**19.** 301 vs 307 — why does it matter for a form submission?
**20.** SIGTERM vs SIGKILL. Which signals cannot be caught?
**21.** What is `umask` and how does it work?
**22.** What does `ndots:5` do and why does it hurt in Kubernetes?
**23.** What is MVCC and what does it cost you?
**24.** Explain database isolation levels and the anomalies each prevents.
**25.** What is idempotency and why does it matter operationally?
**26.** Who enforces CORS?
**27.** Explain fork/exec and copy-on-write.
**28.** What are namespaces and cgroups?
**29.** What is envelope encryption and why is it used?
**30.** What's the difference between an ACL and standard permissions? How do you spot one?
**31.** Difference between a hard link and a symbolic link?
**32.** What is a nonce and why must it never repeat?
**33.** MAC vs digital signature?
**34.** What is DNSSEC — and does it encrypt anything?
**35.** What is the WAL and why does it make writes faster, not slower?
**35a.** TCP connects fine and small requests work, but large uploads hang. What's wrong?
**35b.** Why is "block all ICMP" bad advice?
**35c.** IPv6 has no ARP. What replaces it, and why is it better?
**35d.** How many connections can one machine open to a single destination IP:port?
**35e.** Connection *refused* vs connection *timeout* — what does each tell you?
**35f.** How does a packet find its way across the internet between ISPs?

---
---

# 🟢 TIER 3 — BONUS DEPTH
*Volunteer one of these and it's memorable.*

**36.** Why do we use HMAC instead of `hash(key + message)`?
**37.** Why is a 256-bit ECC key equivalent to a 3072-bit RSA key?
**38.** Why is `sha256()` the wrong function for storing passwords?
**39.** Why is ECB mode broken? Name the famous illustration.
**40.** What's the leftmost-prefix rule for composite indexes?
**41.** What does PACELC add to CAP?
**42.** What is capital `S` vs lowercase `s` in `ls -l` output?
**43.** What are Linux capabilities and why are they better than setuid?
**44.** Why does `chattr +i` block even root?
**45.** What does `nsenter` let you do that `docker exec` doesn't?
**46.** Why does load average go to 40 while the CPU sits idle?
**47.** Why did HTTP/1.1 pipelining fail?
**48.** What is 0-RTT in TLS 1.3 and what's the danger?
**49.** Why does an OCSP failure "fail open", and what does that imply?
**50.** What does `tcpdump` show packets larger than the MTU?

---
---

# ⚡ RAPID FIRE
*30 seconds each. Say them out loud in one pass.*

DNS port · HTTPS port · SSH port · What is `/etc/shadow` for · Default umask ·
`chmod 644` in words · What is PID 1 · Which two signals can't be caught · TTL field purpose ·
What does `ss -tulpn` show · Difference between `df` and `du` · What is an inode ·
What does `dig +trace` do · What is an ETag · What is `X-Forwarded-For` · What is a CSR ·
What does `curl -k` actually do · Default Postgres isolation level · What is `Retry-After` ·
What is anycast

---
---

# 🎯 SCENARIO DRILLS
*These test judgement, not recall. Structure: clarify → mitigate → narrow.*

**S1.** A website is slow. No errors anywhere. Where do you start?

**S2.** `df -h` shows 40% free but writes fail with "No space left on device". Two possible causes —
what are they and how do you tell them apart?

**S3.** A certificate works in Chrome but fails in `curl` and in a Java client. What's wrong?

**S4.** Users report intermittent 502s at a low but steady rate. Backend logs show no errors. What's
your hypothesis?

**S5.** You changed a DNS record 20 minutes ago. Some users see the new IP, some see the old one.
Explain.

**S6.** A process won't die, even with `kill -9`. What's going on and what do you do?

**S7.** Load average is 40. `top` shows CPU mostly idle. What's happening?

**S8.** A pod can reach the internet but resolving `api.internal` takes 5 seconds. Why?

**S9.** After a deploy, you see a burst of 502s that clears within 30 seconds. Every deploy. Why?

**S10.** How would you design DNS failover for a multi-region service, and what's its floor on RTO?

---
---
---
---

# ═══════════ ANSWERS ═══════════

---

## CHAIN 1
**L1.** Eight stages: browser parses the URL and checks HSTS → cache checks → DNS resolution →
kernel routing decision and ARP → TCP handshake → TLS handshake → HTTP request → server response →
render. *Give the map, then ask which layer he wants.*
**L2.** DNS and TLS, in my experience — DNS because of caching and TTL surprises, TLS because of
expiry and chain problems. Both fail in ways that look like "the site is down".
**L3.** No. Google announces its IPs via **anycast** from hundreds of edge POPs, often inside your
own ISP. A **Google Front End** terminates TLS there and speaks an internal protocol over Google's
private backbone.

## CHAIN 2 ⭐
**L1.** **The default gateway's MAC address** — the router's. The destination *IP* is Google's, but
the destination *MAC* is the next hop.
**L2.** Because **ARP cannot cross a router.** It's a broadcast protocol confined to the local L2
segment. My laptop has no way to learn — and no use for — Google's MAC.
**L3.** **MAC addresses are rewritten at every hop. IP addresses stay the same end to end** (except
at NAT). TTL decrements by one and the header checksum is recalculated.
*One sentence: "MAC is local delivery, IP is end-to-end delivery."*
**L4.** It sends packets with TTL 1, then 2, then 3. Each router that decrements TTL to zero
discards the packet and returns **ICMP Time Exceeded**, revealing its own address.

## CHAIN 3 ⭐
**L1.** My machine's stub resolver sends **one recursive query** — "go find this and bring me the
answer." The recursive resolver then performs a **series of iterative queries**: root → TLD →
authoritative. Each of those returns either a **referral** to the next level or the final answer.
**The hierarchy servers never recurse.**
**L2.** **Exactly one.** All the walking is done by the resolver on my behalf.
**L3.** Query volume. Recursion means holding per-query state and doing the downstream work. A
referral is **stateless and cheap** — the same reason we keep service tiers stateless.
**L4.** **RD — Recursion Desired.** Set to 1 in the stub's query, 0 in the resolver's iterative
queries. `RA` in the response says the server is willing to recurse.

## CHAIN 4 ⭐
**L1.** **R** running/runnable · **S** interruptible sleep · **D** uninterruptible sleep ·
**T** stopped · **Z** zombie · **X** dead · **I** idle kernel thread. Plus modifiers — `s` session
leader, `+` foreground, `<` high priority.
**L2.** It's blocked **inside the kernel**, holding kernel resources — locks, buffers, in-flight I/O
structures. **Signals are only delivered when a process is about to return to userspace**, and a
D-state process never reaches that check. Interrupting it could corrupt kernel state, so the kernel
refuses. It leaves D when the I/O completes — or never, if the device is gone.
**L3.** ⭐ **Linux counts D-state processes in the load average.** So a storage problem produces a
load average of 50 on a box with idle CPUs. **High load + low CPU = I/O wait, not CPU pressure.**
**L4.** A **hung NFS mount** is the classic one — processes pile up in D forever, unkillable. Also a
failing disk retrying reads, or iSCSI/SAN path loss.

## CHAIN 5 ⭐
**L1.** Three permission sets — owner, group, others — each with read (4), write (2), execute (1).
But **on a directory the meanings differ**: `r` lists names, `w` creates/deletes entries, `x`
lets you traverse into it.
**L2.** ⭐ **Yes** — if I have **write permission on the directory**. Deleting removes a *directory
entry*, which is modifying the directory, not the file. The file's own permissions are irrelevant.
**L3.** The **sticky bit**. `/tmp` is `1777` — world-writable, but the sticky bit restricts deletion
to the file's owner, the directory's owner, or root. Without it anyone could delete anyone's files.
**L4.** **setuid**: the binary runs with the *owner's* effective UID. `/usr/bin/passwd` is
setuid-root so a normal user can update `/etc/shadow`, which is root-only — that's why real and
effective UID are separate concepts. **setgid on a directory**: new files inherit the *directory's*
group, which is how you build a shared team directory (`chmod 2775`).

## CHAIN 6
**L1.** A **terminated** child whose parent hasn't called `wait()` to collect its exit status. It
uses no CPU and no memory — only a process table entry holding that status.
**L2.** **You can't — it's already dead.** `kill -9` does nothing. Signal the **parent**
(`kill -CHLD`) to prompt reaping, or kill the parent — the zombie is then re-parented to PID 1,
which reaps it immediately.
**L3.** **Zombie = dead child, uncollected** → leaks table entries, and enough of them exhausts
`pid_max` so nothing can fork. **Orphan = live child whose parent died** → adopted by PID 1,
self-correcting, harmless.
**L4.** In a container **your app is PID 1**, but most apps aren't written to be init — they don't
reap adopted orphans, and they don't get default signal handlers, so a naive PID 1 ignores SIGTERM
and burns the full grace period on every deploy. Fix: `tini` / `dumb-init` / `--init`.

## CHAIN 7
**L1.** SYN (client ISN) → SYN-ACK (server ISN + ack of client's) → ACK (ack of server's). Both
sides move to ESTABLISHED.
**L2.** **Each side must have its own ISN acknowledged.** Two messages can only synchronize one
direction.
**L3.** **ISN** (randomized per RFC 6528 to prevent spoofing), **MSS** (typically 1460), **window
scale** (the 16-bit window caps at 64 KB), **SACK permitted**, and **timestamps** (RTT + PAWS).
**L4.** The **accept queue** fills. Once full, new completed handshakes are **dropped silently** —
the client just sees a timeout with no error anywhere. `ss -lnt` shows the queue depths.

## CHAIN 8
**L1.** Handshake then bulk transfer. Asymmetric crypto authenticates the server and agrees a shared
secret; everything after switches to symmetric because it's far faster. Four guarantees:
confidentiality, integrity, authentication, forward secrecy.
**L2.** The client **speculatively sends its ECDHE `key_share` in the ClientHello**, guessing the
group — almost always X25519. It's nearly always right, so the shared secret exists after one round
trip. Wrong guess → `HelloRetryRequest` → one extra RTT.
**L3.** The certificate only says "a CA vouches that this public key belongs to this domain." Anyone
could copy and replay it. **`CertificateVerify` is the server signing a hash of the entire handshake
transcript with its private key** — that's what proves it actually *holds* the key.
**L4.** **Ephemeral keys, generated per session and discarded.** So traffic recorded today stays safe
even if the server's private key is stolen in five years — the private key only *signs*, it never
encrypts the session key. TLS 1.2's RSA key transport lacked this; **TLS 1.3 removed it entirely**.

## CHAIN 9
**L1.** Four properties, different mechanisms: **confidentiality** (encryption), **integrity**
(hash/MAC), **authenticity** (signature/MAC), **non-repudiation** (signature only). Encryption alone
gives only the first — which is why modern protocols use **AEAD**.
**L2.** **Both.** Asymmetric (ECDHE + certificate signature) to authenticate and establish the shared
secret; symmetric (AES-GCM) for the actual data.
**L3.** It's 100–1000× slower and size-limited — RSA literally cannot encrypt data larger than its
key. Asymmetric solves **key distribution**; symmetric does the work.
**L4.** **No.** Encryption is reversible with a key; hashing is one-way and keyless. Confidentiality
vs integrity.

## CHAIN 10
**L1.** By **data model** — relational, then the NoSQL families (key-value, document, wide-column,
graph), then specialised (time-series, search, object, vector, columnar). But the more useful axis
is the **guarantee**: ACID vs BASE.
**L2.** **Atomicity** (all or nothing — a transfer never debits without crediting), **Consistency**
(constraints hold), **Isolation** (concurrent transactions don't interfere), **Durability**
(committed survives a crash — via WAL and fsync).
**L3.** **"Pick 2 of 3" is misleading** — Brewer said so himself in 2012. Partitions aren't optional,
so **P is mandatory**. The real statement: **during a partition you choose C or A. Without a
partition you get both.** PACELC extends it: *else*, choose between Latency and Consistency.
**L4.** ⭐ **No.** ACID's C = database constraints and invariants are preserved. CAP's C =
linearizability, every read sees the latest write. Completely different properties that share a
letter.

## CHAIN 11
**L1.** **Stateless** — the server keeps no memory between requests. Logins work because the client
resends something every time: a **cookie** or a **bearer token**. (The *connection* may be
persistent; the *protocol* is still stateless.)
**L2.** HTTPS is HTTP inside a **TLS tunnel**, port 443. Identical semantics; TLS adds
confidentiality, integrity and server authentication.
**L3.** ⭐ **The destination IP** (in the IP header), **the hostname** (SNI is plaintext in the
ClientHello — ECH fixes this), **DNS queries** (plaintext unless DoH/DoT), and **traffic size and
timing** (enough for fingerprinting).
**L4.** HTTP/2 fixed head-of-line blocking at the *application* layer but still runs on **TCP**,
which enforces in-order delivery — so **one lost packet stalls every multiplexed stream**. HTTP/3
moves to **QUIC over UDP** with per-stream reliability, so a loss on one stream doesn't block others.

---

## TIER 2 answers

**12.** The server must know which certificate to present **before** it can encrypt anything — one IP
hosts thousands of sites. So the hostname is sent in cleartext and **leaks which site you're visiting
even over HTTPS**. ECH encrypts the ClientHello using a key published in the DNS HTTPS record.

**13.** `google.com`'s nameserver is `ns1.google.com` — to resolve `google.com` you need an address
that lives *inside* `google.com`. **Circular.** So `.com` returns the **A record for the nameserver
in the ADDITIONAL section** alongside the referral. Only needed when the NS is inside the zone it
serves.

**14.** **13 names** (a–m.root-servers.net) — because 13 NS records with IPv4 glue was the maximum
that fit in a 512-byte UDP response. But **over 1,900 physical instances** via **anycast**.

**15.** A CNAME **cannot coexist with any other record for the same name**, and the apex must carry
**SOA and NS** records. Hence ALIAS/ANAME/CNAME-flattening — which is why Route 53 has ALIAS records.

**16.** ⭐ **Not "don't cache".** It means *store it, but revalidate with the origin before serving*.
**`no-store`** is the one that forbids storing.

**17.** **401 = unauthenticated** — you haven't proven who you are; **must include
`WWW-Authenticate`**; retrying with credentials may work. **403 = authenticated but not permitted**;
retrying will never help. (The names are historically backwards.)

**18.** **502** = the proxy got an **invalid or broken response** from upstream, or the connection was
refused. **503** = **no healthy upstream at all**, or deliberate load shedding. **504** = connected
fine but **upstream didn't reply in time**. *A timeout is 504, not 502.*

**19.** **301/302 historically convert POST to GET and drop the body. 307/308 preserve both.** So
redirecting a form submission with a 302 **silently loses the data**.

**20.** SIGTERM is a **catchable request** — the process can flush, close connections, deregister,
and exit cleanly. SIGKILL is **never delivered to the process**; the kernel destroys it, no handler
runs. **Only SIGKILL (9) and SIGSTOP (19) cannot be caught.**

**21.** A mask of bits **removed** from defaults (666 files, 777 dirs). `umask 022` → 644 and 755.
Technically `mode & ~umask` — a bitwise mask, not arithmetic subtraction.

**22.** Any name with **fewer than 5 dots** is tried against every entry in the `search` list first.
So `google.com` becomes four lookups — **eight round trips**, since A and AAAA go in parallel.
Fix: trailing dot (FQDN), a per-pod `dnsConfig`, or NodeLocal DNSCache.

**23.** Multi-Version Concurrency Control — the DB keeps **multiple row versions**, so readers see a
consistent snapshot and **never block writers, and vice versa**. **The cost:** dead versions
accumulate and need `VACUUM`; a **long-running transaction blocks vacuum**, causing table bloat and
potentially transaction-ID wraparound.

**24.** Read Uncommitted (nothing prevented) → Read Committed (prevents **dirty reads**) →
Repeatable Read (also prevents **non-repeatable reads**) → Serializable (also prevents **phantoms**).
Dirty = reading uncommitted data. Non-repeatable = same row, different value on re-read. Phantom =
same range query, different row *set*. Postgres defaults to Read Committed; MySQL to Repeatable Read.

**25.** Calling it N times has the same effect as once. **It determines what a client can safely
retry after a timeout** — because a timeout doesn't tell you whether the request succeeded. GET/PUT/
DELETE are idempotent; **POST isn't**, which is why payment APIs use an `Idempotency-Key` header.

**26.** ⭐ **The browser** — not the server. Which is why "it works in Postman/curl but fails in the
browser" is the classic CORS symptom. It protects *users* from malicious sites reading their
authenticated data; it does nothing against a non-browser client.

**27.** `fork()` **duplicates** the process; `exec()` **replaces** its image. They're separate so the
child can adjust its environment in between — redirect stdout, drop privileges — which is how a shell
implements `ls > file`. **Copy-on-write** makes fork cheap: pages are shared read-only and copied
only on write.

**28.** **Namespaces** control what a process can **see** — PID, NET, MNT, UTS, IPC, USER, CGROUP,
TIME. **cgroups** control what it can **use** — CPU, memory, I/O, PIDs. **Containers are these two
kernel features plus a packaging format.** Not a VM.

**29.** Encrypt data with a random **DEK**, then encrypt the DEK with a **KEK** held in a KMS/HSM,
storing the encrypted DEK beside the data. **Rotating the KEK means re-encrypting a small key, not
terabytes** — and the KEK never leaves the HSM.

**30.** Standard permissions only express owner/group/others. **ACLs grant access to specific
additional users or groups.** Spot them by the **`+`** at the end of the `ls -l` mode string. Note
the displayed group bits are actually the ACL **mask** with ACLs present — `getfacl` shows truth.

**31.** A **hard link** is another directory entry pointing at the **same inode** — same filesystem
only, no directories, and the data survives deleting any one name. A **symlink** stores a **path
string** — works across filesystems and to directories, but **dangles** if the target is removed.

**32.** A number used once. In CTR/GCM, **reusing a nonce with the same key means two ciphertexts
share a keystream** — XOR them and it cancels, exposing the plaintext relationship. In GCM it can
also leak the authentication key.

**33.** MAC uses a **shared** secret, so either party could have produced it → **no non-repudiation**.
A signature uses a **private** key only one party holds → **non-repudiation**.

**34.** Signed DNS records — DNSKEY, RRSIG, DS, NSEC — building a **chain of trust from the root**,
structurally identical to an X.509 chain. ⭐ **It provides authenticity and integrity, NOT
confidentiality.** Responses stay plaintext. DoH/DoT/DoQ provide encryption.

**35.** Write-Ahead Log: the change is written to a **sequential** log and `fsync`'d before commit
returns; data pages are flushed later at a checkpoint. **Sequential writes to one file beat random
writes across many pages** — that's why it's faster despite being extra work.

**35a.** ⭐ **PMTUD black hole.** A link on the path has a smaller MTU; the router drops the oversized
packet (DF bit set) and returns ICMP Type 3 Code 4 "Fragmentation Needed" — but a firewall blocks
ICMP, so the sender never learns and retransmits forever. Handshake succeeds because SYN packets are
tiny. Confirm: `ping -M do -s 1472`, `tracepath`. Very common with VPNs and Kubernetes overlays
(VXLAN costs 50 bytes → MTU 1450). Fix: MSS clamping or lower the pod MTU.

**35b.** ICMP isn't just `ping` — **PMTUD depends on it**, so blocking it silently black-holes large
packets. And **ICMPv6 carries address resolution and router discovery**, so blocking it breaks IPv6
entirely.

**35c.** **NDP (Neighbor Discovery Protocol)** over ICMPv6 — Neighbor Solicitation/Advertisement. It
uses **multicast** to the solicited-node group instead of **broadcast**, so only the relevant host's
NIC is interrupted rather than every machine on the segment. `ip -6 neigh` is the ARP-cache
equivalent.

**35d.** About **28,000** — the ephemeral port range. A connection is identified by the **4-tuple**
(src IP, src port, dst IP, dst port), and only the source port varies. **TIME_WAIT** holds tuples for
60s, making exhaustion worse. Fix with **connection pooling** first, then a wider port range,
`tcp_tw_reuse`, or more source IPs.

**35e.** ⭐ **Refused** = the packet **arrived** and the host returned a **TCP RST** — nothing
listening. Network fine, service down. **Timeout** = **no response** — silently dropped by a firewall
or the host is unreachable. Network problem. **That one question halves the problem space.**

**35f.** **BGP.** ~75,000 autonomous systems exchange reachability, building an **AS_PATH**. Selection
is **policy-driven** (local preference → AS path length → MED), **not shortest-path** — which is why
Mumbai→Mumbai traffic can transit Singapore. Each router does longest-prefix-match, decrements TTL,
rewrites the L2 header. **Anycast rests on this**, which is why anycast failover beats DNS failover:
no cache, no TTL, just BGP reconvergence.

---

## TIER 3 answers

**36.** SHA-2 is a **Merkle–Damgård** construction, vulnerable to a **length extension attack**:
given `hash(key‖msg)` and the key length, an attacker can compute `hash(key‖msg‖extra)` **without
knowing the key**. HMAC's nested double-hash with two derived pads breaks that property.

**37.** Because breaking them rests on different problems. Factoring (RSA) has sub-exponential
algorithms; the **elliptic curve discrete logarithm** has only exponential ones. So ECC gets the same
security from far shorter keys.

**38.** **It's too fast.** SHA-256 is *designed* for speed — a GPU does billions per second, so an
offline attacker with a leaked database brute-forces weak passwords in minutes. Password KDFs
(**Argon2id**, bcrypt, scrypt) are **deliberately slow and memory-hard**.

**39.** Each block is encrypted independently with the same key, so **identical plaintext blocks
produce identical ciphertext blocks** — structure survives encryption. **The ECB penguin**: encrypt a
bitmap of Tux with AES-ECB and you can still see the penguin.

**40.** An index on `(a,b,c)` serves queries filtering on `a`, `(a,b)`, or `(a,b,c)` — but **not on
`b` or `c` alone.** Like a phone book sorted by (surname, forename): useless for finding all "Rahul"s.

**41.** "If **P**artition, choose **A** or **C**; **E**lse, choose **L**atency or **C**onsistency."
It captures what CAP misses — **even on a healthy network, synchronous replication costs latency.**
That's a trade-off you make daily, not only during failures.

**42.** **Capital = the corresponding execute bit is NOT set.** `s` = setuid + execute; `S` = setuid
without execute (usually a mistake). Same for `t`/`T` with the sticky bit.

**43.** setuid is **all-or-nothing** — a program that only needs to bind port 80 gets full root.
**Capabilities split root into ~40 discrete privileges** (`CAP_NET_BIND_SERVICE`, `CAP_NET_RAW`…).
This is what Kubernetes `securityContext.capabilities` controls — **best practice is `drop: ["ALL"]`
then add back only what's needed.**

**44.** Because it's enforced at the **filesystem layer**, not the permission layer. `chattr +i` makes
the file unmodifiable, undeletable and unrenameable **even for root** — root must first `chattr -i`.
Good hardening; also a known attacker persistence trick.

**45.** `nsenter` enters the container's namespaces **from the host, using the host's binaries**. So
you can run `tcpdump` or `ip` inside a **distroless container that has no shell and no tools** —
which `docker exec` cannot do, since it runs binaries from inside the image.

**46.** ⭐ **Linux counts D-state (uninterruptible, I/O-blocked) processes in load average**, unlike
most Unixes. High load with idle CPU means **I/O wait**. Check `vmstat` (the `b` column) and
`iostat -x`.

**47.** Responses still had to return **in order**, so one slow response blocked everything behind
it — head-of-line blocking wasn't actually solved. Plus buggy proxies mishandled it. **No browser
enabled it by default.**

**48.** A resuming client sends **application data in the first flight**, before the handshake
completes — zero round trips. ⭐ **The danger: 0-RTT data is replayable** (no freshness guarantee)
and **not forward-secret**. Restrict it to idempotent requests.

**49.** If browsers hard-failed on an unreachable OCSP responder, **a CA outage would break the web**.
So they proceed. ⭐ **Which means an attacker who can block OCSP can use a revoked certificate.**
That's why the industry is moving to very short certificate lifetimes instead.

**50.** **TSO/GSO** — the kernel hands the NIC a large buffer (up to 64 KB) and the NIC segments it
into MTU-sized packets **in hardware**. `tcpdump` taps *before* that, so on the sending host you see
the unsegmented buffer.

---

## SCENARIO answers (structure matters more than the specific cause)

**S1.** Define "slow" first — all users or a subset, one endpoint or everything, regression or
chronic. Then **bisect the path**: DNS → TCP connect → TLS → TTFB → transfer. `curl -w` gives all
four phases in one command. At the app layer look for **saturation before CPU** — queue depth, thread
pool, connection pool waits. "Slow with no errors" is almost always **queuing**, classically
connection-pool exhaustion. Then the data tier: `pg_stat_activity`, `EXPLAIN ANALYZE`. *Close with:
"distributed tracing collapses all of that — the trace tells me which span owns the time."*

**S2.** Either **inode exhaustion** — `df -i` at 100% while `df -h` shows space, from millions of tiny
files — or **deleted-but-open files**: a process holds an fd on an unlinked large file, so the space
isn't freed. **The df/du gap is the clinching test**: `df` says full, `du` says empty. Confirm with
`lsof +L1`; fix without a restart via `truncate -s 0 /proc/<pid>/fd/<n>`.

**S3.** **Missing intermediate certificate.** The server is sending only the leaf. Browsers paper over
it with **AIA fetching** (they download the missing intermediate) or a cached copy; curl and Java
don't. Confirm with `openssl s_client -showcerts` and count the certs. Fix: serve `fullchain.pem`.

**S4.** **Keep-alive timeout mismatch.** The backend's idle timeout is *shorter* than the load
balancer's, so the backend sends FIN just as the LB dispatches a request onto that connection. Low,
steady rate, uncorrelated with load, no backend error. **Fix: make the backend's idle timeout longer
than the LB's**, so the LB is always the side that closes.

**S5.** **Caching, not "propagation".** There is no propagation — the change was live on the
authoritative server instantly. Resolvers around the world are still serving the old record until
**the TTL you set beforehand** expires. That's why you lower TTL 24–48 hours *before* a migration.

**S6.** It's in **D state** — blocked in the kernel on I/O, so signals can't be delivered. Check
`ps -eo pid,stat,wchan`. Most likely a hung mount or failing storage. **You can't fix it from the
process side** — you fix the underlying I/O, or `umount -l`, or reboot.

**S7.** **D-state processes count toward Linux load average.** This is I/O wait, not CPU pressure.
`vmstat 1` (the `b` column), `iostat -x 1` (`%util`, `await`) will confirm a storage problem.

**S8.** Two candidates. **`ndots:5`** causing search-list expansion — though that's usually
milliseconds, not seconds. **Five seconds specifically points at the conntrack race** on parallel
A/AAAA UDP queries from one socket — the classic Kubernetes DNS bug. Fix with NodeLocal DNSCache,
`use-vc`, or `single-request-reopen`.

**S9.** **The endpoint-removal race.** On pod deletion, SIGTERM and EndpointSlice removal happen **in
parallel, not in sequence** — so the proxy keeps routing to a pod that's already shutting down.
Readiness probes don't cover it. **Fix: a `preStop` sleep** (giving the control plane time to
propagate the endpoint removal) plus a properly set `terminationGracePeriodSeconds`.

**S10.** Health check plus a record swap, with a low TTL. **The floor on RTO is the TTL** — and worse,
some clients ignore TTLs entirely (older JVMs cache DNS forever). So DNS failover realistically means
minutes, not seconds. **For sub-minute failover you want anycast or a global load balancer** where
the IP doesn't change at all. *This is exactly why my DR reference architecture treats DNS TTL as a
hard floor on RTO.*
