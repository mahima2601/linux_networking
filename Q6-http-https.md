# Q6 — HTTP and HTTPS

> You already have a deep status-code reference (`HTTP-Status-Codes-DevOps-Field-Guide.docx` in
> `~/Downloads`). **This file covers the protocol itself** — the part that document doesn't:
> the message format, methods, headers, caching, CORS, and the version evolution.

---

## The opening answer (60 seconds)

> "HTTP is a **stateless, text-based request/response protocol** at layer 7. The client sends a
> request — a method, a path, headers, optionally a body — and the server returns a status code,
> headers and a body. Stateless means the server keeps no memory of previous requests; any
> continuity comes from cookies or tokens carried in each request.
>
> **HTTPS is just HTTP running inside a TLS tunnel.** The HTTP semantics are identical — TLS wraps
> the whole thing to give confidentiality, integrity and server authentication.
>
> The interesting part is the version evolution: HTTP/1.1 gave us persistent connections but suffers
> head-of-line blocking, HTTP/2 added binary framing and multiplexing but still blocks at the TCP
> layer, and HTTP/3 moved to QUIC over UDP to fix that properly."

---

# Part 1 — Anatomy of a message

### Request

```
GET /search?q=tls HTTP/1.1                    ← request line: METHOD PATH VERSION
Host: www.google.com                          ← headers
User-Agent: Mozilla/5.0
Accept: text/html,application/xhtml+xml
Accept-Encoding: gzip, deflate, br
Cookie: session=abc123
                                              ← blank line separates headers from body
<optional body>
```

### Response

```
HTTP/1.1 200 OK                               ← status line: VERSION CODE REASON
Content-Type: text/html; charset=utf-8        ← headers
Content-Length: 4823
Cache-Control: max-age=3600
Set-Cookie: session=xyz; HttpOnly; Secure
Strict-Transport-Security: max-age=31536000

<html>...</html>                              ← body
```

**The blank line (CRLF CRLF) is structurally load-bearing** — it is how the parser knows headers
have ended and the body begins.

> ⚠️ **`Host` is mandatory in HTTP/1.1.** It's what allows one IP to serve many sites (virtual
> hosting) — the same problem SNI solves at the TLS layer. Good parallel to draw.

---

# Part 2 — Methods

| Method | Purpose | Safe | Idempotent | Cacheable | Body |
|--------|---------|------|-----------|-----------|------|
| **GET** | Retrieve | ✅ | ✅ | ✅ | No |
| **HEAD** | Headers only, no body | ✅ | ✅ | ✅ | No |
| **POST** | Submit / create | ❌ | ❌ | Rarely | Yes |
| **PUT** | Replace entirely | ❌ | ✅ | ❌ | Yes |
| **PATCH** | Partial update | ❌ | ❌ | ❌ | Yes |
| **DELETE** | Remove | ❌ | ✅ | ❌ | Optional |
| **OPTIONS** | Query capabilities / CORS preflight | ✅ | ✅ | ❌ | No |
| **TRACE** | Echo back the request | ✅ | ✅ | ❌ | No |
| **CONNECT** | Establish a tunnel (HTTPS through a proxy) | ❌ | ❌ | ❌ | No |

### The two definitions that get asked

- **Safe** — does not modify server state. Read-only. A crawler can call it freely.
- **Idempotent** — calling it N times has the same effect as calling it once.

> **Why idempotency matters operationally:** a client that times out doesn't know whether the request
> succeeded. **Idempotent methods can be safely retried; POST cannot** — a retry might charge a card
> twice. This is why payment APIs use an **`Idempotency-Key` header**, letting the server recognise
> and de-duplicate a retry.
>
> **In a banking interview, raise this.** It is exactly the kind of thing Kotak811 cares about.

**Note:** `DELETE` is idempotent even though the second call returns 404 — the *resulting state* is
identical (the resource is gone), which is what idempotency means.

