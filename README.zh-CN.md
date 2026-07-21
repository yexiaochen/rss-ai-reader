# RSS AI Reader

> **[English](./README.md)** | **[官方展示主页](https://yexiaochen.github.io/rss-ai-reader/)**

RSS AI Reader 是一款基于 **Plasmo** & **React 19** 框架构建的智能 Chrome 侧栏 (Side Panel) RSS 阅读器。它深度集成先进大语言模型（LLM），在浏览器侧边栏中提供本地优先的网页正文提取、多模式智能 RAG 检索切片以及高自由度的 AI 对话。

---

## 核心特性 & 深度技术亮点 (3x3 矩阵)

### ⚡ 1. 8步智能网页正文提取管线 (Page Extraction Engine)
针对现代动态单页应用 (SPA) 复杂的 DOM 结构，开发了专门的 **8 步正文提取管线**（在侧栏处于“对话”模块时自动对当前活动网页触发）：
- 结合 **DOM 稳定度检测 (Quiescence)**，基于 MutationObserver 与 SPA 框架 Marker 自动感知渲染完成。
- 内置 **Mozilla Readability** 与 **CETD (文本密度评分算法)**，构建 3 层动态降级兜底方案（Readability → CETD → Fullbody，含 50 字符质量地板质保）。
- 实施 **4 轮 DOM 路径映射噪点清洗**（精确防御弹窗并保护 Giscus/Disqus 等评论系统）与最大 5MB 安全拦截，指数退避自愈重试，后台静默提取出无广告、零干扰的高保真 Markdown 正文作为 AI 纯净上下文。

### 🧠 2. 比例自适应 Token 预算 & 自适应纯聊天 (Token Budget & Pure Chat)
搭载自研的 **Token 比例按需缩放算法**，并支持自动与手动的双轨纯聊天模式：
- **RAG 模式自适应**：根据模型上下文窗口（如 DeepSeek V4 的 1M tokens），自动在“全文发送、段落 BM25 检索、大纲提炼”中缩放。
- **自适应纯聊天**：当浏览非 HTTP 网页（如新建标签页、`chrome://` 页面）时，侧栏会自动智能切入 **“纯聊天模式”**。用户也可以随时手动将上下文模式（Context Mode）设置为“无”，充当干净的随身 AI 助理。

### 🔍 3. 划词快捷对话与 DOM 角色感应 (Highlight Q&A & Role Awareness)
Content Script 实时监听宿主网页的鼠标划词与选区变更，实现精准的**划词快捷对话**：
- 内置高频防抖逻辑，智能判定选区节点在 DOM 树中的角色（是 **CODE 代码块**、**HEADING 标题** 还是 **TEXT 常规文本**）。
- 侧栏输入框上方自动关联浮现划词状态气泡，发送对话时自动将选区内容作为上下文带入 Prompt 中（也可点击气泡随时取消关联）。

### 📊 4. Mermaid 流程图智能纠错与全屏渲染 (Mermaid Auto-Fix & View)
支持大模型在侧边栏中直接流式输出 Mermaid 结构图表（流程图、时序图、甘特图等）：
- 内置 **Mermaid 语法自愈修复流**——当侧栏渲染遇到编译语法错误时，提供一键 AI 修复按钮。点击后自动抓取错误信息与原始代码送交 AI 重新修复语法并刷新呈现。
- 支持一键跳转独立标签页，开启高保真、可自适应缩放的全屏 Mermaid Diagram 深度阅读。

### 🔄 5. 后台 Port 流式通信中转 (Port-Based SW Streaming)
所有的大模型接口调用统一在 **Service Worker (SW) 后台进程** 中执行，彻底避开前端跨域 CORS 拦截：
- 采用 **chrome.runtime.Port 长连接协议**，将大模型的 incremental token 增量流式推送给前端。
- 完美解析并拆分 **DeepSeek 思维链 (reasoning/thinking tokens)** 渲染，并能够实时流式呈现 AI 调用工具（Tool Calling，如 `search_page`, `get_section_by_heading`）的执行轨迹。
- 内置 Keepalive 心跳机制，防止 Service Worker 在处理超长 Reasoning/Thinking 耗时阶段被浏览器静默休眠。

### 🧭 6. SPA 动态路由追踪与窗口隔离 (SPA Route Hijacking & Window Guard)
克服了常规浏览器插件在单页应用页面内切换导航时数据无法刷新或失效的痛点：
- 通过 Monkey-patch 劫持 HTML5 `history.pushState` 与 `history.replaceState` 接口并监听 `popstate`，实现无感知的前端路由切换自动、静默重新提取正文。
- 配合多窗口隔离机制（`hostWindowIdRef`）防止多浏览器窗口间的数据污染。

### 🌐 7. AI 异步后台标题翻译 (Async Title Translation)
如果你订阅了大量英文技术博客（如 Substack、Medium 等）：
- 后台 Service Worker 能够以异步任务队列形式，静默、平滑地将非中文标题自动翻译为更符合中文阅读习惯的优雅译文，无需阻塞你的前台阅读或刷新，极大降低海外资讯吸纳的认知负荷。

### 📂 8. OPML 标准无损互迁 (Feedsmith Engine)
集成现代高性能 `feedsmith` 引擎，解析 OPML 1.0/2.0 标准订阅备份。解析效率相较于传统的、处于停滞状态的 `rss-parser` 提升 **4-5 倍**，支持与 Feedly、Inoreader、NetNewsWire等传统阅读器无损迁移。

### 🔒 9. 本地优先与 IndexedDB 强力隐私保障 (Privacy-First Offline Storage)
- 本插件不设任何云端服务器，无需注册账户，全离线运行。
- 基于 Promise 包装的高速本地 **IndexedDB** 数据库（通过 `idb` 库封装），在本地安全存储你的订阅源、阅读历史（已读/未读）、AI API 密钥和所有会话上下文，隐私权 100% 掌握在你自己手中。

---

## 🚀 极速使用指南

### 第一步：配置您的 AI 接口
1. 点击侧边栏右上角的 **`齿轮`** (设置) 按钮进入设置面板。
2. 在 **`AI API 配置 (AI API Configuration)`** 区域填写：
   - **API 接口地址 (API Endpoint Url)**：填写您大模型服务的 API 基址（如 DeepSeek 官方端点：`https://api.deepseek.com/v1`）。
   - **API 密钥 (API Key)**：粘贴您的秘钥。
   - 点击 **`测试连接 (Test Connection)`**，系统将即时发起握手，若成功则会亮起绿色连接标记。
   - 点击 **`拉取模型 (Fetch Models)`**，插件将自动获取该 Key 下所有可用大模型，并在 **`当前选择模型`** 中供您挑选。
3. 点击设置面板右上角的 **`保存配置 (Save Config)`**。

### 第二步：订阅您的 RSS 源
1. 在侧边栏顶部的主导航栏上，选择并进入 **`RSS`** 选项卡下的 **`订阅源 (Feeds)`** 子页面。
2. 点击 **`订阅源 (Subscribe Feed)`** 展开面板：
   - **单源订阅**：直接输入订阅地址（如 `https://www.tmtpost.com/rss.xml`）并点击 **`添加 (Subscribe)`**。
   - **批量导入**：展开 **`导入 OPML (Import OPML)`** 栏目，选取您的 `.opml` 备份文件即可秒级完成批量订阅。
3. 返回主导航的 **`未读 (Unread)`** 或 **`全部 (All)`** 列表，点击 **`刷新全部 (Refresh All)`**，最新文章即刻拉取完毕。

### 第三步：极速网页跳转与 AI 深度对话 (核心交互流)
1. **活动页面跳转**：在文章列表中点击任何文章卡片。插件会自动**将当前的活动浏览器标签页跳转至该文章的原始链接**，并在侧栏中将其标记为已读。
2. **正文静默提取**：点击侧栏顶部的模式按钮，从 **`RSS`** 切换到 **`对话`** 选项卡。当侧栏识别到你正在浏览刚才打开的网页时，Content Script 自动在后台启动 **8步正文提取管线**，瞬时提取出纯净的 Markdown 正文并展示就绪状态。
3. **一键 AI 快捷指令**：在“对话”面板顶部，点击内置指令按钮（**`总结`**、**`提炼`**、**`解读`**、**`翻译`**）。AI 会立刻基于提取出来的纯净正文流式输出摘要和分析。
4. **沉浸式划词直接对话**：在浏览正文或任何网页时，用鼠标**选中感兴趣的段落、代码块或技术概念**。你会在侧栏对话框上方看到自动关联浮现的 **[选区] 气泡**（显示高亮字符数与节点类型）。发送问题时选区会自动附带为上下文（也可随时点击气泡取消关联），配合你的提问（如：“解释这行代码的操作细节”、“翻译这段话”），AI 助手将基于所选内容精准解答！
5. **自由纯聊天模式**：当你在新建标签页、`chrome://` 等浏览器系统页面时，侧栏会自动检测并开启 **“纯聊天模式”**。你可以随时像使用常规网页版 AI 那样与它聊天。而在常规网页下，你也可以在输入框下方的模式选择中将上下文选为 **“无”**，从而一键切入纯粹的自由会话。

---

## 🛠️ 参与贡献与开发

本仓库为产品的公开文档和 Pages 官网托管仓。

1. **项目构建依赖**（如果你拥有核心开发仓库并希望本地运行）：
   - 本项目依赖 Plasmo SDK，使用 **enpm** 作为包管理工具。
   - 依赖安装：`enpm install`
   - 开发调试：`enpm run dev`（支持 HMR 热重载）
   - 打包生产：`enpm run build`
2. **提交反馈**：
   - 如果你在使用打包发布的离线版本中遇到任何问题，欢迎随时在 [Issues](https://github.com/yexiaochen/rss-ai-reader/issues) 页面提交，我们将根据你提交的 Bug Report / Feature Request 进行核心仓库的代码迭代和修复。

## 许可证

本公开仓库（包含产品文档、发行说明及官方落地页静态源码）基于 **[MIT License](./LICENSE)** 开源协议。核心插件底层应用源代码由原作者保持私有。
