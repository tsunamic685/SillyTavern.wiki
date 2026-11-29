Chat backups are compressed with gzip by default. They can also be merged, which makes them smaller and the data folder faster to archive.

## Merging old backups

Set `backups.chat.mergeOldBackups` to `true` in `config.yaml` and restart the server. It's off by default, because it changes existing backups.

* The 5 most recent backups of each chat stay separate files. Older ones are merged into one file per chat (`merged-chat_*.jsonl.gz`), in which messages that are the same are only stored once.
* Existing backups are merged about 30 seconds after the server started.
* A backup is only deleted after the merged file was read again and its contents are the same. Backups that can't be merged are kept.
* Merged backups are still shown in the list of chat backups, and can be viewed, restored and deleted. They count toward the limits of backups.
* If the option is turned off again, merged backups can still be used, but no more backups are merged.

Try it with a copy of your `data` folder first. If a merged file gets damaged, several old backups of that chat may be lost.

## Switching back to the original SillyTavern

The original SillyTavern can't read compressed or merged backups. Extract them first:

1. Stop SillyTavern.
2. Run `extract-chat-backups.sh`, or `extract-chat-backups.bat` on Windows. Add the path of the data folder if it isn't `data` in the SillyTavern folder.
3. Switch to the original SillyTavern.

The script shows how much space is needed and asks before it extracts anything. Afterwards, the compressed files are deleted.

| Option | Description |
| --- | --- |
| `--dry-run` | Only show what would be done |
| `--keep` | Keep the compressed files. The original SillyTavern counts both files when it deletes old backups, so it would keep fewer of them. |
| `--yes` | Don't ask before extracting |

If you already switched, download [`extract-chat-backups.mjs`](https://github.com/tsunamic685/SillyTavern/blob/develop/extract-chat-backups.mjs) and run it with `node extract-chat-backups.mjs <data folder>`. It only needs Node.js.

To only view a single backup, any tool that supports gzip can decompress it. The first line of merged files is a list of the backups.

## Archiving the data folder

* Compressed files can't be compressed much more, so a fast compression level saves time.
* `data/_webpack`, `data/_cache` and the `thumbnails` folders of users can be left out, as they are created again.
