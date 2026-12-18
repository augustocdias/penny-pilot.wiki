# Penny Pilot wiki

## Architecture decision records

- [[ADR-0001: Multi-currency accounts|ADR-0001-multi-currency-accounts]]
- [[ADR-0002: Transactions are typed; transfers are two linked legs|ADR-0002-transactions-typed-transfers-two-legs]]
- [[ADR-0003: AI calls use a user-chosen model, run wherever the user decides|ADR-0003-model-agnostic-ai-backend-two-roles]]
- [[ADR-0004: One API surface; every client is a thin consumer|ADR-0004-one-api-surface-thin-clients]]
- [[ADR-0005: Backup: app-native snapshots to pluggable backends|ADR-0005-backup-app-native-snapshots-pluggable-backends]]
- [[ADR-0006: Model communication uses native adapters, no default, and self-reported confidence|ADR-0006-native-model-adapters-confidence]]
- [[ADR-0007: Auto-categorization runs asynchronously through a durable background queue|ADR-0007-async-categorization-background-queue]]
- [[ADR-0008: Merchants are entities resolved by learned patterns, not derived strings|ADR-0008-merchant-entity-learned-patterns]]
- [[ADR-0009: Auth is delegated OAuth with configurable modes and per-household databases|ADR-0009-auth-delegated-oauth-modes-households]]
- [[ADR-0010: Config split: app/behavior config in XDG, per-user data and tunables in SQLite|ADR-0010-config-split-app-xdg-runtime-db]]
- [[ADR-0011: Agent automation is gated by a per-tool trust level with an in-app approval queue|ADR-0011-agent-automation-trust-model]]
- [[ADR-0012: Money is integer minor units via laravel-currency|ADR-0012-money-integer-minor-units-laravel-currency]]
- [[ADR-0013: Internal crate architecture, module boundaries, and runtime composition|ADR-0013-internal-crate-architecture-module-boundaries]]
- [[ADR-0014: Testing strategy: e2e every flow, unit-test only pure logic, no coverage numbers|ADR-0014-testing-strategy-e2e-first-no-coverage-numbers]]
