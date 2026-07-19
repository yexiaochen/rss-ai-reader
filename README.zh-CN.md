# RSS AI Reader

> **[English](./README.md)**

RSS AI Reader 是一款基于 Plasmo 构建的智能 Chrome 侧栏 RSS 阅读器。它深度集成大语言模型（LLM），在浏览器侧边栏中提供网页正文提取、一键提炼总结以及基于上下文的检索问答。

## 核心特性

- 📱 **智能侧栏布局**：阅读与对话并重，支持双栏并排交互与无缝流式展示。
- ⚡ **一键网页提取**：基于 Mozilla Readability 精准提取正文、去除广告干扰，并由 AI 自动生成结构化摘要。
- ⚙️ **快捷指令自定义**：内置并支持高度自定义快捷提示词模板（总结、提炼、解读、翻译），点击即触发或填充。
- 🧠 **自定义 AI 模型**：自由配置 API 地址及密钥，支持自动拉取模型列表，灵活掌控算力。
- 🔒 **本地隐私保护**：所有订阅源、配置和文章历史均加密存储于本地 IndexedDB 中，绝不上传云端服务器。

## 安装指南

### 方法 1：Chrome 应用商店安装（推荐）
*即将上线...*

### 方法 2：离线手动安装（开发者模式）
1. 前往本仓库的 [Releases](https://github.com/yexiaocheen/rss-ai-reader/releases) 页面。
2. 下载最新版的 `chrome-mv3-prod.zip` 压缩包，并在本地解压。
3. 打开 Chrome 浏览器，访问地址：`chrome://extensions/`。
4. 勾选右上角的**“开发者模式”**开关。
5. 点击左上角的**“加载已解压的扩展程序”**，选择刚刚解压出的文件夹即可完成安装。

## 问题反馈

如果您在使用过程中遇到任何 Bug，或有新的功能建议，欢迎前往 [Issues 页面](https://github.com/yexiaocheen/rss-ai-reader/issues) 提交反馈。

## 授权协议

本公开仓库（包括文档及 Pages 静态网页资源）采用 [MIT License](./LICENSE) 授权。插件的核心应用程序源码保持私有。
