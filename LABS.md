# LABS — Learn This By Doing, Not Reading

> **You said reading is hard to absorb. You're right, and this is the fix.**
>
> Every lab below is designed so that **something happens on your screen** that you then have to
> explain. That is what makes it stick. Twenty minutes of Lab 8 will teach you more about process
> states than three readings of Q7.
>
> **Rule for every lab: predict the output BEFORE you press enter.** When you're wrong, that's the
> moment you actually learn something.

---

## Setup

You're on macOS, but most of this material is Linux-specific (`ip`, `/proc`, `chattr`, cgroups).
**Get a Linux box.** Options, easiest first:

```bash
# Option A — Docker (fastest, you already have it)
docker run -it --name lab --privileged ubuntu:22.04 bash
apt update && apt install -y iproute2 dnsutils curl tcpdump procps lsof \
    net-tools openssl nginx vim less strace acl attr

# Option B — Multipass (a real VM, better for kernel-level work)
brew install multipass
multipass launch --name lab --cpus 2 --memory 4G
multipass shell lab

# Option C — a cloud VM you already have at work
```

> **For Labs 8, 9 and 12 use Option B (a real VM).** Docker containers share the host kernel and
> restrict some operations (`chattr`, some `/proc` writes), so a few demos won't behave correctly.

**Also install Wireshark on your Mac** — `brew install --cask wireshark`. Lab 1 needs it.

---

# 🔬 LAB 1 — Watch a full page load, packet by packet
### Covers: Q1 (all stages), Q3, Q4, Q6 · Time: 45 min · **Do this one first**

This single lab makes every stage of Q1 visible at once.

```bash
# 1. Clear your DNS cache so you see a real lookup
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder    # macOS

# 2. Start capturing (use your real interface: en0 for WiFi)
sudo tcpdump -i en0 -n -w /tmp/pageload.pcap 'host example.com or port 53'

# 3. In another terminal
curl -v https://example.com

# 4. Stop tcpdump (Ctrl+C), then open it
wireshark /tmp/pageload.pcap
```

### In Wireshark, find and identify each stage:

| Find this | You should see |
|-----------|----------------|
| **DNS query** | Filter `dns`. Note it's **UDP port 53**. Check the flags — is **RD** set? |
| **DNS response** | The A record and its **TTL** |
| **TCP SYN** | Filter `tcp.flags.syn==1`. Expand it — **find the MSS, Window Scale and SACK options** |
| **SYN-ACK, then ACK** | Confirm the sequence numbers: `ack = seq + 1` |
| **TLS ClientHello** | Filter `tls.handshake.type==1`. ⭐ **Find `server_name` (SNI) — it's readable in plaintext.** Find `key_share` and ALPN |
| **ServerHello** | Which cipher suite was chosen? |
| **Certificate** | On TLS 1.3 you'll see "Application Data" — **the certificate is encrypted**. On a TLS 1.2 site you'd see it in the clear |
| **Application Data** | The HTTP request — encrypted, unreadable |
| **FIN / ACK** | Teardown |

### ⭐ The exercise that proves you understood it

**Look at the very first Ethernet frame. Compare the destination MAC to the destination IP.**

```bash
ip neigh          # Linux — your ARP cache
arp -a            # macOS
```

**The destination MAC is your router's. The destination IP is the web server's.**
**Explain out loud why.** If you can do that unprompted, you have Q1 Stage 4 — the part that most
candidates fail.

### Bonus: decrypt your own TLS traffic

```bash
export SSLKEYLOGFILE=/tmp/keys.log
open -a "Google Chrome"          # must be launched from this shell to inherit the env var
# Wireshark → Preferences → Protocols → TLS → (Pre)-Master-Secret log filename → /tmp/keys.log
```

Now you can **read the decrypted HTTP inside the TLS stream.** Seeing this work makes the whole
handshake concrete in a way no diagram does.

---

# 🔬 LAB 2 — DNS deep dive
### Covers: Q4, Q1 Stage 3 · Time: 40 min

```bash
# ⭐ THE most valuable single DNS command — read every line of this output
dig +trace www.google.com
```

**Annotate what you see.** You should be able to point at:
1. The **root servers** being queried, and the **referral** to `.com`
2. `.com` **referring** to Google's nameservers — plus the **glue records** (A records in ADDITIONAL)
3. The **authoritative answer**, with **`AA` flag set**

