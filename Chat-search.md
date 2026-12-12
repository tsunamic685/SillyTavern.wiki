Chat history search in **Manage Chat Files** supports whole-word and sentence ranking, structured search syntax (characters, personas, speakers, dates, tags, branches/checkpoints, filenames, message counts, and exclusions), uppercase boolean expressions (`AND`, `OR`, `NOT`, `NOR`, `XOR`, grouping), per-chat tags with bulk editing and custom colors, and persistent automatic filters.

Open **Manage Chat Files** from any character or group chat menu, type in the search bar, or use the toolbar buttons next to the search bar:
* **Search syntax help** (`🎛️`): opens the interactive syntax reference panel (click any chip to insert it at the current caret position).
* **Bulk edit tags & colors** (`🏷️`): opens the mass tag editor and tag color/library manager.
* **Automatic filters** (`🔽`): opens saved persistent filters that automatically apply whenever you open **Manage Chat Files**.

---

## Plain-text, whole-word, and sentence search

Queries without recognized syntax operators run directly through the ranked text matcher across both **message contents** and **chat filenames** (headers, swipes, and hidden metadata like `extra.memory` are not matched as message text).

### Ranking tiers

Matches are ranked in a single pass and filtered to the highest tier found in any chat's messages (so lower-precision substring noise does not drown out exact hits):

* **Single words** (ranks 1–3):
  1. Whole-word match (rank 3) — e.g. `king` matches `"The king sat."`
  2. Word-start prefix (rank 2) — e.g. `kingd` matches `"The kingdom fell."` while typing
  3. Substring fallback (rank 1) — e.g. `alking` matches `"walking"` when no stronger match exists
* **Contractions & hyphenated terms** (ranks 1–3):
  * Single tokens with internal punctuation (e.g. `don't`, `O'Brien`, `well-known`) match across typographic equivalents like curly apostrophes (`don’t`) and en/em dashes (`well–known`).
* **Multi-word sentences** (ranks 1–5):
  1. Whole-word phrase in order within a single message, ignoring markdown/punctuation/line breaks (rank 5)
  2. Prefix-end phrase in order, useful while typing the last word (rank 4)
  3. All words as whole words in the same message, any order (rank 3)
  4. All words as word starts in the same message, any order (rank 2)
  5. All words as substrings in the same message, any order (rank 1)
* **Non-spaced scripts & symbols**:
  * CJK, Thai, Lao, Khmer, and Myanmar text matches without requiring space boundaries.
  * Symbols (`c++`, `c#`, `$100`, `❤️`) are preserved when present in the query and skipped like markup when omitted.

---

## Search syntax reference

Combine any number of filters with free text. By default, **all** filters and text terms in a query are combined with logical **AND** (every filter must match). Filter keys are case-insensitive.

