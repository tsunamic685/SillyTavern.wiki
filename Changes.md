`develop` is based on upstream `staging` as of 11 December 2026 (`1bcdeee8f`, SillyTavern 1.19.1 plus [unreleased changes](https://github.com/SillyTavern/SillyTavern/compare/1.19.1...1bcdeee8f)). `release` is unmodified 1.19.1.

## Features

* **Service tier:** Auto, Flex, or Priority processing for OpenRouter and NanoGPT (Auto sends nothing). Translated into Simplified/Traditional Chinese, Russian, and French.
* **Google AI Studio & Vertex model providers:** separates **Google AI Studio** and **Google Vertex** in the Model Providers selector for OpenRouter and NanoGPT, and enables both routing options on NanoGPT Gemini models even when NanoGPT's discovery endpoint omits them.
* **Local backends:** llama.cpp and KoboldCpp support under Chat Completion, with their samplers and tokenizers. See [[Local backends]].
* **Chat history limit:** configurable initial page size with a "Load more" button.
* **Chat search syntax, whole-word ranking, chat tags, bulk tagging & automatic filters:** single-pass whole-word and multi-word sentence ranking (matching contractions across typographic punctuation, non-spaced scripts, and symbols), structured search filters (`tag:`, `has:tag`, `char:`, `persona:`, `from:`, creation/updated date ranges, `name:`, `messages:`, `-` exclusions), per-chat tags stored in `chat_metadata.tags`, bulk tag add/remove/rename/clear across selected or query-matched chats, custom tag colors with automatic contrast, and persistent automatic filters. See [[Chat search]].
* **Chat backup options** (`config.yaml`):
  * `backups.chat.compress`: gzip-compress new backups.
  * `backups.chat.spaceOutOldBackups`: thin older backups over time (off by default).
  * `backups.chat.maxTotalSize`: cap total chat backup size (off by default).
  * `backups.chat.mergeOldBackups`: deduplicate and merge older backups into one file per chat (off by default). See [[Chat backups]].

## Changed defaults

* Chat history loads 100 chats initially instead of all (select "All" for upstream behavior).
* New chat backups are gzip-compressed (`backups.chat.compress: false` restores upstream behavior), and identical consecutive backups are skipped.
* The backups browser loads 50 backups per page.
* World Info entries with scan depth `0` skip chat messages only; recursed entries, scanned injections (e.g. Author's Note), and additional matching sources still trigger them. No World Info settings or formats changed.
* NanoGPT sends the selected reasoning effort (or the model's nearest supported level) rather than stepping down one level, which may increase reasoning cost and latency.
* Reasoning effort is also sent for Claude 5 / Fable (OpenRouter, and NanoGPT when the model lists levels) and Grok 4.3 / 4.5 / 4.6 / 4.7 (xAI). Select Auto to omit it.
* The server keeps an in-memory chat search index up to 100 MB (`performance.chatSearchIndexCapacity`; set `0` to disable).

## Fixes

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
* Chat backup fixes: resolved concurrent merging/writing races, clean shutdown flushing, pagination edge cases, and invalid-range / corrupted-entry handling in `extract-chat-backups.mjs`.
* Local backends, reasoning effort, and frontend UI fixes: deduplicated local backend parameter handling and fixed async error handling, drawer/extension/Stable Diffusion UI race conditions, group listing, and PNG CRC checks.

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

* **Chat history:** cached summaries, search index, progressive initial load, and smoother scrolling.
* **Recent chats and groups:** faster directory scanning and group chat lookup.
* **Chat backups:** written asynchronously (only pre-overwrite snapshots are awaited).
* **Streaming & rendering:** finished reasoning isn't re-rendered every chunk; faster markdown scanning and message formatting.
* **World Info:** reuses scanned text across keys/entries; faster entry and persona search filtering.
* **Token counting:** count-only responses skip returning token chunks; token cache only writes when dirty.
* **Character cards:** in-memory cache for disk-cached cards and faster PNG chunk writes.
* **Startup & UI:** doesn't block on image generation options, preloads extension assets, and raises jQuery's selector cache.

See the [disclaimer](https://github.com/tsunamic685/SillyTavern#disclaimer) before using this fork.