```bash
# Compare RD flag: recursive vs iterative
dig google.com | grep flags                       # look for "rd ra"
dig @a.root-servers.net google.com +norecurse     # ⭐ ask root directly, no recursion
        # → you get a REFERRAL, not an answer. This IS the iterative query.

# Caching in action — run twice, compare "Query time"
dig @8.8.8.8 github.com +stats | grep "Query time"
dig @8.8.8.8 github.com +stats | grep "Query time"

# ⭐ Negative caching — prove NXDOMAIN is cached
dig thisdefinitelydoesnotexist12345.com
dig thisdefinitelydoesnotexist12345.com    # second one is instant — the ABSENCE was cached

# Record types
dig google.com MX
dig google.com TXT
dig google.com NS
dig google.com SOA        # ⭐ find the MINIMUM field = negative cache TTL
dig cloudflare.com HTTPS  # the modern SVCB record

# DNSSEC
dig cloudflare.com +dnssec      # look for RRSIG records
dig dnssec-failed.org           # ⭐ SERVFAIL — a deliberate DNSSEC failure
dig dnssec-failed.org +cd       # +cd = checking disabled → now it works. Proves it was DNSSEC.

# Reverse DNS
dig -x 8.8.8.8
```

### Prove the CNAME-at-apex rule

```bash
dig www.github.com          # a CNAME
dig github.com              # an A record — it CANNOT be a CNAME (apex needs SOA+NS)
dig github.com SOA
```

### Run your own authoritative server (30 min, very high value)

```bash
apt install -y bind9 bind9-utils
# Create /etc/bind/db.mylab.local with SOA, NS and A records
# Add the zone to /etc/bind/named.conf.local
systemctl restart bind9
dig @localhost test.mylab.local
```

Then: **change a record but don't bump the serial** — watch nothing update. **Set a TTL of 10** and
watch a change take effect quickly. **This teaches TTL better than any explanation.**

---

# 🔬 LAB 3 — Crypto with OpenSSL
### Covers: Q2 · Time: 45 min

```bash
# --- Symmetric ---
echo "transfer 1000 rupees to account 4567" > secret.txt

openssl enc -aes-256-cbc -pbkdf2 -in secret.txt -out secret.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in secret.enc -out decrypted.txt
diff secret.txt decrypted.txt && echo "identical ✅"
```

### ⭐ See the ECB penguin yourself — the demo that makes mode choice unforgettable

```bash
# Get a simple image and convert to raw PPM
curl -o tux.png https://upload.wikimedia.org/wikipedia/commons/a/af/Tux.png
# (needs imagemagick: apt install imagemagick)
convert tux.png -resize 400x tux.ppm

head -c 60 tux.ppm > header.txt          # keep the PPM header
tail -c +61 tux.ppm > body.raw

openssl enc -aes-128-ecb -nosalt -pbkdf2 -pass pass:test -in body.raw -out ecb.raw
openssl enc -aes-128-cbc -nosalt -pbkdf2 -pass pass:test -in body.raw -out cbc.raw

cat header.txt ecb.raw > ecb.ppm
cat header.txt cbc.raw > cbc.ppm
```

**Open both.** In the ECB image **you can still see the penguin.** In the CBC image you see noise.
**That is why mode of operation matters more than cipher choice.** You will never forget this.

```bash
# --- Asymmetric ---
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem
openssl rsa -in private.pem -text -noout | head -20     # see n, e, d, p, q

# Encrypt with PUBLIC, decrypt with PRIVATE
echo "secret message" | openssl pkeyutl -encrypt -pubin -inkey public.pem -out msg.enc
openssl pkeyutl -decrypt -inkey private.pem -in msg.enc

# ⭐ Prove RSA can't encrypt large data — this FAILS
dd if=/dev/urandom of=big.bin bs=1024 count=1
openssl pkeyutl -encrypt -pubin -inkey public.pem -in big.bin -out big.enc
# "data too large for key size" → THIS is why TLS uses RSA/ECDHE only for key exchange

# --- Signatures: PRIVATE signs, PUBLIC verifies ---
openssl dgst -sha256 -sign private.pem -out sig.bin secret.txt
openssl dgst -sha256 -verify public.pem -signature sig.bin secret.txt   # → Verified OK

echo "tampered" >> secret.txt
openssl dgst -sha256 -verify public.pem -signature sig.bin secret.txt   # → Verification Failure ✅

# --- Hashing ---
echo -n "hello" | sha256sum
echo -n "hellp" | sha256sum        # ⭐ one letter changed → completely different. Avalanche effect.

# --- Key size comparison: ECC vs RSA ---
time openssl genrsa -out rsa4096.pem 4096       # slow
time openssl ecparam -genkey -name prime256v1 -out ec.pem   # instant, ~equivalent security
ls -l rsa4096.pem ec.pem                        # compare the sizes

# --- Password KDFs: see the deliberate slowness ---
time openssl passwd -6 "mypassword"             # SHA-512 crypt
time echo -n "mypassword" | sha256sum           # ⭐ compare — thousands of times faster
```

