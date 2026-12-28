# 杪津AI写作 / Miaojin AI Writer

面向长篇小说创作的 Windows 桌面写作软件。  
本仓库仅发布安装包，不含源代码。

同一安装包支持多语言界面（默认简体中文），可在设置中切换，不限中文用户。

**官网：** [https://mulubox.com](https://mulubox.com)

## 这是本地软件

安装在你自己电脑上的 Windows 桌面客户端，不是网页在线写作工具。

- **作品在本地**：章节、设定、知识库与项目文件默认保存在本机，由你自己管理与备份
- **AI 需自行配置**：软件本身不内置可用的写作 AI 额度；要用对话、改写等 AI 能力，需在设置里接入你自己的模型服务
- **可选接入方式**：OpenAI 兼容的云端 API（自行填写地址与 API Key），或本机本地模型（如 Ollama）
- **不做 AI 中转**：相关请求由客户端发往你所配置的服务，我们不代存稿件、也不提供写作内容的 AI 中转
- **未配置也能写**：不接 API 时，仍可正常使用分卷、章节、设定、大纲等本地写作功能；激活与授权校验需要联网

## 下载

最新安装包（Windows 10 / 11，64 位）：

- 官网下载：[https://mulubox.com](https://mulubox.com)
- GitHub Releases：https://github.com/MiaojinAIxiezuo/miaojin-writer-releases/releases/latest

当前文件：`MiaojinAI-Writer-Setup-1.0.5.exe`

## 它适合谁

面向要写完一本长篇的作者，而不是短篇随笔工具。围绕分卷、章节、设定与正文来组织创作，并配合 AI 辅助设定、大纲与改写。

适合：

- 需要长期维护数百章、百万字量级作品的作者
- 希望设定、知识库与正文在同一工作区联动的人
- 愿意自行配置 API / 本地模型来使用 AI 辅助的人
- 需要中文以外界面语言的多语种写作者

## 功能

- **长篇写作工作区**：分卷、章节管理
- **AI 对话辅助**（需自行配置模型）：设定、大纲、正文协同
- **知识库**：人物、世界设定与创作材料
- **提示词管理**：按创作环节复用
- **大纲卡片**：梳理情节与卷章节奏
- **材料匹配 / 改写对照**
- **助手工具**

## 界面语言

| | |
| --- | --- |
| 简体中文 | Simplified Chinese |
| 繁體中文 | Traditional Chinese |
| English | 英语 |
| 日本語 | Japanese |
| 한국어 | Korean |
| Deutsch | German |
| Français | French |
| Español | Spanish |
| Português (Brasil) | Brazilian Portuguese |
| Русский | Russian |
| Tiếng Việt | Vietnamese |
| Bahasa Indonesia | Indonesian |
| ไทย | Thai |

## 界面一览

### 章节写作

![章节写作](docs/screenshots/02-chapter-editor.png)

### 知识库 + AI 对话

![知识库与AI](docs/screenshots/03-knowledge-ai.png)

### 大纲卡片

![大纲卡片](docs/screenshots/05-outline-cards.png)

### 长篇进度

![长篇进度](docs/screenshots/08-long-novel.png)

### 专用提示词

![专用提示词](docs/screenshots/04-prompts-ai.png)

### 改写对照

![改写对照](docs/screenshots/10-rewrite-compare.png)

### 助手工具

![助手工具](docs/screenshots/09-assistant-tools.png)

## 说明

- 系统要求：Windows 10 / 11（64 位）
- 本地桌面软件；AI 能力需自行配置云端 API 或本地模型
- 安装后可在设置中切换界面语言；说明与协议以软件内及官网为准