**`PUT` vs `PATCH`:** PUT replaces the entire resource (so it's idempotent); PATCH applies a delta
(so `{"balance": "+100"}` is not).

---

# Part 3 — Status codes (summary)

*Full detail is in your existing field guide. The five families:*

| Family | Meaning | Key members |
|--------|---------|-------------|
| **1xx** | Informational | **101** Switching Protocols (WebSocket upgrade) |
| **2xx** | Success | 200 OK · 201 Created (+`Location`) · 204 No Content · 206 Partial |
| **3xx** | Redirection | 301 · 302 · **304** Not Modified · **307** · **308** |
| **4xx** | Client error | 400 · **401** · **403** · 404 · 409 · 413 · **429** |
| **5xx** | Server error | 500 · **502** · **503** · **504** |

### The three distinctions worth memorising

**301/302 vs 307/308**
**301 and 302 historically convert a POST into a GET and drop the body.** 307 and 308 **preserve the
method and body.** So if you redirect a form submission with a 302, the data is silently lost.
- 301 = permanent, may change method · 308 = permanent, preserves method
- 302 = temporary, may change method · 307 = temporary, preserves method

**401 vs 403**
**401 Unauthorized** = *unauthenticated* — you haven't proven who you are. **Must include a
`WWW-Authenticate` header.** Retrying with credentials may work.
**403 Forbidden** = *authenticated but not permitted.* Retrying will never work.
(The names are historically backwards; 401 should have been "Unauthenticated".)

**502 vs 503 vs 504** — the one interviewers use to separate candidates:
- **502 Bad Gateway** — the proxy got an **invalid or broken response** from upstream (or the
  connection was refused)
- **503 Service Unavailable** — the proxy has **no healthy upstream at all**, or the server is
  deliberately shedding load
- **504 Gateway Timeout** — the proxy **connected fine but the upstream didn't reply in time**

> ⚠️ Many tutorials — including a popular YouTube one — describe **502 as a timeout**. That is
> wrong; a timeout is **504**. 502 means the response itself was invalid. Per RFC 9110.

---

# Part 4 — Headers worth knowing

### Request

| Header | Purpose |
|--------|---------|
| `Host` | Which virtual host (mandatory in 1.1) |
| `Authorization` | `Bearer <token>` or `Basic <base64>` |
| `Accept` / `Accept-Language` / `Accept-Encoding` | Content negotiation |
| `Content-Type` | Format of the request body |
| `If-None-Match` / `If-Modified-Since` | Conditional request → enables 304 |
| `Range` | Request part of a resource → 206 |
| `Origin` | Set by the browser for CORS |
| `X-Forwarded-For` | Original client IP through proxies |

### Response

| Header | Purpose |
|--------|---------|
| `Content-Type` | MIME type + charset |
| `Content-Length` / `Transfer-Encoding: chunked` | Body length, or streaming |
| `Cache-Control` | Caching policy |
| `ETag` / `Last-Modified` | Validators for conditional requests |
| `Location` | Redirect target, or the URI of a newly created resource |
| `Set-Cookie` | Set a cookie |
| `Retry-After` | With 429 or 503 — when to retry |
| `WWW-Authenticate` | Required with 401 |
| `Vary` | Which request headers affect the cached response |

### Security headers (a bank will ask)

| Header | Protects against |
|--------|-----------------|
| `Strict-Transport-Security` | SSL stripping / downgrade |
| `Content-Security-Policy` | XSS, injection |
| `X-Content-Type-Options: nosniff` | MIME-type sniffing attacks |
| `X-Frame-Options` / CSP `frame-ancestors` | Clickjacking |
| `Referrer-Policy` | Leaking URLs to third parties |

---

# Part 5 — Statelessness, cookies and sessions

**HTTP is stateless: each request is independent.** The server retains nothing between requests.

State is reconstructed by the client sending something each time:

```
1. POST /login          → server validates
2. Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Strict
3. Every later request  → Cookie: session=abc123
```

### Cookie attributes — know these

| Attribute | Effect |
|-----------|--------|
| **`HttpOnly`** | JavaScript cannot read it → **mitigates XSS token theft** |
| **`Secure`** | Only sent over HTTPS |
| **`SameSite=Strict/Lax/None`** | **Mitigates CSRF** by controlling cross-site sending |
| `Domain` / `Path` | Scope |
| `Max-Age` / `Expires` | Lifetime |

### Session cookie vs JWT

| | Server-side session | JWT |
|---|--------------------|-----|
| **State** | Stored server-side (e.g. Redis) | Self-contained, signed |
| **Revocation** | Easy — delete it | **Hard — valid until expiry** |
| **Scaling** | Needs shared session store | Stateless |
| **Size** | Small opaque ID | Larger token |

> **The JWT revocation problem is a very good thing to raise.** A stolen JWT stays valid until it
> expires unless you maintain a denylist — which reintroduces the state you were trying to avoid.
> The usual answer is short-lived access tokens plus refresh tokens.

---

# Part 6 — Caching

```
Cache-Control: max-age=3600, public
Cache-Control: no-cache          ← must revalidate, but MAY store
Cache-Control: no-store          ← never write to disk at all
Cache-Control: private           ← browser only, not shared caches/CDN
Cache-Control: must-revalidate
Cache-Control: immutable         ← never revalidate; for fingerprinted assets
```

> ⚠️ **`no-cache` does NOT mean "don't cache".** It means *store it, but revalidate before use*.
> **`no-store`** is the one that means don't store. This trips up almost everyone —
> **volunteer the distinction.**

### Conditional requests

```
1st request  → 200 OK, ETag: "abc123"
2nd request  → If-None-Match: "abc123"
               ← 304 Not Modified   (no body — saves bandwidth, still costs an RTT)
```

**ETag** is a content fingerprint. **Last-Modified** is a timestamp with only one-second resolution,
so ETag is more precise.

**`Vary: Accept-Encoding`** tells caches that the response differs by that request header — omitting
it can cause a gzip'd response to be served to a client that can't decompress it.

**Cache hierarchy:** browser cache → CDN/edge → reverse proxy → origin.

---

# Part 7 — CORS

**The Same-Origin Policy** blocks a page on origin A from reading responses from origin B. An
**origin** is `scheme + host + port` — all three must match.

**CORS is the controlled relaxation of that policy, and the server decides.**

### Simple request
Browser adds `Origin:`; server replies with `Access-Control-Allow-Origin:`. If it doesn't match, the
browser **blocks the JavaScript from reading the response** — note the request was still sent and
the server still processed it.

### Preflight
For methods/headers outside the "simple" set (e.g. `PUT`, `DELETE`, or a custom header), the browser
first sends an **`OPTIONS`** request:

```
OPTIONS /api/data
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization

←  Access-Control-Allow-Origin: https://app.example.com
   Access-Control-Allow-Methods: GET, PUT, POST
   Access-Control-Allow-Headers: authorization
   Access-Control-Max-Age: 86400        ← cache the preflight
```

> ### Three things to say about CORS that show you actually understand it
>
> 1. **CORS is enforced by the browser, not the server.** `curl` and Postman ignore it entirely —
>    which is why "it works in Postman but fails in the browser" is the classic CORS symptom.
> 2. **It is not a server security mechanism.** It protects *users* from malicious sites reading
>    their authenticated data. It does nothing to stop a non-browser client.
> 3. **`Access-Control-Allow-Origin: *` cannot be combined with credentials.** If
>    `Allow-Credentials: true`, the origin must be named explicitly.

---

# Part 8 — Version evolution (a favourite question)

| Version | Year | The problem it solved |
|---------|------|----------------------|
| **0.9** | 1991 | GET only, HTML only, no headers, no status codes |
| **1.0** | 1996 | Headers, status codes, `Content-Type`. **One request per connection** |
| **1.1** | 1997 | **Persistent connections (keep-alive)**, `Host` (virtual hosting), chunked encoding, caching |
| **2** | 2015 | **Binary framing, multiplexing, HPACK, server push** |
| **3** | 2022 | **QUIC over UDP** — removes TCP head-of-line blocking |

### HTTP/1.1's limitation

One connection handles one request at a time. Request 2 waits for request 1 — **head-of-line
blocking at the application layer.** Browsers worked around it by opening ~6 connections per origin,
and developers worked around *that* with sprite sheets, domain sharding and file concatenation.

**Pipelining** was HTTP/1.1's attempted fix — send multiple requests without waiting. It failed:
responses still had to return **in order**, so one slow response blocked everything behind it, and
buggy proxies mishandled it. **Effectively no browser enabled it.**

### HTTP/2

- **Binary framing** — not text. Frames carry a stream ID
- **Multiplexing** — many interleaved streams on one TCP connection. **Solves application-layer HOL
  blocking**, so domain sharding and concatenation became counterproductive
- **HPACK** — header compression with a shared dynamic table; highly effective since headers repeat
  almost verbatim
- **Server push** — send resources before they're requested. **Deprecated and removed from Chrome**
  — it was hard to use well and usually pushed things already cached
- **Stream prioritisation**

> ### ⭐ HTTP/2's remaining flaw
> **It still suffers head-of-line blocking at the TCP layer.** TCP guarantees in-order delivery to
> the application, so **one lost packet stalls every multiplexed stream** — even streams whose data
> arrived perfectly. HTTP/2 made this *worse* in lossy conditions than HTTP/1.1's six independent
> connections, because now everything is behind one TCP stream.
>
> **This is exactly the problem HTTP/3 exists to solve. Saying it earns real credit.**

### HTTP/3 and QUIC

- Runs over **UDP**, implementing reliability, ordering and congestion control **in userspace**
- **Per-stream reliability** — a loss on stream 3 doesn't stall stream 7. ⭐ Fixes TCP HOL blocking
- **TLS 1.3 is built in** — the transport and crypto handshakes merge → **1-RTT, or 0-RTT on
  resumption**
- **Connection migration** via connection IDs — your session survives a WiFi→mobile switch, which a
  4-tuple-identified TCP connection cannot
- Deploys faster because it's in userspace, not the kernel — no OS upgrade needed

**Discovery:** a server advertises `Alt-Svc: h3=":443"`, or the client learns it from a DNS **HTTPS
record** and can go straight to HTTP/3.

---

# Part 9 — Connection management

**Keep-alive** — reuse one TCP connection for multiple requests, avoiding a fresh 3-way handshake
(and TLS handshake) each time. Default in HTTP/1.1.

> ### ⭐ The keep-alive timeout mismatch — an outstanding war story
>
> If your **load balancer's idle timeout is longer than the backend's**, this race occurs:
> the backend decides to close an idle connection and sends FIN; at that instant the LB dispatches a
> request onto it; the request lands on a closing socket and fails.
>
> **Symptom: intermittent 502s with no corresponding backend error**, at a low but persistent rate,
> uncorrelated with load.
>
> **Fix: make the backend's keep-alive timeout LONGER than the load balancer's**, so the LB is
> always the side that closes.
>
> This is a real, subtle production bug. If you can tell it, do.

**Chunked transfer encoding** — when the body length isn't known in advance (streaming/generated
content), send `Transfer-Encoding: chunked` and stream size-prefixed chunks terminated by a zero-
length chunk. Removed in HTTP/2, which has framing natively.