| Filter | Aliases | What it matches | Examples |
| --- | --- | --- | --- |
| `tag:<name>` | `tags:` | Chats with a matching tag (word-start match) | `tag:fav`, `tag:"Boss Fight"` |
| `tag:=<name>` | `tags:=` | Chats with an **exact** tag match (case-insensitive) | `tag:=SFW`, `tag:="Act 1"` |
| `has:tag` | `has:tags` | Chats that have at least one tag (`-has:tag` for untagged) | `has:tag`, `-has:tag` |
| `has:parent` | — | Chats that have a parent chat (`chat_metadata.main_chat`) | `has:parent`, `-has:parent` |
| `is:branch` | `is:checkpoint`, `is:bookmark` | Branch or checkpoint chats (`is:main` / `is:root` or `-is:branch` for root chats) | `is:branch`, `is:main`, `-is:branch` |
| `branch:<chat>` | `checkpoint:`, `parent:` | Branches/checkpoints of a matching parent chat (`branch:=<chat>` for exact; `branch:true`/`false` aliases `is:branch`/`is:main`) | `branch:"Main Story"`, `parent:=Act1` |
| `char:<name>` | `character:` | Chats containing a non-user character by name or avatar | `char:Seraphina`, `char:"Elara Vance"` |
| `persona:<name>` | — | Chats using a persona (locked persona, user messages, or header) | `persona:Arthur`, `persona:"Sir Arthur"` |
| `from:<name>` | `speaker:` | Chats with a speaker; scopes free-text search to that speaker's messages | `from:Alice dragon`, `speaker:System` |
| `after:<date>` | — | Chats created strictly after `<date>` (or within relative duration) | `after:2025-05-01`, `after:7d` |
| `since:<date>` | — | Chats created on or after the start of `<date>` | `since:2025-05-01` |
| `before:<date>` | — | Chats created strictly before `<date>` | `before:2025-06-01`, `before:30d` |
| `on:<date>` | `during:` | Chats created on `<date>` or within a date range | `on:2025-05-10`, `during:2025-05`, `on:today` |
| `created:<expr>` | — | Creation date, comparator (`>`, `>=`, `<`, `<=`), or range (`A..B`) | `created:2025-01..2025-06`, `created:>=2025-05-01` |
| `updated:<expr>` | `modified:` | Last message / modified date, comparator, or range | `updated:7d`, `updated:2025-06` |
| `updated-after:<date>` | — | Chats whose last message is after `<date>` | `updated-after:2025-05-01` |
| `updated-before:<date>` | — | Chats whose last message is before `<date>` | `updated-before:2025-01-01` |
| `name:<text>` | `title:` | Chat filename/title only (substring, case-insensitive) | `name:forest`, `title:"Act 1"` |
| `messages:<expr>` | `msgs:` | Message count (`N`, `>N`, `>=N`, `<N`, `<=N`, `N..M`, `N..`, `..M`) | `messages:>50`, `msgs:10..50`, `messages:0` |
| `-<filter>` | — | Negates any filter above | `-char:Bob`, `-persona:Lyra`, `-tag:archive` |
| `-<term>` / `-"<phrase>"` | — | Excludes chats containing the whole word or phrase (in messages or name) | `-king`, `-"bad ending"` |

---

## Filter semantics in detail

### Characters, personas, and speakers

* **`char:` / `character:`** checks:
  * Non-user messages (`is_user: false`) by `name`, `original_avatar`, and `force_avatar` (`/thumbnail?type=avatar&file=...` or `characters/...`).
  * Hidden character messages (`is_system: true` without system metadata) are still counted as character messages.
  * Pure system notes (`is_system: true` with `extra.type`, `extra.isSmallSys`, or the default system avatar `img/five.png`) are skipped by `char:`, but can still be matched with `from:System`.
  * Legacy header `character_name` (when present and not `"unused"`).
* **`persona:`** checks:
  * Locked chat persona (`chat_metadata.persona` in the chat header), resolved dynamically against `power_user.personas` (persona display name) and `power_user.persona_descriptions` (persona title) in the user's `settings.json` — so `persona:"Sir Arthur"` finds locked chats even if the chat only has a greeting and zero user messages yet.
  * User messages (`is_user: true`) by `name`, `original_avatar`, and `force_avatar` (`/thumbnail?type=persona&file=...` or `User Avatars/...`), also resolved via `settings.json`.
  * Legacy header `user_name` (when present and not `"unused"`).
* **`char:` and `persona:` are chat-level filters.** Combining `persona:"Sir Arthur" dragon` finds chats where you played Sir Arthur and **any** message (or the chat filename) mentions `dragon`. Combining `char:Alice char:Bob` in a group chat finds chats where both Alice and Bob participated.
* **`from:` / `speaker:` scopes text to that speaker.**
  * Alone (`from:Alice`): matches any chat where Alice sent at least one message (character, user, or system).
  * Combined with text (`from:Alice dragon`): matches only chats where **Alice's own message** matches `dragon` (chat filenames do not satisfy `from:` text queries).
  * Multiple positive `from:` filters with text (`from:Alice from:Bob dragon`): requires both Alice and Bob to have spoken in the chat, and at least one of their messages to match `dragon`.
* **Word-start matching & avatars:**
  * `tag:`, `char:`, `persona:`, and `from:` use Unicode word-start matching (matching at index 0 or after any non-letter/non-number such as spaces, `_`, or `-`). This prevents mid-word false positives like `tag:sfw` matching `"NSFW"`, `char:Ren` matching `"Serena"`, or `persona:Al` matching `"Paladin"`, while still matching `"Boss Fight"` via `tag:fight`, `"Elara Vance"` via `char:Vance`, and `"bob_warrior.png"` via `char:warrior`.
  * Image extensions (`.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.avif`) are stripped from avatar stems so searching `char:png` does not match every `.png` avatar, while exact filenames like `char:alice_card.png` still match.
  * Non-spaced scripts (CJK, Thai, etc.) match anywhere inside the tag/name.

