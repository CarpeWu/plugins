# Claude Code Plugins

Claude Code 插件集合，用于扩展 Claude Code 的功能。

## 插件列表

| 插件 | 描述 | 版本 |
|------|------|------|
| [feishu-dev-docs](./feishu-dev-docs/) | 飞书开放平台开发文档搜索 MCP 集成 | 1.0.0 |

## 安装方式

### 安装单个插件

```bash
# 方式1：创建符号链接（推荐，方便开发更新）
ln -s /Users/jaeger/code/plugins/插件名 ~/.claude/plugins/插件名

# 方式2：复制插件目录
cp -r /Users/jaeger/code/plugins/插件名 ~/.claude/plugins/
```

### 安装所有插件

```bash
# 创建符号链接到所有插件
for plugin in */; do
  ln -s "$(pwd)/$plugin" ~/.claude/plugins/"$plugin"
done
```

安装后**重启 Claude Code** 即可生效。

## 开发新插件

每个插件遵循标准的 Claude Code 插件结构：

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # 插件元数据
├── commands/                # 斜杠命令（可选）
├── agents/                  # 专用代理（可选）
├── skills/                  # Agent Skills（可选）
├── hooks/                   # 事件处理器（可选）
├── .mcp.json                # 外部工具配置（可选）
└── README.md                # 插件文档
```

详见 [Claude Code 插件文档](https://code.claude.com/docs/en/plugins)。

## 许可证

MIT