**Compression** — `Accept-Encoding: gzip, br, zstd` → `Content-Encoding: br`. Brotli beats gzip by
roughly 15–20% on text; zstd is faster at similar ratios.

---

# Part 10 — HTTPS

**HTTPS = HTTP over TLS.** Default port **443** (vs 80). The HTTP semantics are unchanged; TLS wraps
the transport.

### What HTTPS protects

✅ Request and response **bodies**
✅ **Headers**, including cookies and auth tokens
✅ The **URL path and query string**
✅ Integrity — tampering is detected
✅ Server identity — via the certificate

### What HTTPS does NOT hide

❌ **The destination IP address** — visible in the IP header
❌ **The hostname** — leaked via **SNI in the ClientHello, sent in plaintext** (ECH fixes this)
❌ **DNS queries** — plaintext unless you use DoH/DoT
❌ **Traffic size and timing** — enough for fingerprinting attacks
❌ Anything after termination — inside your LB, traffic may be plaintext

> **That list is a strong answer** because most candidates say "HTTPS encrypts everything." Knowing
> precisely what leaks is the depth Ravi is testing for.

**Proxies and `CONNECT`:** to reach an HTTPS site through a forward proxy, the client sends
`CONNECT host:443`; the proxy opens a raw TCP tunnel and blindly relays bytes. **It cannot see
inside** — unless it's a TLS-inspecting proxy with its own CA installed on every client, which is
common in banks and worth mentioning.

