<p align="center">
  <img src="assets/banner.svg" alt="Awesome Database Query Performance Profiler Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Query-Performance-Profiler/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Database Query Performance Profiler

> **Curated list of the best SaaS/commercial platforms and open-source GitHub projects for database query profiling, slow query analysis, visual `EXPLAIN ANALYZE` execution plans, wait-event diagnostics, and automated SQL index tuning.**

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Query Performance Profilers** across **PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, DuckDB, and cloud-native distributed databases**. These tools capture slow queries, dissect `EXPLAIN ANALYZE` execution plans, track normalized query latency percentiles, identify lock contention and wait events, correlate application traces with SQL statements, and recommend optimal indexes.

**Ideal for:** Database Administrators (DBAs), Site Reliability Engineers (SREs), Backend Developers, Data Engineers, and Performance Engineers.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [📜 Disclaimer](#-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Database Performance Monitoring (DPM) and Observability** market is estimated at **$4.5B–$6.0B+ annually** (growing at ~12–15% CAGR) as cloud-native microservices, AI workloads, and multi-engine data architectures make query latency a primary bottleneck. The sector is **moderately fragmented**: broad full-stack observability giants (Datadog, New Relic) and major database vendors (MongoDB Atlas) capture significant enterprise share, while specialized, engine-specific profilers (pganalyze, Redgate, DBmarlin) and vibrant open-source ecosystems thrive alongside them rather than a single winner-take-all monopoly.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Database Monitoring (DBM)](https://datadoghq.com)** | Full-stack cloud database profiler connecting normalized query performance metrics and explain plans directly to distributed APM traces, hosts, and application services. | $70/database host/month (annual) or $84/database host/month (PAYG) | 14-day free trial with full access to Database Monitoring, APM, and Infrastructure monitoring | ~$60B–$67.5B market cap / $3.43B annual revenue (FY2025) |
| **[MongoDB Atlas Query Profiler & Performance Advisor](https://mongodb.com)** | Built-in visual query profiler for MongoDB Atlas that pinpoints slow-running operations, inspects execution stats (`IXSCAN` vs. `COLLSCAN`), and automatically recommends compound indexes. | $0.011/hour (Flex, capped ~$30/month); $0.08/hour (~$57/month) for Dedicated M10+ | Free forever (M0 tier): 512 MB storage, shared RAM/vCPU, 100 ops/sec, 500 concurrent connections, 10 GB/month outbound data, 1 cluster/project | ~$20.7B–$21B market cap / ~$2.46B–$2.5B annual revenue (FY2026) |
| **[New Relic Database Monitoring](https://newrelic.com)** | Observability and query profiling platform providing slow query traces, wait-state analysis, and end-to-end transaction correlation across relational and NoSQL databases. | $0/month (Free); paid plans charge $0.40/GB beyond free ingest | Free forever: 100 GB/month data ingest, 1 Full Platform User, unlimited Basic Users, 500 synthetic checks | ~$6.5B acquisition valuation (2023) / ~$1B annual revenue |
| **[SolarWinds Database Performance Monitor (DPM)](https://solarwinds.com)** | Cloud-native SaaS database performance profiler offering second-by-second query latency analysis, execution plan inspection, and anomaly detection for MySQL, PostgreSQL, MongoDB, and Redis. | ~$142/database/month (billed annually) | 30-day fully functional free trial for SaaS/cloud offerings (14-day free trial for self-hosted DPA) | ~$4.4B acquisition valuation (2025) / $796.9M annual revenue (FY2024) |
| **[EverSQL](https://eversql.com)** | AI-powered SQL query optimizer and index advisor that analyzes slow queries, rewrites inefficient SQL statements, and generates optimal composite indexes for MySQL and PostgreSQL. | $29–$40+/month (entry developer plans); $129/month (Starter) | Free forever: 1 query optimization, 1 database/sensor, ~0.5 GB/month data limit | Acquired by Aiven ($3B valuation) in 2023 |
| **[Redgate SQL Monitor](https://red-gate.com)** | Comprehensive performance monitoring and query profiling platform for SQL Server, PostgreSQL, MySQL, and Oracle featuring real-time wait statistics, blocking chain detection, and query plan analysis. | ~$1,233/server/year (1–4 servers) | 14-day fully functional free trial (no credit card required) | $135M+ ARR (private) |
| **[Percona Monitoring and Management (PMM - Managed / Enterprise)](https://percona.com)** | Enterprise-supported deployment of Percona's database observability suite featuring deep Query Analytics (QAN) for dissecting query fingerprints, execution counts, and latency distributions. | $0 for PMM software; Enterprise Support priced per server/node (tens of thousands/year for 40+ servers) | Free forever (100% open-source PMM with no host/user limits); 30-day trial on AWS Marketplace wrapper | ~$35M–$41M est. annual revenue (private) |
| **[OtterTune](https://ottertune.com)** | Machine-learning-driven database tuning and profiling service that analyzes query workloads and runtime metrics to optimize PostgreSQL and MySQL knobs, indexes, and queries. | ~$550/database instance/month (historical; shut down mid-2024) | 30-day free trial for up to 3 Amazon database instances (historical; service defunct) | ~$1.3M–$2.2M est. ARR / $14.5M–$17.1M raised (defunct) |
| **[pganalyze](https://pganalyze.com)** | Specialized PostgreSQL performance monitoring and query tuning platform that automatically collects `EXPLAIN` plans, analyzes vacuum/bloat behavior, and provides actionable index recommendations. | $149/month (Production plan, 1 database server) | 14-day free trial (no credit card required) | ~$880K est. annual revenue (bootstrapped) |
| **[DBmarlin](https://dbmarlin.com)** | Cross-platform database performance monitoring and query profiling solution featuring time-slice wait analysis, change detection, and execution plan tracking across Oracle, SQL Server, PostgreSQL, and MySQL. | $0 (Free); Premium quoted per license volume & contract length | Free forever: monitor 1 database instance (no credit card required) | 11–50 employees (Application Performance Ltd, private) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[DuckDB Query Profiler (`EXPLAIN ANALYZE`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Built-in operator-level query profiler in DuckDB outputting detailed timing, cardinality, and memory consumption trees in JSON, Graphviz, or terminal box formats.

- **[pg_stat_statements & auto_explain (PostgreSQL)](https://github.com/postgres/postgres)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  Essential built-in PostgreSQL extensions that track normalized SQL execution statistics (`total_exec_time`, `mean_exec_time`, `shared_blks_hit/read`) and automatically log slow `EXPLAIN` plans.

- **[Vitess (`vttablet` Query Profiler)](https://github.com/vitessio/vitess)** [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  Cloud-native sharded MySQL clustering system featuring built-in query profiling, `/debug/queryz` latency histograms, and query plan caching.

- **[FlameGraph (Brendan Gregg)](https://github.com/brendangregg/FlameGraph)** [![GitHub_Stars](https://img.shields.io/github/stars/brendangregg/FlameGraph?style=social&color=white)](https://github.com/brendangregg/FlameGraph/stargazers)  
  Open-source stack trace visualizer widely used alongside `perf` and eBPF profilers to generate CPU and off-CPU flame graphs of database query execution internals.

- **[pgHero](https://github.com/ankane/pghero)** [![GitHub_Stars](https://img.shields.io/github/stars/ankane/pghero?style=social&color=white)](https://github.com/ankane/pghero/stargazers)  
  Lightweight, open-source performance dashboard for PostgreSQL surfacing long-running queries, missing indexes, unused indexes, duplicate indexes, and table bloat.

- **[Coroot](https://github.com/coroot/coroot)** [![GitHub_Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF-based observability platform featuring built-in query profiling, slow query tracking, and lock contention diagnostics for PostgreSQL, MySQL, MongoDB, and Redis.

- **[OpenTelemetry Database Semantic Conventions & Collectors](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Vendor-neutral open-source telemetry collectors and database receivers (`postgresql`, `mysql`, `mongodb`, `sqlserver`) for exporting query latency metrics and trace spans to Grafana or Jaeger.

- **[pgBadger](https://github.com/darold/pgbadger)** [![GitHub_Stars](https://img.shields.io/github/stars/darold/pgbadger?style=social&color=white)](https://github.com/darold/pgbadger/stargazers)  
  Fast, zero-dependency PostgreSQL log analyzer written in Perl that parses slow query logs into rich interactive HTML reports with hourly query distributions, lock stats, and slowest queries.

- **[Prometheus PostgreSQL Exporter](https://github.com/prometheus-community/postgres_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus-community/postgres_exporter?style=social&color=white)](https://github.com/prometheus-community/postgres_exporter/stargazers)  
  Official Prometheus exporter for PostgreSQL metrics, exporting `pg_stat_statements`, lock contention, and replication lag into Grafana dashboards.

- **[PEV2 (Postgres Explain Visualizer 2)](https://github.com/dalibo/pev2)** [![GitHub_Stars](https://img.shields.io/github/stars/dalibo/pev2?style=social&color=white)](https://github.com/dalibo/pev2/stargazers)  
  Modern open-source web visualizer for PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` plans that highlights expensive nodes, row estimation mismatches, disk spills, and I/O bottlenecks.

- **[pg_activity](https://github.com/dalibo/pg_activity)** [![GitHub_Stars](https://img.shields.io/github/stars/dalibo/pg_activity?style=social&color=white)](https://github.com/dalibo/pg_activity/stargazers)  
  Interactive `top`-like command-line utility for real-time PostgreSQL query profiling, displaying active running queries, wait events, CPU/memory usage, and blocking PIDs.

- **[Prometheus MySQLd Exporter](https://github.com/prometheus/mysqld_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/mysqld_exporter?style=social&color=white)](https://github.com/prometheus/mysqld_exporter/stargazers)  
  Official Prometheus exporter for MySQL and MariaDB server metrics, including Performance Schema query digest latencies and InnoDB buffer pool stats.

- **[Dexter (PostgreSQL Index Advisor)](https://github.com/ankane/dexter)** [![GitHub_Stars](https://img.shields.io/github/stars/ankane/dexter?style=social&color=white)](https://github.com/ankane/dexter/stargazers)  
  Open-source automatic indexer for PostgreSQL that ingests slow query logs or `pg_stat_statements` and tests hypothetical indexes via `HypoPG` to recommend high-impact optimizations.

- **[mtools (`mloginfo` / `mplotqueries`)](https://github.com/rueckstiess/mtools)** [![GitHub_Stars](https://img.shields.io/github/stars/rueckstiess/mtools?style=social&color=white)](https://github.com/rueckstiess/mtools/stargazers)  
  Open-source Python log parsing and visualization suite for profiling MongoDB slow query logs, index scans, and connection spikes.

- **[HypoPG](https://github.com/HypoPG/hypopg)** [![GitHub_Stars](https://img.shields.io/github/stars/HypoPG/hypopg?style=social&color=white)](https://github.com/HypoPG/hypopg/stargazers)  
  PostgreSQL extension adding support for hypothetical (virtual) indexes so DBAs and profilers can test whether an index improves an `EXPLAIN` plan without incurring disk or write overhead.

- **[pt-query-digest (Percona Toolkit)](https://github.com/percona/percona-toolkit)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-toolkit?style=social&color=white)](https://github.com/percona/percona-toolkit/stargazers)  
  Industry-standard open-source command-line query profiler that parses MySQL slow logs, `tcpdump` traffic, and general logs to rank queries by total response time and variance.

- **[Percona Monitoring and Management (PMM)](https://github.com/percona/pmm)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/pmm?style=social&color=white)](https://github.com/percona/pmm/stargazers)  
  Flagship open-source database observability and Query Analytics (QAN) platform providing granular query profiling, explain plans, and metrics for MySQL, PostgreSQL, MongoDB, and Valkey.

- **[PoWA (PostgreSQL Workload Analyzer)](https://github.com/powa-team/powa)** [![GitHub_Stars](https://img.shields.io/github/stars/powa-team/powa?style=social&color=white)](https://github.com/powa-team/powa/stargazers)  
  Open-source workload profiler for PostgreSQL aggregating `pg_stat_statements`, `pg_qualstats`, and `pg_stat_kcache` into a unified web UI with automated index suggestions.

- **[innotop](https://github.com/innotop/innotop)** [![GitHub_Stars](https://img.shields.io/github/stars/innotop/innotop?style=social&color=white)](https://github.com/innotop/innotop/stargazers)  
  Real-time terminal-based query profiler and monitor for MySQL and InnoDB showing currently executing queries, lock waits, transaction lists, and buffer pool metrics.

- **[SQLCommenter (Google)](https://github.com/google/sqlcommenter)** [![GitHub_Stars](https://img.shields.io/github/stars/google/sqlcommenter?style=social&color=white)](https://github.com/google/sqlcommenter/stargazers)  
  Open-source ORM instrumentation library that injects application route, controller, and OpenTelemetry trace context as SQL comments for end-to-end query profiling.

- **[pg_qualstats](https://github.com/powa-team/pg_qualstats)** [![GitHub_Stars](https://img.shields.io/github/stars/powa-team/pg_qualstats?style=social&color=white)](https://github.com/powa-team/pg_qualstats/stargazers)  
  PostgreSQL extension that records statistics on predicates (`WHERE` and `JOIN` clauses) executed across queries to identify missing indexes automatically.

- **[pg_stat_kcache](https://github.com/powa-team/pg_stat_kcache)** [![GitHub_Stars](https://img.shields.io/github/stars/powa-team/pg_stat_kcache?style=social&color=white)](https://github.com/powa-team/pg_stat_kcache/stargazers)  
  PostgreSQL extension gathering real OS-level CPU time and physical disk read/write statistics per query beyond PostgreSQL's internal buffer counters.

- **[pg_sentinel](https://github.com/pgsentinel/pgsentinel)** [![GitHub_Stars](https://img.shields.io/github/stars/pgsentinel/pgsentinel?style=social&color=white)](https://github.com/pgsentinel/pgsentinel/stargazers)  
  Open-source PostgreSQL extension providing Active Session History (ASH) sampling to capture second-by-second query execution states, wait events, and session bottlenecks.

- **[pg_wait_sampling](https://github.com/postgrespro/pg_wait_sampling)** [![GitHub_Stars](https://img.shields.io/github/stars/postgrespro/pg_wait_sampling?style=social&color=white)](https://github.com/postgrespro/pg_wait_sampling/stargazers)  
  Lightweight PostgreSQL extension providing sampling-based statistics of wait events per query and session.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add new database query profilers, update pricing/metrics, or fix broken links. Keep descriptions factual, concise, and link to official sites or GitHub repositories.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Query-Performance-Profiler&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Query-Performance-Profiler&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database Query Performance Profiler**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize your own stack
- 📢 **Share** it with fellow DBAs, SREs, and backend engineers
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 📜 Disclaimer

This list is maintained for educational and informational purposes. Pricing, free tier limits, company valuations, and GitHub Stars_Counts are subject to change—always verify directly with the respective vendor or repository.