**That last comparison is the entire argument for why you never store passwords with SHA-256.**

---

# 🔬 LAB 4 — Build your own Certificate Authority
### Covers: Q3, Q2 · Time: 60 min · **The single best PKI lesson there is**

```bash
mkdir -p ~/ca && cd ~/ca

# === 1. ROOT CA ===
openssl genrsa -aes256 -out rootCA.key 4096
openssl req -x509 -new -key rootCA.key -sha256 -days 3650 -out rootCA.crt \
  -subj "/C=IN/ST=Karnataka/O=Mahima Lab/CN=Mahima Lab Root CA"

openssl x509 -in rootCA.crt -text -noout | head -30
# ⭐ Note: Issuer == Subject. It is SELF-SIGNED. Nothing proves it — you just trust it.

# === 2. SERVER KEY + CSR ===
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr -subj "/CN=lab.local"

openssl req -in server.csr -text -noout
# ⭐ The CSR contains the PUBLIC key. The private key NEVER leaves this machine.

# === 3. SIGN IT (with SAN — mandatory for modern browsers) ===
cat > san.cnf <<EOF
subjectAltName = DNS:lab.local, DNS:www.lab.local, IP:127.0.0.1
extendedKeyUsage = serverAuth
EOF

openssl x509 -req -in server.csr -CA rootCA.crt -CAkey rootCA.key \
  -CAcreateserial -out server.crt -days 365 -sha256 -extfile san.cnf

openssl x509 -in server.crt -text -noout | grep -A2 "Alternative Name"

# === 4. VERIFY THE CHAIN ===
openssl verify -CAfile rootCA.crt server.crt         # → server.crt: OK
openssl verify server.crt                            # → FAILS: unable to get local issuer ⭐

# === 5. SERVE IT ===
echo "127.0.0.1 lab.local" | sudo tee -a /etc/hosts
openssl s_server -accept 4443 -cert server.crt -key server.key -www

# In another terminal:
curl https://lab.local:4443                          # ❌ certificate verify failed
curl --cacert rootCA.crt https://lab.local:4443      # ✅ works
curl -k https://lab.local:4443                       # ⚠️ works, but verification DISABLED
```

> ### What this teaches that reading cannot
>
> - The root is trusted **because you put it in the trust store** — nothing proves it. That is the
>   axiom the entire web rests on.
> - The CSR carries the **public** key. The private key never travels.
> - `-k` / `verify=False` doesn't "fix" anything — **it disables the check.**
> - **Step 4 is the missing-intermediate bug in miniature**, the most common real TLS failure.

---

# 🔬 LAB 5 — Break TLS deliberately
### Covers: Q3 · Time: 30 min · **Do this right after Lab 4**

Generate one certificate per failure and observe the *exact* error. **Recognising errors instantly
is what production experience looks like.**

```bash
# 1. WRONG HOSTNAME
openssl req -x509 -newkey rsa:2048 -nodes -keyout w.key -out w.crt -days 30 \
  -subj "/CN=wrong.local" -addext "subjectAltName=DNS:wrong.local"
openssl s_server -accept 4443 -cert w.crt -key w.key -www &
curl --cacert w.crt https://lab.local:4443
#    → "certificate subject name does not match target host name"

# 2. EXPIRED
openssl req -x509 -newkey rsa:2048 -nodes -keyout e.key -out e.crt \
  -days -1 -subj "/CN=lab.local" -addext "subjectAltName=DNS:lab.local"
#    → "certificate has expired"

# 3. SELF-SIGNED / UNKNOWN CA
curl https://self-signed.badssl.com/
#    → "self-signed certificate"

# 4. ⭐ MISSING INTERMEDIATE — the most common real-world bug
curl https://incomplete-chain.badssl.com/
openssl s_client -connect incomplete-chain.badssl.com:443 -showcerts 2>/dev/null | grep -c "BEGIN CERT"
#    → only 1 certificate returned. A correct server sends 2+.

# 5. Explore the whole badssl.com suite
for h in expired wrong.host self-signed untrusted-root revoked \
         incomplete-chain sha1-intermediate tls-v1-0; do
  echo "=== $h ==="
  curl -sS -o /dev/null "https://${h}.badssl.com/" 2>&1 | head -2
done
```

**https://badssl.com is a purpose-built site with every possible TLS misconfiguration.** Open it in
Chrome and click through — seeing each browser error next to its cause is 30 minutes extremely well
spent.

