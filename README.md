<p align="center">
  <img src="./docs/assets/icon.png" alt="RSS AI Reader Logo" width="128" height="128">
</p>

<h1 align="center">RSS AI Reader</h1>

<p align="center">
  <strong>Browse feeds by group in Chrome’s side panel and save frequent searches as topics. Open an article, ask AI Copilot about a passage and pick up the conversation later.</strong>
</p>

<p align="center">
  <a href="https://developer.chrome.com/docs/extensions/mv3/intro/"><img src="https://img.shields.io/badge/Manifest-V3-blue.svg" alt="Manifest V3"></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-61dafb.svg" alt="React 19"></a>
  <a href="https://www.plasmo.com/"><img src="https://img.shields.io/badge/Framework-Plasmo-purple.svg" alt="Plasmo"></a>
  <a href="https://deepseek.com/"><img src="https://img.shields.io/badge/AI-DeepSeek_Integrated-0052cc.svg" alt="DeepSeek"></a>
</p>

<p align="center">
  <strong>[ <a href="./README.zh-CN.md">简体中文</a> ]</strong> |
  <strong>[ <a href="https://yexiaochen.github.io/rss-ai-reader/">Official Landing Page</a> ]</strong> |
  <strong>[ <a href="https://yexiaochen.github.io/rss-ai-reader/privacy/">Privacy Policy</a> ]</strong> |
  <strong>[ <a href="#quick-start">Quick start</a> ]</strong>
</p>

---

## Screenshots

| Browse articles | Quick actions |
| :---: | :---: |
| <img src="./docs/assets/slide-5.jpg" width="100%" alt="RSS Aggregation Stream"> | <img src="./docs/assets/slide-1.jpg" width="100%" alt="Page Extraction & Summarization"> |
| With AI configured, the Chinese interface translates new foreign-language article titles into Chinese automatically. | Extract page text and request a summary or explanation. |

| Ask about a selection | Diagrams and quotes |
| :---: | :---: |
| <img src="./docs/assets/slide-2.jpg" width="100%" alt="Highlight Context Dialogues"> | <img src="./docs/assets/slide-3.jpg" width="100%" alt="Mermaid diagram"> |
| Highlight text or code and ask about it in the side panel. | Zoom in on Mermaid diagrams or quote a reply to follow up. |

---

## Quick start

