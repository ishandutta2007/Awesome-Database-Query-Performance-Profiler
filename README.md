# Awesome-Database-Query-Performance-Profiler

# Top Database Query Performance Profiler Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Query Profiling, Slow Query Analysis, Visual EXPLAIN Plans, Wait-Event Diagnostics & Automated SQL Tuning*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Query Performance Profilers**. These tools capture slow queries, dissect `EXPLAIN ANALYZE` execution plans, track normalized query latency percentiles, identify lock contention and wait events, correlate application traces with SQL statements, and recommend optimal indexes across relational, NoSQL, and cloud-native databases.

**Examples** include MongoDB Atlas Query Profiler, SolarWinds DPM, pganalyze, EverSQL, Datadog DBM, New Relic, OtterTune, DBmarlin, Percona PMM, and Redgate (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, query analytics dashboards, slow-log parsers, visual execution plan explorers, and database profiling extensions — ideal for DBAs, SREs, backend developers, and performance engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Query Profiler & Performance Advisor](https://mongodb.com)**  
  Built-in visual query profiler for MongoDB Atlas that pinpoints slow-running operations, inspects execution stats (`IXSCAN` vs. `COLLSCAN`), and automatically recommends compound indexes.

- **[SolarWinds Database Performance Monitor (DPM)](https://solarwinds.com)**  
  Cloud-native SaaS database performance profiler offering second-by-second query latency analysis, execution plan inspection, and anomaly detection for MySQL, PostgreSQL, MongoDB, and Redis.

- **[pganalyze](https://pganalyze.com)**  
  Specialized PostgreSQL performance monitoring and query tuning platform that automatically collects `EXPLAIN` plans, analyzes vacuum/bloat behavior, and provides actionable index recommendations.

- **[EverSQL](https://eversql.com)**  
  AI-powered SQL query optimizer and index advisor that analyzes slow queries, rewrites inefficient SQL statements, and generates optimal composite indexes for MySQL and PostgreSQL.

- **[Datadog Database Monitoring (DBM)](https://datadoghq.com)**  
  Full-stack cloud database profiler connecting normalized query performance metrics and explain plans directly to distributed APM traces, hosts, and application services.

- **[New Relic Database Monitoring](https://newrelic.com)**  
  Observability and query profiling platform providing slow query traces, wait-state analysis, and end-to-end transaction correlation across relational and NoSQL databases.

- **[OtterTune](https://ottertune.com)**  
  Machine-learning-driven database tuning and profiling service that analyzes query workloads and runtime metrics to optimize PostgreSQL and MySQL knobs, indexes, and queries.

- **[DBmarlin](https://dbmarlin.com)**  
  Cross-platform database performance monitoring and query profiling solution featuring time-slice wait analysis, change detection, and execution plan tracking across Oracle, SQL Server, PostgreSQL, and MySQL.

- **[Percona Monitoring and Management (PMM - Managed / Enterprise)](https://percona.com)**  
  Enterprise-supported deployment of Percona's database observability suite featuring deep Query Analytics (QAN) for dissecting query fingerprints, execution counts, and latency distributions.

- **[Redgate SQL Monitor](https://red-gate.com)**  
  Comprehensive performance monitoring and query profiling platform for SQL Server, PostgreSQL, MySQL, and Oracle featuring real-time wait statistics, blocking chain detection, and query plan analysis.

## Open-Source GitHub Projects

- **[Percona Monitoring and Management (PMM)](https://github.com)**  
  Flagship open-source database observability and Query Analytics (QAN) platform providing granular query profiling, explain plans, and metrics for MySQL, PostgreSQL, MongoDB, and Valkey.

- **[pg_stat_statements (PostgreSQL)](https://github.com)**  
  Essential built-in PostgreSQL extension that tracks planning and execution statistics (`total_exec_time`, `mean_exec_time`, `shared_blks_hit/read`, rows) for all normalized SQL statements.

- **[pgBadger](https://github.com)**  
  Fast, zero-dependency PostgreSQL log analyzer written in Perl that parses slow query logs into rich interactive HTML reports with hourly query distributions, lock stats, and slowest queries.

- **[PEV2 (Postgres Explain Visualizer 2)](https://github.com)**  
  Modern open-source web visualizer for PostgreSQL `EXPLAIN (ANALYZE, BUFFERS)` plans that highlights expensive nodes, row estimation mismatches, disk spills, and I/O bottlenecks.

- **[pgMustard / Explain Dalibo](https://github.com)**  
  Open-source visual execution plan analyzer that transforms raw text or JSON PostgreSQL `EXPLAIN` output into an intuitive, color-coded node tree.

- **[pg_qualstats](https://github.com)**  
  PostgreSQL extension that records statistics on predicates (`WHERE` and `JOIN` clauses) executed across queries to identify missing indexes automatically.

- **[PoWA (PostgreSQL Workload Analyzer)](https://github.com)**  
  Open-source workload profiler for PostgreSQL aggregating `pg_stat_statements`, `pg_qualstats`, and `pg_stat_kcache` into a unified web UI with automated index suggestions.

- **[pg_stat_kcache](https://github.com)**  
  PostgreSQL extension gathering real OS-level CPU time and physical disk read/write statistics per query beyond PostgreSQL's internal buffer counters.

- **[auto_explain (PostgreSQL)](https://github.com)**  
  Built-in PostgreSQL module that automatically logs execution plans of slow statements exceeding a configurable duration threshold without manual intervention.

- **[pt-query-digest (Percona Toolkit)](https://github.com)**  
  Industry-standard open-source command-line query profiler that parses MySQL slow logs, `tcpdump` traffic, and general logs to rank queries by total response time and variance.

- **[Coroot](https://github.com)**  
  Open-source eBPF-based observability platform featuring built-in query profiling, slow query tracking, and lock contention diagnostics for PostgreSQL, MySQL, MongoDB, and Redis.

- **[pgHero](https://github.com)**  
  Lightweight, open-source performance dashboard for PostgreSQL surfacing long-running queries, missing indexes, unused indexes, duplicate indexes, and table bloat.

- **[pg_activity](https://github.com)**  
  Interactive `top`-like command-line utility for real-time PostgreSQL query profiling, displaying active running queries, wait events, CPU/memory usage, and blocking PIDs.

- **[mytop / innotop](https://github.com)**  
  Real-time terminal-based query profiler and monitor for MySQL and InnoDB showing currently executing queries, lock waits, transaction lists, and buffer pool metrics.

- **[Dexter (PostgreSQL Index Advisor)](https://github.com)**  
  Open-source automatic indexer for PostgreSQL that ingests slow query logs or `pg_stat_statements` and tests hypothetical indexes via `HypoPG` to recommend high-impact optimizations.

- **[HypoPG](https://github.com)**  
  PostgreSQL extension adding support for hypothetical (virtual) indexes so DBAs and profilers can test whether an index improves an `EXPLAIN` plan without incurring disk or write overhead.

- **[pg_sentinel](https://github.com)**  
  Open-source PostgreSQL extension providing Active Session History (ASH) sampling to capture second-by-second query execution states, wait events, and session bottlenecks.

- **[FlameGraph (Brendan Gregg)](https://github.com)**  
  Open-source stack trace visualizer widely used alongside `perf` and eBPF profilers to generate CPU and off-CPU flame graphs of database query execution internals.

- **[Holistic / DuckDB Query Profiler (`EXPLAIN ANALYZE`)](https://github.com)**  
  Built-in operator-level query profiler in DuckDB outputting detailed timing, cardinality, and memory consumption trees in JSON, Graphviz, or terminal box formats.

- **[OpenTelemetry Database Semantic Conventions & Collectors](https://github.com)**  
  Vendor-neutral open-source telemetry collectors and database receivers (`postgresql`, `mysql`, `mongodb`, `sqlserver`) for exporting query latency metrics and trace spans to Grafana or Jaeger.

### Additional Strong Open-Source Options

- **[pg_wait_sampling](https://github.com)** — Lightweight PostgreSQL extension providing sampling-based statistics of wait events per query and session.
- **[mtools (`mloginfo` / `mplotqueries`)](https://github.com)** — Open-source Python log parsing and visualization suite for profiling MongoDB slow query logs, index scans, and connection spikes.
- **[SQLCommenter (Google)](https://github.com)** — Open-source ORM instrumentation library that injects application route, controller, and OpenTelemetry trace context as SQL comments for end-to-end query profiling.
