# my-first-mcp

我的第一个 MCP (Model Context Protocol) 服务器

## 功能

### 工具

- **hello_world** - 返回问候语
  - 参数: `name` - 要问候的名字

- **get_current_time** - 获取当前时间
  - 参数: `timezone` - 时区（如 'Asia/Shanghai'）

### 资源

- **config://app-settings** - 应用配置信息

## 安装

```bash
npm install
npm run build
```

## 使用

在 Claude Desktop 或其他 MCP 客户端中配置:

```json
{
  "mcpServers": {
    "my-first-mcp": {
      "command": "node",
      "args": ["/path/to/my-first-mcp/dist/index.js"]
    }
  }
}
```

## 开发

```bash
npm run dev
```

## License

MIT