1. Download `chrome-mv3-prod.zip` from [Releases](https://github.com/yexiaochen/rss-ai-reader/releases). Open `chrome://extensions` and enable **Developer mode**.
   - **First install** — Unzip the files into a folder you can keep. Click **Load unpacked** and select the folder containing `manifest.json`.
   - **Upgrade** — [Back up and verify your data first](#backup-and-recovery). Keep the original Chrome profile, extension ID and folder. Then unpack the full new ZIP over that folder and click **Reload** on the same card. Do not uninstall, clear data or load a second folder.
2. Click the extension icon to open the side panel. In Reader, open **Feeds**, add a feed URL or import an OPML file, then refresh the list. **RSS reading works without AI setup.**
3. For AI features, open Settings, enter a compatible API endpoint (such as `https://api.deepseek.com/v1`) and API key, then click **Test Connection**. Use **Fetch Models** or add a model manually. Select a model and click **Save Config**.
4. Open an article and click **AI Copilot** next to Settings. Check that page access is enabled. Once the text is ready, request a summary or highlight a passage and ask a question. Click the character-count badge to clear the selection.

## Backup and recovery

OPML saves subscriptions only. The offline tool backs up the reader database (v7 or v12), including articles, read state, saved chats and local settings. Finish any work in progress. Keep your backup private because settings can include saved keys. Keep the passphrase separately. The recovery tool is not part of the extension's normal Settings: it is enabled only in a maintenance mode in which `recovery/manifest.json` replaces the root manifest. The public release ZIP includes `recovery/manifest.json`; a package without it cannot enable recovery mode.

1. **Enter recovery mode before upgrading.** Keep a copy of the old extension files and note the profile, folder and extension ID shown in Developer mode. Close the side panel. Unpack the trusted new ZIP elsewhere. If it lacks `recovery/manifest.json` (or the `recovery/` folder), stop. Copy only that folder into the original extension folder. Then **copy** `recovery/manifest.json` over the original top-level `manifest.json`. Click **Reload** on the original card. Check that it says **RSS AI Reader Recovery** and the ID is unchanged.
2. **Save and check.** Open **Details → Extension options**. Enter a strong passphrase of at least 12 characters and choose **Save backup**. Select the downloaded file, re-enter the passphrase and choose **Compare with current data**. Wait for **Verified** and check the counts. Only then install the full ZIP as described above. Check feeds, unread and all articles, chat history and settings.
3. **If the upgrade fails**, stop using the reader. Keep the original profile. Repeat steps 1–2 to save a separate copy of the current data. For a v12 database, reload a verified v12-compatible fix in the same folder. Never force a downgrade or load a v7 reader on v12. A v7 backup cannot recover later changes. The two copies do not merge.
4. **To recover a separate copy**, leave the recovery manifest in place and close the original profile. In a fresh Chrome profile, enable Developer mode and load the same original root folder. Check the ID. In Extension options, select your own file, enter the passphrase and choose **Restore into empty profile**. Confirm and wait for **Restored and verified**. Install the full compatible ZIP at the original path and reload. A restored v7 copy can upgrade to v12. Before returning to the original profile, check that the installed reader supports its database.

If the ID differs, verification fails or storage runs out, stop. Preserve the original files and profile. A failed restore can leave a partial copy in the new profile. Retry only in another fresh profile. Never share the backup or passphrase.

## Features

### RSS reading

- **Follow your feeds** — Add an RSS URL and refresh on a schedule or on demand. Browse unread or all articles. Click an article to open it and mark it as read, or use the new-tab button.
- **My groups** — In Feeds, add one or more feeds to a group. Expand it to see its members. Browse, refresh or mark the group as read. Deleting a group keeps its feeds.
- **Filter articles** — Filter unread or all articles by date, feed and keyword. Pick a suggested feed or press Enter to add a keyword tag. Search covers feed names, original and translated titles, and URLs. It excludes article bodies.
- **My topics** — Type a keyword in article search and choose Create topic or press Ctrl+Enter (⌘+Enter also works on Mac). Topics save the keyword only. Group and date filters stay separate. Reapply a topic from Feeds → My topics.
- **Manage feeds in bulk** — Import OPML as a flat list without nested folders. Select all visible feeds or clear the selection. Export selected feeds or delete them along with their articles.
- **Language and title translation** — Choose English or Simplified Chinese. With the Chinese interface and an AI model configured, new foreign-language article titles are translated into Simplified Chinese automatically in the background (no separate toggle; switch the interface to English or clear the AI configuration to stop).

### AI and web research

- **Ask about a page** — Use shortcuts to summarize, extract key points, explain or translate the current page. Ask about selected text or code. For long articles, the assistant can select passages relevant to your question.
- **Follow up or change topics** — Quote a reply to follow up. Suggested questions are generated automatically after page-mode answers; they are on by default, can be turned off in Settings, and can be refreshed in chat. Reset context to keep messages visible, start a new chat for a different topic, or switch to pure chat to leave the page out.
- **Find past chats** — Search titles and messages, rename chats, or select several to export as JSON or delete. When reopening a page chat, check the source label for a live page, a saved snapshot or a transcript only. Set retention days and the chat limit in Settings.
- **Search and check sources** — The endpoint and model determine whether chat uses DeepSeek’s native search or the extension’s search tools. Native search is unavailable in chunked page mode. Expand sources to check cited answers.
- **Inspect and repair diagrams** — View Mermaid flowcharts and sequence diagrams in chat, or zoom in on a separate tab. If rendering fails with a syntax error, request an AI repair.

### Settings and access

- **Customize your assistant** — Edit the system prompt and shortcuts. Switch models in chat and read replies as they stream. Enable thinking where supported, or turn it off to adjust temperature.
- **Sidebar and article retention** — Enable Reader, AI Copilot or both. When both are enabled, use the icon next to Settings to switch. Limit recent days in the list separately from retention days and the article cap per feed.
- **Local storage and network requests** — Feeds, articles and chats are stored on your device. Refreshing contacts feed publishers. AI features send relevant content to the service you choose, including automatic title translation and suggested questions in page mode. Web searches send queries to external services. Page access checks send a device fingerprint hash and a license hash (empty if not activated) to the licensing service. See the [Privacy Policy](https://yexiaochen.github.io/rss-ai-reader/privacy/) for all recipients, retention and deletion.
- **Page chat access** — Loading the release ZIP in Developer mode still requires a page access check. Configure your AI endpoint; a free promotion needs no activation, otherwise enter a license key you have obtained in Settings. When the side panel opens without a valid cached decision, the extension automatically checks the licensing service, sending a device fingerprint hash and a license hash (empty if not activated). If the licensing service is unavailable, page chat works only while a verified grant remains valid. Pure chat still works with your AI endpoint.

## Usage notes

- **Combined search** matches any selected feed and all keyword tags. Remove a tag to drop that condition.
- **Page context** is extracted in stages. When the side panel is in AI Copilot mode, the current page is extracted locally automatically and refreshed on tab/page changes. Depending on the context budget, the assistant receives the full text or an outline with relevant passages. Dynamic or restricted pages may be incomplete. A snapshot reflects the page when saved and may contain only part of it.
- **Chat retention** defaults to 30 days and 100 conversations. Adjust both limits under Chat history in Settings. Daily cleanup skips favorites. Clearing history also affects chats outside the search results. Export important chats first.
- **Web research** uses server-side search for supported models on DeepSeek’s official endpoint in full-text or pure chat mode. Other models or third-party endpoints use the extension’s `web_search` and `read_webpage` tools and require tool calling support. Searches, further reading and citations depend on the response.
- **Data and access**. IndexedDB stores feeds, article titles/links/excerpts, read status and chats. Settings, including the API key and license key, use `chrome.storage.local` (not encrypted at rest). AI requests can include questions, chat history, page text and titles, selections, custom prompts, tool results or article titles for translation; in the Chinese UI, new foreign-language article titles are translated automatically, and suggested follow-ups are generated automatically in page mode unless disabled. Access checks send a device-characteristics hash and a license-key hash (null when not activated) to the licensing service and run automatically when the side panel opens without a valid cached decision. Review the relevant providers’ data policies before use. See the [Privacy Policy](https://yexiaochen.github.io/rss-ai-reader/privacy/) ([PRIVACY.md](./PRIVACY.md)) for all recipients, automatic flows, retention, deletion and contact.

## Technical overview

The extension uses Manifest V3, Plasmo and React 19. A content script tracks page navigation and selections. The service worker streams replies, available reasoning output and tool progress to the side panel over a Chrome Port. Batch deletion removes feeds and their articles in one IndexedDB transaction.

## Feedback

This repository hosts documentation, the website and releases. The extension source is private. Report problems in [Issues](https://github.com/yexiaochen/rss-ai-reader/issues) with your version and reproduction steps. Issues are public: remove API keys, license keys, email addresses, private page or chat content and sensitive URLs first. For data practices, see the [Privacy Policy](https://yexiaochen.github.io/rss-ai-reader/privacy/) ([PRIVACY.md](./PRIVACY.md)); statements in earlier pre-release versions and tags are superseded by it.
