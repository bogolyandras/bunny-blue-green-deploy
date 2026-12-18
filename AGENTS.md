# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

A composite GitHub Action (`action.yml`) that runs a single dependency-free script, `deploy.ts`, to blue-green deploy a directory to one of two Bunny Storage zones. There is no build step, package.json, linter or test suite.

## Running

```
BUNNY_API_KEY=... BUNNY_PULL_ZONE_ID=... BUNNY_STORAGE_ZONE_A=... BUNNY_STORAGE_ZONE_B=... node deploy.ts [dir]
```

Requires Node 22.18+ (runs `.ts` natively, so only erasable TypeScript syntax: no enums, namespaces or parameter properties). `dir` defaults to `dist`. Running it against real credentials switches live traffic, so there is no safe local dry run.

## Architecture

- `action.yml` only maps the action inputs to `BUNNY_*` env vars and invokes `node "$GITHUB_ACTION_PATH/deploy.ts" "$DIRECTORY"`. A new input needs an `action.yml` entry, an env var read in `deploy.ts`, and a row in the README inputs table.
- `deploy.ts` is a top-level-await script with this flow:
  1. GET the pull zone; its `StorageZoneId` is the live zone and the only deploy state (nothing is persisted). The idle zone is the other of A/B; fail if the live one is neither.
  2. Fetch the idle zone's password via the core API (`api.bunny.net`, account `api-key`) and mask it with `::add-mask::`. Storage requests use that zone password as `AccessKey`, not the account key.
  3. Sync: list the remote tree recursively, upload new or changed files (SHA-256 compared with Bunny's `Checksum`), then delete stale files and stale directories (directories are deleted as a whole, since Bunny deletes recursively).
  4. Sleep 5s for replication if anything changed, POST the pull zone with `OriginType: 2` + `StorageZoneId`, then GET it back to verify the switch (Bunny can accept the update without applying it), then purge the cache.
- Ordering is the safety property: uploads, then deletes, then switch, then purge. A failure before the switch never affects live traffic. The guard against an empty local directory exists because the sync would otherwise wipe the idle zone.
- Concurrent runs would pick the same idle zone, so callers should use a `concurrency` group.
