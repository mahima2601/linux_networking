# Q2 — Encryption: How It Actually Works

> **The framing that wins this question:** most candidates say "encryption scrambles data."
> Start instead with **the four security properties** and say which mechanism delivers each.
> That immediately shows you think in terms of *guarantees*, not tools.

---

## The opening answer (60 seconds)

> "Cryptography gives you four distinct properties, and it's worth separating them because different
> mechanisms provide each:
>
> | Property | Question it answers | Mechanism |
> |----------|--------------------|-----------|
> | **Confidentiality** | Can anyone else read it? | Encryption (AES, ChaCha20) |
> | **Integrity** | Was it modified in transit? | Hash / MAC (SHA-256, HMAC) |
> | **Authenticity** | Is the sender who they claim? | Digital signature / MAC |
> | **Non-repudiation** | Can the sender later deny it? | Digital signature only |
>
> Encryption alone gives you *only* confidentiality. That's why modern protocols use AEAD, which
> combines encryption and integrity in one construction.
>
> Then there are two families: **symmetric** (one shared key, fast, but how do you share the key?)
> and **asymmetric** (a keypair, slow, but solves key distribution). Real systems use both — TLS
> uses asymmetric to establish a shared secret, then symmetric for the actual data."

**That answer alone puts you ahead of most candidates.** Everything below is the depth behind it.

---

# Part 1 — Symmetric encryption

**One key. Same key encrypts and decrypts.**

```
Plaintext ──[ AES + key K ]──► Ciphertext ──[ AES + key K ]──► Plaintext
```

### AES (Advanced Encryption Standard)

- A **block cipher**: operates on fixed 128-bit (16-byte) blocks
- Key sizes: **128, 192, 256 bits**
- Rounds: 10 / 12 / 14 respectively
- Based on the Rijndael algorithm; selected by NIST in 2001
- **Hardware accelerated** on virtually every modern CPU (AES-NI instructions) — this is why AES is
  fast enough to encrypt everything by default

**What one round does** (enough depth for an interview):
1. **SubBytes** — byte substitution through an S-box (non-linearity)
2. **ShiftRows** — rows shifted by different offsets (diffusion)
3. **MixColumns** — columns mixed via matrix multiplication (diffusion)
4. **AddRoundKey** — XOR with the round key derived from the master key

The design goal is **confusion and diffusion** (Shannon): confusion hides the key-ciphertext
relationship; diffusion spreads each plaintext bit's influence across the whole block.

---

### 🔴 Modes of operation — the most important sub-topic

A block cipher only encrypts 16 bytes. A *mode* defines how you handle longer messages.
**Choosing the wrong mode breaks the encryption even though the cipher is fine.**

#### ECB (Electronic Codebook) — NEVER USE

Each block encrypted independently with the same key.
**Identical plaintext blocks produce identical ciphertext blocks.**

> **The ECB penguin.** Encrypt a bitmap image of Tux the penguin with AES-ECB and you can still
> clearly see the penguin in the ciphertext — because the repeating background pixels encrypt to
> repeating ciphertext. This image is the single most famous illustration in cryptography.
> **If you can name it in an interview, do.**

#### CBC (Cipher Block Chaining)

Each block is XORed with the *previous ciphertext block* before encryption. The first block uses an
**IV (Initialization Vector)**.

```
C₁ = E(P₁ ⊕ IV)
C₂ = E(P₂ ⊕ C₁)
C₃ = E(P₃ ⊕ C₂)
```

- Identical plaintext now produces different ciphertext ✅
- **The IV must be random and unpredictable** — a predictable IV enabled the BEAST attack
- **Sequential — cannot be parallelized on encryption**
- Requires padding → **padding oracle attacks** (POODLE, Lucky13)
- **Removed entirely from TLS 1.3**

#### CTR (Counter)

Turns a block cipher into a **stream cipher**: encrypt a counter, XOR the result with plaintext.

```
C₁ = P₁ ⊕ E(nonce ‖ 1)
C₂ = P₂ ⊕ E(nonce ‖ 2)
```

- **Parallelizable** ✅, no padding needed ✅
- ⚠️ **Catastrophic if a nonce is reused with the same key** — XOR two ciphertexts and the keystream
  cancels out, revealing `P₁ ⊕ P₂`

#### GCM (Galois/Counter Mode) — the modern default

**CTR mode + a GHASH authentication tag.** This is **AEAD**: Authenticated Encryption with
Associated Data.

- Provides confidentiality **and** integrity in one pass
- Parallelizable, hardware-accelerated
- Produces a **16-byte authentication tag**; if the tag doesn't verify, decryption **fails** rather
  than returning garbage
