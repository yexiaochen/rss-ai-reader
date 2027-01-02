# RSS AI Reader Privacy Policy

**Last updated:** January 2, 2027  
**Applies to:** RSS AI Reader 2.2.0 (Chrome extension) · Website ZIP and store build

[English](./PRIVACY.md) | [简体中文](./PRIVACY.zh-CN.md) | [Website version](https://yexiaochen.github.io/rss-ai-reader/privacy/)

RSS AI Reader is a browser side-panel extension developed and published by yexiaochen. It combines RSS/Atom feed reading with an AI reading assistant. Its single purpose is to let you follow the feeds you choose and to read, summarize, translate and ask questions about the page or article you are viewing, using an AI service you configure. This policy explains what data the extension processes, when data leaves your device, who receives it, how long it is kept, how you can delete it, and how to contact us.

**Key points**

- No account, no cloud sync and no advertising. The extension contains no analytics, telemetry or crash-reporting SDKs.
- Feeds, articles, conversations and settings are stored locally in your browser by default.
- Data leaves your device only to the recipients described in section 2: the AI service you configure; the developer's license service; Microsoft Bing (when the extension's web-search tool is used); the RSS hosts you subscribe to; websites loaded by the read-webpage tool or full-article Q&A; and sites you open via links.
- Both builds extract page text locally in AI Copilot mode. Feed refresh, title translation, suggested follow-ups and license checks can run automatically under the conditions below.
- We do not sell, rent or transfer your data to data brokers, and we do not use it for advertising, creditworthiness or lending purposes.

## Which 2.2.0 build do you have?

**Website ZIP.** The public download has no data-sharing prompt, consent record, withdrawal control or feed refresh switch. The automatic requests in sections 2.1–2.4 can run whenever their feature conditions are met, without a separate consent step. Deactivation does not stop feed refresh or all automatic AI calls. To stop scheduled feed requests, remove all subscriptions or disable or uninstall the extension.

**Store build.** Look for Data Sharing & AI Features Notice in Settings. After installation or an update, the choice resets and cached page access is cleared. On first opening the side panel, the bilingual notice links to both policies and requires you to agree to enable AI and licensing or decline for RSS only. There is no dismiss button.

**Before consent, after declining or after withdrawal**, the store build blocks AI requests (including automatic calls, testing, model lists and diagram repair), search and webpage tools, activation and license checks. Only a separately confirmed deactivation is allowed (section 2.4). With consent and AI configured, plain chat works without page access. Page-context features also require a valid activation or a server-granted promotion.

**Change your choice** in Settings → Data Sharing & AI Features Notice. Withdrawal clears cached access and interrupts chats, suggested follow-ups, automatic title translation and access checks. Manual requests already sent, such as connection tests, model lists or diagram repairs, may finish. Data already sent cannot be recalled. Agreeing again starts a new session without resuming cancelled tasks. Declining or withdrawing keeps local feeds, articles, chats, AI settings including your API key, license key and activation record.

**Local record.** The store build keeps your choice, consent version (`2.2.0-2027-01-02`, policy `2027-01-02`), time and random session ID in `chrome.storage.local` under `privacyConsent`. This record stays on your device until replaced or reset. Clearing extension data or uninstalling removes it. A missing, unreadable, invalid or outdated record counts as undecided. If the consent version changes, the notice appears again when you open the side panel. Each change clears cached access.

**Feed refresh is independent of consent.** Both builds contact subscribed hosts directly about one minute after scheduling and then every 15 minutes by default. In the store build, refresh follows the saved setting even before you choose, after you decline or after you withdraw. A missing or unreadable switch value is treated as on.

In the store build, open Settings. If Copilot Only hides Feed refresh, select Both under Module Display Settings. Under Feed refresh, change Automatic feed refresh and click Save Config to apply it. Turning it off stops only scheduled refreshes. You can still refresh manually. Sending titles to AI is a separate step (section 2.3).

## Limited Use disclosure

**The use of information received from Google APIs will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use), including the Limited Use requirements.**

