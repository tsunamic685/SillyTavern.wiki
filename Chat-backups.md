Chat backups are gzip-compressed by default and can optionally be merged to save disk space and speed up archiving.

## Merging old backups

Set `backups.chat.mergeOldBackups: true` in `config.yaml` and restart the server (off by default because it rewrites existing backups).

* The 5 most recent backups per chat remain standalone files. Older ones merge into `merged-chat_*.jsonl.gz`, storing identical lines once.
* Existing backups start merging ~30 seconds after startup.
* Standalone backups are only deleted after the merged file is read back and verified; unreadable backups are left untouched.
* Merged backups remain viewable, restorable, deletable, and counted toward backup limits.
* Turning the option off stops new merges while keeping existing merged backups readable.

Test on a copy of `data` first — a corrupted merged file can affect multiple older backups for that chat.

## Switching back to the original SillyTavern

Upstream SillyTavern can't read compressed or merged backups. Extract them first:

1. Stop SillyTavern.
2. Run `extract-chat-backups.sh` (or `extract-chat-backups.bat` on Windows), passing your `data` path if it's not `./data`.
3. Switch back to upstream SillyTavern.

The script reports required disk space and prompts before deleting compressed files after extraction.

| Option | Description |
| --- | --- |
| `--dry-run` | Show what would be extracted without modifying files |
| `--keep` | Keep compressed files (note: upstream counts both copies against backup limits) |
| `--yes` | Skip confirmation prompt |

If you already switched, download [`extract-chat-backups.mjs`](https://github.com/tsunamic685/SillyTavern/blob/develop/extract-chat-backups.mjs) and run `node extract-chat-backups.mjs <data folder>` (Node.js only, no dependencies).

Individual `.jsonl.gz` files can be opened with any gzip tool; merged files store their backup index on line 1.

## Archiving the data folder

* Use a fast archive compression level — backups are already compressed.
* `data/_webpack`, `data/_cache`, and user `thumbnails` folders can be excluded (they regenerate automatically).
