# Summary
**Interface — HTTP/HTML Admin for Provider**

Interface is the lightweight web console and HTTP layer for Provider. It ships in the same binary and gives you a simple, standalone way to manage users, plugins, and projects, plus issue and revoke authentication tokens used by the TCP server.

**What Interface does**
- Users: create, edit, disable, or delete users; reset passwords; assign roles.
- Plugins: hot-load/unload Python providers and manage built-in Rust providers’ visibility.
- Projects: add/remove projects and set each project’s plugin set and defaults.
- Tokens: mint, list, rotate, and revoke access/refresh tokens that clients include in TCP requests.

**When to use it**
- You want a GUI to bootstrap a fresh deployment (/setup), add your first admin, and issue tokens.
- You need to hot-load a Python provider at runtime without restarting the server.
- You prefer clicking to manage users/projects, but still want stable HTTP endpoints for automation.

Key concepts
- Auth-first (optional): When --auth is enabled, every Interface action requires a valid session.
- Roles: owner (bootstrap, full control), admin (manage users/plugins/projects), user (view/run).

Token lifecycle: short-lived access tokens and long-lived refresh tokens. Revocation takes effect immediately for new TCP/HTTP requests.