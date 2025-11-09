**Provider** is a cache-first data hub that sits between your apps and external APIs. It stores JSON results in SQLite, serves responses from the DB whenever possible, and stitches only the missing slices when a request spans uncached ranges—giving you low-latency reads with minimal upstream calls.

The server exposes two interfaces: a lightweight TCP protocol for fast, line-delimited queries, and an HTTP API for admin/ops tasks (like listing and hot-loading Python providers at runtime—no restart). Providers can be written in Rust or Python, and Python plugins can run one-off pulls or scheduled/recurring jobs.

Built-in authentication gates both users and providers, so once auth is enabled every TCP/HTTP request is token-checked before any provider runs. Under the hood, Diesel + r2d2 manage a pooled SQLite connection, keeping things simple and production-ready in a single binary.

Why use Provider?
- DB-first performance: instant responses from cache, fetch only what’s missing.
- Pluggable data sources: Rust providers plus hot-loadable Python plugins.
- Operationally simple: one process, SQLite on disk, TCP + HTTP out of the box.
- Secure by default: optional token-based auth across both protocols.

If you need a small, dependable layer to cache API data, schedule pulls, and serve it quickly to your tools or services, Provider gives you a pragmatic foundation without the overhead of a full data platform.