- Same fatal nonce-reuse constraint as CTR — this is why TLS carefully derives per-record nonces
- **This is what `TLS_AES_128_GCM_SHA256` means**

#### ChaCha20-Poly1305

A stream cipher (ChaCha20) plus a MAC (Poly1305). The alternative AEAD.
**Faster than AES in software** on CPUs without AES-NI — so it is the preferred suite on mobile
devices and low-power hardware.

| Mode | Type | Parallel | Authenticated | Verdict |
|------|------|----------|---------------|---------|
| ECB | Block | Yes | No | ❌ Never |
| CBC | Block | Decrypt only | No | ⚠️ Legacy |
| CTR | Stream | Yes | No | ⚠️ Needs separate MAC |
| **GCM** | Stream | Yes | **Yes** | ✅ Default |
| **ChaCha20-Poly1305** | Stream | Yes | **Yes** | ✅ Mobile/no-AES-NI |

---

# Part 2 — The key distribution problem

Symmetric encryption is fast and secure. **But how do two parties who have never met agree on a
shared key over a network an attacker is watching?**

You cannot send the key over the channel — the attacker reads it.
You cannot meet in person — this is the internet.

> **This problem is the entire reason asymmetric cryptography exists.** Say this sentence in the
> interview; it shows you understand *why*, not just *what*.

---

# Part 3 — Asymmetric (public-key) cryptography

**A mathematically linked keypair:**

- **Public key** — published to the world
- **Private key** — never leaves the owner

```
Encrypt with PUBLIC  → decrypt with PRIVATE   = confidentiality
Sign    with PRIVATE → verify  with PUBLIC    = authenticity + non-repudiation
```

> ⚠️ **Note the directions are opposite.** Getting this backwards is a classic interview failure.
> *Encrypt to someone with their public key. Sign as yourself with your private key.*

### RSA

Security rests on **the difficulty of factoring large integers.**

```
1. Pick two large primes p and q
2. n = p × q                       (n is public, the modulus)
3. φ(n) = (p−1)(q−1)               (Euler's totient)
4. Choose e coprime to φ(n)        (commonly 65537 — public exponent)
5. Compute d such that e·d ≡ 1 (mod φ(n))    (private exponent)

Public key  = (n, e)
Private key = (n, d)

Encrypt:  C = M^e mod n
Decrypt:  M = C^d mod n
```

Multiplying `p × q` is trivial. **Factoring `n` back into `p` and `q` is computationally infeasible**
for a 2048-bit or 4096-bit `n`. That asymmetry of effort is the whole trick.

**Key sizes:** 2048-bit minimum today; 3072/4096-bit for longer-term security. RSA-1024 is broken.

⚠️ **Textbook RSA is insecure** — it is deterministic, so identical messages produce identical
ciphertext. Real implementations use padding: **OAEP** for encryption, **PSS** for signatures.

### ECC (Elliptic Curve Cryptography)

Security rests on the **elliptic curve discrete logarithm problem**: given points `P` and `Q = kP`,
finding `k` is infeasible.

**Why it matters — dramatically smaller keys for the same security:**

| Security level | RSA | ECC |
|---------------|-----|-----|
| 112-bit | 2048 | 224 |
| **128-bit** | **3072** | **256** |
| 192-bit | 7680 | 384 |
| 256-bit | 15360 | 521 |

**A 256-bit ECC key ≈ a 3072-bit RSA key.** Smaller keys = faster operations, less bandwidth, less
storage. This is why modern TLS overwhelmingly uses ECDHE and why certificates are moving to ECDSA.

Common curves: **X25519** (Curve25519, the modern default — fast, misuse-resistant, designed by
Daniel J. Bernstein), **P-256 / secp256r1** (NIST), **secp256k1** (Bitcoin).

---

# Part 4 — Diffie-Hellman key exchange

> **The single most elegant idea in cryptography, and a frequent interview question.**
> Two parties derive a shared secret **over a public channel**, and an eavesdropper who sees
> everything transmitted still cannot compute it.

### The paint analogy (use this — it lands instantly)

1. Alice and Bob publicly agree on a **common yellow paint**. Everyone sees it.
2. Alice secretly picks **red**; Bob secretly picks **blue**.
3. Alice mixes yellow + red = **orange**, and sends orange publicly.
4. Bob mixes yellow + blue = **green**, and sends green publicly.
5. Alice mixes green + her red = **brown**.
6. Bob mixes orange + his blue = **brown**. **Same colour.**

The eavesdropper has yellow, orange and green — but **un-mixing paint is hard**, so they cannot get
brown.

