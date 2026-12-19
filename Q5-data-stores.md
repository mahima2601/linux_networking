# Q5 — Classification of Data Stores: RDBMS, NoSQL, and Everything Else

> **He wrote "AQL" — he almost certainly meant SQL.** Answer for **SQL / RDBMS vs NoSQL**, and cover
> the full taxonomy. This is likely your least familiar topic, so it needs the most reading — but you
> have more relevant experience than you think: you run **PostgreSQL, Redis, object storage,
> VictoriaMetrics and VictoriaLogs** in production. Use them as examples throughout.

---

## The opening answer (60 seconds)

> "I'd classify data stores by **data model** first, then by **consistency guarantees**.
>
> By model: **relational** (tables with a fixed schema and joins), and then the NoSQL families —
> **key-value**, **document**, **wide-column**, and **graph**. Beyond those there are specialised
> stores: **time-series**, **search**, **object storage**, **vector**, and **log/stream**.
>
> The more useful axis in practice is the guarantee: **ACID** transactions in relational systems
> versus **BASE** and eventual consistency in most distributed NoSQL systems. And the reason that
> split exists is CAP — when a network partition happens, you must choose between consistency and
> availability.
>
> In practice most real architectures are **polyglot** — I run PostgreSQL for transactional data,
> Redis for caching and sessions, object storage for media, and VictoriaMetrics for time-series
> metrics. Each is chosen for its access pattern, not out of preference."

**That answer already demonstrates production judgement rather than textbook recall.**

---

# Part 1 — The full taxonomy

```
DATA STORES
│
├── RELATIONAL (RDBMS) ── SQL, fixed schema, joins, ACID
│     PostgreSQL · MySQL · Oracle · SQL Server · MariaDB
│
├── NoSQL
│   ├── Key-Value ────── simplest; get/put by key
│   │     Redis · Memcached · DynamoDB · etcd
│   ├── Document ─────── self-describing JSON/BSON documents
│   │     MongoDB · CouchDB · Firestore
│   ├── Wide-Column ──── rows with dynamic columns, partitioned by key
│   │     Cassandra · HBase · ScyllaDB · Bigtable
│   └── Graph ────────── nodes and edges; relationships are first-class
│         Neo4j · Neptune · JanusGraph
│
├── NewSQL ───────────── SQL + ACID + horizontal scale
│     CockroachDB · Google Spanner · TiDB · YugabyteDB
│
└── SPECIALISED
    ├── Time-series ──── Prometheus · VictoriaMetrics · InfluxDB · TimescaleDB
    ├── Search ───────── Elasticsearch · OpenSearch · Solr
    ├── Object storage ─ S3 · GCS · Azure Blob · MinIO
    ├── Log / stream ─── Kafka · Pulsar · VictoriaLogs · Loki
    ├── Vector ───────── pgvector · Pinecone · Milvus · Weaviate
    └── Columnar/OLAP ── ClickHouse · Snowflake · BigQuery · Redshift
```

---

# Part 2 — RDBMS (relational)

**Data as tables of rows and columns, with a fixed schema and relationships enforced by the
database.**

### Core concepts

| Concept | Meaning |
|---------|---------|
| **Table / relation** | A set of rows with identical structure |
| **Primary key** | Uniquely identifies a row |
| **Foreign key** | Enforces a reference to another table — **referential integrity** |
| **Index** | A separate structure for fast lookup |
| **Join** | Combine rows across tables at query time |
| **Transaction** | A group of operations that succeed or fail as one unit |
| **Schema** | The structure, enforced on write |

### Normalization

Organizing data to eliminate redundancy.

| Form | Rule |
|------|------|
| **1NF** | Atomic values — no repeating groups or arrays in a column |
| **2NF** | 1NF + no partial dependency on part of a composite key |
| **3NF** | 2NF + no transitive dependency (non-key → non-key) |
| **BCNF** | Stricter 3NF |

> **The trade-off to state:** normalization eliminates update anomalies and saves storage, but
> requires **joins** at read time. **Denormalization** duplicates data to avoid joins — faster reads,
> but now you must keep the copies consistent on write.
>
> **"Normalize until it hurts, denormalize until it works."**

