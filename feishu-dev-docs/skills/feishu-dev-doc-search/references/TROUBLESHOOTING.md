# 故障恢复指南

## MCP 连接失败
- 检查是否全局安装 `@larksuiteoapi/lark-mcp`。
- 确认 plugin.json 中的 mcpServers 配置正确。
- 重启 Claude Code 或重新加载插件。

## 搜索无结果
- 问题：关键词不匹配官方术语。
- 解决方案：尝试使用文档中常见英文术语（如 "card message" 而非 "卡片"）。

## 工具调用超时
- 检查网络连接（MCP 需要访问飞书服务器）。
- 如持续失败，建议手动访问 https://open.feishu.cn/document/ 。
