`develop` is based on upstream `staging` as of 23 December 2026 (`b48ed9ad1`, SillyTavern 1.20.1 plus [unreleased changes](https://github.com/SillyTavern/SillyTavern/compare/1.20.1...b48ed9ad1)). `release` is unmodified 1.19.1. The fork does not aim for exact compatibility with upstream. Existing chats, characters, lorebooks, settings and backups keep working.

## Features

* **Service tier:** Auto, Flex, or Priority processing for OpenRouter and NanoGPT (Auto sends nothing). Translated into Simplified/Traditional Chinese, Russian, and French.
* **Google AI Studio & Vertex model providers:** separates **Google AI Studio** and **Google Vertex** in the Model Providers selector for OpenRouter and NanoGPT, and enables both routing options on NanoGPT Gemini models even when NanoGPT's discovery endpoint omits them.
* **Local backends:** llama.cpp and KoboldCpp support under Chat Completion, with their samplers and tokenizers. See [[Local backends]].
* **Chat history limit:** configurable initial page size (compact icon+value control) with a "Load more" button.
* **Chat search (whole-word, syntax, boolean expressions, tags & automatic filters):** single-pass whole-word and multi-word sentence ranking (matching contractions across typographic punctuation, non-spaced scripts, and symbols), structured search filters (`tag:`, `has:tag`, `has:parent`, `is:branch` / `is:checkpoint` / `is:main`, `branch:` / `checkpoint:` / `parent:`, `char:`, `persona:`, `from:`, creation/updated date ranges, `name:`, `messages:`, `-` exclusions), uppercase boolean expressions (`AND`, `OR`, `NOT`, `NOR`, `XOR`, `(...)`, `-(...)`, `NOR(a, b, ...)` with 3-valued short-circuiting and caret-aware syntax chips), per-chat tags stored in `chat_metadata.tags`, bulk tag add/remove/rename/clear across selected or query-matched chats, custom tag colors with automatic contrast, and persistent automatic filters. See [[Chat search]].
* **World Info character filter on mobile:** a button for each selected character, tag, or persona sets it to One of, Required, or Excluded.
* **Enhanced Chat History (experimental):** collapsible branches and checkpoints flattened under root chats with clickable parent lineage, pinned Current chat bar, All Chats / Recent tabs, All / Branches / Checkpoints / Flat filters, Compact toggle, reversible Newest/Oldest sort, and Expand all / Collapse all. Toggle in **User Settings → Enhanced Chat History** (`power_user.enhanced_chat_history`). See [[Enhanced chat history]].
* **Backup options** (`config.yaml`, see [[Chat backups]]):
  * `backups.common.compressOldBackups`: gradually gzip-compress pre-existing chat and settings backups in the background on startup (off by default).
  * `backups.settings.compress`: gzip-compress new settings backups (`.json.gz`), while keeping legacy `.json` snapshots readable and restorable.
  * `backups.chat.compress` & `backups.chat.compressionLevel`: gzip-compress new chat backups (default level `6`, range `1`–`9`), with duplicate detection across up to 5 recent snapshots.
  * `backups.chat.spaceOutOldBackups`: thin older chat backups over time (off by default; exempts safety snapshots).
  * `backups.chat.maxTotalSize`: cap total chat backup size (off by default; exempts safety snapshots).
  * `backups.chat.mergeOldBackups`: deduplicate and merge older chat backups into one slot-clustered file per chat with automatic corruption quarantine and salvage (off by default).
* **Backup safety & Data Maid integration:** sudden-truncation guard (`chat_pre_truncate_` snapshots), protected pre-restore settings snapshots (`settings_<handle>_pre_restore_*`), atomic read-back-verified writes for chat and settings backups, `extract-chat-backups --verify`, and inline text previews for `.json.gz` / `.jsonl.gz` files in Data Maid.

## Changed defaults

* Chat history loads 100 chats initially instead of all (select "All" for upstream behavior), and **Enhanced Chat History** is enabled by default (`power_user.enhanced_chat_history: true`; uncheck in **User Settings** for the classic flat list).
* New chat and settings backups are gzip-compressed (`backups.chat.compress: false` and `backups.settings.compress: false` restore upstream behavior). Chat backups check up to 5 recent snapshots for duplicates (refreshing the matched snapshot's mtime when returning to a recent state; with global limits or safety snapshots, consecutive duplicates only), and identical consecutive settings backups are skipped.
* The backups browser loads 50 backups per page.
* World Info entries with scan depth `0` skip chat messages only; recursed entries, scanned injections (e.g. Author's Note), and additional matching sources still trigger them. No World Info settings or formats changed.
* NanoGPT sends the selected reasoning effort (or the model's nearest supported level) rather than stepping down one level, which may increase reasoning cost and latency.
* Reasoning effort is also sent for Claude 5 / Fable (OpenRouter, and NanoGPT when the model lists levels) and Grok 4.3 / 4.5 / 4.6 / 4.7 (xAI). Select Auto to omit it.
* The server keeps an in-memory chat search index up to 100 MB (`performance.chatSearchIndexCapacity`; set `0` to disable).

## Fixes

* World Info character filter:
  * Entries from older versions that need one of several characters and one of several tags keep that meaning. The tags get a `group`, which upstream ignores.
  * A required character or persona no longer blocks the entry if others are set to One of.
  * `characterFilterNames` and `characterFilterTags` of `/setentryfield` keep an excluding filter excluding.
* Saving or loading a lorebook no longer drops unsaved edits of another one.
* Macros in the additional parameters of a Connection Profile are replaced in background requests too.
* Renaming the open chat no longer drops a save that is still waiting.
* Reloading a chat while its last message is edited no longer blocks Continue.
* Saving a chat no longer counts or deletes backups of other chats with a matching prefix (e.g. "Bob Smith" when saving "Bob").
* `<details>` blocks preserve their open/closed state while streaming.
* Top-bar drawers slide open and closed smoothly across Firefox and Chromium, and pressing Escape twice won't reopen a closing drawer.
* Group members aren't dropped or shown as missing while the character list reloads.
* Triggering the reasoning save button twice no longer overwrites reasoning with `"undefined"`.
* Vector Storage applies the score threshold to chat messages and removes adjacent retrieved messages cleanly without duplicating them in the prompt.
* Fuzzy search clears previous results when switching folders.
* Recent chats scope pinned names per character/group and don't hide other chats if one folder is unreadable.
* Unhandled request errors, damaged sprite archives, and malformed lines during text export no longer crash the server.
* Switching Chat Completion sources keeps the new status check active (from [SillyTavern#6260](https://github.com/SillyTavern/SillyTavern/pull/6260) by [tandede](https://github.com/tandede)).
* Minimum reasoning effort for GPT-5.1 / 5.2 on OpenAI and Azure sends `none` instead of `minimal`.
* Streaming responses now end cleanly if the backend drops the connection instead of hanging.
* Chat search fixes: resolved search index capacity deadlocks, linear-time sentence matching (preventing catastrophic regex backtracking), cache invalidation on same-size saves, whitespace-only queries, and word-boundary / typographic-contraction edge cases.
* Chat & settings backup fixes: atomic temp-file + `fsync` + read-back-verified writes (including shutdown exit flushes), safe atomic settings restore (validating JSON and stripping UTF-8 BOM without unlinking `settings.json` first), per-user settings serialization, deterministic hash-truncation for overly long chat names and user handles, numeric suffixes for same-second collisions, strict handle-prefix isolation (`bob` vs `bob_alt`), automatic quarantine and SHA-256 salvage of damaged merged archives, Data Maid `.tmp` exclusion and locked deletions, pagination edge cases, and invalid-range / corrupted-entry handling in `extract-chat-backups.mjs`.
* Local backends, reasoning effort, and frontend UI fixes: deduplicated local backend parameter handling and fixed async error handling, drawer/extension/Stable Diffusion UI race conditions, group listing, PNG CRC checks, Chat History dragover shaking, post-render chat loader flash, and branch open jumps.

## Taken from upstream

Backported before rebasing onto `staging` (not in 1.19.1):

* Group chats are only looked up in the group chats directory ([SillyTavern#6239](https://github.com/SillyTavern/SillyTavern/pull/6239) by [Wolfsblvt](https://github.com/Wolfsblvt)).
* System prompt migration sanitizes filenames ([SillyTavern#6239](https://github.com/SillyTavern/SillyTavern/pull/6239) by [Wolfsblvt](https://github.com/Wolfsblvt)).
* Private request filter recognizes more private address forms; if enabled, Tailscale/CGNAT backends need `100.64.0.0/10` in `privateAddressWhitelist.allowedRanges` ([SillyTavern#6240](https://github.com/SillyTavern/SillyTavern/pull/6240) by [Wolfsblvt](https://github.com/Wolfsblvt)).
* External media filter covers additional CSS, attribute, and SVG references ([SillyTavern#6241](https://github.com/SillyTavern/SillyTavern/pull/6241) by [Wolfsblvt](https://github.com/Wolfsblvt)).
* Blurred panels keep transparency in Firefox 157+ ([SillyTavern#6104](https://github.com/SillyTavern/SillyTavern/pull/6104) by [Yueliup](https://github.com/Yueliup)).

## Dependencies

* Updated packages with known vulnerabilities (`npm install` after updating).
* Upgraded `simple-git` to v4, which no longer forwards env vars like `GIT_ASKPASS` or `GIT_SSH_COMMAND` to Git (relevant for private extensions).

## Performance

* **Chat history:** disk-persisted chat summary cache (`data/_cache/chats/chat-info-cache.json`), in-memory search index, progressive initial load, windowed tree rendering for 5,000+ chats, in-place rename/delete without full reload, and smoother scrolling.
* **Recent chats and groups:** faster directory scanning and group chat lookup.
* **Chat & settings backups:** async I/O (only pre-overwrite chat snapshots are awaited), queued chat write coalescing, incremental deduplicated-line pool updates and streaming gzip/gunzip verification for merged archives, early-stop streaming reads, slot-clustered line ordering (smaller archives and faster compression while staying Format v1 compatible), and monotonic-clock autosave throttling for settings.
* **Streaming & rendering:** finished reasoning isn't re-rendered every chunk; faster markdown scanning and message formatting.
* **World Info:** reuses scanned text across keys/entries; faster entry and persona search filtering.
* **Token counting:** count-only responses skip returning token chunks; token cache only writes when dirty.
* **Character cards:** in-memory cache for disk-cached cards and faster PNG chunk writes.
* **Startup & UI:** doesn't block on image generation options, preloads extension assets, and raises jQuery's selector cache.

See the [disclaimer](https://github.com/tsunamic685/SillyTavern#disclaimer) before using this fork.