```bash
# Inspect real-world TLS
openssl s_client -connect google.com:443 -servername google.com </dev/null 2>&1 | \
  grep -E "Protocol|Cipher|Verify"

# Force an old protocol — a well-configured server refuses
openssl s_client -connect google.com:443 -tls1_1     # → should FAIL

# Check expiry (the basis of a real monitoring check)
echo | openssl s_client -connect google.com:443 2>/dev/null | \
  openssl x509 -noout -dates
```

---

# 🔬 LAB 6 — HTTP by hand
### Covers: Q6 · Time: 30 min

```bash
# ⭐ Type raw HTTP into a TLS socket — nothing demystifies HTTP faster
printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n' | \
  openssl s_client -quiet -connect example.com:443

# Plain HTTP (no TLS)
printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n' | nc example.com 80

# ⭐ Omit the Host header — HTTP/1.1 requires it
printf 'GET / HTTP/1.1\r\n\r\n' | nc example.com 80        # → 400 Bad Request
```

```bash
# --- Version comparison on the same URL ---
curl --http1.1 -sI https://cloudflare.com | head -1
curl --http2   -sI https://cloudflare.com | head -1
curl --http3   -sI https://cloudflare.com | head -1     # needs a curl built with HTTP/3

# --- Caching: watch a 304 happen ---
curl -sI https://example.com | grep -i etag
curl -sI -H 'If-None-Match: "<paste the etag>"' https://example.com | head -1
#    → HTTP/1.1 304 Not Modified, no body

# --- Redirects: see the method change ---
curl -v -X POST -d "a=1" http://httpbin.org/redirect-to?url=/post\&status_code=302 -L
curl -v -X POST -d "a=1" http://httpbin.org/redirect-to?url=/post\&status_code=307 -L
# ⭐ 302 → the POST becomes a GET and the body is DROPPED.  307 → both preserved.

# --- Status codes ---
for c in 200 301 401 403 404 429 500 502 503 504; do
  echo -n "$c → "; curl -s -o /dev/null -w "%{http_code}\n" "https://httpbin.org/status/$c"
done

# --- Timing breakdown ---
curl -w "dns:%{time_namelookup}s tcp:%{time_connect}s tls:%{time_appconnect}s ttfb:%{time_starttransfer}s total:%{time_total}s\n" \
  -o /dev/null -s https://example.com
# ⭐ Run against a slow site and a fast one. Learn to read which PHASE is slow.

# --- Compression ---
curl -sI -H "Accept-Encoding: gzip" https://example.com | grep -i content-encoding
```

### CORS — see the browser block it
Open Chrome DevTools on any site, go to the Console and run:
```javascript
fetch('https://example.com').then(r => r.text()).then(console.log)
```
**You get a CORS error.** Now run `curl https://example.com` in your terminal — **it works fine.**

> **That contrast is the whole point: CORS is enforced by the browser, not the server.** The request
> was sent and answered either way.

---

# 🔬 LAB 7 — Databases in practice
### Covers: Q5 · Time: 60 min · **Highest-value lab for your weakest topic**

```bash
docker run --name pg -e POSTGRES_PASSWORD=lab -p 5432:5432 -d postgres:16
docker exec -it pg psql -U postgres
```

```sql
CREATE TABLE accounts (id INT PRIMARY KEY, owner TEXT, balance NUMERIC CHECK (balance >= 0));
INSERT INTO accounts VALUES (1,'mahima',1000), (2,'ravi',500);
```

### ⭐ Atomicity — watch a transfer roll back

```sql
BEGIN;
UPDATE accounts SET balance = balance - 1500 WHERE id = 1;   -- violates CHECK
-- ERROR: new row violates check constraint
ROLLBACK;
SELECT * FROM accounts;    -- both balances UNCHANGED. That is atomicity.
```

### ⭐ Isolation — open TWO terminals and watch the anomalies

```bash
# Terminal A                          # Terminal B
docker exec -it pg psql -U postgres   docker exec -it pg psql -U postgres
```

**Non-repeatable read (default Read Committed):**
```sql
-- A:
BEGIN;
SELECT balance FROM accounts WHERE id=1;      -- 1000

                                    -- B:
                                    UPDATE accounts SET balance=2000 WHERE id=1;

-- A: (same transaction!)
SELECT balance FROM accounts WHERE id=1;      -- ⭐ 2000 — CHANGED mid-transaction
COMMIT;
```

**Now prevent it:**
```sql
-- A:
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id=1;      -- 2000
                                    -- B: UPDATE accounts SET balance=3000 WHERE id=1;
SELECT balance FROM accounts WHERE id=1;      -- ⭐ still 2000 — snapshot held
COMMIT;
SELECT balance FROM accounts WHERE id=1;      -- now 3000
```