RSS AI Reader's use of user data complies with the Chrome Web Store User Data Policy, including the Limited Use requirements. In particular:

- We limit our use of user data to providing and improving the extension's single purpose, as described in this policy.
- We do not sell or transfer user data to third parties outside the permitted use cases: transfers necessary to provide or improve the extension's single purpose, to comply with applicable law, to protect against fraud or abuse, or as part of a merger, acquisition or sale of assets with your explicit prior consent.
- We do not use or transfer user data for personalized advertising, for advertising platforms, data brokers or information resellers, or to determine creditworthiness or for lending purposes.
- We do not allow humans to read user data unless you gave explicit consent to read specific data, the data is aggregated and anonymized for internal operations, it is necessary for security purposes such as investigating abuse, or it is required by law.

## 1. Data stored on your device, retention and deletion

| Data | Where it is stored | Default retention | How to control or delete it |
| --- | --- | --- | --- |
| **Feeds and articles:** feed URLs, article titles, links, excerpts (up to about 900 characters), translated titles, publication dates, read state and the local search index (titles, translated titles and links) | IndexedDB (`rss-ai-reader`) | Articles: 365 days; at most 50 articles per feed | **Settings → Local Data Management:** article retention days (1–365) and max articles per feed (1–100); a separate display filter hides older articles from the list without deleting them. Delete a feed or selected feeds in the feed list, which also deletes their local articles and search index entries. Expired articles are removed when feeds are fetched, refreshed or added. |
| **Chats and saved page sources:** messages, suggested questions, page URL/title and extracted page text snapshot (up to 120,000 characters), source metadata, and large tool results | IndexedDB (`chat_sessions`, `chat_parts`, `chat_sources`, `tool_results`) | Chats: 30 days and 100 chats. Favorites are exempt from automatic cleanup and from Clear. Closing a tab archives its chat into history (if it has messages) instead of deleting it; archived chats remain subject to retention and count limits unless favorited. Tool results: 24 hours. | **Settings → Chat history:** retention days (1–365) and chat limit (10–500). In the chat history view, delete one or more chats, or choose **Clear** (deletes stored chats and source snapshots except favorites, the current chat and sessions of open tabs). Selected chats can be exported as JSON. Daily maintenance removes expired chats and tool results; tool results are also cleaned when the service worker starts. |
| **Settings and AI configuration:** API endpoint, API key, model list, temperature and thinking preferences, custom prompts and quick actions, reading lists and topics, language, module and retention preferences, and local operation counters (for example, token-cache hit statistics) | `chrome.storage.local` | Until you change or delete them individually, or uninstall the extension | Edit in Settings. Clearing the API key and saving stops AI features. Uninstalling the extension removes extension storage (see below). |
| **License data:** the license key you enter, its activation record, and the signed access decision | `chrome.storage.local` | Until you deactivate the license, uninstall the extension, or clear your browser's extension data | **Settings → Activate License → Deactivate** asks the license service to remove this device's binding and clears the local key, activation record and access cache on success. |
| **Temporary per-tab state:** current-tab extraction result and page text, per-tab route aliases (up to 60 URLs), unsent input draft, web-search rate-limit timestamps and temporary diagram previews | `chrome.storage.session` | Cleared when the browser closes; per-tab keys are removed when the tab closes | Close the tab or browser. No persistent copy is kept. |
| **Backup file** (optional): created only when you use the offline recovery tool | A file you export to your own device | Until you delete the file | The offline recovery tool is provided in the public release package and is not available from the extension's normal Settings. It is enabled by a maintenance mode in which `recovery/manifest.json` replaces the root manifest, as described in the [installation and upgrade guide](https://github.com/yexiaochen/rss-ai-reader/blob/main/README.md#backup-and-recovery); if your package does not include `recovery/manifest.json`, the recovery tool cannot be enabled. Backups are passphrase-encrypted (at least 12 characters; PBKDF2 with 600,000 iterations and AES-256-GCM) and contain all local IndexedDB stores (feeds, articles, read state, search index, chats, message parts, source snapshots and tool results), all `chrome.storage.local` entries (which include your API key, license key, activation record and settings) and localStorage. They do not include `chrome.storage.session` or unsaved input. Keep the file and passphrase separate; delete the file when it is no longer needed. |