### Dates, ranges, and timezones

* **How chat dates are determined:**
  * **Creation date** (`after:`, `since:`, `before:`, `on:`, `during:`, `created:`): uses `header.create_date` → first message's `send_date` → file timestamp fallback (`min(birthtimeMs, mtimeMs)` when `birthtimeMs > 0`, otherwise `mtimeMs`).
  * **Updated date** (`updated:`, `modified:`, `updated-after:`, `updated-before:`): uses the last message's `send_date` → file `mtimeMs`.
  * Stored timestamps in Unix ms, ISO 8601, SillyTavern humanized dates (`2024-07-12@01h31m37s123ms` / `2024-6-5 @14h 56m 50s 682ms`), and legacy meridiem dates (`June 19, 2023 2:20pm`) are all parsed automatically.
* **Supported date formats:**

| Format | Example | Interpreted span |
| --- | --- | --- |
| Year | `2025` | `2025-01-01 00:00:00` – `2025-12-31 23:59:59.999` |
| Year-Month | `2025-05` or `2025/05` | All of May 2025 |
| Date | `2025-05-10` or `2025/05/10` | That full calendar day |
| Date & time | `2025-05-10T14:30`, `2025-05-10T14:30:00Z`, `"2025-05-10 14:30+02:00"` | Minute / second / ms precision |
| Keywords | `today`, `yesterday` | Full local calendar day |
| Relative duration | `12h`, `7d`, `2w`, `3m`, `1y` | Instant `N` hours/days/weeks/months/years ago |

* **Boundary rules:**
  * `before:D`, `on:D`, and `after:D` partition time with no overlap or gaps:
    * `before:2025-05-10` → strictly before May 10 (`< 2025-05-10 00:00`)
    * `on:2025-05-10` / `created:2025-05-10` → during May 10 (`[May 10 00:00, May 11 00:00)`)
    * `after:2025-05-10` → strictly after May 10 (`>= 2025-05-11 00:00`)
    * `since:2025-05-10` → inclusive from May 10 (`>= 2025-05-10 00:00`)
  * For relative durations (`7d`, `30d`, etc.), `after:7d` / `since:7d` / `created:7d` / `updated:7d` match chats **within the last 7 days**, while `before:7d` matches chats **older than 7 days**.
  * Ranges (`created:A..B`, `updated:A..B`, `on:A..B`) are inclusive of both endpoints (`A..` for open end, `..B` for open start). Comparators `>`, `>=`, `<`, `<=` are also supported on `created:`, `updated:`, and `on:`.
* **Timezones:** The web UI sends the browser's `tz_offset` (`new Date().getTimezoneOffset()`) so calendar days match your local clock even when SillyTavern runs on a remote server in another timezone. Explicit timezone suffixes (`Z`, `+02:00`) override `tz_offset`. Direct API calls without `tz_offset` default to UTC.

### Quoting, escaping, exclusions, and typing behavior

* **Spaces in values:** Wrap values in double or single quotes: `persona:"Sir Arthur"`, `char:'Elara Vance'`, `tag:"Boss Fight"`. Escape quotes inside with `\"`, `\'`, or `\\`.
* **Literal text that looks like a filter:** Wrap it in double quotes (e.g. `"char:Alice"`, `"after:2025-01-01"`) to search for it as literal text instead of a filter.
* **Unrecognized `key:value` tokens:** Unknown prefixes (e.g. `12:30`, `https://example.com`, `chapter:1`) are left untouched as plain text.
* **Negated text (`-term`, `-"phrase"`):** Uses whole-word / whole-phrase matching so `-king` excludes `"The king sat"` without excluding `"looking"` or `"kingdom"`, and `-"bad ending"` excludes `"a bad ending"` without excluding `"bad"` and `"ending"` in separate sentences. Also excludes chats whose filename contains the excluded word/phrase.
* **Incomplete vs invalid filters:**
  * In flat syntax mode, a trailing empty filter while typing (e.g. `persona:Arthur after:`) is ignored so existing results stay visible until you type a value.
  * Malformed date, `has:`, `is:`, or message-count values (e.g. `after:2025-02-30`, `messages:abc`, `has:unknown`), or malformed boolean expressions (unbalanced parentheses, missing operands, empty `NOR()`, empty filters inside expressions), return zero results rather than silently matching all chats.

