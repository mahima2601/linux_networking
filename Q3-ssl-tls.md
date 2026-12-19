# Q3 — SSL / TLS: How It Works

> **First thing to say:** *"SSL is the historical name. Every version of SSL is deprecated and
> insecure — SSL 2.0 and 3.0 are both formally prohibited. What we actually run today is TLS,
> currently 1.2 and 1.3. The industry still says 'SSL' out of habit, the way we still say 'dial'
> a phone number."*
>
> That one sentence establishes you know the field, not just the vocabulary.

---

## The opening answer (60 seconds)

> "TLS gives four guarantees: **confidentiality** (nobody can read it), **integrity** (nobody can
> modify it undetected), **authentication** (the server is who it claims), and **forward secrecy**
> (recorded traffic stays safe even if the server's key is later stolen).
>
> Mechanically it's a **handshake followed by bulk transfer**. The handshake uses asymmetric crypto
> to authenticate the server and agree a shared secret; after that everything switches to symmetric
> encryption because it's far faster. TLS 1.3 does that handshake in one round trip.
>
> The authentication half is the part people underrate — the certificate and the chain of trust are
> what stop an attacker simply doing the key exchange with you themselves."

---

# Part 1 — Version history

| Version | Year | Status |
|---------|------|--------|
| SSL 1.0 | — | Never released (broken internally) |
| SSL 2.0 | 1995 | ❌ Prohibited (RFC 6176) |
| SSL 3.0 | 1996 | ❌ Prohibited (RFC 7568) — POODLE |
| TLS 1.0 | 1999 | ❌ Deprecated 2021 (RFC 8996) |
| TLS 1.1 | 2006 | ❌ Deprecated 2021 (RFC 8996) |
| **TLS 1.2** | 2008 | ✅ Still widely used (RFC 5246) |
| **TLS 1.3** | 2018 | ✅ Current standard (RFC 8446) |

**PCI-DSS requires TLS 1.2 minimum** — relevant to a banking interview. Kotak811 will care about
this. Modern policy: TLS 1.2 as the floor, TLS 1.3 preferred, everything below disabled.

---

# Part 2 — The TLS 1.3 handshake (learn this cold)

```
CLIENT                                                      SERVER

ClientHello ─────────────────────────────────────────────────►
  + supported_versions: TLS 1.3
  + cipher_suites: TLS_AES_128_GCM_SHA256, TLS_CHACHA20_POLY1305_SHA256
  + supported_groups: X25519, secp256r1
  + key_share: <client's ephemeral ECDHE public key>   ◄── the 1-RTT trick
  + server_name: www.google.com                         (SNI, PLAINTEXT)
  + ALPN: h2, http/1.1
  + signature_algorithms

                                            ◄──────────── ServerHello
                                              + selected_version: TLS 1.3
                                              + cipher_suite: TLS_AES_128_GCM_SHA256
                                              + key_share: <server ephemeral pubkey>

        ══ BOTH SIDES NOW COMPUTE THE SHARED SECRET VIA ECDHE ══
        ══ EVERYTHING BELOW THIS LINE IS ALREADY ENCRYPTED    ══

                                            ◄──────────── {EncryptedExtensions}
                                            ◄──────────── {Certificate}
                                            ◄──────────── {CertificateVerify}
                                            ◄──────────── {Finished}

{Finished} ──────────────────────────────────────────────────►
[Application Data] ──────────────────────────────────────────►
        ↑ can be sent in the SAME flight — 1-RTT total
```

### Message-by-message

| Message | What it does |
|---------|-------------|
| **ClientHello** | Offers versions, cipher suites, curves; **speculatively sends a key_share**; names the host (SNI); proposes protocols (ALPN) |
| **ServerHello** | Picks **one** cipher suite; returns its own key_share. Both sides can now derive the secret |
| **EncryptedExtensions** | Extensions that don't affect key agreement — moved here so they're encrypted (a TLS 1.3 privacy win) |
| **Certificate** | The server's cert chain (leaf + intermediates). **Encrypted in TLS 1.3** — in 1.2 it was plaintext |
| **CertificateVerify** | Server signs a hash of the **entire handshake transcript** with its private key. ⭐ **This proves possession of the private key** |
| **Finished** | HMAC over the whole transcript. Proves neither side's messages were tampered with — **downgrade protection** |

### Why 1-RTT, when TLS 1.2 needed 2-RTT

**TLS 1.2 flow:**
```
ClientHello →
              ← ServerHello, Certificate, ServerKeyExchange, ServerHelloDone
ClientKeyExchange, ChangeCipherSpec, Finished →
              ← ChangeCipherSpec, Finished
Application data →                                    ═ 2 round trips
```
The client had to *learn* the server's chosen parameters before it could send key material.

**TLS 1.3's insight:** there are only a handful of sensible groups, so **guess**. The client sends a
`key_share` for X25519 in the very first message. It's almost always right. If not, the server
replies `HelloRetryRequest` naming the group it wants and you pay one extra RTT.

**Combined with a TCP handshake:** TLS 1.2 = 3 RTTs before data. TLS 1.3 = 2 RTTs.
**HTTP/3 over QUIC = 1 RTT**, because QUIC merges the transport and crypto handshakes.

---

# Part 3 — Cipher suites

### TLS 1.2 format (four parts)

```
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
│   │     │        │            │
│   │     │        │            └── MAC / PRF hash
│   │     │        └─────────────── bulk cipher + mode
│   │     └──────────────────────── authentication (certificate type)
│   └────────────────────────────── key exchange
└────────────────────────────────── protocol
```

### TLS 1.3 format (two parts only)

```
TLS_AES_128_GCM_SHA256
```

**Why shorter?** TLS 1.3 **fixed** the key exchange (always ECDHE) and decoupled the signature
algorithm into a separate extension. Only five suites exist:

```
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
TLS_AES_128_CCM_SHA256
TLS_AES_128_CCM_8_SHA256
```

> **This is a design principle worth stating: reducing the number of choices is a security feature.**
> Most TLS attacks of the last decade — FREAK, Logjam, POODLE, DROWN — were **downgrade attacks**
> exploiting the sheer number of negotiable options. TLS 1.3 deleted them.

### What TLS 1.3 removed and why

| Removed | Reason |
|---------|--------|
| RSA key transport | **No forward secrecy** |
| Static DH | No forward secrecy |
| CBC mode | Padding oracles (Lucky13, POODLE) |
| RC4 | Statistical biases |
| MD5, SHA-1 signatures | Collisions practical |
| TLS compression | CRIME attack |
| Renegotiation | Triple-handshake attack |
| Custom DH groups | Logjam |

---

# Part 4 — Certificates and X.509

A certificate is a **signed statement binding a public key to an identity.**

### Structure

```
Certificate
├── Version (v3)
├── Serial Number
├── Signature Algorithm       (e.g. sha256WithRSAEncryption)
├── Issuer                    (who signed it — the CA)
├── Validity: notBefore / notAfter
├── Subject                   (who it identifies)
├── Subject Public Key Info   ← THE PUBLIC KEY
├── Extensions
│   ├── Subject Alternative Name (SAN)   ⭐ the hostnames it is valid for
│   ├── Key Usage                        (digitalSignature, keyEncipherment)
│   ├── Extended Key Usage               (serverAuth, clientAuth)
│   ├── Basic Constraints                (CA: TRUE/FALSE, pathlen)
│   ├── Authority Information Access     (OCSP URL, issuer URL)
│   └── SCT list                         (Certificate Transparency)
└── Signature                 ← the CA's signature over all of the above
```

> ⚠️ **CN (Common Name) is dead for hostname validation.** Chrome has required **SAN** since
> Chrome 58 (2017) and ignores CN entirely. If you say *"it checks the Common Name"*, you'll be
> corrected. Say **SAN**.

### The chain of trust

```
Root CA  (self-signed, in the OS/browser trust store, offline in an HSM)
    │  signs
    ▼
Intermediate CA  (online, does the day-to-day issuing)
    │  signs
    ▼
Leaf / end-entity certificate  (yourdomain.com)
```

**Why intermediates exist:** the root's private key is so valuable it is kept **offline**, often in
an air-gapped HSM. Intermediates do the daily work, and if one is compromised it can be revoked
without invalidating the root — which would otherwise require a browser update on every device on
earth.

**The root is trusted because it is in the trust store — not because anything proves it.**
That is the axiom the whole system rests on. Trust is *distributed with the operating system*.

### Validation levels

| Level | Verifies | Issuance |
|-------|----------|----------|
| **DV** (Domain Validated) | You control the domain | Minutes, automated, free (Let's Encrypt) |
| **OV** (Organization Validated) | Domain + the legal organization | Days, manual |
| **EV** (Extended Validation) | Extensive legal verification | Weeks, expensive |

**All three provide identical cryptographic strength.** Browsers removed the EV green bar (2019)
after research showed users ignored it. EV is largely a commercial product now.

### Certificate lifecycle

```
1. Generate a private key                      (never leaves your server)
2. Create a CSR (Certificate Signing Request)  (contains the PUBLIC key + subject)
3. Submit CSR to a CA
4. CA validates control of the domain          (ACME HTTP-01 / DNS-01 challenge)
5. CA issues the signed certificate
6. Install cert + intermediate chain on the server
7. Renew before expiry                          ← automate this
```

**The private key never leaves your machine and is never sent to the CA.** Good detail.

---

# Part 5 — Revocation

**The unsolved problem of PKI.** A certificate is valid until `notAfter` — so how do you invalidate
one early (key compromise, decommissioned server)?

| Mechanism | How | Problem |
|-----------|-----|---------|
| **CRL** | CA publishes a list of revoked serials | Lists grew to megabytes. Impractical |
| **OCSP** | Client queries the CA per certificate | Extra RTT; **leaks browsing history to the CA**; fails open |
| **OCSP stapling** | Server fetches a signed, timestamped OCSP response and includes it in the handshake | ✅ No client→CA request. Needs server support |
| **OCSP Must-Staple** | Certificate extension making stapling mandatory | Hard fail if the staple is missing |
| **CRLSets** (Chrome) | Google curates a compact list, pushed to browsers | Only covers high-priority revocations |
| **Short-lived certs** | Expiry *is* the revocation mechanism | ✅ The direction the industry is going |

> **"Fails open" is the key insight.** If an OCSP responder is unreachable, browsers historically
> proceed anyway — otherwise a CA outage would break the web. Which means **an attacker who can
> block OCSP can use a revoked certificate.** That is why the industry is moving to very short
> certificate lifetimes instead.

**Certificate Transparency:** every publicly trusted certificate must be logged in public,
append-only, cryptographically verifiable logs. Chrome requires **SCTs** (Signed Certificate
Timestamps) in the handshake. This doesn't *prevent* mis-issuance — it makes it **publicly
detectable**, so domain owners can monitor for certificates they never requested.

---

# Part 6 — mTLS (mutual TLS)

Standard TLS authenticates **only the server**. mTLS authenticates **both directions**.

```
Standard TLS:  client verifies server's certificate
mTLS:          client verifies server's certificate
               AND server requests + verifies the client's certificate
```

The server sends a `CertificateRequest`; the client responds with its own `Certificate` and
`CertificateVerify`.

**Where you meet it:** service mesh (Istio, Linkerd — mTLS between all pods), Kubernetes API server
↔ kubelet, banking/payment APIs, zero-trust networking, IoT devices.

> **Your angle:** if you've worked with a service mesh or with client certificates for a regulated
> customer, mention it. In a banking interview mTLS is a very relevant topic — it's how
> partner/vendor API integrations are typically secured.

---

# Part 7 — Session resumption

A full handshake costs CPU and a round trip. Resumption skips it for returning clients.

| Mechanism | How |
|-----------|-----|
| **Session ID** (TLS 1.2) | Server stores session state, keyed by ID. Doesn't scale across a fleet |
| **Session tickets** (TLS 1.2/1.3) | Server encrypts the state and hands it to the client to store. Stateless ✅ |
| **PSK** (TLS 1.3) | Unified mechanism — the ticket *is* a pre-shared key |

### 0-RTT — and its danger

TLS 1.3 lets a resuming client send **application data in the very first flight**, before the
handshake completes. Zero round trips.

> ⚠️ **0-RTT data is replayable.** It carries no freshness guarantee, so an attacker who captures
> it can resend it. **It must be restricted to idempotent requests** — GET, never a POST that
> transfers money. Also: **0-RTT data is not forward-secret.**
>
> Knowing this trade-off is exactly the kind of depth Ravi is looking for.

---

# Part 8 — TLS termination patterns (your DevOps home ground)

**This is where your actual experience gives you an advantage. Lead with it if the conversation
allows.**

| Pattern | Description | Trade-off |
|---------|-------------|-----------|
| **TLS termination** | LB decrypts; plaintext to the backend | Simplest, offloads CPU. Internal traffic unencrypted |
| **TLS passthrough** | LB forwards encrypted bytes untouched (L4) | End-to-end encryption; **LB cannot see HTTP** → no path routing, no header injection |
| **TLS re-encryption** | LB decrypts, inspects, re-encrypts to the backend | Best of both; twice the CPU |

### The consequences worth naming

- With **passthrough**, the load balancer can't read the Host header — so **no L7 routing, no
  `X-Forwarded-For` injection**. This is exactly the client-IP problem you solved with the HAProxy
  DaemonSet: at L4 you must use the **PROXY protocol** instead, because there's no HTTP layer to put
  a header into.
- With **termination**, you need a story for internal traffic. In a bank, "plaintext inside the
  cluster" will be challenged — the answer is a service mesh doing mTLS, or re-encryption.
- **SNI-based routing** works even in passthrough mode, because SNI is plaintext in the ClientHello.
  That's how an L4 proxy can route to different backends without decrypting.

### cert-manager / ACME (mention if relevant)

In Kubernetes, `cert-manager` automates the whole lifecycle: an `Issuer`/`ClusterIssuer` points at
Let's Encrypt, a `Certificate` resource requests a cert, cert-manager solves the ACME challenge
(HTTP-01 or DNS-01), stores the result in a `Secret`, and renews automatically before expiry.

**DNS-01 vs HTTP-01** is a good detail: DNS-01 is required for **wildcard** certificates and works
for services with no public HTTP endpoint, but needs API credentials for your DNS provider.

---

# Part 9 — Debugging TLS (know these commands)

```bash
# Full handshake, verbosely
openssl s_client -connect example.com:443 -servername example.com

# Force a version
openssl s_client -connect example.com:443 -tls1_2
openssl s_client -connect example.com:443 -tls1_3

# Show the certificate chain the server actually sends  ⭐ finds missing intermediates
openssl s_client -connect example.com:443 -showcerts

# Decode a certificate
openssl x509 -in cert.pem -text -noout

# Check expiry only
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates

# Verify a key matches a certificate (these three moduli must be identical)
openssl x509 -noout -modulus -in cert.pem | openssl md5
openssl rsa  -noout -modulus -in key.pem  | openssl md5
openssl req  -noout -modulus -in csr.pem  | openssl md5

# Which cipher was negotiated
curl -v https://example.com 2>&1 | grep -i "SSL connection\|TLS"

# Test a specific cipher / list what's supported
nmap --script ssl-enum-ciphers -p 443 example.com

# See the SANs
openssl x509 -in cert.pem -noout -ext subjectAltName
```

---

# Part 10 — Common TLS errors and their real causes

| Error | Cause | Fix |
|-------|-------|-----|
| `NET::ERR_CERT_AUTHORITY_INVALID` | Self-signed, or the issuing CA isn't trusted | Install the CA, or use a public CA |
| `NET::ERR_CERT_COMMON_NAME_INVALID` | Hostname not in the SAN list | Reissue with the correct SAN |
| `NET::ERR_CERT_DATE_INVALID` | Expired — **or the client's clock is wrong** | Renew; check NTP |
| **`unable to get local issuer certificate`** | ⭐ **Missing intermediate in the served chain** | Serve the full chain (`fullchain.pem`) |
| `SSL_ERROR_NO_CYPHER_OVERLAP` | No cipher suite in common | Client too old, or server config too strict |
| `handshake failure` after enabling TLS 1.3 only | Old client can't negotiate | Keep TLS 1.2 enabled |
| `certificate verify failed` in Python/Java only | Missing intermediate, or a separate trust store | Serve full chain; check the JVM truststore |

> ## ⭐ The missing-intermediate problem — the single most common real-world TLS bug
>
> **Symptom: "It works in Chrome but fails in `curl`, Java, Python, and on mobile."**
>
> **Cause:** the server is serving only the leaf certificate. Browsers often paper over this using
> **AIA fetching** (they follow the `Authority Information Access` URL to download the missing
> intermediate) or a cached copy from a previous site. Most other clients do **not** — they fail.
>
> **Diagnosis:** `openssl s_client -connect host:443 -showcerts` and count the certificates. You
> should see the leaf *and* at least one intermediate.
>
> **Fix:** configure the server with `fullchain.pem`, not `cert.pem`.
>
> **If you can tell this story in an interview, do it** — it's a real operational problem that
> demonstrates you've actually run TLS in production rather than just read about it.

---

# Part 11 — HSTS

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

Tells the browser: *for the next year, never contact this host over HTTP — upgrade internally
before sending anything.*

**The bootstrap gap:** HSTS only protects *after* a successful first HTTPS visit. Your very first
connection is still hijackable. The **preload list**, compiled into the browser binary, closes that
gap — see Q1 Stage 1.3.

⚠️ **HSTS is hard to undo.** Once a browser has cached the policy, you cannot serve that host over
HTTP until `max-age` expires. Start with a short `max-age` and increase it.

**HPKP (public key pinning) is dead** — it was too easy to permanently brick your own domain.
Certificate Transparency replaced it.

---

# Interview follow-ups with answers

**Q. What's the difference between SSL and TLS?**
SSL is the predecessor; all versions are deprecated and prohibited. TLS is the successor —
1.2 and 1.3 are current. The names are used interchangeably in industry, but only TLS is deployed.

**Q. Walk me through the TLS handshake.**
Use the diagram in Part 2. Emphasise: ClientHello carries a speculative key_share → ServerHello
returns one → both derive the shared secret → everything after that is encrypted → the server proves
key possession with CertificateVerify → Finished protects the transcript against downgrade.

**Q. What does the certificate actually prove?**
That a CA verified control of that domain and bound this public key to it. The certificate alone
proves nothing — **CertificateVerify** is what proves the server holds the matching private key.

**Q. Why do we need a CA at all? Why not just exchange keys?**
Diffie-Hellman gives you a shared secret but says nothing about *who* you shared it with — it's
trivially MITM'd. The certificate authenticates the key exchange. Trust has to be anchored
somewhere, and the trust store is that anchor.

**Q. What is forward secrecy?**
Ephemeral per-session keys, destroyed after use. Recorded traffic remains safe even if the server's
long-term private key is later stolen. Guaranteed in all of TLS 1.3.

**Q. Where does encryption start in the handshake?**
In TLS 1.3, immediately after ServerHello — the certificate itself is encrypted. In TLS 1.2 it was
only after ChangeCipherSpec, so the certificate was visible in plaintext.

**Q. What is SNI and why is it a privacy problem?**
The hostname in the ClientHello, needed so a server hosting many sites knows which certificate to
present. It's sent **before** encryption is established, so it leaks which site you're visiting.
ECH fixes it by encrypting the ClientHello with a key published in DNS.

**Q. How do you debug "certificate works in the browser but not in curl"?**
Almost always a missing intermediate. Browsers do AIA fetching; curl doesn't. Confirm with
`openssl s_client -showcerts` and serve the full chain.

**Q. What is mTLS and when would a bank use it?**
Both sides present certificates. Used for partner/vendor API integration, service-to-service auth
inside a mesh, and zero-trust architectures where network location grants no trust.

**Q. TLS 1.3 has only 5 cipher suites. Why is that good?**
Fewer negotiable options means fewer downgrade paths. FREAK, Logjam, POODLE and DROWN all exploited
legacy options that shouldn't have been offered. Removing choice removes attack surface.

---

## Hands-on for this question
See **`LABS.md` → Lab 4 (Build your own Certificate Authority)** and **Lab 5 (Break TLS
deliberately)**. Running your own CA teaches PKI better than any amount of reading — you will
generate a root, sign an intermediate, issue a leaf, install it, and then watch each specific
error appear as you break each property one at a time.