**Short-lived request results.** While a background request completes, a temporary result may also be stored in `chrome.storage.local` (for example, expanded article text, for up to about 65 seconds); it is removed after the request completes or cleaned up when the service worker starts.

**Other local exports.** In the chat history view you can export one or more conversations as a plain (unencrypted) JSON file containing messages and saved page sources. In the feed view you can export your subscriptions as an OPML file (feed URLs and feed titles only), which is also unencrypted. Keep these files private.

**Uninstalling the extension.** Chrome removes the extension's local storage and IndexedDB data when you uninstall it. Files you exported yourself (backup, JSON, OPML) remain on your disk and must be deleted by you. Activation records held by the license service are not deleted automatically when you uninstall; use **Deactivate** in Settings before uninstalling, or contact us as described in section 7.

**No single "delete all" control.** The extension does not provide a one-click button to clear all local data and does not provide per-article deletion. You can delete feeds (which removes their articles and search entries), delete or clear chats, adjust retention settings, deactivate your license, or uninstall the extension.

**No cloud sync.** The extension does not use Chrome sync storage and does not sync your data to a developer-operated cloud.

### 1.1 Page content processing on your device

To support page reading and page chat, the extension's content script runs on HTTP/HTTPS pages. When a page loads or its single-page-app route changes, the content script reports the current page URL to the extension's background process so the side panel knows which page is open; a short-lived list of per-tab route aliases (up to 60 URLs) is kept in `chrome.storage.session` and cleared when the tab closes. When the side panel is open in AI Copilot mode, the extension automatically extracts the active page's text locally and refreshes it when the page or active tab changes. The extracted text is held in memory and temporary session state. It is not uploaded unless you send an AI request that needs it, the read-webpage tool loads a page (section 2.6), or automatic suggested follow-ups send page structure derived from it (section 2.3). Page URLs, titles and text are persisted only as part of a saved chat's source snapshot, as large tool results in the 24-hour `tool_results` store, or briefly as a short-lived request result (for example, expanded article text). The extension does not create or upload a browsing-history log.

## 2. When data leaves your device, who receives it, and why

As with any internet request, each recipient listed in this section can see ordinary request metadata such as your IP address, browser user-agent, request time and relevant headers. We send data only to the recipients described in this section.

### 2.1 At a glance

| When | Recipient | Data | Purpose |
| --- | --- | --- | --- |
| **Automatic, local only:** opening the side panel in AI Copilot mode on an HTTP(S) page | None — stays on your device | Current page text, title and URL | Prepare page context for page chat |
| **Automatic (store build requires consent):** opening the side panel or license settings, or using page-context features, without a valid cached decision | Developer's license service (Cloudflare Worker, `rss-license.yexiaocheen.workers.dev`) | `key_hash` (SHA-256 of your license key; `null` if not activated) and `device_fp` (a device-characteristics hash) | Decide whether page-context features are available and enforce the device limit |
| **Automatic (scheduled):** feed refresh every 15 minutes by default (store switch on); **user-triggered:** adding a feed, manual refresh and OPML import | Hosts of the feeds you subscribed to | Direct HTTP GET of the feed URL; ordinary request metadata | Fetch new articles |
| **Automatic (store build requires consent):** Chinese interface with an AI model configured; new or untranslated foreign-language article titles | Your AI service provider | Article titles that need translating | Translate titles to Simplified Chinese |
| **Automatic (store build requires consent):** after an AI answer in page mode when Suggested Follow-ups is on (default), page content is available and page access is granted | Your AI service provider | Question and answer (truncated), page title, page structure (headings, short excerpts and keywords), recent 2 conversation turns and recent suggested questions | Generate follow-up questions |
| **Manual:** chat, page Q&A, summary, translation, follow-up, full-article Q&A, diagram repair, library analysis, connection test, fetching models | Your AI service provider | See section 2.2 | Provide the feature you requested |
| **During a chat:** the model calls the extension's web-search tool (client-side search path) | Microsoft Bing (`www.bing.com` and/or `cn.bing.com`) | Search query generated from the conversation/context; ordinary request metadata | Retrieve web results |
| **During a chat:** the model calls the read-webpage tool, or you ask about a subscribed article's full text | The target website | Page request (your browser's normal cookie rules apply); the extracted page text is then sent to your AI provider | Load page text for an AI answer |
| **Manual:** activate or deactivate a license | Developer's license service | `key_hash` and `device_fp` | Bind or remove this device |
| **Manual:** click the homepage, feedback, article or citation link | GitHub Pages, GitHub Issues or the linked website | Ordinary browser navigation (the extension attaches no data) | Open information, support pages or the linked article |