---

## ⭐ ACID — know each letter with an example

| Letter | Property | Meaning | Example |
|--------|----------|---------|---------|
| **A** | **Atomicity** | All operations succeed or none do | A transfer debits A and credits B — **never one without the other** |
| **C** | **Consistency** | Transactions move the DB from one valid state to another; constraints hold | A balance cannot go negative if a CHECK constraint says so |
| **I** | **Isolation** | Concurrent transactions don't interfere | Two simultaneous withdrawals can't both see the same starting balance |
| **D** | **Durability** | Once committed, it survives a crash | Power loss after commit → the data is still there (WAL/fsync) |

> ⚠️ **The "C" in ACID is not the "C" in CAP.**
> **ACID consistency** = database constraints and invariants are preserved.
> **CAP consistency** = every read sees the most recent write (linearizability).
> Brewer himself flagged this confusion. **Knowing the difference is a strong signal.**

### How durability actually works — WAL

**Write-Ahead Logging:** before modifying a data page, the change is written to a sequential log and
`fsync`'d to disk. On crash recovery, the log is replayed.

**Why it's faster:** sequential writes to one log file beat random writes across many data pages.
The data pages are flushed later, in the background (a checkpoint).

> **Your angle:** PostgreSQL's WAL is exactly what streaming replication ships to the standby — which
> is the mechanism underneath your DR architecture. And **WAL pinning by a stalled logical
> replication slot can fill the primary's disk and take production down** — you already know that
> failure mode. Mentioning it would be very strong.

---

## ⭐ Isolation levels — the anomalies each one prevents

| Level | Dirty read | Non-repeatable read | Phantom read |
|-------|-----------|--------------------|--------------|
| **Read Uncommitted** | ❌ possible | ❌ possible | ❌ possible |
| **Read Committed** | ✅ prevented | ❌ possible | ❌ possible |
| **Repeatable Read** | ✅ | ✅ | ❌ possible* |
| **Serializable** | ✅ | ✅ | ✅ |

\* *PostgreSQL's Repeatable Read (snapshot isolation) actually prevents phantoms too.*

### The three anomalies

- **Dirty read** — you read data another transaction wrote but has not committed. It then rolls
  back, so you read something that never existed.
- **Non-repeatable read** — you read a row twice in one transaction and get different values,
  because another transaction committed an UPDATE in between.
- **Phantom read** — you run the same *range* query twice and get a different set of rows, because
  another transaction INSERTed one matching the condition.

**Defaults:** PostgreSQL and Oracle default to **Read Committed**. MySQL/InnoDB defaults to
**Repeatable Read**. Knowing the defaults differ is a nice detail.

### MVCC (Multi-Version Concurrency Control)

Rather than locking, the database keeps **multiple versions of each row**. Readers see a consistent
snapshot from when their transaction started; writers create new versions.

**Result: readers never block writers, and writers never block readers.** This is why PostgreSQL
handles mixed read/write workloads well.

**The cost:** dead row versions accumulate and must be cleaned up — PostgreSQL's `VACUUM`. A
**long-running transaction blocks vacuum**, causing table bloat and, in the worst case,
transaction-ID wraparound. That's a genuine production issue worth naming.

---

## Indexes

| Type | Use |
|------|-----|
| **B-tree** | The default. Equality **and range** queries, ORDER BY |
| **Hash** | Equality only. No ranges |
| **GIN** | Full-text search, JSONB, arrays (inverted index) |
| **GiST / SP-GiST** | Geometric, nearest-neighbour |
| **BRIN** | Very large, naturally-ordered tables (e.g. time-series) — tiny index |
| **Composite** | Multiple columns — **order matters** |
| **Covering** | Includes all columns the query needs → index-only scan |
| **Partial** | Indexes only rows matching a condition |

> **The leftmost-prefix rule** — a good interview question:
> An index on `(a, b, c)` can serve queries filtering on `a`, on `(a,b)`, or on `(a,b,c)`.
> It **cannot** efficiently serve a query filtering only on `b` or only on `c`.
> Think of a phone book sorted by (surname, forename): useless for finding all "Rahul"s.

