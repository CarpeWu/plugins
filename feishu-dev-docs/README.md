# 飞书开发文档搜索插件

飞书开放平台开发文档搜索 MCP 集成，专用于检索官方 API 文档。

## 功能

- 自动搜索飞书开放平台官方文档
- 基于搜索结果生成准确的代码示例
- 支持中文查询，自动匹配官方术语

## 安装

```bash
# 创建符号链接
ln -s /Users/jaeger/code/plugins/feishu-dev-docs ~/.claude/plugins/feishu-dev-docs
```

重启 Claude Code 后即可使用。

## 使用方式

### 自动触发
直接询问飞书 API 相关问题，Claude 会自动使用此技能：

- "如何发送飞书卡片消息？"
- "飞书机器人事件订阅怎么实现？"
- "tenant_access_token 如何获取？"

### 手动调用
使用斜杠命令：

```
/feishu-dev-docs:feishu-dev-doc-search
```

## 技术实现

- **MCP Server**: `@larksuiteoapi/lark-mcp` (recall-developer-documents)
- **官方文档**: https://open.feishu.cn/document/

## 目录结构

```
feishu-dev-docs/
├── .claude-plugin/
│   └── plugin.json          # MCP 服务器配置
├── skills/
│   └── feishu-dev-doc-search/
│       ├── SKILL.md         # 技能定义
│       └── references/
│           └── TROUBLESHOOTING.md
└── README.md
```

## 故障排查

详见 [skills/feishu-dev-doc-search/references/TROUBLESHOOTING.md](./skills/feishu-dev-doc-search/references/TROUBLESHOOTING.md)。

## 版本

1.0.0
