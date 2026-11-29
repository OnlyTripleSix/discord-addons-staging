# Purge Tools 0.1.4 — Valenced recovery test

This is an isolated test package, not the stable release. It reuses the previously published Valenced 0.1.1 module wrapper with the updated recovery engine and storage adapter. The official CLI/Gradle release build and physical Android validation are still pending. The bundle and archive passed JavaScript fixture and integrity checks. Install only for testing; try a read-only preview first. Existing settings and account-owned checkpoints retain the same plugin ID. Auto-resume is OFF per account until enabled. Previously unconfirmed or paused jobs are never automatically executed.

SHA-256: `4fc58fba0da6b6b3064003675853f25db7063e0eba4f3a6b74424262f48b620b`

The numeric version is required by Valenced's manifest parser. This package remains a staging test build.

Version 0.1.3 excludes documented non-deletable system messages during discovery, handles explicit Discord error 50021 on individual deletes, and reports numeric API error codes. Other access denials stop the job. Existing snapshots and settings remain compatible.

Version 0.1.4: adaptive author-only DM discovery switches after two sparse history pages, saves search cursors, falls back on incomplete/unsupported search, batches DM progress updates per page, retains full reaction coverage and full history verification. No deletion pacing changes. 19 recovery checks and 15 DM scanning checks passed in simulated fixtures. Android validation and official build remain pending.