### The actual maths

```
Public:  a large prime p, and a generator g

Alice:   picks secret a,  sends  A = g^a mod p
Bob:     picks secret b,  sends  B = g^b mod p

Alice computes:  s = B^a mod p = (g^b)^a = g^(ab) mod p
Bob   computes:  s = A^b mod p = (g^a)^b = g^(ab) mod p

Shared secret s = g^(ab) mod p   ← never transmitted
```

The attacker sees `p, g, A, B` but computing `a` from `A = g^a mod p` is the **discrete logarithm
problem** — infeasible for large `p`.

### DH vs ECDH vs DHE vs ECDHE — know these four

| Name | Meaning |
|------|---------|
| **DH** | Classic Diffie-Hellman over integers mod p |
| **ECDH** | Same idea over elliptic curves — smaller, faster |
| **DHE** | **E = Ephemeral.** New keypair every session |
| **ECDHE** | Elliptic curve + ephemeral. **The modern standard** |

> ### 🔑 Forward secrecy — say it exactly like this
>
> *"The 'E' in ECDHE means ephemeral: a fresh keypair is generated per session and destroyed
> afterwards. So if an attacker records my encrypted traffic today and steals the server's private
> key in five years, they still cannot decrypt it — because the server's private key only signs the
> handshake; it never encrypts the session key.*
>
> *TLS 1.2 also allowed RSA key transport, where the client encrypted the session key with the
> server's public key. That has no forward secrecy — one stolen key retroactively decrypts every
> recorded session. TLS 1.3 removed that option entirely, so every TLS 1.3 cipher suite is
> forward-secret by construction."*

⚠️ **Plain Diffie-Hellman is vulnerable to man-in-the-middle** — it establishes a shared secret but
proves nothing about *who* you shared it with. That is exactly why TLS pairs DH with a
**certificate**: the signature authenticates the key exchange.

---

# Part 5 — Hashing (NOT encryption)

> ⚠️ **"Hashing is a type of encryption" is a wrong answer that will cost you the question.**
> Encryption is **reversible** (with a key). Hashing is **one-way, with no key**.

A hash function maps arbitrary input to a **fixed-size** output (a digest).

### Properties

| Property | Meaning |
|----------|---------|
| **Deterministic** | Same input → always same output |
| **Fixed output size** | SHA-256 always produces 256 bits, regardless of input size |
| **Fast to compute** | Forward direction is cheap |
| **Pre-image resistant** | Given `h`, infeasible to find `m` where `hash(m) = h` |
| **Second pre-image resistant** | Given `m₁`, infeasible to find `m₂` with the same hash |
| **Collision resistant** | Infeasible to find *any* `m₁ ≠ m₂` with the same hash |
| **Avalanche effect** | Changing one input bit flips ~50% of output bits |

### The algorithms

| Algorithm | Output | Status |
|-----------|--------|--------|
| MD5 | 128-bit | ❌ **Broken** — collisions trivially computable |
| SHA-1 | 160-bit | ❌ **Broken** — SHAttered attack, 2017 |
| **SHA-256 / SHA-512** | 256/512-bit | ✅ SHA-2 family, current standard |
| **SHA-3** | Variable | ✅ Different internal design (Keccak sponge) — a hedge against SHA-2 |
| BLAKE2 / BLAKE3 | Variable | ✅ Faster than SHA-2, well regarded |

### Uses
File integrity (checksums), digital signatures (you sign the *hash*, not the message — much faster),
password storage (with a KDF, see below), blockchain, Git commit IDs, deduplication.

---

# Part 6 — MAC and HMAC

A hash proves integrity — but an attacker who modifies the message can simply recompute the hash.
**You need a secret key involved.**

A **MAC (Message Authentication Code)** = hash + secret key. Proves **integrity AND authenticity**.

### Why HMAC, and not just `hash(key ‖ message)`?

> **This is a genuinely deep question and a great one to volunteer.**
>
> Because SHA-256 (and MD5, SHA-1) are **Merkle–Damgård** constructions, they are vulnerable to a
> **length extension attack**: given `hash(key ‖ message)` and the length of `key`, an attacker can
> compute `hash(key ‖ message ‖ extra)` **without knowing the key at all.**
>
> **HMAC** defeats this with a nested double-hash and two derived pads:
>
> ```
> HMAC(K, m) = H( (K ⊕ opad) ‖ H( (K ⊕ ipad) ‖ m ) )
>              where ipad = 0x36 repeated, opad = 0x5C repeated
> ```
>
> The outer hash of a fixed-length inner digest breaks the extension property.