**Indexes are not free** — every INSERT/UPDATE/DELETE must update every index. Over-indexing slows
writes and wastes storage.

---

# Part 3 — NoSQL: the four families

## 3.1 Key-Value

**The simplest model: `GET(key)` / `PUT(key, value)`.** The store treats the value as opaque bytes.

| Store | Notes |
|-------|-------|
| **Redis** | In-memory, rich data types (strings, lists, sets, sorted sets, hashes, streams), optional persistence (RDB snapshots + AOF), pub/sub, Lua scripting |
| **Memcached** | Simpler, pure cache, multi-threaded |
| **DynamoDB** | Managed, serverless, single-digit-ms at any scale |
| **etcd** | Strongly consistent (Raft) — **this is where Kubernetes stores all cluster state** |

**Use for:** caching, sessions, rate limiting, leaderboards, distributed locks, feature flags.

**Trade-off:** blazing fast on key lookup. **You cannot query by value** — no "find all users in
Mumbai" without maintaining a secondary structure yourself.

> **Your angle:** Redis is one of the three stateful components in your DR architecture, and you
> already know its replication is asynchronous and best-effort — which is precisely why your RPO
> target for Redis (~60s) is looser than for PostgreSQL. Great, concrete example.

## 3.2 Document

**Stores self-describing documents (JSON/BSON). Schema-flexible.**

```json
{
  "_id": "u123",
  "name": "Mahima",
  "roles": ["devops", "sre"],
  "address": { "city": "Bengaluru", "pin": "560001" }
}
```

| Store | Notes |
|-------|-------|
| **MongoDB** | The dominant one. Replica sets, sharding, aggregation pipeline |
| **CouchDB** | HTTP/JSON API, multi-master replication |
| **Firestore** | Managed, realtime listeners |

**Use for:** content management, catalogues, user profiles, anything where the shape varies per
record or evolves rapidly.

**Trade-off:** no schema enforcement means **the application owns data integrity.** Joins are weak
or absent — you embed related data instead, which duplicates it.

> ⚠️ **"Schemaless" is misleading.** There is always a schema — it just lives in your application
> code instead of the database, and it is no longer enforced. That's a very good line to deliver.

**MongoDB has supported multi-document ACID transactions since 4.0** — the old "NoSQL means no
transactions" claim is out of date, and saying so shows you're current.

## 3.3 Wide-Column (column-family)

**Rows identified by a partition key; each row can have different columns. Built for enormous
write throughput across many nodes.**

| Store | Notes |
|-------|-------|
| **Cassandra** | Masterless (every node equal), tunable consistency, linear scale |
| **ScyllaDB** | Cassandra-compatible, C++ rewrite, much faster |
| **HBase** | On HDFS, strongly consistent |
| **Bigtable** | Google's managed original |

**Key concept — you model for your queries, not for your entities.** There are no joins and no ad-hoc
queries; the partition key determines which node holds the data, and you design tables per access
pattern, duplicating data as needed.

**Tunable consistency:** you choose per query how many replicas must respond — `ONE`, `QUORUM`,
`ALL`. **If read_quorum + write_quorum > replication_factor, you get strong consistency.** That
formula is a great thing to state.

**Use for:** time-series at scale, IoT telemetry, messaging history, event logging.

## 3.4 Graph

**Nodes, edges, and properties. Relationships are stored as first-class entities.**

| Store | Notes |
|-------|-------|
| **Neo4j** | Cypher query language |
| **Neptune** | AWS managed, Gremlin/SPARQL |
| **JanusGraph** | Distributed |

**Use for:** social networks, recommendation engines, **fraud detection**, network topology,
identity/access graphs.

> **Why it matters in banking:** fraud detection is the canonical graph use case. "Find accounts
> within 3 hops of a known fraudulent account" is a query that would need three self-joins in SQL
> and gets exponentially worse with depth. A graph database traverses pointers directly and stays
> roughly constant per hop. **This is a good example to raise in a Kotak811 interview.**

---

# Part 4 — Specialised stores

