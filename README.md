# RSS AI Reader

> **[简体中文](./README.zh-CN.md)** | **[Official Landing Page](https://yexiaochen.github.io/rss-ai-reader/)**

RSS AI Reader is an intelligent Chrome Side Panel RSS reader built on top of **Plasmo** and **React 19**. It features seamless integration with Large Language Models (LLMs) to provide privacy-first high-fidelity webpage content extraction, adaptive RAG slicing, and contextual sidebar chat.

---

## Technical Features & Highlights

### ⚡ 1. 8-Step Page Extraction Engine
Designed for modern dynamic Single Page Applications (SPAs) with complex DOM trees, our custom **8-step page extraction pipeline** provides:
- **DOM Quiescence Tracking**: Automatically waits for lazy-loaded assets and JS-rendered elements to complete.
- **Mozilla Readability & CETD (Text Density Scoring)**: Combined into a robust 3-way fallback strategy (Readability → CETD → Fullbody Fallback).
- **DOM Size Safeguards**: Safely handles large parsed DOM structures (up to 5MB) to compile pristine, ad-free Markdown contents in milliseconds.

### 🧠 2. Proportional Token Budgeting & Multi-Mode RAG
Features a custom **proportional token allocation and scaling algorithm**. Before dispatching prompts to the LLM, the extension dynamically checks the model's active context window (e.g. DeepSeek V4's 1M tokens) and intelligently selects the best RAG context format:
- **Full Context**: Injects the complete extracted webpage when the text size fits comfortably in the token budget.
- **BM25 Retrieval Mode**: Chunks the webpage and utilizes the **Okapi BM25** algorithm locally to retrieve only the most relevant paragraphs.
- **Outline Mode**: Dynamically falls back to structural heading outlines to ensure core information density.
- **Zero-Context (Chat) Mode**: Provides clean, generic conversation without webpage overhead.

### 💬 3. Automatic & Manual Dual-Track "Pure Chat Mode"
In addition to deep webpage reading, the extension features a versatile **Pure Chat Mode**:
- **Smart Auto-Adaptation**: When you browse non-HTTP webpages (such as `about:blank`, New Tab, or `chrome://` system configuration pages), the sidepanel automatically detects that content scripts cannot be injected and seamlessly switches into **"Pure Chat Mode"**.
- **On-Demand Assistant**: In standard web contexts, you can manually switch your Context Mode to **"None"** at any time to bypass webpage noise and use the sidebar as your generic AI coding and writing assistant.

### 🔍 4. Interactive Selection & DOM Role Awareness
The Content Script actively monitors mouse highlights and selection changes on the host page to enable seamless **Highlight Selection Dialogues**:
- Integrates high-frequency debouncing and detects node roles (such as **CODE blocks**, **HEADINGs**, or standard **TEXT** paragraphs).
- A selection badge will float above the sidebar input box in real time. Simply click it to sync the highlighted text directly as context, avoiding the hassle of copying and pasting code or quotes manually.

### 📊 5. Mermaid Diagram Auto-Fix & Fullscreen Rendering
Renders Mermaid flowcharts, sequential diagrams, and mindmaps directly within the chat bubble:
- **Self-Healing Background Pipeline**: Powered by `chrome.storage.local` event listeners. When rendering faults occur, the background worker quietly catches the syntax errors and dispatches a healing prompt to the LLM to auto-fix the syntax on-the-fly.
- Supports single-click fullscreen high-fidelity zoom inside a separate browser tab.

### 🔄 6. SW Port-Based Streaming Communication
All LLM API calls are executed strictly within the **Service Worker (SW) background process** to 100% bypass CORS cross-origin blocks:
- Employs the **chrome.runtime.Port connection protocol** to push incremental token streams to the Side Panel.
- Fully parses and renders **DeepSeek Reasoning (thinking) tokens** alongside stream-rendered tool invocations (Tool Calling, such as `search_page`, `get_section_by_heading`).
- Integrates keepalive heartbeats to prevent Chrome from aggressively putting the Service Worker to sleep during prolonged AI thinking phases.

### 🌐 7. Async Background Title Translation
If you subscribe to global newsletters or Substacks:
- A Service Worker background queue quietly translates non-Chinese feed titles into elegant, contextually accurate Chinese in an asynchronous pipeline, reducing information cognitive load without blocking your browsing.

