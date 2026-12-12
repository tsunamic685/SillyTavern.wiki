**Enhanced Chat History** (experimental) replaces the flat **Manage Chat Files** list with a collapsible branch/checkpoint tree, quick-access tabs and filters, and performance optimizations for large histories.

## Enabling or disabling

Enabled by default (`power_user.enhanced_chat_history: true`). Uncheck **Enhanced Chat History** under **User Settings → Chat/Message Handling** to switch back to the classic flat list.

## Features

* **Collapsible branches & checkpoints:** Groups branches and checkpoints (via `chat_metadata.main_chat`, with legacy `Branch #` / `Checkpoint #` name fallback) flattened under their root chat with clickable parent lineage labels and **Expand all / Collapse all** controls.
* **Pinned Current chat bar:** Displays the currently open chat at the top with a locate button to scroll to it in the tree.
* **Tabs & view filters:**
  * **All Chats / Recent** tabs.
  * **All / Branches / Checkpoints / Flat** filters (**Flat** shows an untreed chronological list without leaving Enhanced Chat History).
  * **Compact** toggle (works in both tree and Flat views) and reversible **Newest first / Oldest first** sort toggle.
* **Search integration:** Works with all syntax filters, boolean expressions, tags, and automatic filters (including `is:branch`, `is:checkpoint`, `is:main`, `has:parent`, and `branch:` / `checkpoint:` / `parent:`). See [[Chat search]].

## Performance

* **Disk-persisted summary cache:** `chatInfoCache` summaries are persisted to `data/_cache/chats/chat-info-cache.json` across server restarts (and invalidated automatically when files change).
* **Large-history scaling:** Windowed tree rendering, lazy branch DOM rendering, and per-parent pagination keep histories with 5,000+ chats responsive.
* **In-place updates:** Renaming or deleting a chat updates the list in place without triggering a full reload or loader flash.