### Time-series (you run these)
**Prometheus, VictoriaMetrics, InfluxDB, TimescaleDB.**
Optimised for append-only, timestamp-ordered numeric data. Heavy **delta and compression** encoding,
automatic **downsampling** and retention.

**Cardinality is the defining constraint** — every unique label combination creates a new series.
A label containing a user ID or a request ID will explode memory. *You have hit this in your own
observability work; it's a strong, specific example.*

### Search
**Elasticsearch, OpenSearch.** Inverted index: term → list of documents. Provides full-text search,
relevance ranking, fuzzy matching, aggregations.
**Not a system of record** — no ACID, eventually consistent. Index *into* it from your primary store.

### Object storage
**S3, GCS, Azure Blob, MinIO.** Flat namespace of immutable blobs addressed by key, accessed over
HTTP. Effectively infinite capacity, very cheap, very durable (S3 quotes 11 nines).
**Not a filesystem** — no partial writes, no rename (a rename is a copy + delete), higher latency.
**Read-after-write consistency for new objects** is now guaranteed on S3.

### Log / stream
**Kafka.** An append-only, partitioned, replayable commit log. Not a database — a **durable event
stream**. Consumers track their own offset, so the same data can be read many times by many
consumers.

### Vector
**pgvector, Pinecone, Milvus, Weaviate.** Stores high-dimensional embeddings and finds nearest
neighbours by cosine/Euclidean distance. The storage layer behind semantic search and RAG.
**Mentioning this shows you're current.**

### Columnar / OLAP
**ClickHouse, Snowflake, BigQuery, Redshift.** Store data **by column rather than by row.**

> **Why columnar wins for analytics:** `SELECT AVG(amount) FROM transactions` reads only the
> `amount` column instead of every byte of every row. And because a column holds one data type with
> similar values, **compression ratios are dramatically better.**
>
> The inverse: fetching one entire row means touching every column file — which is why columnar is
> terrible for OLTP.

---

# Part 5 — ⭐ CAP theorem (state it correctly)

Three properties of a distributed system:

- **C — Consistency**: every read returns the most recent write (linearizability)
- **A — Availability**: every request receives a non-error response
- **P — Partition tolerance**: the system keeps working despite dropped messages between nodes

> ### The naive statement "pick 2 of 3" is misleading — Brewer said so himself in 2012.
>
> **Network partitions are not optional.** Networks fail; you don't get to choose otherwise. So **P
> is mandatory** for any distributed system, and the real theorem is:
>
> **When a partition occurs, you must choose between C and A.**
>
> - **CP** — refuse to serve rather than return possibly-stale data → **stay correct, lose
>   availability**
> - **AP** — keep serving, accept divergence, reconcile later → **stay up, lose consistency**
>
> And critically: **when there is no partition, you get both.** The trade-off only manifests during
> the partition, which is a comparatively rare event.