### 2.2 Your AI service provider (manual AI features)

The default AI endpoint is `https://api.deepseek.com/v1` (DeepSeek). You can configure any OpenAI-compatible endpoint and API key in **Settings → AI API Configuration**. Requests are sent directly from your browser to that endpoint; they are not proxied through the developer's servers.

When you use AI features — plain chat, page Q&A, summaries, translations, follow-ups, full-article Q&A, Mermaid diagram repair, single-article or batch library analysis, Test Connection or Fetch Models — the extension sends to that endpoint the content needed for the request:

- your question, instruction, prompt template, any selected text or code, and any quoted reply;
- conversation history: recent turns verbatim and summaries of older turns;
- the current page or the saved page snapshot: extracted text (or an outline with relevant passages for long pages), page title, URL and basic metadata;
- for article and library features: selected article records (title, feed, link, date and excerpt) and your question; for full-article Q&A, the article's link is loaded in a background tab and the extracted text (trimmed to about 2,000 tokens) is sent with your question; when more than 12 sources are selected for batch analysis, the same AI provider generates intermediate summaries in batches;
- for diagram repair: the diagram source code and error message;
- your custom system prompt, quick-action instructions and model parameters.

While answering, the model may automatically call tools provided by the extension (for example page search, reading stored tool results, web search, read webpage or a research subtask). Tool inputs and results are processed by the same AI provider.

Your API key is sent in the request's `Authorization` header. The OpenAI-compatible client library also attaches standard request metadata (for example, client library version, runtime/OS/browser identifiers and retry count), and the provider can see ordinary HTTP metadata such as your IP address and user-agent. Test Connection and Fetch Models send the API key and endpoint from the form (which may not yet be saved) to query the model list; they do not send page or chat content.

The developer does not operate or relay these requests. The privacy policy of the AI provider you choose applies to the data it receives; choose a provider you trust.

### 2.3 Automatic AI calls

**Title translation.** The store build requires consent for this request. When the interface language is Chinese (the default unless the browser language starts with `en` or you choose English), an AI model is configured with an API key, and an article title contains no Chinese characters, the extension automatically sends the title to your configured AI provider for translation into Simplified Chinese. Each title that needs translation is sent in a separate request containing only the title and a short translation instruction, not the article body; up to 3 requests run concurrently and failed attempts are retried up to 2 times. Untranslated titles may be retried on a later refresh. This occurs when feeds are fetched, including scheduled refreshes, adding a feed, manual refresh and OPML import, and does not require Pro access. There is no separate setting for title translation: to avoid these automatic calls, switch the interface language to English or clear your AI configuration (for example, clear the API key or remove the model).

**Suggested follow-ups.** The store build requires consent for this request. Suggested follow-ups (**Settings → Suggested Follow-ups**) are on by default. In page mode, after an AI answer finishes (and the answer is at least 120 characters and was not truncated, failed, or a synthetic/placeholder reply), when the page has extracted content and page access is granted, the extension automatically sends a separate request to your AI provider to generate up to three follow-up questions (at most two automatic attempts per answer, silent on failure). That request contains the page title, the page structure (up to 40 sections: heading, an excerpt of up to about 90 characters and up to 3 keywords), the recent 2 conversation turns (each answer truncated to 300 characters), the current question and answer (answer truncated to 4,000 characters) and up to 6 recently suggested questions. It does not send the full page text; page text is used locally to build the structure and filter suggestions. No suggested-question request is made in plain chat mode. Turn the switch off to stop new automatic requests; suggestions already generated remain in the conversation.

