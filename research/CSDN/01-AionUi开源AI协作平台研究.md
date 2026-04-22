# AionUi 项目研究：免费开源的 AI 协作平台

## 一、项目概述

AionUi 是一款免费、开源的 AI 协作（Cowork）平台，核心理念是让 AI Agent 与用户在电脑上并肩工作——读取文件、编写代码、浏览网页、自动执行任务。用户可以实时查看 Agent 的所有操作，并始终保持控制权。

**项目基本信息：**

| 属性 | 值 |
|------|------|
| 项目名称 | AionUi |
| 当前版本 | 1.9.19 |
| 许可证 | Apache-2.0 |
| 官方网址 | https://www.aionui.com |
| 开源地址 | https://github.com/iOfficeAI/AionUi |

## 二、项目能做什么？

### 2.1 内置 Agent - 零配置开箱即用

AionUi 内置了完整的 AI Agent 引擎，无需单独安装任何 CLI 工具：

- **无需安装 Agent CLI**：内置 Agent 引擎，安装即可使用
- **无需复杂配置**：登录 Google 账号或粘贴任意 API Key 即可开始
- **完整 Agent 能力**：文件读写、网页搜索、图片生成、MCP 工具
- **20+ 内置专业助手**：Cowork、PPT 制作、Word 文档、Excel 表格、Morph PPT 3D、学术论文写作、财务模型生成器等

### 2.2 多 Agent 模式 - 整合现有 CLI 工具

如果用户已经在使用 Claude Code、Codex、Qwen Code 等工具，AionUi 可以自动识别它们，并提供统一的协作界面：

**支持的 Agent：**
- 内置 Agent（零配置）
- Claude Code
- Codex
- Qwen Code
- Goose AI
- OpenClaw
- Augment Code
- CodeBuddy
- Kimi CLI
- Snow CLI
- Kiro
- Hermes Agent
- Cursor Agent
- 以及更多...

### 2.3 团队协作模式 - 多 Agent 协同工作

AionUi 支持多 Agent 作为团队协同工作：

- **Leader Agent**：接收用户指令，分解任务，委派给团队成员
- **Teammate Agent**：并行执行任务，通过异步邮箱共享结果
- **共享工作空间**：所有 Agent 读写同一文件夹
- **权限隔离**：每个 Agent 有独立的权限确认对话框

### 2.4 跨平台远程访问

AionUi 支持多种远程访问方式：

| 方式 | 说明 |
|------|------|
| WebUI 模式 | 通过浏览器访问，支持局域网、跨网络、服务器部署 |
| Telegram | 通过 Telegram 与 AI Agent 协作 |
| 飞书 (Lark) | 通过飞书机器人进行企业协作 |
| 钉钉 | 支持 AI Card 流式输出 |
| 企业微信 | 企业微信机器人团队协作 |
| 微信 | 个人微信账号集成 |

### 2.5 定时任务 - 24/7 无人值守

AionUi 支持定时任务功能，可以设置 AI Agent 按计划自动运行：

- **自然语言交互**：像聊天一样告诉 Agent 要做什么
- **三种调度模式**：标准 Cron 表达式、固定间隔、一次性触发
- **AI 创建任务**：Agent 可以在对话中自主创建定时任务
- **保持唤醒**：AionUi 会在任务活跃时阻止系统休眠

### 2.6 文档处理能力

AionUi 内置了强大的文档处理能力：

- **PPT 助手**：生成 Morph PPT 动画演示文稿
- **Word 助手**：生成可编辑的 .docx 文档
- **Excel 助手**：生成分析报告、自动格式化、图表生成
- **学术论文写作**：结构化学术论文生成
- **财务模型**：财务模型和预测生成

### 2.7 预览面板

AionUi 内置预览面板，支持 10+ 格式即时查看：

- **文档**：PDF、Word、Excel、PowerPoint
- **代码**：JavaScript、TypeScript、Python、Java、Go、Rust 等 30+ 编程语言
- **标记**：Markdown、HTML
- **图片**：PNG、JPG、SVG、WebP 等
- **其他**：Diff 文件、JSON、XML

## 三、为什么选择 AionUi？

### 3.1 与 Claude Cowork 对比

