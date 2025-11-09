# Summary

## Interface — HTTP/HTML Admin for Provider

**Interface** is the lightweight web console and HTTP layer for **Provider**. It ships in the same binary and gives you a standalone way to manage **users, plugins, and projects**, and to **issue/revoke authentication tokens** used by the TCP server.

### What Interface does
- **Users:** create, edit, disable/enable, delete; reset passwords; assign roles.
- **Plugins:** hot-load/unload **Python providers**; manage visibility of built-in Rust providers.
- **Projects:** add/remove; configure each project’s plugin set and defaults.
- **Tokens:** mint, list, rotate, and revoke **access/refresh tokens** used by TCP/HTTP clients.

### When to use it
- Bootstrap a fresh deployment (`/setup`), add the first admin, and issue tokens.
- Hot-load a Python provider at runtime without restarting the server.
- Prefer a click-first GUI for ops, with stable HTTP endpoints for automation.

### Key concepts
- **Auth-first (optional):** When `--auth` is enabled, every Interface action requires a valid session.
- **Roles:** **owner** (bootstrap, full control), **admin** (manage users/plugins/projects), **user** (view/run).
- **Token lifecycle:** short-lived **access** tokens and longer-lived **refresh** tokens. Revocation takes effect immediately for new TCP/HTTP requests.

---

# Getting Started

Run without auth (dev/try-out):

```bash
cargo run -- --server
```

This starts TCP and HTTP and creates the SQLite database in the current directory.

Run with auth (recommended):

```bash
cargo run -- --db provider.db --auth
```

On first run, the server applies migrations and—if no users exist—exposes a **`/setup`** flow to create the initial **owner** user. Example log:

```
[2025-11-09T23:37:18.448Z INFO  main] Database ready and migrations applied at provider.db
[2025-11-09T23:37:18.461Z INFO  main] Auth is enabled and at least one user exists.
[2025-11-09T23:37:18.464Z INFO  main] PYTHONPATH seeded with: ~/Code/rust/provider:~/Code/rust/provider/providers
[2025-11-09T23:37:18.466Z INFO  main] Starting server (TCP=127.0.0.1:7000, HTTP=127.0.0.1:7070, DB=provider.db, BASE=/Users/augustusrizza/Code/rust/provider)
[2025-11-09T23:37:18.519Z INFO  provider::tcp::server] TCP listening on 127.0.0.1:7000
[2025-11-09T23:37:18.534Z INFO  provider::tcp::server] HTTP listening on 127.0.0.1:7070
```

- **TCP:** `127.0.0.1:7000` (used by the Rust client and other services)
- **HTTP (Interface):** `127.0.0.1:7070` (admin console)

> This section documents the **Interface** (admin console). For client usage, see the **lib-client** docs.

---

# Interface

![alt](https://github.com/jackrizza/provider/blob/main/wiki/interface_landing_http.png)
**Interface lets you:**
- **Users:** create, update, delete; change roles (owner/admin/user); enable/disable.
- **Providers/Plugins:** create, delete, change settings; gate which users/projects can access a provider.
- **Plugins (Python):** load/unload at runtime; schedule one-off or recurring jobs.
- **Tokens:** issue, list, rotate, and revoke tokens for TCP/HTTP clients.

**Scope:** Interface is for **operations and access control**, not for exploring or mutating dataset contents. The goal is a **standalone admin app** that can be embedded in Rust/Python projects while remaining **persistent** and simple to operate.

---

## Common workflows

- **Bootstrap:** start with `--auth` → visit `/setup` → create owner → log in → issue tokens → paste into CLI/services.
- **Load a Python plugin:** open **Plugins** → **Load by module** or **Load by file** → pick an alias → available immediately to TCP clients.
- **Gate access:** in **Projects** or **Users**, assign which providers/plugins are allowed.
- **Rotate a token:** **Tokens** → **Revoke** old → **Issue** new → update clients.

## Security notes

- Prefer running Interface behind a reverse proxy with TLS.
- Keep **owner** accounts scarce; use **admin** for daily ops.
- Rotate tokens regularly; use least-privilege where applicable.
- Enable structured logging to audit token and plugin events.



## images

### Providers
![alt](https://github.com/jackrizza/provider/blob/main/wiki/interface_providers_http.png)

### Plugins 
![alt](https://github.com/jackrizza/provider/blob/main/wiki/interface_plugins_http.png)

### Users
![alt](https://github.com/jackrizza/provider/blob/main/wiki/interface_users_http.png)

### Projects
![alt](https://github.com/jackrizza/provider/blob/main/wiki/interface_projects_http.png)