---

# Part 11 — REST (brief)

An architectural style, not a protocol.

- **Resources** identified by URLs (`/accounts/123`), nouns not verbs
- **HTTP methods carry the semantics** (GET read, POST create, PUT replace, DELETE remove)
- **Stateless** — each request self-contained
- **Meaningful status codes** — 201 for create with a `Location` header, 404 for missing, 409 for
  conflict
- Representations in JSON (or XML)

**REST vs gRPC:** gRPC uses HTTP/2 with Protocol Buffers — binary, smaller, faster, strongly typed,
supports streaming. Common for internal service-to-service; REST/JSON remains the norm for public
and browser-facing APIs.

---

# Part 12 — Debugging

```bash
curl -v https://example.com                      # full request/response + TLS
curl -I https://example.com                      # HEAD — headers only
curl -L https://example.com                      # follow redirects
curl --http1.1 / --http2 / --http3 https://…     # force a version
curl -H "Accept-Encoding: gzip" -I https://…     # check compression
curl -X POST -d '{"a":1}' -H 'Content-Type: application/json' https://…

# Timing breakdown — DNS / TCP / TLS / TTFB
curl -w "dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" -o /dev/null -s https://example.com

# Which HTTP version was actually negotiated
curl -sI https://example.com | head -1

# Watch a conditional request produce a 304
curl -I -H 'If-None-Match: "abc123"' https://example.com

# Raw HTTP by hand — great for understanding the wire format
printf 'GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n' | openssl s_client -quiet -connect example.com:443
```

