# CHEATSHEET — Final Revision

> **For week 7 and the morning of the interview. Not for learning — for refreshing.**
> Only what must be recalled instantly: numbers, orderings, and the exact phrasings.

---

## 🎯 THE FOUR SENTENCES

Memorise these word for word. Each answers a question he is very likely to ask.

> **1.** *"MAC addresses are local delivery. IP addresses are end-to-end delivery."*

> **2.** *"My machine sends exactly one recursive query. The resolver then performs a sequence of
> iterative queries on my behalf. The hierarchy servers never recurse — they only ever return a
> referral or the answer."*

> **3.** *"The key is ephemeral — generated per session and thrown away. So traffic recorded today
> stays safe even if the server's private key is stolen in five years."*

> **4.** *"Pick two of three is misleading. Partitions aren't optional, so P is mandatory. During a
> partition you choose C or A; without one you get both."*

---

## 🗣️ THE ANSWERING PATTERN

```
1. Layered map in ~60 seconds
2. STOP → "which layer would you like me to go into?"
3. Three levels deep on whatever he picks
```

**When you don't know:** *"I haven't worked with that directly. Here's the closest thing I have…
and here's how I'd find out."* — stronger than a bluff.

---
---

## Q1 — THE 8 STAGES

```
0  Keystroke → interrupt → input subsystem → browser
1  URL parse · HTTPS-Upgrade / HSTS (BEFORE dns; google.com NOT preloaded → 301 to www) · process model
2  Caches: service worker → memory → disk → open conn reuse → browser DNS → /etc/hosts → OS DNS cache
3  DNS: getaddrinfo → nsswitch → resolv.conf → recursive → iterative
4  ROUTING: longest prefix match → default gw → ARP → dst MAC = ROUTER
5  TCP: SYN / SYN-ACK / ACK  (why 3? RFC: stop OLD DUPLICATE SYNs + ack both ISNs)
6  NAT: conntrack rewrites src ip:port (every packet, from the 1st DNS query/SYN)
6.5 BGP: AS_PATH, policy not shortest path
7  TLS 1.3: 1-RTT, speculative key_share
8  HTTP/2 (1st visit) → Alt-Svc says h3 → HTTP/3 next time
9  Server: GeoDNS → Google edge (GFE terminates TLS) → backbone → backend
10 Render: DOM + CSSOM → render tree → layout → paint → composite
11 Teardown: FIN/ACK ×2 → TIME_WAIT 60s (active closer; port exhaustion = CLIENT problem)
```

**At every hop:** MAC rewritten · IP unchanged · TTL −1 · checksum recomputed
**Fragment (`#x`) is never sent to the server.**

---

## Q2 — ENCRYPTION

| Property | Mechanism |
|---|---|
| Confidentiality | Encryption |
| Integrity | Hash / MAC |
| Authenticity | Signature / MAC |
| Non-repudiation | **Signature only** |

**Symmetric:** AES-128/192/256 (10/12/14 rounds), ChaCha20
**Modes:** ECB ❌ (penguin) · CBC ⚠️ (padding oracle) · CTR (nonce!) · **GCM ✅** · ChaCha20-Poly1305 ✅
**Asymmetric:** RSA (factoring) · ECC (discrete log). **256-bit ECC ≈ 3072-bit RSA**
**Directions:** encrypt with PUBLIC, decrypt with PRIVATE · sign with PRIVATE, verify with PUBLIC
**DH:** `g^a mod p` → shared `g^(ab)`. **E = ephemeral = forward secrecy**
**Hash:** MD5 ❌ SHA-1 ❌ **SHA-256 ✅**. One-way, keyless. **Not encryption.**
**HMAC** — because SHA-2 is Merkle–Damgård → **length extension attack**
**Passwords:** Argon2id > scrypt > bcrypt > PBKDF2. **Never sha256 — too fast**
**Post-quantum:** Shor breaks RSA/DH/ECC · Grover halves symmetric → **AES-256 survives**

---

## Q3 — TLS

**Versions:** SSL 1/2/3 ❌ · TLS 1.0/1.1 ❌ (deprecated 2021) · **1.2 ✅ · 1.3 ✅**
**PCI-DSS floor = TLS 1.2**

```
ClientHello  [versions, ciphers, groups, KEY_SHARE, SNI, ALPN]
ServerHello  [chosen cipher, key_share]
  ══ shared secret derived — everything below encrypted ══
{EncryptedExtensions} {Certificate} {CertificateVerify} {Finished}
{Finished} + [Application Data]              ← 1-RTT
```

**1-RTT because** the client speculatively sends `key_share` (X25519). Wrong → `HelloRetryRequest`
**CertificateVerify** = signs the transcript = **proves possession of the private key**
**Finished** = HMAC over transcript = **downgrade protection**
**Cert checks:** chain → signatures → dates → **SAN (not CN!)** → revocation → CT/SCTs
**Revocation:** CRL ❌ · OCSP ⚠️ · **stapling ✅** · CRLSets · **OCSP fails open**
**TLS 1.3 removed:** RSA key transport, static DH, CBC, RC4, SHA-1, compression, renegotiation
**5 cipher suites only** — fewer options = fewer downgrade attacks
**Termination / passthrough / re-encryption.** Passthrough → no L7 → **PROXY protocol** for client IP