---

## Boolean expressions & grouping

Combine filters and text clauses using uppercase boolean operators and grouping parentheses:

| Syntax | Meaning | Example |
| --- | --- | --- |
| `A AND B` | Both `A` and `B` must match (cross-message for text leaves) | `dragon AND castle` |
| `A OR B` | Either `A` or `B` matches | `tag:Favorite OR name:"Checkpoint #1"` |
| `NOT A` / `-(...)` | Negates a filter, text term, or grouped expression | `NOT tag:Archive`, `-(tag:Draft OR tag:Archive)` |
| `A NOR B` / `NOR(a, b, ...)` | Neither/none of the clauses match (`!(a \|\| b \|\| ...)`) | `NOR(tag:Draft, tag:Archive)`, `tag:Draft NOR (tag:Archive OR tag:SFW)` |
| `A XOR B` | Exactly one of `A` or `B` matches | `char:Alice XOR char:Bob` |
| `(...)` | Groups subexpressions to control precedence | `(char:Alice OR char:Bob) AND NOT tag:Archive` |

* **Precedence (highest to lowest):** `(...)` / `NOR(...)` / atoms > `NOT` / `-` > `AND` (explicit or implicit) > `XOR` > `OR` / `NOR`. Unparenthesized `A NOR B NOR C` chains flatten to `!(A || B || C)`, while explicitly grouped `(A NOR B) NOR C` and `NOR(A, B) NOR C` preserve non-associativity (`!(!(A || B) || C)`).
* **Natural-language safety:** Operators are strictly uppercase. Lowercase queries and casual parentheticals (`the king and queen`, `to be or not to be`, `neither here nor there`, `Alice (laughing)`, `hello :)`) stay verbatim plain text, and double-quoted `"OR"` / `"NOT"` search literally.
* **Cross-message `AND` vs same-message phrases:** Explicit `dragon AND castle` (or separately grouped `(dragon) (castle)`) matches when `dragon` and `castle` appear in different messages of the same chat, while adjacent `dragon castle` still requires both in the same message.
* **Strict negation & ranking:** Text under `NOT` / `NOR` uses whole-word/whole-phrase matching (so `NOT king` does not exclude `"kingdom"`). Positive text matches use a 3-tier scale (whole-word/whole-phrase, word-start prefix, substring), and metadata-only matches (`tag:`, `NOT`, `NOR`) stay at the top tier without suppressing text `OR` siblings.
* **`from:` speaker scoping:** Propagates cleanly across `AND` siblings (including nested `AND`, saved filters, and negated `AND` groups), e.g. `from:Alice AND (dragon OR wyvern)`, `(from:Alice OR from:Bob) AND forest`, `(from:Alice AND tag:Archive) AND king`, and `NOT (from:Alice AND forest)`.
* **Syntax chips:** Clicking `( ... )` or `NOR(a, b)` places the caret inside the parentheses, and subsequent chip clicks insert at the current caret position.
* **Bulk tagging & automatic filters:** Boolean expressions work in `POST /api/chats/tags/bulk`, and persistent automatic filters automatically wrap boolean fragments in `(...)` when combined with the live search bar so operator precedence never leaks across filter boundaries.

---

## Example queries

```text
# Chats with persona Sir Arthur created in the first half of 2025 mentioning "dragon"
persona:"Sir Arthur" created:2025-01-01..2025-06-30 dragon

# Group chats where Alice and Bob spoke, without Charlie
char:Alice char:Bob -char:Charlie

# Chats where Seraphina specifically said "forest" (not the user)
from:Seraphina forest

# Long chats updated in the last week that aren't tagged Archive
messages:>50 updated:7d -tag:Archive

# Untagged chats created more than 30 days ago (cleanup)
-has:tag before:30d

# Exact tag match (won't pull in "Act 10")
tag:="Act 1"

# Empty chats or short test chats
messages:0
messages:<=3 -tag:Favorite

# Exclude a phrase while keeping a specific title
name:"Forest Arc" -"bad ending"

# Boolean expressions with grouping, NOR, XOR, and cross-message AND
(char:Alice OR char:Bob) AND NOT tag:Archive
persona:"Sir Arthur" AND (dragon OR wyvern)
NOR(tag:Draft, tag:Archive) AND is:branch
dragon AND castle
from:Alice AND (dragon OR king)
```

