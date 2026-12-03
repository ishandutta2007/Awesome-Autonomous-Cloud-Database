# Awesome-Autonomous-Cloud-Database

# Awesome Autonomous Cloud Database [![Awesome](https://awesome.re)](https://awesome.re)

Top Autonomous Cloud Database (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source autonomous cloud database software, distributed SQL & self-healing NewSQL databases (CockroachDB / TiDB / YugabyteDB alternatives), serverless Postgres & Backend-as-a-Service engines (Neon / Supabase / OrioleDB alternatives), Kubernetes self-healing database operators (CloudNativePG / KubeBlocks / Vitess), ML-driven database auto-tuners & index advisors, cloud data warehouses, and commercial SaaS autonomous database platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Distributed SQL & Self-Healing Cloud Databases (Spanner / CockroachDB / TiDB Alternatives)](#distributed-sql--self-healing-cloud-databases-spanner--cockroachdb--tidb-alternatives)
  - [Serverless Postgres, Database Branching & BaaS Engines (Neon / Supabase Alternatives)](#serverless-postgres-database-branching--baas-engines-neon--supabase-alternatives)
  - [Kubernetes Autonomous Database Operators & Self-Healing Orchestrators](#kubernetes-autonomous-database-operators--self-healing-orchestrators)
  - [Autonomous Database Tuning, AI Index Advisors & Self-Optimizing Engines](#autonomous-database-tuning-ai-index-advisors--self-optimizing-engines)
  - [Open-Source Cloud Data Warehouses & Analytical Engines (Snowflake Alternatives)](#open-source-cloud-data-warehouses--analytical-engines-snowflake-alternatives)
  - [Distributed NoSQL, Multi-Model & Edge Databases (MongoDB Atlas / PlanetScale Alternatives)](#distributed-nosql-multi-model--edge-databases-mongodb-atlas--planetscale-alternatives)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Distributed SQL & Self-Healing Cloud Databases (Spanner / CockroachDB / TiDB Alternatives)

* [YugabyteDB](https://yugabyte.com) - High-performance, cloud-native distributed SQL database built on PostgreSQL featuring automated shard rebalancing, self-healing failover, and multi-region active-active resilience. ([Source Code](https://github.com))
* [TiDB](https://pingcap.com) - Open-source distributed SQL database supporting Hybrid Transactional and Analytical Processing (HTAP) with autonomous cluster scheduling via Placement Driver (PD) and independent compute/storage scaling. ([Source Code](https://github.com))
* [CockroachDB (Core)](https://cockroachlabs.com) - Distributed SQL database engineered for survivable, self-healing multi-region deployments with automated Raft consensus replication and rebalancing. ([Source Code](https://github.com))
* [Citus (Microsoft)](https://citusdata.com) - Open-source PostgreSQL extension transforming Postgres into a distributed database with automated shard placement and elastic worker scaling. ([Source Code](https://github.com))

### Serverless Postgres, Database Branching & BaaS Engines (Neon / Supabase Alternatives)

* [Neon (Open-Source Serverless Postgres)](https://neon.tech) - Open-source architecture separating PostgreSQL storage and compute with instant copy-on-write branching, bottomless S3 storage, and automated scale-to-zero. ([Source Code](https://github.com))
* [Supabase (Self-Hosted Stack)](https://supabase.com) - Open-source Firebase and cloud database platform built around PostgreSQL, Supavisor connection pooling, PostgREST, Realtime, and `pgvector`. ([Source Code](https://github.com))
* [OrioleDB](https://orioledb.com) - Cloud-native storage engine for PostgreSQL designed for decoupled compute/storage, S3 object storage tiering, and high-concurrency scalability. ([Source Code](https://github.com))
* [Dolt](https://dolthub.com) - Open-source SQL database with Git-style branching, merging, diffing, and instant point-in-time rollback. ([Source Code](https://github.com))

### Kubernetes Autonomous Database Operators & Self-Healing Orchestrators

* [CloudNativePG](https://cloudnative-pg.io) - CNCF open-source Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with automated failover, rolling updates, and continuous WAL backups. ([Source Code](https://github.com))
* [KubeBlocks](https://kubeblocks.io) - Open-source Kubernetes operator providing unified autonomous lifecycle management, auto-healing, scaling, and PITR backups across PostgreSQL, MySQL, MongoDB, Redis, and Qdrant. ([Source Code](https://github.com))
* [Vitess (CNCF)](https://vitess.io) - CNCF graduated open-source database clustering system for horizontal MySQL sharding with VTOrc automated primary failover and self-healing (open-source core behind PlanetScale). ([Source Code](https://github.com))
* [Zalando Postgres Operator](https://github.com) - Production-hardened Kubernetes operator automating PostgreSQL provisioning, Patroni high availability, and WAL-G S3 backups.
* [Percona Operators for Kubernetes](https://percona.com) - Open-source operators automating deployment, self-healing, backups, and upgrades for PostgreSQL, MySQL (XtraDB), and MongoDB. ([Source Code](https://github.com))

### Autonomous Database Tuning, AI Index Advisors & Self-Optimizing Engines

* [OtterTune (Open-Source Core)](https://github.com) - Pioneering open-source automatic database management system developed at CMU using machine learning to tune PostgreSQL and MySQL configuration knobs.
* [Dexter & HypoPG](https://github.com) - Automatic index advisor for PostgreSQL analyzing slow query logs and testing hypothetical indexes without CPU or disk overhead.
* [Index Advisor (Supabase)](https://github.com) - Open-source PostgreSQL extension that analyzes SQL workloads and recommends optimal indexes automatically.
* [pg_repack](https://github.io) - Open-source PostgreSQL extension automating online table and index bloat reclamation without holding disruptive exclusive locks. ([Source Code](https://github.com))

### Open-Source Cloud Data Warehouses & Analytical Engines (Snowflake Alternatives)

* [ClickHouse](https://clickhouse.com) - Blazing-fast open-source column-oriented SQL database management system built for real-time analytics, observability, and petabyte-scale workloads. ([Source Code](https://github.com))
* [Apache Doris](https://apache.org) - High-performance open-source real-time analytical database featuring decoupled compute-storage architecture and automated data tiering. ([Source Code](https://github.com))
* [StarRocks](https://starrocks.io) - Linux Foundation open-source next-generation sub-second MPP analytical database with automated materialized view query rewrites. ([Source Code](https://github.com))
* [Apache Trino & DuckDB](https://trino.io) - Open-source distributed SQL query engine and high-speed in-process analytical engine powering modern cloud lakehouses. ([Source Code](https://github.com))

### Distributed NoSQL, Multi-Model & Edge Databases (MongoDB Atlas / PlanetScale Alternatives)

* [ScyllaDB (Open Source)](https://scylladb.com) - Ultra-low-latency open-source NoSQL database (DynamoDB / Cassandra compatible) engineered in C++ with autonomous workload prioritization and linear scale. ([Source Code](https://github.com))
* [SurrealDB](https://surrealdb.com) - Cloud-native multi-model database (document, graph, relational, vector) built in Rust with separated storage and compute layers. ([Source Code](https://github.com))
* [FerretDB](https://ferretdb.com) - Open-source MongoDB-compatible document database proxy backed by PostgreSQL and DocumentDB engines. ([Source Code](https://github.com))
* [libSQL (Turso)](https://turso.tech) - Open-source fork of SQLite engineered for serverless environments, HTTP/WebSocket access, and embedded edge replicas. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Oracle Autonomous Database (ATP / ADW)](https://oracle.com) - Self-driving, self-securing, and self-repairing cloud database service using machine learning to automate provisioning, tuning, indexing, patching, and scaling.
* [Snowflake AI Data Cloud](https://snowflake.com) - Fully managed cloud data platform featuring zero-maintenance micro-partition optimization, instant elastic compute scaling, time travel, and Cortex AI.
* [Amazon Aurora (Serverless v2 & Limitless)](https://amazon.com) - Cloud-native MySQL and PostgreSQL-compatible relational database offering self-healing storage, automated multi-AZ failover, and fine-grained autoscaling.
* [Google Cloud Spanner & AlloyDB](https://google.com) - Fully managed, globally distributed relational database and AI-powered PostgreSQL service with automated sharding, replication, and index/vacuum management.
* [Azure SQL Database & Azure Cosmos DB](https://microsoft.com) - Intelligent, fully managed cloud database services featuring built-in AI automatic index/plan tuning, serverless autoscaling, and multi-region distribution.
* [MongoDB Atlas](https://mongodb.com) - Multi-cloud developer data platform providing automated cluster scaling, Performance Advisor index recommendations, continuous cloud backups, and Atlas Vector Search.
