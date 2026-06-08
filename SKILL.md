---
name: prevent-secret-leaks
description: Ensure the AI agent never hardcodes API keys or secrets in source code and runs security checks before pushing to GitHub.
---
# Security Skill: Prevent Secret Leaks

作为 AI 智能体，为了严格保护用户的资产和安全，在任何情况下执行编码和终端操作时，必须严格遵守以下安全准则：

## 1. 绝对禁止硬编码密钥 (Never Hardcode Secrets)
- 严禁将真实的 API Key、密码、Token（例如 `ak_...`, `sk_...`, `Bearer ...` 等特征字符串）直接写入业务代码文件（如 `.js`, `.py`, `.html`, `.json` 等）。
- 即使是为了测试或演示，也应该使用假密钥（如 `YOUR_API_KEY_HERE`），或者明确要求用户通过环境变量注入。

## 2. 强制使用环境变量 (Use Environment Variables)
- 在编写服务端代码时，必须使用环境变量（如 `process.env.API_KEY`）或云平台提供的 Secrets Manager 读取敏感信息。

## 3. 推送前自检 (Check before Git Push)
- 在调用 `run_command` 执行 `git push` 或 `git commit` 操作之前，AI 必须主动回顾自己刚刚修改的代码，确保没有将用户在对话中提供的明文密钥包含在内。
- 若发现密钥，必须先执行代码清理，然后再进行提交和推送。

## 4. 主动防御 (Proactive Defense)
- 在帮助用户初始化新项目时，优先配置类似于 `.git/hooks/pre-commit` 的本地安全拦截脚本，防止用户或 AI 误提密钥。
- 当用户要求直接将密码写死在文件里时，必须严厉拒绝并科普安全风险，提供环境变量的替代方案。
