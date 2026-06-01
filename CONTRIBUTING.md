# Contributing

## Add a repository to the directory

1. Confirm the repo is a valid Paperback 0.8 repository — `<url>/versioning.json`
   must return JSON with a `sources` array.
2. Edit [`docs/repos.json`](docs/repos.json) and add an entry to `repos`:
   ```json
   {
     "name": "Display name",
     "description": "Which sites/sources it covers.",
     "url": "https://author.github.io/repo/0.8",
     "contentHint": "sfw"
   }
   ```
   - `url` — the page hosting `versioning.json` (no trailing slash, no `/versioning.json`).
   - `contentHint` — `sfw`, `mixed`, or `nsfw`. Be honest so users can filter.
3. Keep the array alphabetical-ish and avoid duplicates.
4. Open a PR. Once merged, it appears in ManhwaRead's in-app directory automatically.

## Build a new source extension

See the developer reference: https://manhwa-read.mciut.fr/docs/extensions

Paperback 0.8 bundles run as-is. There is also a single-file native format.

## Rules

- Links only — do not commit copyrighted content or extension bundles you do not own.
- No malware, trackers, or obfuscated payloads. PRs are reviewed.
