# Kotak811 Interview Prep — Ravi Srivastav, SVP Platform Engineering
### Interview: **Monday 26 October 2026** · Prepared: 9 September 2026 · **7 weeks**

---

## The seven questions he gave you

| # | Question | File | Priority |
|---|----------|------|----------|
| **1** | When we open a website (google.com) on a laptop, what exactly happens? | [Q1](Q1-what-happens-when-you-open-a-website.md) | ⭐⭐⭐ **Master question** |
| **2** | Encryption — how does encryption work? | [Q2](Q2-encryption.md) | ⭐⭐ |
| **3** | SSL — how does SSL work? | [Q3](Q3-ssl-tls.md) | ⭐⭐⭐ |
| **4** | How does DNS work? Recursive query (all queries) | [Q4](Q4-dns.md) | ⭐⭐⭐ **He named this** |
| **5** | Classification of data stores — SQL, NoSQL, RDBMS | [Q5](Q5-data-stores.md) | ⭐⭐ **Your weakest** |
| **6** | HTTP, HTTPS basics | [Q6](Q6-http-https.md) | ⭐⭐ |
| **7** | Unix/Linux commands, process states, permissions, extended permissions | [Q7](Q7-linux-fundamentals.md) | ⭐⭐⭐ **Biggest surface** |
| — | **Hands-on labs and the capstone project** | [LABS](LABS.md) | ⭐⭐⭐ **Where it sticks** |
| — | **Self-test question bank** (questions separated from answers) | [DRILL](DRILL.md) | ⭐⭐⭐ **Trains recall** |
| — | **Final-revision cheatsheet** (week 7 + the morning of) | [CHEATSHEET](CHEATSHEET.md) | ⭐⭐ |

---

## The key insight about this list

> **Q1 is the master question.** DNS (Q4), SSL (Q3), encryption (Q2) and HTTP (Q6) are all
> *sub-stages of it*. If you truly own Q1, you have covered **four of the seven questions** and can
> pivot into any of them naturally.
>
> That leaves **Q5 (data stores)** and **Q7 (Linux)** as genuinely separate topics.

---

## What went wrong last time, and the fix

The problem wasn't that you didn't know things. It was:

1. **He went deeper than you had rehearsed.** Reading gives you *recognition*; interviews demand
   *recall*. Different skills.
2. **No structure to fall back on** when a question opened up.

### The fix — use this pattern on every question

```
1.  Give the layered map in ~60 seconds.        ← proves you have the whole picture
2.  Stop. "Which layer would you like me to go into?"
3.  When he picks one, go THREE levels deep.
```

**Why this works:** it makes *him* choose the depth, so you never guess wrong. It turns a
recitation into a conversation. And it means you never dump everything at once and run out of road.

**Every Q file starts with the 60-second version and then the depth behind it.**

---

## The 7-week schedule

| Week | Dates | Study | Labs |
|------|-------|-------|------|
| **1** | Sep 9–14 | **Q7 Linux** | Labs 8, 9 |
| **2** | Sep 15–21 | **Q1** + **Q4 DNS** | Labs 1, 2 |
| **3** | Sep 22–28 | **Q2 Encryption** + **Q3 TLS** | Labs 3, 4, 5 |
| **4** | Sep 29–Oct 5 | **Q6 HTTP** + **Q5 Data stores** | Labs 6, 7 |
| **5** | Oct 6–12 | **CAPSTONE PROJECT** | Labs 10, 11 |
| **6** | Oct 13–19 | Revision + **mock interviews** | Re-run weak labs |
| **7** | Oct 20–25 | `CHEATSHEET.md` only. **Do not cram** | Re-run `DRILL.md` |
| | **Mon Oct 26** | **INTERVIEW** | |

**Realistic effort: 2–3 sessions of ~1 hour per week ≈ 20 hours total.** That is enough, but only if
some of it is spent being *questioned*, not just reading.

### How to study each topic — the four steps

1. **Read the Q file once** (30 min). Don't try to memorise.
2. **Do the lab.** This is where it becomes real.
3. ⭐ **Close everything and explain it out loud.** Record yourself on your phone.
4. **Open `DRILL.md`, cover the answers, and self-test.** Anything you can't say out loud, you
   don't know yet.
5. **Re-read only what you couldn't explain.**

> **Step 3 is the one that matters and the one everyone skips.** It is the exact skill that failed
> you last time. Recognition ≠ recall.

---

## Your existing material (already written, in `~/Downloads`)

- `HTTP-Status-Codes-DevOps-Field-Guide.docx` — deep status-code reference (supports Q6)
- `SRE-Simple-Guide.docx` — SRE practices, SLI/SLO, error budgets

---

## Use your own experience — it's your biggest advantage

You are not a fresh graduate. **Ground abstract answers in things you have actually run.** Where a
file says "your angle", that's a place to do it.

| Your work | Which question it strengthens |
|-----------|------------------------------|
| **HAProxy DaemonSet + `externalTrafficPolicy: Local`** for client-IP preservation | Q1 (routing, SNAT), Q3 (TLS termination vs passthrough, PROXY protocol) |
| **Cross-region + cross-cloud DR architecture** | Q5 (CAP/PACELC, sync vs async replication), Q4 (DNS TTL as an RTO floor) |
| **PostgreSQL, Redis, object storage** in the DR design | Q5 (all of it — three different consistency models in one system) |
| **VictoriaMetrics / VictoriaLogs** | Q5 (time-series, cardinality) |
| **`df` vs `du` / deleted-open-files diagnosis** | Q7 (inodes, file descriptors, link counts) |
| **Four-cloud Terraform platform** | Architecture questions generally |
| **Kubernetes DNS / `ndots`** | Q4, Q1 |

> **The move:** answer the general question first, *then* say "in our platform, this came up as…".
> Theory plus a real scar is far stronger than either alone.

---

## The highest-value things in this whole folder

If time gets short, do these and nothing else:

1. **`LABS.md` → Lab 1** (packet capture) — makes Q1, Q3, Q4 and Q6 visible in one screen
2. **`Q4.md` → Part 3** (recursive vs iterative) — he asked for it *by name*
3. **`Q7.md` → Parts 2, 5, 6** (process states, permissions, extended permissions) — he asked for
   these *by name*
4. **`LABS.md` → Lab 9** (permissions) — 40 minutes, very high retention
5. **`LABS.md` → Capstone** — turns recitation into "a system I built"

---

## Before the interview

- [ ] Can you draw the **8 stages of Q1** on a blank page from memory?
- [ ] Can you state **recursive vs iterative** in one sentence, correctly?
- [ ] Can you explain why the **destination MAC is the router's, not Google's**?
- [ ] Can you list the **process states** and explain why `kill -9` fails on **D**?
- [ ] Can you explain **setuid, setgid and sticky** with one real example each?
- [ ] Can you state **CAP correctly** (not "pick 2 of 3") and mention **PACELC**?
- [ ] Can you explain **forward secrecy** in two sentences?
- [ ] Do you have **one production war story** ready per topic?
- [ ] Have you done a **mock interview** where someone pushed you three levels deep?

---

## On the day

**The single most important habit:** answer at one level of depth, then **stop and let him probe.**

Dumping everything reads as recitation. A crisp answer followed by *"want me to go deeper on any of
those?"* reads as someone who knows the material well enough to organise it.

**And when you don't know something:**

> *"I haven't worked with that directly. Here's the closest thing I have… and here's how I'd find
> out."*

That is **stronger than a bluff**, because it tells a platform lead you know the boundaries of your
own knowledge — which is the thing they most need to trust about a hire.
# linux_networking