> **You just watched isolation levels do their job.** That is worth more than the table in Q5.

**Deadlock — watch the database detect and break it:**
```sql
-- A: BEGIN; UPDATE accounts SET balance=balance-100 WHERE id=1;
-- B: BEGIN; UPDATE accounts SET balance=balance-100 WHERE id=2;
-- A: UPDATE accounts SET balance=balance+100 WHERE id=2;   -- waits
-- B: UPDATE accounts SET balance=balance+100 WHERE id=1;   -- ⭐ DEADLOCK DETECTED
```

### Indexes and query plans

```sql
CREATE TABLE big AS SELECT g AS id, md5(g::text) AS data
  FROM generate_series(1,1000000) g;

EXPLAIN ANALYZE SELECT * FROM big WHERE id = 500000;    -- ⭐ Seq Scan, slow
CREATE INDEX idx_big_id ON big(id);
EXPLAIN ANALYZE SELECT * FROM big WHERE id = 500000;    -- ⭐ Index Scan, ~1000x faster

-- ⭐ Leftmost-prefix rule
CREATE INDEX idx_ab ON big(id, data);
EXPLAIN ANALYZE SELECT * FROM big WHERE data = 'x';     -- index NOT used
```

### Redis — the contrast

```bash
docker run --name redis -p 6379:6379 -d redis
docker exec -it redis redis-cli

SET user:1 "mahima"
GET user:1
EXPIRE user:1 10        # ⭐ TTL — impossible in most RDBMS
TTL user:1
INCR counter            # atomic
LPUSH queue "job1"
ZADD scores 100 mahima  # sorted set → leaderboards
KEYS *                  # ⚠️ never in production — O(n), blocks the server
```