### 2.4 Developer's license service

The extension uses a license service operated by the developer at `https://rss-license.yexiaocheen.workers.dev`, running on Cloudflare Workers, to decide whether page-context AI features (current-page chat, page-context suggested follow-ups, and full-article or library analysis) are allowed and to enforce the per-license device limit.

**Automatic access checks.** The store build requires consent for this request. When the side panel page opens, the chat view and the license area in Settings both check page access. If no valid signed access decision is cached locally, the extension sends `POST /access`. A cached decision is accepted only while its signed `until` time is in the future; the service issues decisions valid for 24 hours. Failed requests are not cached. Access is checked again before page/article content is sent, before full-article Q&A, before page-context suggested follow-ups, and when license or access state changes. Installing the extension does not itself send network requests, and when no feed is configured and no extension page is open, no request is made.

**What is sent.** The request body contains two fields, `key_hash` and `device_fp`:

- `key_hash`: the SHA-256 hash of your license key. It is `null` unless this device is activated with a valid, unexpired license whose activation record matches this device. The raw license key is never sent.
- `device_fp`: a SHA-256 hash derived from the browser's reported CPU logical core count, platform string, browser language and time zone. It is a persistent device-characteristics identifier used for license checks and device limits; it does not include your name, email address, or page/chat content.

The request does not contain page content, chat messages, your email address or your AI API key. Request headers are `Content-Type`, `Origin` and ordinary browser headers; no authentication header or extension cookie is attached. When the above conditions are met, the request is sent even if you have not activated a license (`key_hash` is `null`), and during a free-promotion period.

**Activation and deactivation.** **Activate Premium** and **Deactivate** in Settings send `POST /activate` and `POST /deactivate` with the same `key_hash` and `device_fp` fields. Activation first verifies the license key locally using its Ed25519 signature, then sends the request. Activation binds the device to the license key (at most 2 devices per key; repeated activation of the same device is idempotent). Deactivation removes this device's hash from the activation record and clears local license data. In the store build, Deactivate sends one request directly with consent. Otherwise a bilingual prompt asks once for permission to send only these two fields to the license service. Cancel sends nothing. Success clears the local key, activation and access cache without changing your consent choice.

**Response and local cache.** Responses are signed by the service and verified by the extension using Ed25519. The extension stores the signed decision in `chrome.storage.local` and reuses it until it expires (up to 24 hours); it then checks again if needed. During a developer-configured free-promotion period, the service returns an access-granted decision without a license; whether a promotion is active is controlled on the server and may change. During a promotion, `/access` does not read or write activation records; unactivated requests do not read or write them either.

**What the service stores.** Activation records in Cloudflare KV, keyed by `key_hash`: the list of bound `device_fp` hashes (at most 2) and an activation timestamp (`lastSeen`), written when a device is activated. `/access` is read-only and does not update the timestamp. The service does not store chat messages, page content, AI API keys or email addresses in its activation records. After deactivation, this device's hash is removed, but the `key_hash` record itself remains (with the remaining devices or an empty device list) together with its activation timestamp. The current implementation sets no automatic expiry for these records; we will remove them on request unless we are required to retain them (see section 7).

**Infrastructure metadata.** Cloudflare, as the hosting provider, may process ordinary network metadata such as IP address, browser user-agent and request time as part of operating the service, under its own policies. The developer does not use the license service to read or store your chats or page content.

### 2.5 Web search via Bing

