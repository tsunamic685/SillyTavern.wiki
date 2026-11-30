These are all changes on the `develop` branch compared to SillyTavern 1.19.1 (`82b64a45c`).

## Features

* **Service tier:** choose Auto, Flex or Priority processing for OpenRouter and NanoGPT. Auto doesn't request a tier. Translated into Simplified and Traditional Chinese, Russian and French.
* **Local backends:** use llama.cpp and KoboldCpp with Chat Completion, with their samplers and tokenizer. See [[Local backends]].
* **Chat history limit:** choose how many chats the chat history loads, with a button to load more.
* **Chat backup options** in `config.yaml`:
  * `backups.chat.compress`: compress new backups with gzip.
  * `backups.chat.spaceOutOldBackups`: keep older backups at increasing intervals. Off by default.
  * `backups.chat.maxTotalSize`: limit the total size of chat backups. Off by default.
  * `backups.chat.mergeOldBackups`: merge older backups into one file per chat. Off by default. See [[Chat backups]].

## Changed defaults

* The chat history loads 100 chats at first instead of all of them. Select "All" to get the original behavior.
* New chat backups are compressed. Set `backups.chat.compress` to `false` to get the original behavior.
* Chat backups that are identical to the chat's newest backup are not saved again.
* The backups browser loads 50 backups at a time.
* World Info entries with a scan depth of 0 can be activated by recursed entries, by injections that are scanned (such as the Author's Note) and by their additional matching sources, as documented. Only chat messages are skipped. To keep such an entry from being activated by keywords, remove its keys.
* The server uses up to 100 MB of memory for a chat search index. Set `performance.chatSearchIndexCapacity` to change the limit, or to `0` to disable it.

## Fixes

* Saving a chat no longer counts and deletes the backups of other chats with a similar name, such as "Bob Smith" when saving "Bob".
* `<details>` blocks stay open or closed while a message streams.
* Top bar menus slide open and closed smoothly. In Firefox they closed without an animation, and in Chromium World Info and the side panels stopped for a moment while moving.
* Pressing Escape twice no longer opens a menu again that is being closed.
* Group members are no longer removed or shown as missing while the character list reloads.
* Reasoning can no longer be replaced with the text "undefined" if its save button is triggered twice, such as by an extension.
* Vector Storage applies the score threshold to chat messages. Less relevant messages that were inserted before are left out.
* Vector Storage no longer leaves retrieved messages in the chat if they are next to each other, which duplicated them in the prompt.
* Fuzzy search no longer shows results of the previous search in folders.
* Recent chats no longer treat a chat as pinned because a pinned chat of another character has the same name, and an unreadable folder no longer hides other chats.
* Errors in requests no longer shut the server down, and neither do damaged sprite archives or exporting a chat with invalid lines as text.
* A response that is being streamed ends if the backend drops the connection. Before, the client waited forever.
* Chats of groups are only looked up in the group chats directory. Fix by [Wolfsblvt](https://github.com/Wolfsblvt), taken from [SillyTavern#6239](https://github.com/SillyTavern/SillyTavern/pull/6239).
* File names are sanitized when system prompts are migrated. Fix by [Wolfsblvt](https://github.com/Wolfsblvt), taken from [SillyTavern#6239](https://github.com/SillyTavern/SillyTavern/pull/6239).
* The private request filter recognizes more forms of private addresses. If it is enabled, backends on Tailscale and similar networks need `100.64.0.0/10` in `privateAddressWhitelist.allowedRanges`. Fix by [Wolfsblvt](https://github.com/Wolfsblvt), taken from [SillyTavern#6240](https://github.com/SillyTavern/SillyTavern/pull/6240).
* The external media setting also applies to more references in CSS, attributes and SVG images. Fix by [Wolfsblvt](https://github.com/Wolfsblvt), taken from [SillyTavern#6241](https://github.com/SillyTavern/SillyTavern/pull/6241).
* Blurred panels keep their transparency in Firefox 157 and newer. Fix by [Yueliup](https://github.com/Yueliup), taken from [SillyTavern#6104](https://github.com/SillyTavern/SillyTavern/pull/6104).

## Performance

* **Chat history:** faster opening and searching with cached summaries and a search index. The menu opens with the newest chats and adds the others while it's open, and long lists scroll smoothly.
* **Recent chats and groups:** faster loading with many chats.
* **Chat backups:** written in the background instead of blocking the server.
* **Streaming:** finished reasoning is not rendered again for every update, and markdown characters are counted faster.
* **Chat rendering:** less repeated work when formatting messages in long chats.
* **World Info:** scanned text is reused between keys and entries. Filtering search results of entries and personas is faster too.
* **Token counting:** the server only returns the count when that is all that's needed, and the token cache is only saved when it has changed.
* **Character cards:** cards read from the disk cache are kept in memory, and card images are written faster.
* **Startup:** the app no longer waits for the image generation service, and the files of extensions are preloaded.
* **Interface:** more compiled selectors are cached, which makes typing and clicking more responsive.

## World Info compatibility

The [official World Info documentation](https://docs.sillytavern.app/usage/core-concepts/worldinfo/) still applies. Entries are activated like in SillyTavern 1.19.1, except for those with a scan depth of 0, which now work as the documentation of the Scan Depth setting describes. The Vector Storage section says that there are no keyword matches with a depth of 0, which isn't the case for recursed entries, injections and additional matching sources. No World Info settings, default values or file formats were changed.

See the [disclaimer](https://github.com/tsunamic685/SillyTavern#disclaimer) before using this fork.