---

## Chat tags

Users can create, assign, remove, and search tags on both **character chats** and **group chats** directly inside **Manage Chat Files**.

### Managing tags in the UI

1. Open **Manage Chat Files** and click the **Manage chat tags** (`🏷️`) icon on any chat row.
2. Type a tag name in **Create or add tag…** and press `Enter` (or click **Add**) to create and attach it.
3. Previously created or seen tags appear below the input as clickable **`+ Tag`** suggestions (filtered live as you type). Click a suggestion to attach it in one click.
4. Attached tags render as pills on the chat row:
   * **Click a tag name** to filter the chat list by that exact tag (`tag:=<name>` or `tag:="<name>"`).
   * **Click `×`** on a pill to remove the tag from that chat.
5. Press `Escape` or click the tags icon again to close the inline editor.

### How tags are stored

* Tags are saved inside each chat `.jsonl` file's header line under `chat_metadata.tags` (e.g. `{"chat_metadata":{"tags":["Favorite","Forest Arc"],...}}`).
* Updating tags rewrites only line 0 atomically (`write-file-atomic`) without touching any message lines or other metadata (`integrity`, `persona`, `create_date`, etc.). When editing the currently open chat, pending changes are flushed first and in-memory `chat_metadata.tags` is kept in sync.
* Because tags live inside the chat file itself, they automatically survive renames, JSONL exports/imports, and chat backups. Upstream SillyTavern safely ignores `chat_metadata.tags` if you ever switch back.
* Tag normalization: trims whitespace, collapses internal whitespace, strips control characters, deduplicates case-insensitively (preserving first-seen casing), caps tags at 64 characters, and caps each chat at 100 tags. Removing all tags omits `chat_metadata.tags` from the header.
* Reusable tag suggestions are cached in `accountStorage` (`chat_tags_library`) and automatically merged with tags seen on loaded chats.
* Branches and checkpoints created from a chat inherit its `chat_metadata.tags` at creation time and stay independent afterward.

### Bulk editing tags

Click the **Bulk edit tags & colors** (`🏷️`) button next to the search bar to edit tags across multiple chats at once.

1. **Choose which chats to target:**
   * **Selected chats:** enables checkboxes on each chat row, with **Select visible**, **Invert**, and **Clear** helpers.
   * **All matching current search:** targets every chat matching the active search bar + automatic filters (even beyond the currently displayed page).
   * **Matching query / title:** targets chats matching any search-syntax query (for example `title:"Act 1"`, `persona:Arthur`, `before:30d`, or `-has:tag`).
   * **All chats for this character / group:** targets every chat in the current character or group scope.
