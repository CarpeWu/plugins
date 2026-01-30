---
name: feishu-dev-doc-search
description: 当用户询问飞书开放平台 API、开发文档、卡片消息、机器人、事件订阅或相关实现细节时，使用此技能搜索官方文档并提供准确内容与链接。
version: 1.0.0
compatibility: Requires feishu-dev-docs MCP server (recall-developer-documents)
allowed-tools:
  - recall_developer_documents
  - feishu-dev-docs.*
user-invocable: true
---

# 飞书开发文档搜索 Skill

## 1. 触发场景与约束
- **适用**：用户询问飞书开放平台任何 API、SDK、使用方法、示例代码、错误码、权限配置等。
- Acquired examples:
  - "如何发送飞书卡片消息？"
  - "飞书机器人事件订阅怎么实现？"
  - "tenant_access_token 如何获取？"
- **不适用**：非飞书官方文档问题（如第三方库实现、通用编程问题）。

## 2. 自由度级别（DoF）
**DoF 1（引导式解决）**：
严格基于 MCP 搜索结果生成回答。如果搜索结果不足，可进行一次补充查询（调整关键词）。如果仍无相关文档，报告"未找到官方文档"并建议访问 https://open.feishu.cn/document/ 。**严禁**编造或基于记忆生成飞书 API 细节。

## 3. 前置检查
- 确认 feishu-dev-docs MCP server 已配置并可用。
- 如果工具调用失败，立即报告错误并停止。

## 4. 执行流程

### 步骤 1：理解查询并制定搜索关键词
- 提取用户问题中的核心 API、功能或错误码。
- 生成 1-3 组精确关键词（优先使用官方术语，如 "interactive card"、"send message API"）。

### 步骤 2：调用文档搜索工具
- 使用 MCP 工具（recall_developer_documents 或 feishu-dev-docs 命名空间工具）执行搜索。
- 参数：用户原始问题 + 优化关键词。
- 要求返回：文档标题、链接、关键段落摘要。

### 步骤 3：总结与呈现
- 结构化输出：
  1. 核心回答（基于官方文档）。
  2. 关键代码示例（如果文档中有）。
  3. 官方文档链接（必须提供）。
  4. 如需更多细节，附带额外链接。
- 如果结果为空：诚实说明并引导至官网搜索。

## 5. 错误处理与恢复
- 参考 `references/TROUBLESHOOTING.md`。
- 常见错误：
  - MCP 未配置 → 指导用户检查 plugin 配置。
  - 无结果 → 建议用户调整问题描述或直接访问官网。

## 6. 输出规范
- 始终包含官方文档链接。
- 使用 Markdown 表格呈现多条结果。
- 最终回答以中文呈现（匹配飞书文档语言）。
