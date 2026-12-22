# Config split: app/behavior config in XDG, per-user data and tunables in SQLite

**Status:** accepted

Penny Pilot splits configuration into two stores with different lifetimes and scopes.

**App/behavior config** — everything the machine owner sets once, independent of any budget space — lives in `$XDG_CONFIG_HOME/penny-pilot/config.toml` (TOML, resolved via the `directories` crate), is written declaratively by home-manager (`home.file`), and is read at startup: a change requires a restart. It holds: server bind address, log level, auth mode, database path, backup location, backup retention days, the model provider + endpoint + per-role model names (classifier/reasoning), the auto-categorization confidence threshold, the webhook retry policy (max attempts + backoff schedule), the queue worker concurrency (default 1, ceiling 4), and OAuth client IDs. Secrets — model-provider API keys and OAuth client secrets — never enter the file or the database. On a desktop or a logged-in Mac they live in the OS keychain via the `keyring` crate (macOS Keychain, Linux Secret Service). On a headless server, where no keychain is unlocked at boot, they are deployed credential files: when the process runs with systemd's `$CREDENTIALS_DIRECTORY` (from `LoadCredential=`, fed by an encrypted secret such as a sops-nix file), each secret is the file of the same name there, and the app reads it but never writes it.

**Runtime data** lives in the per-scope SQLite file (one file per household or isolated user). It holds all domain data (categories, budgets, accounts, transactions, merchants, patterns, rules, alerts) plus the few per-user *tunables* that differ per household or must toggle live in the UI: the budget rollover toggle and the unusual-spend multiple + absolute threshold, stored as dedicated typed columns on a single `config` table. The webhook is a per-user runtime entity (a `webhooks` table), not an app setting — multi-user will want a different webhook per household — and carries no shared secret in v1. Only the webhook *URL* is per-user; its *retry policy* (attempts + backoff) is machine-level app config shared by all households.

## Considered Options

- **Everything tunable in config.toml, DB = data only** — rejected: the budget rollover toggle is a live in-app display switch (flipping it must not need a restart), the unusual-spend thresholds are per-user, and the webhook must vary per household in multi-user mode.
- **Runtime settings as a key-value table** — rejected in favor of dedicated typed columns on a single `config` table, so each setting has a real type and constraint.
- **Keychain only** — rejected: a headless Linux server has no Secret Service unless it runs a keyring daemon in a session and unlocks it at every boot, which no service can do unattended.
- **Secrets in environment variables** — rejected: the value shows in the process environment and passes to every child process; a credential file is readable by the service alone.
- **Secrets in the runtime DB** — rejected: the database is backed up to cloud via snapshots (ADR-0005), so plaintext secrets must not ride in it; secrets go to the OS keychain.
- **Webhook shared secret in v1** — dropped: no secret support for now.
- **Model provider as a runtime setting** — rejected: the provider (and its keys) is a machine-level choice the owner sets once, not per-household data.

## Consequences

- Editing `config.toml` (e.g. adding a model provider) requires a server restart; on startup the server enqueues parked auto-categorization jobs when a model is now configured (ADR-0007).
- The runtime `config` table is per SQLite file, so per household/isolated user; app config is per machine.
- With credential files, onboarding cannot store a new key: it reuses the deployed one and answers 409 to a different key, which the owner changes in the deployment.
- The desktop app (thin client, ADR-0004) needs only its own small connection config (server URL), outside this split.