2. **Choose an action:**
   * **Add tags** (accepts comma-separated tags, e.g. `SFW, Act 1`)
   * **Remove tags** (comma-separated)
   * **Rename tag** (renames one tag to another across matched chats; preserves the tag's custom color)
   * **Clear all tags** (removes all tags from matched chats)
3. **Preview & confirmation:** Click **Preview** to run a dry-run (`dry_run: true`) and see how many chats match and would change before applying. Applying changes always previews first and asks for confirmation.

### Tag colors & library management

Switch to the **Tag Colors & Library** tab inside the bulk panel to manage tag appearance and suggestions:

* Pick a custom background color for any tag using the color picker or preset swatches (saved in `accountStorage` under `chat_tag_styles`), or reset to the default theme color.
* Text color is chosen automatically for WCAG contrast against the selected background color.
* **Rename** a tag globally across all chats in the current character/group and transfer its saved color.
* **Delete** a tag across all chats in the current character/group and remove it from the saved library.

---

## Automatic persistent filters

Click the **Automatic filters** (`🔽`) button next to the search bar to create filters that automatically stay active whenever you open **Manage Chat Files**.

* **Preset builders:** choose a filter type (**Has tag**, **Exclude tag**, **Persona**, **Character**, **Title contains**, **Updated within**, or **Custom query**), enter a value and optional label, and click **Add filter**.
* **Enable / disable individually:** toggle any saved filter on or off with its checkbox, or click **Disable all** / **Clear** in the active filters strip shown above the chat list.
* **Composes with the search bar:** active automatic filters are combined with whatever you type in the search bar (all active filters and your search query must match).
* **Persistence:** saved filters are stored per-account in `accountStorage` (`chat_saved_filters`).

---

## Performance and caching

* **Metadata-only queries & 3-valued short-circuiting:** Metadata filters (`tag:`, `has:`, `is:`, `branch:`, `after:`, `before:`, `created:`, `updated:`, `name:`, `messages:`) evaluate directly against the disk-persisted `chatInfoCache` summary (`data/_cache/chats/chat-info-cache.json`) without reopening chat files on disk. Boolean expressions use Kleene 3-valued logic (`true` / `false` / `unknown`) across stages (filename → cached summary → cached participants → single-pass message scan), short-circuiting queries like `tag:Favorite OR dragon` or `NOR(tag:Draft, dragon)` without reading files when metadata already decides the result.
* **Participant queries** (`char:`, `persona:`, `from:`) cache each chat's unique speaker names and avatar filenames in an LRU `chatParticipantCache` (invalidated automatically when a chat is saved, renamed, deleted, or re-tagged). Persona names and titles are resolved dynamically from a stat-cached read of `settings.json`, so renaming a persona takes effect immediately.
* **Text queries** continue to use the in-memory UTF-8 chat search index (`performance.chatSearchIndexCapacity`, default `100mb`).

---

## HTTP API

### `POST /api/chats/search`

Request body (JSON):

* `query` (`string`): Plain text and/or search syntax.
* `avatar_url` (`string | null`): Character avatar filename (e.g. `"Seraphina.png"`), or `null` for group chats.
* `group_id` (`string | null`): Group ID when searching group chats.
* `tz_offset` (`number`, optional): Minutes from UTC (`Date.prototype.getTimezoneOffset()`). Defaults to `0` (UTC).
* `limit` (`number`, optional): Maximum results to return (scans most recently modified first).
* `offset` (`number`, optional): Number of matched results to skip for pagination.
* `current_chat` (`string`, optional): Chat filename (without `.jsonl`) to scan first when `limit` is set.

Response: array of chat objects with `{ file_name, file_size, message_count, last_mes, last_mes_ms, mtime_ms, preview_message, tags, main_chat }`.

### `POST /api/chats/tags`

Request body (JSON):

* `file_name` (`string`): Chat filename (with or without `.jsonl`).
* `tags` (`string[]`): Complete normalized tag list to store on the chat (pass `[]` to clear tags).
* `avatar_url` (`string`, required for character chats) or `group_id` / `is_group: true` (for group chats).

Response: `{ "ok": true, "tags": [...] }`.

### `POST /api/chats/tags/bulk`

Request body (JSON):

* `avatar_url` (`string | null`): Character avatar filename, or `null` for group chats.
* `group_id` (`string | null`): Group ID when targeting group chats.
* `action` (`"add" | "remove" | "rename" | "clear"`): Bulk operation to perform.
* `tags` (`string[]`, for `add` / `remove`): Tags to add or remove.
* `from_tag` / `to_tag` (`string`, for `rename`): Source and destination tag names.
* `file_names` (`string[]`, optional): Explicit list of chat filenames to target.
* `query` (`string`, optional): Search syntax query used to select target chats (when `file_names` is omitted; empty query targets all chats in scope).
* `tz_offset` (`number`, optional): Minutes from UTC for date filters in `query`.
* `dry_run` (`boolean`, optional): When `true`, returns counts and sample matches without modifying any files.

Response: `{ "ok": true, "matched": N, "updated": M, "dry_run": false, "updated_files": [{ "file_name": "...", "tags": [...] }] }`.

---

## Planned / future improvements

Ideas under consideration for future updates:

* **Global / cross-character chat search:** Search across all characters and group chats from one place (e.g. from the welcome screen or a dedicated modal), making `char:` and `persona:` useful across the entire library.
* **Autocomplete for filter values:** Suggest existing character names, persona names, and chat tags inline as you type `char:`, `persona:`, `from:`, or `tag:`.
* **Additional `has:` predicates:** `has:persona` (locked persona), `has:note` (Author's Note), `has:attachment`, `has:image`, and `has:reasoning`.
* **Message-level jump & snippet preview:** Show the matching message snippet in search results and jump directly to that message when opening the chat.
* **Regex search (`/pattern/i`):** Optional regular expression matching over message text or chat titles (with ReDoS safeguards).