During an AI chat, the model may call the extension's `web_search` tool when you are using a custom or third-party AI endpoint, or an official DeepSeek endpoint with a model that does not support DeepSeek's server-side search tools. The extension then sends a GET request with a query generated by the model from your question and relevant conversation or page context to `https://www.bing.com/search?q=...` and `https://cn.bing.com/search?q=...`, using the first non-empty result set. The request carries the query and ordinary browser request metadata, without credentials or cookies; the extension attempts to set a fixed browser-like User-Agent and `Accept-Language` header. Bing (Microsoft) processes the request under its own policies. When you use DeepSeek's official endpoint with a supported model, web search and webpage reading are performed on DeepSeek's servers instead, so the extension does not send a Bing request for that tool. These server-side web tools are available in pure chat and full-text page mode; chunked page mode registers neither server-side nor client-side web tools.

### 2.6 Reading webpages and articles

Two AI features read content from other websites: the model's `read_webpage` tool (available on the client-side tool set) and full-article questions about a subscribed article. For these, the extension opens the target URL in a temporary inactive background tab, extracts the readable text locally, closes the tab, and may send the extracted text to your AI provider as part of the request. The target website receives a page request like a normal browser visit: it sees your IP address and user-agent and may receive cookies or logged-in session data that your browser normally attaches for that site. The extension only allows HTTP/HTTPS URLs and rejects URLs that directly specify common private or loopback addresses (for example `localhost`, `127.0.0.1`, `10.x`, `172.16–31.x`, `192.168.x`, `169.254.x` and `::1`). This is a basic safeguard: the extension does not resolve hostnames or validate redirects, so it is not a general guarantee against private-network access. Extracted results may be cached temporarily in memory and, when a tool result is large, stored in IndexedDB for up to 24 hours (`tool_results`).

When you ask about the page that is already open in your browser, the extension's content script extracts that page locally (section 1.1) and does not make an additional page request. Clicking an article link in the reader opens it in a normal browser tab.

### 2.7 Fees

The extension is currently free. We do not sell license keys. The extension has no in-app purchases, subscription billing or payment processing. We charge no AI usage or access-check fee. Manual AI requests, automatic title translation and suggested follow-ups use your provider’s quota or tokens and may incur charges from that provider.

### 2.8 Links in the extension

The About section links to the homepage (`https://yexiaochen.github.io/rss-ai-reader/`) and the issue tracker (`https://github.com/yexiaochen/rss-ai-reader/issues`). Article links, AI citation links and these links open in a browser tab; the extension does not attach user data, though the browser may send ordinary request metadata such as your IP address, user-agent or referrer. The external site's own privacy policy applies.

## 3. What we do not do

- We do not operate accounts or provide registration or login, and we do not provide cloud sync. The extension does not use Chrome sync storage and does not use cookies for its own data.
- The extension contains no advertising, analytics, telemetry, crash-reporting, session-replay or tracking SDKs, and no advertising identifiers. The device hash described in section 2.4 is used only for license checks and device limits, not to track you across sites or for advertising. The extension does not make its own update-check, favicon or CDN requests; Chrome manages extension updates.
- All executable code is bundled in the extension package. The Mermaid diagram library is loaded locally from the package, not from a CDN; license responses are signed data that the extension verifies, not code.
- We do not sell, rent, trade or transfer user data to data brokers or advertising platforms, and we do not use it for creditworthiness or lending purposes or for purposes unrelated to the extension's single purpose.
- The developer does not relay your AI requests, and the license service does not receive or store your chats or page content; its requests contain only the two hash fields described in section 2.4.
- The extension does not create or upload a browsing-history log. The content script runs on HTTP/HTTPS pages and reports the current page URL to the extension's background process; page content is extracted locally as described in section 1.1 and is sent onward only through the AI flows described in section 2.
- The extension does not ask you to register or log in, and it does not send your name, email address or other identity information to the license service.
- We do not allow humans to read your chats or page content except as permitted under "Limited Use disclosure" above. Third-party providers listed in section 2 process data they receive under their own policies.

## 4. Browser permissions and page access

The extension requests only the permissions needed for its reading and AI features:

