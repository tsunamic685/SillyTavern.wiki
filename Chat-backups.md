Chat and settings backups are gzip-compressed by default, written atomically with read-back verification, and support optional merging and gradual compression of older backups.

## Configuration (`config.yaml`)

| Option | Default | Description |
| --- | --- | --- |
| `backups.common.compressOldBackups` | `false` | Gradually gzip-compress pre-existing chat and settings backups after startup. |
| `backups.settings.compress` | `true` | Gzip-compress new settings backups (`.json.gz`). Legacy `.json` snapshots remain readable and restorable. |
| `backups.chat.compress` | `true` | Gzip-compress new chat backups (`.jsonl.gz`). |
| `backups.chat.compressionLevel` | `6` | Gzip compression level for chat backups (`1` = fastest, `9` = smallest; shutdown flushes cap at `6`). |
| `backups.chat.spaceOutOldBackups` | `false` | Keep the 10 most recent backups per chat, then thin older ones to hourly (1 day), daily (1 month), and weekly. |
| `backups.chat.maxTotalSize` | `0` | Cap total chat backup size per user (e.g. `'5gb'`), keeping the most recent (`0` = no limit). |
| `backups.chat.mergeOldBackups` | `false` | Deduplicate and merge older chat backups (beyond the 5 most recent) into one file per chat. |

## Chat backup behavior & safety

* **Compression & duplicate detection:** New chat backups write `.jsonl.gz` files (set `backups.chat.compress: false` for uncompressed `.jsonl`). Duplicate detection works with or without compression across up to 5 recent snapshots; returning to a recent snapshot refreshes its modification time while keeping its filename. When global limits (`maxTotalBackups` / `maxTotalSize`) are active, or for safety snapshots, only consecutive duplicates are skipped.
* **Durable writes & coalescing:** Chat backups are written asynchronously (only pre-overwrite snapshots are awaited) via random temporary files with `fsync`, read-back/gunzip verification, atomic rename, and parent-directory sync — including on synchronous shutdown exit flushes. Rapid saves to the same conversation coalesce safely without dropping truncation baselines or reordering deletes and merges.
* **Filename & collision safety:** Distinct backups saved in the same second receive numeric suffixes (`_01`, `_02`, …) with locale-independent numeric sorting instead of overwriting each other. Overly long chat names are deterministically hash-truncated so writes and merges don't fail with `ENAMETOOLONG` (existing short ASCII keys stay unchanged).
* **Protected safety snapshots:**
  * `chat_pre_overwrite_*`: captured before overwriting a chat.
  * `chat_pre_truncate_*`: sudden-truncation guard — when a chat with at least 10 lines loses 50% or more of its lines under the same chat identity (`chat_metadata.integrity` or `create_date`), or is wiped to 0 lines, the previous backup is preserved without false positives when switching chats of the same character.
  * Both safety prefixes are exempt from `maxTotalBackups`, `maxTotalSize`, and `spaceOutOldBackups` eviction/thinning, and are never coalesced.

## Settings backups

* **Compression & deduplication:** New settings snapshots write asynchronously as `settings_<handle>_YYYYMMDD-HHMMSS.json.gz` (`backups.settings.compress: true`), skipping identical consecutive backups. Existing `.json` snapshots remain transparently listable, readable, deduplicated, and restorable.
* **Safe atomic restore:** Restoring a snapshot verifies ownership, decompresses `.gz`, validates a non-null JSON object (stripping any leading UTF-8 BOM), automatically saves a protected `settings_<handle>_pre_restore_YYYYMMDD-HHMMSS.json[.gz]` snapshot of the live `settings.json` (kept in its own retention class with at least 1 retained), and atomically replaces `settings.json` without unlinking it first.
* **Isolation & Data Maid:** Settings saves, snapshots, restores, and Data Maid deletions are serialized per user, with strict handle-prefix isolation (e.g. `bob` vs `bob_alt`) and UTF-8-safe hash-truncation for long handles. In Data Maid, **View** previews `.json.gz` and `.jsonl.gz` backups inline as readable text while **Download** keeps the raw `.gz` archive; active `.tmp` files are excluded.

## Gradually compressing existing backups