---

## Q4 — DNS

**Roles:** stub → recursive resolver → root → TLD → authoritative
**RD=1** recursive (stub→resolver) · **RD=0** iterative (resolver→hierarchy)
**AA=1** = authoritative answer
**13 root NAMES** (512-byte UDP limit) · **1,900+ instances** via anycast
**Glue** = A record for an in-zone nameserver, in the parent's ADDITIONAL section

| Record | |
|---|---|
| A/AAAA | IPv4 / IPv6 |
| CNAME | **no coexistence, no apex** → ALIAS/ANAME |
| MX NS SOA TXT PTR SRV CAA | |
| HTTPS/SVCB | IP + ALPN + ECH in one lookup |

**SOA MINIMUM = negative cache TTL** (not the default record TTL)
**UDP/53** → EDNS(0) → **TC bit** → **TCP/53**. Blocking TCP/53 breaks DNSSEC
**RCODE:** 0 NOERROR · 2 SERVFAIL (often DNSSEC) · 3 NXDOMAIN
**DNSSEC:** DNSKEY / RRSIG / DS / NSEC3. **Authenticity + integrity, NOT confidentiality**
**DoT 853 · DoH 443** — encrypts stub→resolver only
**"Propagation" doesn't exist** — you're waiting for caches to expire = the TTL you set beforehand
**k8s:** CoreDNS · `svc.namespace.svc.cluster.local` · headless = pod IPs · **ndots:5 = 4 lookups**

---

## Q5 — DATA STORES

```
RDBMS ─ Postgres MySQL Oracle
NoSQL ─ KV (Redis etcd Dynamo) · Doc (Mongo) · Wide-col (Cassandra) · Graph (Neo4j)
NewSQL ─ Cockroach Spanner
Special ─ TSDB · Search · Object · Vector · Columnar/OLAP · Kafka
```

**ACID:** Atomicity · Consistency · Isolation · Durability(WAL+fsync)
⭐ **ACID's C ≠ CAP's C** (constraints vs linearizability)

| Isolation | Dirty | Non-repeat | Phantom |
|---|---|---|---|
| Read Uncommitted | ❌ | ❌ | ❌ |
| **Read Committed** (PG default) | ✅ | ❌ | ❌ |
| **Repeatable Read** (MySQL default) | ✅ | ✅ | ❌* |
| Serializable | ✅ | ✅ | ✅ |

**CAP:** P mandatory → during partition choose C or A → **no partition = both**
**PACELC:** if P → A or C; **Else → Latency or Consistency**
**CP:** Postgres, etcd, ZooKeeper, Spanner · **AP:** Cassandra, DynamoDB
**Sync repl = RPO 0, intra-region only. Async = RPO>0, mandatory cross-region**
**MVCC** → readers don't block writers · cost = VACUUM, long txns cause bloat
**Index:** B-tree default · **leftmost-prefix rule** · every index slows writes
**OLTP row-oriented · OLAP column-oriented** (scan one column, compress better)

---

## Q6 — HTTP

**Stateless.** State via cookies/tokens resent each request.

| Method | Safe | Idempotent |
|---|---|---|
| GET HEAD OPTIONS | ✅ | ✅ |
| PUT DELETE | ❌ | ✅ |
| **POST PATCH** | ❌ | **❌** |

**301/302 → POST becomes GET, body dropped. 307/308 preserve both**
**401** unauthenticated (needs `WWW-Authenticate`) · **403** authenticated, forbidden
**502** broken/refused upstream response · **503** no healthy upstream · **504** upstream timeout
**`no-cache`** = revalidate (still stores) · **`no-store`** = don't store
**ETag → If-None-Match → 304**
**CORS enforced by the BROWSER, not the server**
**Cookies:** `HttpOnly` (XSS) · `Secure` · `SameSite` (CSRF)

| Version | Fixed |
|---|---|
| 1.1 | keep-alive, Host, chunked |
| 2 | binary, multiplexing, HPACK — **still TCP HOL blocking** |
| 3 | **QUIC/UDP**, per-stream reliability, connection migration |

**HTTPS hides:** body, headers, path/query. **Does NOT hide:** dest IP, **SNI**, DNS, size/timing
**Intermittent 502s = keep-alive timeout mismatch** → make backend idle timeout > LB's

---

## Q7 — LINUX

### Process states
| | |
|---|---|
| **R** | running/runnable |
| **S** | interruptible sleep |
| **D** | **uninterruptible — kill -9 does NOT work** |
| **T** | stopped (Ctrl+Z / debugger) |
| **Z** | zombie — dead, unreaped |
| **I** | idle kernel thread |

Modifiers: `s` session leader · `+` foreground · `<` high prio · `l` threaded
⭐ **D counts in load average** → high load + idle CPU = **I/O wait**
**Zombie** = dead child, kill the PARENT · **Orphan** = live child, adopted by PID 1
**fork() duplicates (COW) · exec() replaces**

