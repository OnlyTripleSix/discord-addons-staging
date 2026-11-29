# Purge Tools 0.1.3 — Valenced recovery test

This is an isolated test package, not the stable release. It reuses the previously published Valenced 0.1.1 module wrapper with the updated recovery engine and storage adapter. The official CLI/Gradle release build and physical Android validation are still pending. The bundle and archive passed JavaScript fixture and integrity checks. Install only for testing; try a read-only preview first. Existing settings and account-owned checkpoints retain the same plugin ID. Auto-resume is OFF per account until enabled. Previously unconfirmed or paused jobs are never automatically executed.

SHA-256: `3c84b25d888c575f945fde6c69d0e866ab7435c31c018b5b6df5b37d2e5a62cc`

The numeric version is required by Valenced's manifest parser. This package remains a staging test build.

Version 0.1.3 excludes documented non-deletable system messages during discovery, handles explicit Discord error 50021 on individual deletes, and reports numeric API error codes. Other access denials stop the job. Existing snapshots and settings remain compatible.
