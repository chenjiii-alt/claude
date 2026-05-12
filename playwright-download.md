# Playwright MCP 下载与安装记录

## 环境
- 系统: Windows 11, Node v24.11.0, npm 11.6.1
- Claude Code v2.1.139 (通过 Clawd on Desk 使用)
- 执行目录: `D:\claudeworking`

## 修复的前置问题

Playwright MCP 正常运行前，修复了两个关键问题：

### 1. npm script-shell 路径错误（根因）
npm 配置中 `script-shell` 指向了不存在的路径 `D:\software\git\bin\bash.exe`，导致 npx 运行任何 MCP 服务器时都会报 `spawn D:\software\git\bin\bash.exe ENOENT` 错误。

**修复**: 执行 `npm config set script-shell "D:\\Git\\usr\\bin\\bash.exe"`，指向实际存在的 Git bash 路径。

### 2. 缺少 MCP 服务器配置
`settings.json` 中没有配置 MCP 服务器，且用户环境中 `/mcp` 交互对话框不可用（Clawd GUI 限制，会显示 "MCP dialog dismissed"）。

**修复**: 
- 创建 `D:\claudeworking\.mcp.json`，配置了 Playwright 和 Context7 两个 MCP 服务器
- 在 `C:\Users\cchen\.claude\settings.json` 中添加 `"enabledMcpjsonServers": ["playwright", "context7"]` 实现自动加载

## Playwright MCP 下载过程

Playwright MCP 包安装分两个阶段：

### 第一阶段：npm 包下载
通过 `npx -y @playwright/mcp@latest` 触发：
- npx 从 npm registry 下载 `@playwright/mcp@latest` 包
- `-y` 参数自动确认安装，跳过交互式提示
- 下载 **成功**（无网络错误）

### 第二阶段：浏览器二进制文件下载
`@playwright/mcp` 安装过程中，Playwright 的 postinstall 脚本会自动下载浏览器二进制文件（chromium、firefox、webkit 等）。

但有以下需要注意的情况：
- Playwright MCP 服务器本身可启动（`--help` 正常输出），说明 npm 包安装成功
- 浏览器二进制文件是否已下载无法从捕获的日志中直接确认（npx 的 stderr 输出未在工具结果中保留）
- 如果这是首次运行 Playwright，浏览器下载可能耗时会较长

## 验证结果

Playwright MCP 安装完成后测试通过：

```
$ npx --yes @playwright/mcp@latest --help
Usage: Playwright MCP [options]

Options:
  -V, --version                         output the version number
  --allowed-hosts <hosts...>            comma-separated list of hosts this
                                        server is allowed to serve from.
  --allowed-origins <origins>           semicolon-separated list of TRUSTED
                                        origins to allow the browser to request.
  --allow-unrestricted-file-access      allow access to files outside of the
  ...
```

## 配置文件现状

**`.mcp.json`** (`D:\claudeworking\.mcp.json`):
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

**`settings.json`** (`C:\Users\cchen\.claude\settings.json`) — 追加内容:
```json
"enabledMcpjsonServers": ["playwright", "context7"]
```

## 注意事项

1. 如果浏览器操作时提示找不到浏览器，可能需要手动运行 `npx playwright install chromium` 来安装浏览器
2. Clawd 环境下 `/mcp` 交互对话框无法正常使用，需通过 `.mcp.json` 直接配置
3. Context7 需要 `CONTEXT7_API_KEY` 环境变量才能正常使用，当前未配置
4. 所有对外 API 密钥（`GITHUB_PERSONAL_ACCESS_TOKEN`、`ANTHROPIC_API_KEY`、`OPENAI_API_KEY`）均未设置

## 会话时间线

| 时间 | 事件 |
|------|------|
| 2026-05-12 11:37 | 开始排查 MCP 错误，读取插件配置 |
| 2026-05-12 11:38 | 发现 npm script-shell 配置错误 |
| 2026-05-12 11:45 | 修复 npm 配置，验证修复 |
| 2026-05-12 11:48 | 创建 `.mcp.json` |
| 2026-05-12 11:54 | 测试 Playwright MCP — 成功 |
| 2026-05-12 11:55 | 测试 Context7 MCP — 成功 |
| 2026-05-12 11:57 | 更新 `.mcp.json` 添加 `-y` 参数 |
| 2026-05-12 11:58 | 更新 `settings.json`，添加 `enabledMcpjsonServers` |
| 2026-05-12 12:10 | 用户测试 `/skills`、`/mcp`、`/context` 命令 |
| 2026-05-12 12:12 | 执行 `/compact` 上下文压缩 |
