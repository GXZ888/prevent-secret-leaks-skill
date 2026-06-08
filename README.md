# 🛡️ Prevent Secret Leaks Skill

这是一个专为各类 AI 编程助手（AI Agents / Cursor / Copilot / Claude 等）设计的**安全防御指令集（Skill/Rules）**。

在日常由 AI 辅助编程的过程中，极易发生 AI 将真实的明文 API Key、Token 或密码直接硬编码到代码文件中，并最终被意外推送到开源仓库（如 GitHub）导致资产泄漏的安全事故。

引入本仓库的规则，可以强制在 AI 的底层逻辑中植入安全准则：**绝对禁止硬编码密钥、必须使用环境变量、在 Git Push 前强制自检。**

## 📦 包含的文件及用法

本仓库针对不同类型的 AI 助手提供了三种格式的安全指令：

### 1. 针对 Cursor / GitHub Copilot / 本地代码 AI
👉 **使用文件：** `.cursorrules`

**用法：** 
将本仓库中的 `.cursorrules` 文件直接复制到你正在开发的项目**根目录**下。大多数现代代码 AI 在工作时会自动读取并遵循该文件中的安全预设，确保生成的代码始终使用 `process.env` 或 `.env` 文件读取密码，并在终端执行 push 前进行审核。

### 2. 针对 Claude (Desktop / Web / Project)
👉 **使用文件：** `claude_instructions.txt`

**用法：**
打开 `claude_instructions.txt` 文件，复制其中的 `<security_instructions>...</security_instructions>` 标签段落。前往 Claude 的设置页面，将其粘贴到你的 **"Custom Instructions"（自定义指令）** 或新建项目的 **"Project Instructions"** 设置框中。这样以后的每次对话，Claude 都会牢记安全红线。

### 3. 针对标准的 AI Agent (如 Antigravity 智能体)
👉 **使用文件：** `SKILL.md`

**用法：**
该文件采用标准的 Agent 技能系统元数据格式。你可以直接将本仓库（或者该文件）放入你所使用 Agent 的 `skills` 配置目录中，作为一项全局拦截技能生效。

---

> 🔒 **安全提示**：即使配置了 AI 规则，对于极为关键的生产项目，仍建议在项目中配合部署本地 `.git/hooks/pre-commit` 拦截脚本，以达到 100% 的双重保险。