| 维度 | Claude Cowork | AionUi |
|------|---------------|--------|
| 操作系统 | 仅 macOS | macOS / Windows / Linux |
| 模型支持 | 仅 Claude | Gemini、Claude、DeepSeek、OpenAI、Ollama 等 20+ |
| 交互方式 | 桌面 GUI | 桌面 GUI + WebUI + Telegram / 飞书 / 钉钉 / 微信 |
| 自动化 | 仅手动 | Cron 定时任务 — 24/7 无人值守 |
| 费用 | $100/月 | **免费开源** |

### 3.2 核心优势

1. **零配置 Agent**：内置 Agent，安装即用，无需安装任何 CLI 工具
2. **全模型支持**：支持 20+ AI 平台，包括云服务和本地部署
3. **真正的协作**：AI Agent 不仅能聊天，还能操作文件、执行任务
4. **远程访问**：WebUI + 多平台消息通道，随时随地访问
5. **定时任务**：24/7 无人值守，自动执行
6. **多 Agent 协同**：团队模式，多 Agent 并行工作

## 四、同类项目对比

| 项目 | 特点 | 优势 | 劣势 |
|------|------|------|------|
| **Claude Desktop** | Anthropic 官方客户端 | 官方支持、体验好 | 仅 Claude、仅 macOS、付费 |
| **Cursor** | AI 代码编辑器 | 强大的代码生成能力 | 主要针对开发场景 |
| **Copilot** | GitHub AI 编程助手 | 深度集成 GitHub | 付费、场景单一 |
| **Dify** | 开源 LLM 应用开发平台 | 流程编排、API 部署 | 偏向开发者、配置复杂 |
| **FastGPT** | 知识库问答平台 | 知识库管理、向量检索 | 偏向企业客服场景 |
| **MaxKB** | 智能知识库问答系统 | 开源、RAG 支持 | 部署复杂 |
| **AionUi** | AI 协作平台 | 零配置、多模型、远程访问、定时任务、多 Agent | 桌面应用 |

## 五、如何安装？

### 5.1 系统要求

| 操作系统 | 最低版本 | 推荐 |
|----------|----------|------|
| macOS | 10.15+ | 最新版本 |
| Windows | Windows 10+ | Windows 11 |
| Linux | Ubuntu 18.04+ / Debian 10+ / Fedora 32+ | Ubuntu 20.04+ |

内存：4GB+ 推荐
存储空间：500MB+

### 5.2 下载安装

**方式一：直接下载**

