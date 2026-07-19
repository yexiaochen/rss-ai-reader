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

### Step 1: Configure Your AI Model (BYOK)
1. Click the **`Gear`** (Settings) icon in the top-right corner of the sidebar.
2. In the **`AI API Configuration`** section:
   - Enter your LLM API endpoint URL (e.g., DeepSeek: `https://api.deepseek.com/v1`, or compatible custom URLs).
   - Enter your personal `API Key`.
   - Click **`Fetch Models`** to automatically retrieve all models available under your Key.
   - Select your preferred model from the dropdown.
3. Click the **`Save Config`** button in the top-right corner.

### Step 2: Subscribe to RSS Feeds
1. Navigate to the **`Feeds`** tab on the main screen.
2. Click the **`Subscribe Feed`** button:
   - **Single Feed**: Enter your target RSS URL (e.g., `https://36kr.com/feed`) and click "Subscribe".
   - **Bulk Import**: Click **`Import OPML`** to upload your `.opml` subscription file from another RSS reader.
3. Return to the main list and click **`Refresh All`** to fetch latest articles.

### Step 3: Immersive Reading & AI Interaction
1. **Clean Reading View**: Click on any article card. The extension extracts clean article body using Readability, hiding sidebar elements and ads.
2. **One-Click Quick Actions**: Use the AI command shortcut buttons (e.g., Summarize, Outline, Explain, Translate) on top of the article body to get instant AI summaries.
3. **Contextual Chat**: Click on the **`AI Copilot`** tab. You can ask any question about the current article (e.g., "What are the core arguments mentioned here?"). The AI will formulate answers based strictly on the article body context.

## Feedback and Support

If you encounter any bugs or have feature requests, please submit an issue via the [Issues Page](https://github.com/yexiaochen/rss-ai-reader/issues).

## License

This public repository (including documentation and Pages content) is licensed under the [MIT License](./LICENSE). The core application source code remains private.