---

# Interview follow-ups with answers

**Q. Is HTTP stateful or stateless?**
Stateless — the server keeps no memory between requests. Continuity comes from cookies or tokens
the client resends each time. (Note: the *connection* may be persistent; the *protocol* is still
stateless.)

**Q. Difference between HTTP and HTTPS?**
HTTPS is HTTP inside a TLS tunnel, port 443. Same semantics; TLS adds confidentiality, integrity and
server authentication. Then list what it does *not* hide — that's the differentiator.

**Q. What's the difference between PUT and POST?**
PUT replaces a resource at a known URI and is idempotent. POST creates a subordinate resource or
submits data and is not idempotent — repeating it may create duplicates.

**Q. Explain idempotency and why it matters.**
Same effect whether called once or N times. It determines what a client can safely retry after a
timeout. POST isn't idempotent, which is why payment APIs use an `Idempotency-Key`.

**Q. What does `Cache-Control: no-cache` mean?**
Store it, but revalidate with the origin before serving. `no-store` is the one that forbids storing.

**Q. Why did HTTP/2 need HTTP/3?**
HTTP/2 solved application-layer HOL blocking but sits on TCP, which enforces in-order delivery — so
one lost packet stalls every stream. HTTP/3 moves to QUIC over UDP with per-stream reliability.

**Q. What is CORS and who enforces it?**
The browser's controlled relaxation of the Same-Origin Policy. **Enforced by the browser, not the
server** — which is why it works in curl but fails in the browser.

**Q. 401 vs 403?**
401 = not authenticated (must send `WWW-Authenticate`); credentials may fix it.
403 = authenticated but not permitted; retrying won't help.

**Q. 502 vs 504?**
502 = the upstream returned an invalid/broken response or refused the connection.
504 = the upstream connected but didn't reply in time.

**Q. You're seeing intermittent 502s with no backend errors. Why?**
Most likely a **keep-alive timeout mismatch** — the backend closes an idle connection just as the LB
dispatches onto it. Fix by making the backend's idle timeout longer than the LB's.

---

## Hands-on for this question
See **`LABS.md` → Lab 6 (HTTP by hand)** — you'll type a raw HTTP request into a TLS socket, watch a
304 fire, trigger a CORS failure, and compare HTTP/1.1, /2 and /3 on the same URL.