### 📂 8. Standard OPML Integration via Feedsmith
Utilizes the high-performance `feedsmith` parser (achieving **4-5x faster** parsing benchmarks than the legacy `rss-parser`). Easily import and export OPML 1.0/2.0 standard subscription lists from Feedly, NetNewsWire, or Inoreader with zero loss.

### 🔒 9. Privacy-First Local IndexedDB Architecture
- Zero cloud servers, no account registrations required, completely offline-first.
- All subscription sources, article details, read/unread states, chat history, and API configurations are saved in your local **IndexedDB** database (encapsulated using high-performance Promise-based `idb`), ensuring complete ownership of your personal data.

---

## 🚀 Quick Start Guide

### Step 1: Configure Your AI Connection
1. Click the **`Gear`** (Settings) icon in the top-right corner of the sidebar to open the Settings panel.
2. In the **`AI API Configuration`** section, fill in the following:
   - **API Endpoint Url**: Enter your LLM base address (e.g. DeepSeek official API: `https://api.deepseek.com/v1`).
   - **API Key**: Paste your secret key.
   - Click **`Test Connection`** to run an instant handshake. A green badge indicates success.
   - Click **`Fetch Models`** to automatically retrieve all models available under your Key, then select your desired model from the dropdown.
3. Click the **`Save Config`** button in the top-right corner.

### Step 2: Subscribe to RSS Feeds
1. In the main sidebar header navigation, select the **`Feeds`** sub-tab under the **`RSS`** tab.
2. Click **`Subscribe Feed`** to expand the feed subscription panel:
   - **Single Feed**: Paste your target RSS feed URL (e.g. `https://www.tmtpost.com/rss.xml`), and click **`Subscribe`**.
   - **Bulk Import**: Expand the **`Import OPML`** section, click **`Import OPML File`**, and select your `.opml` backup file to import all feeds at once.
3. Return to the main list (click **`Unread`** or **`All`**), and click the **`Refresh All`** button to load the latest articles.

### Step 3: Fast Page Navigation & Deep AI Chat (Core Interaction Flow)
1. **Host Page Navigation**: Click any article card in your RSS list. The extension automatically **navigates your active browser tab to the article's original link** and marks the item as read in the sidebar.
2. **Silent Web Extraction**: Click the module toggle button in the sidebar header to switch from **`RSS`** to **`Chat`**. When the sidebar detects you are viewing the newly navigated article page, the Content Script immediately starts the **8-step extraction pipeline** in the background, making the pure Markdown context ready for chat.
3. **One-Click Quick Actions**: At the top of the Chat panel, click any built-in action shortcut (**`Summarize`**, **`Outline`**, **`Explain`**, **`Translate`**). The AI instantly compiles an summary and comment above the text.
4. **Seamless Highlight & Selection Q&A**: When reading any article or browsing any webpage, simply **highlight any code snippet, technical term, or paragraph** with your mouse. A floating **[Selection] badge** will instantly appear above the sidebar input. Click it once to bind the selection as context, type your request (e.g., "Explain this block of code", or "Translate this phrase"), and the AI will respond instantly with extreme precision!
5. **Flexible Free Chatting**: When you are on a blank tab, New Tab, or a `chrome://` system page, the sidepanel automatically activates **"Pure Chat Mode"** so you can talk with the AI freely. In standard web contexts, you can also toggle the Context Mode selector below the input to **"None"** to initiate a clean, unrestricted conversation.

---

## 🛠️ Contribution & Development

This repository hosts public documentation and website assets for GitHub Pages.

1. **Build Requirements** (for core developers working with private codebase):
   - Uses **enpm** as the required package manager.
   - Install dependencies: `enpm install`
   - Run in development (HMR active): `enpm run dev`
   - Build for production production package: `enpm run build`
2. **Feedback & Reports**:
   - Encountered any bugs or have feature suggestions? Feel free to submit an issue via the [Issues Page](https://github.com/yexiaochen/rss-ai-reader/issues).

## License

This public repository (including docs, release notes, and static page sources) is licensed under the **[MIT License](./LICENSE)**. The core application codebase remains private.