Set `backups.common.compressOldBackups: true` in `config.yaml` and restart the server to compress pre-existing uncompressed chat and settings backups (including safety snapshots) from before the current server run.

* Starts after the 30-second startup delay, leftover temp cleanup, and any `mergeOldBackups` pass.
* Walks each backup directory incrementally, streaming one file at a time with a 1-second pause between attempts and logging progress every 1,000 conversions.
* Preserves modification times and permissions, verifies the synced temporary `.gz` against a SHA-256 hash of the original, publishes it with a no-overwrite hard link, and rechecks file identity before removing the original. Requires hard-link support (filesystems without it leave originals untouched).
* Works independently of `backups.chat.compress` and `backups.settings.compress`, skips chat backups when `backups.chat.enabled: false`, stops cleanly on shutdown, and resumes scanning on the next enabled startup (recovering any interrupted publications before startup retention runs).
* Recently listed plain filenames remain readable and restorable for the last 4,096 conversions in the current process (deletes use exact filenames).

## Merging old chat backups

Set `backups.chat.mergeOldBackups: true` in `config.yaml` and restart the server (off by default because it rewrites existing backups).

* The 5 most recent backups per chat remain standalone files. Older ones merge into `merged-chat_*.jsonl.gz` (Format v1), storing identical lines once.
* Unique line versions are clustered by logical message slot so edited headers and swiped/edited messages sit adjacent inside gzip's window, reducing archive size and speeding up compression while staying 100% Format v1 compatible.
* Existing backups start merging ~30 seconds after startup. Merge updates operate incrementally on the deduplicated line pool using streaming gzip/gunzip and SHA-256 verification.
* Standalone backups are only deleted after the merged file is read back and verified; unreadable standalone backups are left untouched.
* **Self-healing & quarantine:** Intact SHA-256-verified backups can still be viewed and restored directly from a partially damaged or truncated merged archive. If genuine stream, format, or checksum corruption is detected during a merge (never on OS I/O errors or unsupported newer format versions `version > 1`), the damaged file is quarantined as `corrupt-merged-*.jsonl.gz` (surfaced in Data Maid), all verified entries are salvaged into a healthy rebuilt archive, and future merges continue unblocked.
* Merged backups remain viewable, restorable, deletable, and counted toward backup limits.
* Turning the option off stops new merges while keeping existing merged backups readable.

Test on a copy of `data` first — a corrupted merged file can affect multiple older backups for that chat.

## Verifying and switching back to the original SillyTavern

Upstream SillyTavern can't read compressed or merged backups. Extract them first:

1. Stop SillyTavern.
2. Run `extract-chat-backups.sh` (or `extract-chat-backups.bat` on Windows), passing your `data` path if it's not `./data`, to extract chat backups.
3. If you have compressed settings backups (`settings_*.json.gz` in `data/<user>/backups/`), decompress them with a standard gzip tool (e.g. `gzip -d data/*/backups/settings_*.json.gz`) — upstream lists all `settings_<handle>_*` files and would copy raw `.gz` bytes if restored.
4. Switch back to upstream SillyTavern.

`extract-chat-backups` reports required disk space and prompts before deleting compressed chat backup files after extraction.

| Option | Description |
| --- | --- |
| `--dry-run` | Show what would be extracted without modifying files |
| `--verify` | Verify all compressed and merged chat backups without extracting or modifying files (fails on truncated gzip trailers or damaged entries, and reports quarantined `corrupt-merged-*` files) |
| `--keep` | Keep compressed files (note: upstream counts both copies against backup limits) |
| `--yes` | Skip confirmation prompt |

If you already switched, download [`extract-chat-backups.mjs`](https://github.com/tsunamic685/SillyTavern/blob/develop/extract-chat-backups.mjs) and run `node extract-chat-backups.mjs <data folder>` (Node.js only, no dependencies).

Individual `.jsonl.gz` and `.json.gz` files can be opened with any gzip tool; merged chat backup files store their backup index on line 1.

## Archiving the data folder

* Use a fast archive compression level — backups are already compressed.
* `data/_webpack`, `data/_cache`, and user `thumbnails` folders can be excluded (they regenerate automatically).