| System | Choice |
|--------|--------|
| PostgreSQL (single primary), **etcd**, ZooKeeper, HBase, Spanner | **CP** |
| Cassandra, DynamoDB, CouchDB, Riak | **AP** (tunable in Cassandra's case) |
| MongoDB | CP by default; tunable via read/write concerns |

**Brewer's 2012 refinement:** all three properties are **continuous, not binary**. Availability runs
from 0–100%; there are many levels of consistency; and even partitions have nuance — including
disagreement *within* the system about whether one is happening.

### PACELC — the better model

> **"If there is a Partition, choose between Availability and Consistency; Else, choose between
> Latency and Consistency."**

This captures what CAP misses: even with a perfectly healthy network, **synchronous replication
costs latency**. That is a trade-off you make every single day, not only during failures.

| System | PACELC |
|--------|--------|
| PostgreSQL | PC/EC |
| Cassandra | PA/EL |
| DynamoDB | PA/EL |
| Spanner | PC/EC (buys consistency with atomic clocks — TrueTime) |

> **Connect it to your DR work:** *"This is exactly the choice in cross-region DR. Synchronous
> replication gives RPO = 0 but adds the inter-region round trip to every commit, so it's only
> viable within a region. Cross-region you must go asynchronous, which means accepting RPO > 0.
> That's PACELC's 'else' branch in production."* **That's an outstanding answer.**

---

# Part 6 — ACID vs BASE

| | ACID | BASE |
|---|------|------|
| **Stands for** | Atomicity, Consistency, Isolation, Durability | **B**asically **A**vailable, **S**oft state, **E**ventual consistency |
| **Philosophy** | Correctness first | Availability first |
| **Typical of** | RDBMS | Distributed NoSQL |
| **Consistency** | Immediate | Eventual |
| **Scaling** | Usually vertical | Horizontal |

### Consistency models — a spectrum, not a binary

| Model | Guarantee |
|-------|-----------|
| **Strong / linearizable** | Every read sees the latest write. Behaves like a single copy |
| **Sequential** | All nodes see operations in the same order |
| **Causal** | Causally related operations are seen in order; concurrent ones may differ |
| **Read-your-writes** | You always see your own writes (others may lag) |
| **Monotonic reads** | You never see time go backwards |
| **Eventual** | Given no new writes, replicas converge — eventually |

> **"Eventual consistency" in practice:** you post a comment and it appears for you but not yet for
> your friend. **Read-your-writes** is the session guarantee that makes eventual consistency
> tolerable for users, and it's usually implemented by pinning a session to the primary or to a
> specific replica. Naming that is a strong detail.

---

# Part 7 — Scaling patterns

| Pattern | What it does |
|---------|-------------|
| **Vertical scaling** | Bigger machine. Simple; has a hard ceiling |
| **Read replicas** | Copies serving reads. Writes still go to one primary. **Replica lag = stale reads** |
| **Sharding / partitioning** | Split data across nodes by a shard key |
| **Federation** | Split by function into separate databases |
| **Caching** | Redis in front. Cache invalidation is the hard part |
| **CQRS** | Separate the write model from the read model |

### Sharding strategies

| Strategy | How | Trade-off |
|----------|-----|-----------|
| **Range** | Split by key ranges | Simple; **hotspots** if traffic is skewed |
| **Hash** | Hash the key | Even distribution; **range queries break** |
| **Consistent hashing** | Hash ring | Adding a node moves only 1/n of the data |
| **Directory** | A lookup service maps key → shard | Flexible; the directory is a SPOF |

**The hard parts of sharding:** cross-shard joins and transactions become application problems;
rebalancing is painful; **choosing the shard key is a near-irreversible decision.**

### Replication

- **Synchronous** — commit waits for the replica. **RPO = 0**, higher latency, and the primary
  stalls if the replica is slow. Practical only within a region.
- **Asynchronous** — commit returns immediately, replica catches up. **RPO > 0**, lower latency.
  Required across regions.
- **Semi-synchronous** — wait for at least one replica.

> **This is your DR material verbatim.** "Synchronous is RPO 0 but only viable intra-region;
> asynchronous is mandatory cross-region and therefore RPO > 0" is the sentence that explains why
> HA and DR are separate disciplines.

---

# Part 8 — OLTP vs OLAP

| | **OLTP** | **OLAP** |
|---|---------|----------|
| **Purpose** | Run the business | Analyse the business |
| **Workload** | Many small reads/writes | Few large scans and aggregations |
| **Query** | "Get account 12345's balance" | "Average transaction value by region, by month" |
| **Rows touched** | One or a few | Millions |
| **Schema** | Normalized | Star / snowflake, denormalized |
| **Storage** | **Row-oriented** | **Column-oriented** |
| **Examples** | PostgreSQL, MySQL | ClickHouse, Snowflake, BigQuery |

**Row vs columnar — the crux:**
Row storage keeps a whole record contiguously → excellent for "give me this one record".
Column storage keeps one field for all records contiguously → excellent for "aggregate this one
field across everything", and compresses far better because the values are similar.

**Data warehouse** = structured, schema-on-write, curated.
**Data lake** = raw files in object storage, schema-on-read.
**Lakehouse** = lake storage + warehouse semantics (Delta Lake, Iceberg, Hudi).

**ETL vs ELT:** transform before loading (classic warehouse) vs load raw then transform in the
warehouse (modern, because storage and compute are cheap and elastic).

---

# Part 9 — How to choose (the decision answer)

**Never answer "which database is best?" with a name. Answer with questions:**

| Question | Points toward |
|----------|--------------|
| Do I need multi-record transactions and invariants? | **RDBMS** |
| Is the schema stable and relational? | **RDBMS** |
| Do I need ad-hoc queries and joins? | **RDBMS** |
| Do I know all my access patterns in advance? | NoSQL is viable |
| Write volume beyond one machine? | **Cassandra / wide-column** |
| Sub-millisecond key lookups? | **Redis** |
| Relationship traversal is the core query? | **Graph** |
| Timestamped metrics? | **Time-series** |
| Full-text relevance search? | **Elasticsearch** |
| Large immutable blobs? | **Object storage** |
| Scans and aggregations over billions of rows? | **Columnar / OLAP** |

> ### The default position to state
>
> *"I'd start with PostgreSQL unless there's a specific reason not to. It handles relational data,
> JSONB documents, full-text search, time-series with TimescaleDB, and vectors with pgvector — so it
> covers most needs without adding operational surface. I'd introduce a specialised store when a
> concrete access pattern demands it, because every additional datastore is another thing to back
> up, monitor, patch and recover."*
>
> **That is a platform-engineering answer, and it is exactly what an SVP of Platform Engineering
> wants to hear** — it weighs operational cost, not just features.

### For a bank specifically

Core banking ledgers are **overwhelmingly relational and ACID**, because the invariants are
non-negotiable — a balance must never be wrong, and "eventually consistent" is not an acceptable
property for money. Around that core you'll find Redis for sessions, Kafka for event streaming,
Elasticsearch for search, a graph store for fraud, and a warehouse for analytics and regulatory
reporting.

---

# Interview follow-ups with answers

**Q. SQL vs NoSQL — when would you use each?**
Use the decision table. Emphasise: it's about access patterns and consistency requirements, not
about scale. PostgreSQL scales much further than most people assume.

**Q. Explain ACID.**
Four properties with the bank-transfer example for each. Then add: *"note the C in ACID is not the
C in CAP — ACID's C is about constraints and invariants; CAP's C is linearizability."*

**Q. Explain CAP.**
"Pick 2 of 3" is misleading. P is mandatory. During a partition you choose C or A; without a
partition you get both. Then offer PACELC as the better model.

**Q. Why is MongoDB called schemaless?**
It doesn't enforce a schema on write. But there's always a schema — it just moved into the
application, unenforced. Since 4.0 MongoDB also supports multi-document ACID transactions.

**Q. What's the difference between a database and a data warehouse?**
OLTP vs OLAP: many small transactions on normalized, row-oriented storage versus large analytical
scans on denormalized, column-oriented storage.

**Q. What is eventual consistency and how do you make it usable?**
Replicas converge given no new writes. It becomes usable through session guarantees —
read-your-writes and monotonic reads — typically by pinning a session to one replica or to the
primary.

**Q. How does a database guarantee durability?**
Write-ahead logging: the change goes to a sequential log that is `fsync`'d before commit returns.
Data pages are flushed later at a checkpoint. On crash, the log is replayed.

**Q. What is an index and what does it cost?**
A separate structure — usually a B-tree — giving O(log n) lookup instead of a full scan. It costs
storage and slows every write, since every index must be maintained.

**Q. Why can't you index your way out of every problem?**
Leftmost-prefix limits which queries an index serves; writes get slower with each index; and an
index doesn't help when the query touches most of the table — a sequential scan wins there.

**Q. What is sharding and what's the hardest part?**
Splitting data across nodes by a shard key. The hardest part is **choosing the key**, because
cross-shard joins and transactions become application problems and rebalancing later is very
painful.

---

## Hands-on for this question
See **`LABS.md` → Lab 7 (Databases in practice)** — you will open two `psql` sessions and *watch* a
dirty read, a non-repeatable read and a phantom appear and disappear as you change the isolation
level. Doing that once teaches isolation better than any table.