访问 [GitHub Releases](https://github.com/iOfficeAI/AionUi/releases) 页面，下载对应平台的安装包：

- macOS：`.dmg` 安装包
- Windows：`.exe` 安装包
- Linux：`.deb` 或 `.AppImage`

**方式二：Homebrew（仅 macOS）**

```bash
brew install aionui
```

### 5.3 服务器部署

AionUi 支持无头服务器部署，适合云主机、K8s Pod、容器环境：

```bash
# 下载 .deb 包
wget https://github.com/iOfficeAI/AionUi/releases/latest/download/AionUi-linux-amd64.deb

# 安装
sudo dpkg -i AionUi-linux-amd64.deb
sudo apt-get install -f  # 修复依赖
```

服务器部署需要安装 Xvfb 创建虚拟显示：

```bash
sudo apt-get install -y xvfb
```

启动 WebUI 模式：

```bash
xvfb-run --auto-servernum --server-args="-screen 0 1920x1080x24" \
    /usr/bin/AionUi --webui --remote --no-sandbox
```

## 六、如何使用？

### 6.1 快速开始（三步走）

1. **安装** AionUi
2. **登录**：使用 Google 账号登录或输入任意 API Key
3. **开始协作**：内置 AI Agent 已准备就绪

### 6.2 配置 AI 模型

AionUi 支持多种 AI 模型配置方式：

| 模型来源 | 配置方式 |
|----------|----------|
| Gemini API Key | Settings → Gemini Settings |
| OpenAI API Key | Settings → OpenAI Settings |
| Anthropic API Key | Settings → Claude Settings |
| AWS Bedrock | 通过 Aion CLI (aionrs) |
| Ollama / LM Studio | 本地模型 |
| NewAPI Gateway | 20+ 模型统一访问 |

### 6.3 使用内置助手

AionUi 内置了 20+ 专业助手，覆盖办公、创作、开发等多个场景：

- **🤝 Cowork**：自主任务执行（文件操作、文档处理、工作流规划）
- **📊 PPT Creator**：PPT 演示文稿生成
- **📝 Word Creator**：Word 文档生成
- **📗 Excel Creator**：电子表格生成
- **🎓 Academic Paper Writer**：学术论文写作
- **💰 Financial Model Creator**：财务模型生成

### 6.4 定时任务使用

1. 在设置中启用定时任务功能
2. 创建新任务，设置执行时间和频率
3. 绑定到对话，AI 会保留完整上下文
4. 支持三种调度模式：Cron 表达式、固定间隔、一次性

### 6.5 远程访问配置

**WebUI 模式：**

```bash
# 启动 WebUI
bun run webui

# 启用远程访问
bun run webui:remote
```

WebUI 默认监听端口 25808，访问 `http://localhost:25808` 即可。

## 七、技术架构

### 7.1 技术栈

| 层级 | 技术选型 |
|------|----------|
| 桌面框架 | Electron |
| 前端框架 | React 19 |
| 类型系统 | TypeScript |
| 构建工具 | Vite (electron-vite) |
| 样式方案 | UnoCSS + CSS Modules |
| 数据库 | better-sqlite3 |
| 测试框架 | Vitest |

### 7.2 多进程模型

AionUi 是一个 Electron 应用，采用三进程架构：

| 进程 | 路径 | 职责 |
|------|------|------|
| Main Process | `src/process/` | 应用逻辑、数据库、IPC 处理 |
| Renderer Process | `src/renderer/` | React UI 界面 |
| Worker Process | `src/process/worker/` | 后台 AI 任务（gemini、codex、acp workers） |

进程间通信必须通过 IPC 桥接。

### 7.3 WebUI 服务器

WebUI 服务器位于 `src/process/webserver/`，基于 Express + WebSocket：

- Express + WebSocket 实现实时通信
- JWT 认证确保远程访问安全
- 支持网络客户端远程访问 Agent UI

### 7.4 运行模式

AionUi 支持四种运行模式：

| 模式 | 说明 |
|------|------|
| `start` / `cli` | Electron 桌面模式 |
| `webui` | Electron 运行，无窗口，浏览器访问 |
| `server` | 纯 Node.js，无 Electron |

## 八、开发相关

### 8.1 开发环境搭建

```bash
# 克隆项目
git clone https://github.com/iOfficeAI/AionUi.git
cd AionUi

# 安装依赖
bun install

# 启动开发模式
bun start
```

### 8.2 常用命令

| 命令 | 说明 |
|------|------|
| `bun start` | 启动 Electron 开发模式 |
| `bun run webui` | 启动 WebUI 模式 |
| `bun run test` | 运行单元测试 |
| `bun run dist` | 构建发布包 |

### 8.3 技术特点

- **跨平台**：macOS、Windows、Linux 全支持
- **开源免费**：Apache-2.0 许可证
- **隐私优先**：所有数据存储在本地 SQLite 数据库
- **可扩展**：支持 MCP 工具、插件系统、自定义助手
- **自动化**：定时任务、无人值守运行

## 九、适用场景

AionUi 适合以下场景：

| 场景 | 说明 |
|------|------|
| **办公自动化** | 定时生成报告、自动处理文档 |
| **文件管理** | 批量重命名、自动整理文件夹 |
| **数据处理** | Excel 数据分析、自动格式化 |
| **文档生成** | PPT、Word、Markdown 文档制作 |
| **远程协作** | 通过 WebUI 或消息平台远程使用 |
| **多 Agent 协作** | 团队模式，多 Agent 协同完成复杂任务 |
| **AI 编程** | 支持 Claude Code、Codex 等多种 Agent |

## 十、总结

AionUi 是一款功能强大的免费开源 AI 协作平台，其核心特点可以概括为：

1. **零配置**：安装即用，无需安装任何 CLI 工具
2. **全模型**：支持 20+ AI 平台
3. **真协作**：AI Agent 可以操作文件、执行任务，而不仅仅是聊天
4. **远程访问**：WebUI + 多平台消息通道，随时随地使用
5. **定时任务**：24/7 无人值守自动运行
6. **多 Agent**：团队模式，多 Agent 并行协同

如果你正在寻找一款免费、功能全面、跨平台的 AI 协作工具，AionUi 是一个值得尝试的选择。

---

**参考资料：**
- 官方网站：https://www.aionui.com
- GitHub 仓库：https://github.com/iOfficeAI/AionUi
- 官方文档：https://github.com/iOfficeAI/AionUi/wiki