**Note:** SHA-3 and BLAKE are *not* Merkle–Damgård, so they don't have this weakness — but HMAC is
still the interoperable standard.

---

# Part 7 — Digital signatures

```
SIGNING (sender):
  1. hash the message              → digest
  2. encrypt/sign digest with PRIVATE key   → signature
  3. send message + signature

VERIFYING (receiver):
  1. hash the received message     → digest₁
  2. verify signature with the sender's PUBLIC key → digest₂
  3. digest₁ == digest₂  → valid ✅
```

**You sign the hash, not the message** — because asymmetric operations are slow and messages are
large, while a digest is always 32 bytes.

**What a signature proves:**
- **Integrity** — the message was not altered
- **Authenticity** — it came from the holder of the private key
- **Non-repudiation** — the signer cannot later deny it (only they hold the key)

**Algorithms:** RSA-PSS, **ECDSA**, **Ed25519** (fast, deterministic, no dependence on per-signature
randomness — ECDSA has famously broken when RNG failed, as in the Sony PS3 hack).

> **MAC vs signature — a likely follow-up:**
> A MAC uses a *shared* key, so either party could have produced it → **no non-repudiation**.
> A signature uses a *private* key only one party holds → **non-repudiation**.

---

# Part 8 — Password storage (a favourite interview trap)

> **Never encrypt passwords. Never plain-hash them either.**

| Approach | Verdict |
|----------|---------|
| Plaintext | ❌ Catastrophic |
| Encrypted | ❌ Reversible — if the key leaks, all passwords leak |
| `md5(password)` | ❌ Instantly cracked by rainbow tables |
| `sha256(password)` | ❌ **Too fast** — GPUs try billions/second |
| `sha256(salt + password)` | ⚠️ Salt defeats rainbow tables but it's still too fast |
| **bcrypt / scrypt / Argon2** | ✅ **Correct** |

### Why fast hashes are wrong for passwords

SHA-256 is *designed* to be fast. A modern GPU computes **billions of SHA-256 hashes per second**, so
an offline attacker with a leaked database brute-forces weak passwords in minutes.

**Password KDFs are deliberately slow and tunable:**

| KDF | Hard on | Notes |
|-----|---------|-------|
| **PBKDF2** | CPU (iteration count) | Old, still FIPS-approved; weak against GPUs |
| **bcrypt** | CPU + small memory | Long-proven; caps input at 72 bytes |
| **scrypt** | CPU + **memory** | Memory-hardness resists GPU/ASIC |
| **Argon2id** | CPU + memory + parallelism | ✅ **Current recommendation** (PHC winner, 2015) |

**Salt** — a unique random value per password, stored alongside the hash. Defeats rainbow tables and
ensures two users with the same password get different hashes. **It is not secret.**

**Pepper** — a secret value applied to all passwords, stored *separately* (e.g. in an HSM or env
var), so a database-only leak is not enough.

---

# Part 9 — HKDF (key derivation for protocols)

Different problem from passwords: you have one high-entropy secret (the ECDHE output) and need
**several** keys from it.

**HKDF = Extract-then-Expand:**
1. **Extract** — condense the input into a uniformly random pseudorandom key
2. **Expand** — derive multiple independent keys, each bound to a context label

This is exactly what TLS 1.3 does: from the ECDHE shared secret it derives separate keys for
**each direction** and **each phase** (handshake vs application). Compromise of one key does not
expose the others.

---

# Part 10 — Randomness

> **Weak randomness has broken more real systems than weak algorithms.**

- **`/dev/urandom`** — the correct choice on Linux for essentially all purposes. A CSPRNG seeded
  from kernel entropy. **Non-blocking.**
- **`/dev/random`** — historically blocked waiting for entropy. On modern kernels (5.6+) it behaves
  almost identically once initialized. *The old advice to prefer it is outdated.*
- **`getrandom()`** syscall — the modern interface; blocks only until the pool is first initialized.
- **Never** use `rand()`, `Math.random()`, or anything seeded from the clock for cryptography.

**Real-world failures:** the 2008 Debian OpenSSL bug (a removed line reduced the key space to 32,767
possibilities); the Sony PS3 ECDSA break (a reused nonce leaked the private key); Android Bitcoin
wallet thefts from a broken SecureRandom.

---

# Part 11 — Encryption at rest vs in transit

| | In transit | At rest |
|---|-----------|---------|
| **Protects against** | Network eavesdropping, MITM | Stolen disk, seized backup, cloud provider |
| **Mechanism** | TLS, SSH, IPsec, WireGuard | LUKS/dm-crypt, BitLocker, S3 SSE, TDE |
| **Key management** | Ephemeral, per-session | Long-lived → KMS, HSM, Vault |

