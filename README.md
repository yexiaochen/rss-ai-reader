# RSS AI Reader

> **[简体中文](./README.zh-CN.md)**

An intelligent Chrome Side Panel RSS reader built with Plasmo. It features deep integration with Large Language Models (LLMs) to provide webpage content extraction, quick summarization, and context-based Q&A directly in your browser sidebar.

## Core Features

- 📱 **Smart Side Panel Layout**: Split-screen design for simultaneous article reading and AI Copilot dialogue.
- ⚡ **One-Click Web Extraction**: Powered by Mozilla Readability to extract clean article content, block ads, and generate structured summaries.
- ⚙️ **Customizable Quick Actions**: Built-in or customized LLM prompt templates (Summarize, Outline, Explain, Translate) with single-click execution.
- 🧠 **Custom LLM Providers**: Set your own API Endpoint and API Key. Supports automatic model list fetching.
- 🔒 **Privacy-First**: All configurations, subscription lists, and article history are saved locally in your browser's IndexedDB. No cloud servers are involved.

## Installation

### Method 1: Chrome Web Store (Recommended)
*Coming soon...*

### Method 2: Manual Installation (Offline Extension)
1. Go to the [Releases](https://github.com/yexiaochen/rss-ai-reader/releases) page of this repository.
2. Download the latest `chrome-mv3-prod.zip` package and extract it to a local folder.
3. Open Google Chrome and navigate to `chrome://extensions/`.
4. Turn on the **"Developer mode"** switch in the top-right corner.
5. Click the **"Load unpacked"** button in the top-left corner and select the extracted folder.

## Usage Guide

Get started with RSS AI Reader in just three simple steps:

### Step 1: Configure Your AI API Connection
1. Click the **`Gear`** (Settings) icon in the top-right corner of the sidebar to open the Settings panel.
2. In the **`AI API Configuration`** section, fill in the following:
   - In the **`API Endpoint Url`** field, enter your LLM base address (e.g., DeepSeek official API: `https://api.deepseek.com/v1`).
   - In the **`API Key`** field, paste your secret key.
   - We highly recommend clicking the **`Test Connection`** button to verify the connection status.
   - Once connected, click **`Fetch Models`**. The extension will automatically retrieve all models available under your Key.
   - Select your desired active model from the **`Currently Selected Model`** dropdown.
3. Click the **`Save Config`** button in the top-right corner of the Settings header to apply changes.

### Step 2: Subscribe to RSS Feeds
1. Click on the **`Feeds`** tab in the main sidebar header.
2. Click **`Subscribe Feed`** to expand the feed subscription panel:
   - **Single Feed**: Paste your target RSS feed URL (e.g., `https://36kr.com/feed`) into the **`Feed URL`** field, and click **`Subscribe`**.
   - **Bulk Import**: Expand the **`Import OPML`** section, click **`Import OPML File`**, and select your `.opml` backup file to import all feeds at once.
3. Return to the main list (click **`Unread`** or **`All`**), and click the **`Refresh All`** button to load the latest articles.

### Step 3: Immersive Reading & AI Copilot Chat
1. **Clean Reading View**: Click on any article card. The extension extracts clean article body using Readability, filtering out webpage advertisements and sidebars.
2. **One-Click Quick Actions**: On top of the article body, you will find built-in quick action shortcut buttons (**`Summarize`**, **`Outline`**, **`Explain`**, **`Translate`**). Click any of them to immediately generate an **`AI Summary`** and **`AI Comment`** above the text. (You can customize and reorder these actions under **`Quick Action Configuration`** in settings).
3. **Contextual Chat**: Toggle the view mode button in the header from **`Reader`** to **`AI Copilot`**. You can enter questions directly in the chat box to ask about any detail of the current article (e.g., "What are the core arguments mentioned here?"). The AI Copilot will answer accurately based on the context of the extracted article body.

## Feedback and Support

If you encounter any bugs or have feature requests, please submit an issue via the [Issues Page](https://github.com/yexiaochen/rss-ai-reader/issues).

## License

This public repository (including documentation and Pages content) is licensed under the [MIT License](./LICENSE). The core application source code remains private.