**Ask yourself:** how would you do `EXPIRE` in PostgreSQL? (You'd need a cron job.)
**That is why caches are separate systems.**

---

# 🔬 LAB 8 — Processes, states and signals
### Covers: Q7 Parts 1–4 · Time: 40 min · **Do this on a real VM**

### ⭐ Create a zombie on purpose

```bash
cat > zombie.c <<'EOF'
#include <stdio.h>
#include <unistd.h>
int main() {
    if (fork() == 0) { printf("child exiting\n"); return 0; }   // child dies
    sleep(300);                                                  // parent never wait()s
    return 0;
}
EOF
gcc zombie.c -o zombie && ./zombie &

ps -eo pid,ppid,stat,comm | grep -w Z         # ⭐ there it is: Z / <defunct>
kill -9 <zombie_pid>                          # ⭐ does NOTHING — already dead
ps -eo pid,ppid,stat,comm | grep -w Z         # still there

kill <parent_pid>                             # ⭐ kill the PARENT
ps -eo pid,ppid,stat,comm | grep -w Z         # gone — reparented to init and reaped
```

### ⭐ Create an orphan

```bash
cat > orphan.sh <<'EOF'
( sleep 200 ) &                 # child
echo "child PID $!  parent PID $$"
EOF
bash orphan.sh                  # parent exits immediately
ps -eo pid,ppid,comm | grep sleep
# ⭐ PPID is now 1 (or a systemd user manager). The orphan was ADOPTED. Still running, not a zombie.
```

### ⭐ Observe D state

```bash
# Generate heavy I/O
dd if=/dev/zero of=/tmp/bigfile bs=1M count=4000 oflag=direct &

# In another terminal, catch it:
watch -n0.2 'ps -eo pid,stat,wchan:25,comm | grep -E "^\s*[0-9]+ D"'
vmstat 1        # ⭐ watch the 'b' column (blocked) rise
uptime          # ⭐ load average climbs even though CPU is idle
```

**Explain out loud why load average rises while CPU is idle.** (Because Linux counts D-state
processes in load average.) That's the interview answer.

### Signals

```bash
cat > trap.sh <<'EOF'
trap 'echo "caught SIGTERM — cleaning up"; exit 0' SIGTERM
trap 'echo "caught SIGINT"'                       SIGINT
echo "PID $$"
while true; do sleep 1; done
EOF
bash trap.sh &

kill -TERM %1      # ⭐ handler runs, clean exit
bash trap.sh &
kill -9 %1         # ⭐ NO output — SIGKILL is never delivered to the process

# Stop and continue
sleep 500 & 
kill -STOP %1 ; ps -o pid,stat,comm -p $!    # ⭐ T state
kill -CONT %1 ; ps -o pid,stat,comm -p $!    # ⭐ S state
```

> **That SIGTERM-vs-SIGKILL demo is the single clearest way to internalise the difference**, and it
> directly explains why Kubernetes sends SIGTERM first and why a `preStop` hook matters.

```bash
# Explore /proc
ls /proc/$$/
cat /proc/$$/status | head -20
ls -l /proc/$$/fd/            # ⭐ your open file descriptors — 0=stdin 1=stdout 2=stderr
cat /proc/$$/limits
cat /proc/$$/cmdline | tr '\0' ' '
```

---

# 🔬 LAB 9 — Permissions and extended permissions
### Covers: Q7 Parts 5–9 · Time: 40 min · **He asked for this specifically**

```bash
sudo useradd -m alice && sudo useradd -m bob
```

### ⭐ Prove: you can delete a file you don't own

```bash
sudo mkdir /shared && sudo chmod 777 /shared
sudo -u alice touch /shared/alice-file
sudo -u alice chmod 600 /shared/alice-file        # alice-only, no access for bob

sudo -u bob cat /shared/alice-file                # ❌ Permission denied — correct
sudo -u bob rm  /shared/alice-file                # ⭐ SUCCEEDS!
```

**Why?** Deleting removes a *directory entry*. Bob has write on the directory. **The file's own
permissions are irrelevant.**

### ⭐ Now fix it with the sticky bit

```bash
sudo chmod 1777 /shared           # or: chmod +t
ls -ld /shared                    # → drwxrwxrwt  ⭐ note the 't'

sudo -u alice touch /shared/alice-file2
sudo -u bob rm /shared/alice-file2               # ❌ Operation not permitted ✅
```

**That is exactly why `/tmp` is `1777`.** You have now derived the sticky bit's purpose from first
principles rather than memorising it.

### ⭐ setgid on a directory

```bash
sudo groupadd devteam
sudo usermod -aG devteam alice && sudo usermod -aG devteam bob
sudo mkdir /team && sudo chgrp devteam /team

sudo chmod 775 /team
sudo -u alice touch /team/f1 && ls -l /team/f1    # group = alice's primary group ❌

sudo chmod 2775 /team                             # ⭐ setgid
sudo -u alice touch /team/f2 && ls -l /team/f2    # ⭐ group = devteam — INHERITED ✅
ls -ld /team                                      # drwxrwsr-x — note the 's'
```

### ⭐ setuid

```bash
find / -perm -4000 -type f 2>/dev/null | head     # audit setuid binaries
ls -l /usr/bin/passwd                             # -rwsr-xr-x — the 's'

cat > whoami_test.c <<'EOF'
#include <stdio.h>
#include <unistd.h>
int main(){ printf("real UID=%d  effective UID=%d\n", getuid(), geteuid()); return 0; }
EOF
gcc whoami_test.c -o /tmp/uidtest
sudo chown root:root /tmp/uidtest

sudo -u alice /tmp/uidtest         # real=1001 effective=1001
sudo chmod 4755 /tmp/uidtest       # ⭐ setuid
sudo -u alice /tmp/uidtest         # ⭐ real=1001 effective=0   ← THIS is setuid
```

**You have just demonstrated exactly how `passwd` works.**

### Capital S vs lowercase s

```bash
touch /tmp/x
chmod 4755 /tmp/x ; ls -l /tmp/x     # -rwsr-xr-x  (setuid + execute)
chmod 4644 /tmp/x ; ls -l /tmp/x     # ⭐ -rwSr--r--  CAPITAL S = setuid WITHOUT execute
```

### umask

```bash
umask                    # e.g. 0022
touch a && mkdir b && ls -l a && ls -ld b     # 644 and 755
umask 077
touch c && mkdir d && ls -l c && ls -ld d     # ⭐ 600 and 700
umask 022
```

### ACLs

```bash
sudo -u alice touch /tmp/acltest && sudo -u alice chmod 600 /tmp/acltest
sudo -u bob cat /tmp/acltest                  # ❌ denied

sudo setfacl -m u:bob:r /tmp/acltest
sudo -u bob cat /tmp/acltest                  # ✅ allowed
ls -l /tmp/acltest                            # ⭐ note the '+' at the end
getfacl /tmp/acltest
```

### ⭐ Immutable — even root is blocked

```bash
sudo touch /tmp/protected
sudo chattr +i /tmp/protected
sudo rm /tmp/protected            # ⭐ Operation not permitted — AS ROOT
lsattr /tmp/protected             # ----i---------
sudo chattr -i /tmp/protected && sudo rm /tmp/protected
```

### Capabilities

```bash
sudo apt install -y libcap2-bin
getcap /usr/bin/ping              # cap_net_raw=ep — that's why ping works without root
python3 -m http.server 80         # ❌ Permission denied
sudo setcap cap_net_bind_service=+ep $(readlink -f $(which python3))
python3 -m http.server 80         # ✅ works — WITHOUT being root
sudo setcap -r $(readlink -f $(which python3))     # clean up
```

---

# 🔬 LAB 10 — Namespaces and cgroups (containers from scratch)
### Covers: Q7 Part 13 · Time: 30 min

```bash
# ⭐ Build a "container" by hand
sudo unshare --fork --pid --mount-proc bash
ps aux                       # ⭐ you are PID 1. Only your own processes visible.
exit

sudo unshare --net bash
ip addr                      # ⭐ only loopback. No network at all.
exit

lsns                         # all namespaces on the system
ls -l /proc/$$/ns/           # your own
```

### ⭐ nsenter — debug a container from the host

```bash
docker run -d --name web nginx
PID=$(docker inspect -f '{{.State.Pid}}' web)

sudo nsenter -t $PID -n ip addr        # container's network, from the host
sudo nsenter -t $PID -n ss -tlnp       # its listening sockets
sudo nsenter -t $PID -p ps aux         # its process tree
```

**This is how you debug a distroless container with no shell and no tools.** A genuinely useful
production skill and a strong thing to mention.

### cgroups — watch a limit bite

```bash
docker run --rm -it --memory=50m --memory-swap=50m ubuntu bash
apt update && apt install -y stress-ng
stress-ng --vm 1 --vm-bytes 100M --timeout 10s     # ⭐ OOM killed

# From the host:
docker inspect <id> --format '{{.State.OOMKilled}} {{.State.ExitCode}}'
# ⭐ true, 137   ← 128 + 9 (SIGKILL)

# CPU limits THROTTLE rather than kill:
docker run --rm --cpus=0.5 ubuntu bash -c 'time timeout 5 yes > /dev/null'
```

**Memory limits kill. CPU limits throttle.** Prove it to yourself — it's a very common interview
question.

---

# 🔬 LAB 11 — Troubleshooting drills
### Covers: everything · Time: 45 min · **Closest to a real interview scenario**

### ⭐ Recreate the "df shows space but writes fail" problem

```bash
# Fill a small filesystem
sudo dd if=/dev/zero of=/tmp/disk.img bs=1M count=100
sudo mkfs.ext4 /tmp/disk.img
sudo mkdir -p /mnt/small && sudo mount /tmp/disk.img /mnt/small

# Create a big file, then delete it WHILE a process holds it open
sudo bash -c 'dd if=/dev/zero of=/mnt/small/big.log bs=1M count=80'
sudo bash -c 'tail -f /mnt/small/big.log > /dev/null &'
sudo rm /mnt/small/big.log

df -h /mnt/small            # ⭐ still shows FULL
du -sh /mnt/small           # ⭐ shows nearly EMPTY  ← the df/du gap
sudo lsof +L1 | grep small  # ⭐ the deleted-but-open file

# Fix WITHOUT restarting:
sudo truncate -s 0 /proc/<pid>/fd/<n>
df -h /mnt/small            # ⭐ space reclaimed
```

### ⭐ Inode exhaustion — same error, different cause

```bash
sudo mkdir /mnt/small/many
sudo bash -c 'for i in $(seq 1 30000); do touch /mnt/small/many/f$i; done'
df -h /mnt/small     # ⭐ plenty of SPACE free
df -i /mnt/small     # ⭐ inodes 100% USED
sudo touch /mnt/small/newfile     # ❌ "No space left on device" — but there IS space
```

**Two completely different causes, one identical error message.** `df -i` and `du` vs `df` are what
tell them apart. **This is a ready-made interview story for you.**

### Connectivity drill — practise the layered walk

```bash
# For a failing service, walk OUTWARD-IN in this exact order:
ping -c2 8.8.8.8                  # L3 reachability
dig example.com                   # DNS
nc -zv example.com 443            # TCP reachability
openssl s_client -connect example.com:443 </dev/null   # TLS
curl -v https://example.com       # HTTP
ss -tanp | grep 443               # local socket states
sudo tcpdump -i any -n host example.com   # the wire
```

**Practise narrating this out loud.** "I'd bisect the path — first L3, then DNS, then TCP, then TLS,
then HTTP" is exactly the structured troubleshooting answer Ravi wants.

---

# 🏆 CAPSTONE PROJECT — Serve a real website end to end
### Covers: Q1–Q4, Q6, Q7 · Time: one weekend · **The highest-value thing in this document**

**Goal: own every layer of Q1 yourself.** Everything you've read becomes something you built.

### Steps

1. **Buy a cheap domain** (~₹200/yr on Namecheap or Cloudflare) — or use a free
   DuckDNS/nip.io name.
2. **Provision a small VM** — Oracle Cloud has a genuinely free ARM tier; AWS/GCP/Azure free tiers
   work too. You already know Terraform, so provision it that way.
3. **Configure DNS**: create an A record. Then:
   - `dig +trace yourdomain.com` — **watch the resolution walk down to YOUR nameserver**
   - Set the TTL to 60, change the record, watch how fast it updates
   - Set it to 86400, change it, watch how slow. **You will never misunderstand TTL again**
4. **Install nginx** and serve plain HTTP on port 80. Capture the request with `tcpdump` and read it
   in plaintext.
5. **Get a real Let's Encrypt certificate** with certbot. Watch the **ACME HTTP-01 challenge**
   happen — this is domain validation in action.
   ```bash
   sudo certbot --nginx -d yourdomain.com
   ```
6. **Inspect what you just got:**
   ```bash
   openssl s_client -connect yourdomain.com:443 -showcerts
   openssl x509 -in /etc/letsencrypt/live/yourdomain.com/cert.pem -text -noout
   ```
   **Count the certificates in the chain. Find the SAN. Find the SCTs.**
7. **Break it on purpose:**
   - Serve `cert.pem` instead of `fullchain.pem` → ⭐ **reproduce the missing-intermediate bug**.
     Confirm it still works in Chrome but fails in curl. **This is the single most valuable
     experiment in the project.**
   - Point the DNS at the wrong IP → see the hostname mismatch error
8. **Harden it:** add HSTS, CSP, `X-Content-Type-Options`. Score yourself at
   **https://www.ssllabs.com/ssltest/** — aim for an A+.
9. **Enable HTTP/2, then HTTP/3.** Verify with `curl --http2` / `--http3` and in DevTools.
10. **Capture the whole thing** with tcpdump and walk through it in Wireshark — **your own DNS, your
    own handshake, your own certificate.**
11. **Set up permissions properly**: a dedicated service user, `600` on the private key, correct
    ownership, `setgid` on the web root for a shared group.
12. **Write it up** — one page: what you built, what broke, what you learned.

> ### Why this project wins interviews
>
> When Ravi asks *"what happens when you open a website?"*, you won't be reciting a diagram. You'll
> be describing **a system you built and debugged yourself**, and the difference in how that sounds
> is enormous.
>
> And step 7 gives you a genuine war story: *"I once served only the leaf certificate instead of the
> full chain. It worked in Chrome because browsers do AIA fetching, but curl and our Java client both
> failed. That taught me to always test with something other than a browser."*

---

# 7-week schedule (interview: Mon 26 October 2026)

| Week | Dates | Study | Labs |
|------|-------|-------|------|
| **1** | Sep 9–14 | **Q7 Linux** (biggest surface area) | Labs 8, 9 |
| **2** | Sep 15–21 | **Q1** + **Q4 DNS** | Labs 1, 2 |
| **3** | Sep 22–28 | **Q2 Encryption** + **Q3 TLS** | Labs 3, 4, 5 |
| **4** | Sep 29–Oct 5 | **Q6 HTTP** + **Q5 Data stores** | Labs 6, 7 |
| **5** | Oct 6–12 | **CAPSTONE PROJECT** | Labs 10, 11 |
| **6** | Oct 13–19 | Revision + **mock interviews** | Re-run weak labs |
| **7** | Oct 20–25 | Light revision only. **Do not cram** | — |
| | **Mon Oct 26** | **INTERVIEW** | |

### How to actually study each topic

1. **Read the Q file once** — 30 minutes, don't try to memorise
2. **Do the lab** — this is where it becomes real
3. **Close everything and explain it out loud** to an empty room, or record yourself
4. **Re-read only the sections you couldn't explain**

> ⭐ **Step 3 is the one that matters and the one everyone skips.** Your failure in the last
> interview wasn't a reading failure — it was that you'd never had to *produce* the material under
> pressure. Recognition and recall are different skills. **Practise recall.**

### If you only have 10 hours total

Do these in order and stop when time runs out:
1. **Lab 1** (packet capture) — covers four questions at once
2. **Q7 Parts 2, 5, 6** (states + permissions) — what he named explicitly
3. **Lab 9** (permissions) — 40 minutes, high retention
4. **Q4 Part 3** (recursive vs iterative) — he asked for it by name
5. **Lab 4** (build a CA) — makes Q2 and Q3 concrete