**Envelope encryption** — the pattern every cloud KMS uses, and worth knowing by name:
1. Generate a random **Data Encryption Key (DEK)**; encrypt the data with it
2. Encrypt the DEK with a **Key Encryption Key (KEK)** held in the KMS/HSM
3. Store the encrypted DEK next to the data

**Why:** rotating the KEK means re-encrypting only the small DEK, not terabytes of data. And the
KEK never leaves the HSM.

**Also worth mentioning:** encryption at rest does **not** protect a running system — if the disk is
mounted and the process is live, the data is decrypted in memory. It protects against *physical*
loss.

---

# Part 12 — Post-quantum (a strong closing note)

**Shor's algorithm**, on a sufficiently large quantum computer, breaks **RSA, DH, and ECC** —
everything whose security rests on factoring or discrete logarithms.

**Grover's algorithm** halves the effective security of symmetric ciphers — so **AES-256 remains
safe**, while AES-128 drops to ~64-bit effective security.

> **"Harvest now, decrypt later"** — adversaries are recording encrypted traffic today to decrypt
> once quantum computers arrive. This is why post-quantum migration is urgent *now* for
> long-lived secrets, even though the machines don't yet exist.

NIST standardized in 2024:
- **ML-KEM** (formerly **Kyber**) — key encapsulation, replaces ECDH
- **ML-DSA** (formerly **Dilithium**) and **SLH-DSA** (SPHINCS+) — signatures

**Hybrid key exchange** (e.g. `X25519MLKEM768`) is already deployed in Chrome and Cloudflare: it
combines a classical and a post-quantum exchange so the session is safe if *either* holds.

---

# Common mistakes (great to volunteer)

| Mistake | Consequence |
|---------|-------------|
| Using ECB mode | Patterns visible in ciphertext — the penguin |
| Reusing an IV/nonce with the same key | Catastrophic in CTR/GCM — keystream recoverable |
| Rolling your own crypto | Almost always broken. Use a vetted library |
| `sha256()` for passwords | Too fast — GPU brute-force |
| No salt | Rainbow tables |
| Hardcoded keys in source/images | The most common real-world breach cause |
| Encrypt-without-authenticate | Vulnerable to bit-flipping/padding-oracle. Use AEAD |
| Ignoring certificate verification (`curl -k`, `verify=False`) | Silently disables MITM protection |
| MD5 or SHA-1 for signatures | Collisions are practical |

---

# Interview follow-ups with answers

**Q. Is hashing encryption?**
No. Encryption is reversible with a key; hashing is one-way and keyless. Different purposes:
confidentiality vs integrity.

**Q. Symmetric or asymmetric — which does TLS use?**
Both. Asymmetric (ECDHE + certificate signature) to authenticate and establish a shared secret;
symmetric (AES-GCM) for the bulk data because it is orders of magnitude faster.

**Q. Why not use asymmetric for everything?**
It is roughly 100–1000× slower and constrained in message size. Asymmetric solves key distribution;
symmetric does the actual work. That hybrid is the design of every real protocol.

**Q. Why is AES-256 not simply twice as secure as AES-128?**
Security scales exponentially with key length, not linearly. AES-128 is already infeasible to
brute-force. AES-256 mainly matters as a hedge against quantum (Grover) and for compliance.

**Q. What is a nonce and why must it never repeat?**
A number used once. In CTR/GCM, reusing a nonce with the same key means two ciphertexts share a
keystream — XOR them and the keystream cancels, exposing the plaintext relationship. In GCM it can
also leak the authentication key.

**Q. What's the difference between a MAC and a digital signature?**
MAC uses a shared secret → both parties could have made it → no non-repudiation.
Signature uses a private key → only one party could → non-repudiation.

**Q. What is AEAD and why does it matter?**
Authenticated Encryption with Associated Data — confidentiality and integrity in one construction
(AES-GCM, ChaCha20-Poly1305). It removes an entire class of bugs from combining encryption and MACs
incorrectly, which is what caused Lucky13, POODLE and BEAST.

**Q. If I have the public key, can I derive the private key?**
No — that is the entire premise. For RSA it would require factoring `n`; for ECC, solving the
elliptic curve discrete logarithm. Both are computationally infeasible classically.

---

## Hands-on for this question
See **`LABS.md` → Lab 3 (Crypto with OpenSSL)** — you will generate keys, sign, verify, watch the
ECB penguin appear, and see a GCM tag reject a tampered message.