| Permission | Why it is needed |
| --- | --- |
| `sidePanel` | The extension's entire user interface is a browser side panel. |
| `alarms` | Schedules feed refresh (every 15 minutes by default) and daily local cleanup of expired chats and tool results. |
| `storage` | Stores settings, AI configuration, license state and temporary session state locally. |
| `tabs` | Reads the active tab's URL/title so the side panel can extract the page you are reading; opens article links and the temporary background tab used by the read-webpage tool; opens local viewer pages. |
| `webNavigation` | Detects real main-frame navigations to invalidate stale extraction caches. |
| `webRequest` | Observes request-completion metadata only, to detect when the temporary read-webpage tab has finished loading. It does not read, modify or block request or response content. |
| Host permissions for `http://*/*` and `https://*/*`, plus a content script on those pages injected at `document_start` | Feeds and AI endpoints can be on any host, and the page you ask about can be any HTTP/HTTPS page. The content script reports the current page URL, extracts page text locally when needed, tracks text selection and single-page-app navigation, and adds no persistent UI; its only visual effect is a brief highlight animation when you click an AI citation to locate a section. |
| `web_accessible_resources` (`assets/mermaid.min.js`) | A locally bundled diagram library loaded by extension pages through `chrome.runtime.getURL`; it is not fetched from a CDN and contains no user data. The file is declared web-accessible to `<all_urls>`, so websites may be able to load this static file and detect that the extension is installed; it contains no extension state. |

The extension does not request `history`, `bookmarks`, `cookies`, `identity`, `downloads`, `debugger`, `management` or `nativeMessaging` permissions, and it does not use `storage.sync` or inject ads or persistent UI into pages.

## 5. Security

- The default AI endpoint and the license service use HTTPS. RSS feed, target webpage and custom AI endpoint requests use the scheme of the URL you configure; a custom `http://` AI endpoint would send your API key and content unencrypted. Use HTTPS endpoints.
- Local extension data is stored unencrypted at rest in your browser profile: this includes feeds, articles, chats, page source snapshots, settings, your AI API key and your license key. It is protected by your browser profile and device access controls, not by extension-level encryption. Anyone with access to your browser profile or device can read it. Use a restricted API key and protect access to your device and browser profile.
- Backup files are encrypted with a passphrase you choose (at least 12 characters; PBKDF2 with 600,000 iterations and AES-256-GCM) and can include your settings, API key and license key. Conversation JSON exports and OPML exports are not encrypted. Keep backup files, exports and passphrases separate and secure.
- License keys and license responses are verified with Ed25519 signatures to check authenticity and detect tampering; a cached access decision is accepted only while its signed deadline is valid.
- No method of transmission or storage is completely secure. The extension does not provide end-to-end encryption between you and your AI provider, feeds, Bing or websites; those recipients can see the data sent to them and ordinary request metadata such as your IP address and user-agent.
- If you believe a credential such as an API key or license key has been exposed, revoke or replace it with the relevant provider, and do not post it in a public issue.

## 6. Changes to this policy

We may update this policy when the extension or its data practices change. We will post the updated policy on this page and revise the "Last updated" date. Where a change is material, we will describe it in the updated policy. This version takes effect when published. This policy supersedes privacy statements in earlier versions and pre-release builds of the extension.

## 7. Contact

For privacy questions or requests about your data, please open an issue at `https://github.com/yexiaochen/rss-ai-reader/issues`. Issues are public: please do not include API keys, license keys, email addresses or private page or chat content; describe your request without sensitive details so we can follow up. If you need to share sensitive details, ask in the issue for a private channel.

You can exercise the local deletion controls described in section 1 yourself, and use **Deactivate** in Settings to remove this device's binding. For server-side records that cannot be removed through Settings (for example, an activation record left after deactivation), contact us through the issue tracker; we will handle deletion requests unless we are required to retain the records for legal or operational reasons.

---

This policy is available in English at `https://yexiaochen.github.io/rss-ai-reader/privacy/` and in Simplified Chinese at `https://yexiaochen.github.io/rss-ai-reader/zh/privacy/`.