### Signals
**1 HUP** (reload) · **2 INT** (Ctrl+C) · **9 KILL** ❌uncatchable · **15 TERM** (default) ·
**19 STOP** ❌uncatchable · **20 TSTP** (Ctrl+Z)
**Only 9 and 19 cannot be caught**

### Permissions
```
r=4 w=2 x=1        644 files · 755 exec/dirs · 600 keys · 700 ~/.ssh
```
**On a DIRECTORY:** r=list names · w=**create/delete entries** · x=traverse
⭐ **w on a directory lets you delete files you don't own** → hence the sticky bit

| Special | Octal | Effect |
|---|---|---|
| **setuid** | 4 | runs as file **owner** — `/usr/bin/passwd` → writes `/etc/shadow` |
| **setgid** | 2 | dir: **new files inherit the dir's group** — `chmod 2775` shared dir |
| **sticky** | 1 | dir: **only owner can delete** — `/tmp` = **1777** |

**`s`/`t` lowercase = execute set · `S`/`T` CAPITAL = execute NOT set**
**umask** = bits removed (`mode & ~umask`). 022 → 644/755
**ACL:** `setfacl -m u:bob:r` · spot it by the **`+`** in `ls -l`
**`chattr +i`** = immutable, **blocks even root**
**Capabilities** = split root ~40 ways. `CAP_NET_BIND_SERVICE`, `CAP_NET_RAW`(ping).
k8s: **`drop: ["ALL"]`** then add back

### Containers
**Namespaces = what you SEE** (PID NET MNT UTS IPC USER CGROUP TIME)
**cgroups = what you USE** (CPU mem I/O PIDs)
**Memory limit → OOMKilled, exit 137. CPU limit → throttle, not kill**
**`nsenter -t <pid> -n`** = debug a distroless container from the host

### df vs du
**`df` full + `du` empty** = deleted-but-open file → `lsof +L1` → `truncate -s 0 /proc/PID/fd/N`
**`df -h` free + `df -i` 100%** = inode exhaustion. **Same ENOSPC error, different fix**

---
---

## 📞 PORTS
```
20/21 FTP · 22 SSH · 25 SMTP · 53 DNS · 80 HTTP · 110 POP3 · 143 IMAP
389 LDAP · 443 HTTPS · 853 DoT · 3306 MySQL · 5432 Postgres · 6379 Redis
9092 Kafka · 27017 Mongo · 2379 etcd · 6443 k8s API
```

## 🔢 NUMBERS
```
MSS 1460 (1500 − 20 − 20)      Initial cwnd 10 MSS (~14 KB)
TIME_WAIT 60s (Linux)          DNS UDP limit 512B → EDNS0
AES block 128 bits             RSA min 2048 · ECC 256
Root server names: 13          Root instances: 1900+
k8s grace period: 30s          Exit 137 = 128 + 9
```

## ⚡ COMMANDS THAT IMPRESS
```bash
curl -w "dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer}\n" -o /dev/null -s URL
dig +trace google.com
ip route get 8.8.8.8
openssl s_client -connect host:443 -showcerts
lsof +L1
ps -eo pid,stat,wchan:25,comm | awk '$2 ~ /D/'
find / -perm -4000 -type f 2>/dev/null
nsenter -t $(docker inspect -f '{{.State.Pid}}' web) -n ss -tlnp
```

---

## ⚠️ DON'T SAY THESE

| ❌ | ✅ |
|---|---|
| "It checks the Common Name" | **SAN** — CN ignored since Chrome 58 |
| "Hashing is a type of encryption" | One-way and keyless. Not encryption |
| "CAP — pick 2 of 3" | P is mandatory; choose C or A **during a partition** |
| "502 means timeout" | 502 = broken response. **504** = timeout |
| "no-cache means don't cache" | It means **revalidate**. `no-store` = don't store |
| "DNS propagation takes 24h" | **Caches expiring** = the TTL you set beforehand |
| "SSL" as the current protocol | TLS. All SSL versions are prohibited |
| "Just kill -9 it" | SIGTERM first — SIGKILL runs no cleanup |
| "The IP changes at each hop" | **MAC** changes. IP is end-to-end |
| "DNSSEC encrypts DNS" | Authenticity + integrity only |

---

## 🎤 YOUR EXPERIENCE — deploy these

| Story | Use it for |
|---|---|
| **HAProxy DaemonSet + externalTrafficPolicy: Local** | Q1 routing/SNAT · Q3 termination vs passthrough |
| **Cross-region/cross-cloud DR** | Q5 CAP/PACELC, sync vs async · Q4 TTL as RTO floor |
| **df/du deleted-open-files** | Q7 inodes, fds, link counts |
| **PostgreSQL + Redis + object storage** | Q5 — three consistency models in one system |
| **VictoriaMetrics/Logs** | Q5 time-series, cardinality |
| **ndots / CoreDNS** | Q4, Q1 |

**The move:** answer the general question first, *then* — *"in our platform this came up as…"*
