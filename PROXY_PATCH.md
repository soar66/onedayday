# NPS GUI 代理功能补丁说明

基于 yisier/nps master（v0.26.41，MyGo 原生 UI 版本）修改，为 GUI 客户端增加「连接服务器时走 HTTP/SOCKS5 代理」的能力。

## 改动点

### cmd/npc/npc-gui/app_bindings.go
- `ShortClient` 结构体新增 `Proxy string \`json:"proxy"\`` 字段（自动纳入 npc_data.json 持久化，向后兼容）。
- 新增 `findProxyById(id)`：按 `addr|key` 从配置中查找代理 URL。
- `ToggleClient` 启动时读取该客户端的 proxy，并传给 `startNpcClientWithContext`。
- `startNpcClientWithContext` 新增 `proxyUrl` 参数，替换原来写死的空字符串：
  `client.NewRPClient(server, vkey, connType, strings.TrimSpace(proxyUrl), nil, disconnectTimeout)`
- `AddShortcutFromBase64` 支持 4 段（旧格式 `nps:name|addr|key|tls`）和 5 段（新增第 5 段为代理 URL）两种格式。

### cmd/npc/npc-gui/ui.go
- 手工添加/编辑对话框新增「代理地址」输入框，占位示例 `http://user:pass@127.0.0.1:7897`。
- 客户端卡片在有代理时显示「代理」一行。
- 提交与编辑回填均带上 `Proxy` 字段。

## 使用方法

1. 打开 GUI，点「手工添加」，填写名称、服务地址、密钥。
2. 在「代理地址」填入代理 URL，格式（与官方 npc `-proxy` 参数一致）：
   - HTTP：`http://user:pass@127.0.0.1:7897`（无密码可写 `http://127.0.0.1:7897`）
   - SOCKS5：`socks5://user:pass@127.0.0.1:1080`
3. 勾选 TLS（如服务端 8025 端口开启），点确定。
4. 打开连接开关即可通过代理连接服务器。

也可粘贴扩展格式的 Base64 快捷命令：
`nps:<名称>|<地址>|<密钥>|<tls>|<代理URL>`，例如
`nps:home|1.2.3.4:8024|abc123|false|http://127.0.0.1:7897`
的 Base64 编码。

## 在线编译

由 `.github/workflows/build-gui.yml` 在 GitHub Actions 上用 windows-latest + Go(1.27.3, mygo tool) 编译，产出 windows/amd64 与 windows/386 两个 zip。
