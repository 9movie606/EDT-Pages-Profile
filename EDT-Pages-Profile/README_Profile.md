# EDTunnel Profile 单页面订阅 Worker

## 1. 项目组成

- `worker_profile_single_page.js`：Worker 后端，基于当前精简版订阅 Worker，并选择性移植原版 EDTunnel 的管理端代理检测代码。
- `EDT-Pages-Profile/`：原版 EDT-Pages 前端的修改版。继续使用原版 `/admin` 表单、IP 工具、Clash/Subconverter 转换和链式代理管理界面，只增加顶部 Profile 操作区。

## 2. 部署

1. 将 `worker_profile_single_page.js` 部署为 Cloudflare Worker。
2. 绑定 KV 命名空间，绑定名称必须为 `KV`。
3. 设置管理密码环境变量 `ADMIN`。
4. 可选设置 `ADMIN_PATH`，默认 `panel`，管理入口为 `https://你的域名/panel`。
5. 将整个 `EDT-Pages-Profile/` 目录发布到 GitHub Pages 或其他静态托管。必须保留 `admin/index.html`、`login/index.html` 等原始相对目录。
6. 如果静态页面不是 `https://edt-pages.github.io`，修改 Worker 顶部的 `Pages静态页面` 常量为自己的 Pages 根 URL。

## 3. Profile 规则

- 最多 10 个 Profile；内部 ID 仅用于关联数据，不显示给用户。
- 页面下拉框显示保存的 Profile 名称，不显示 1、2、3 等槽位编号。
- 新建 Profile 时，以当前 Profile 最近一次暂存/保存的配置和 `ADD.txt` 为模板，生成新的 UUID 和独立 TOKEN。
- Profile 改名只在点击「保存 Profile」时提交；名称不允许重复（忽略大小写）。
- 保存 Profile 不改变原 TOKEN，因此旧订阅链接继续有效，并读取该 Profile 的最新配置。
- 删除 Profile 会删除其配置及临时工作区，并使其 TOKEN 失效。
- `/sub?token=...` 按 TOKEN 定位 Profile，不依赖管理页面当前选中的 Profile。

## 4. 保存机制

- 原版各分区的保存按钮只把内容写入当前 Profile 的临时工作区，不直接更新 Profile 持久配置。
- 顶部「保存 Profile」会处理页面中已修改的分区，将配置和 `ADD.txt` 暂存后，再一次性提交当前 Profile。
- 若某个分区暂存失败或校验未通过，整体保存会中止，不会提交半套配置。
- 临时工作区 KV 键为 `admin.workspace.<内部ID>`，有效期 24 小时。临时内容不会影响订阅，直到点击「保存 Profile」。
- Cloudflare 账号凭据及用量查询仍是系统级共享设置，沿用原版 `cf.json` 保存接口，不属于 Profile。其原版保存行为保持独立。
- Telegram 通知、TG Web 代理及 TG 配置接口不再提供。

## 5. 链式代理检测与 ADD.txt 格式

- 管理端检测接口为 `/{ADMIN_PATH}/check`，受管理登录 Cookie 保护。
- 支持 SOCKS5、HTTP、HTTPS、TURN、SSTP。
- Worker 通过 `request.fetcher.connect()` 主动连接待测代理，完成协议握手，再经代理向固定目标 `cloudflare.com:443` 请求 `/cdn-cgi/trace`，读取 `ip`、`loc` 和响应时间，随后关闭连接。
- 检测接口不接受任意目标地址，不提供用户流量转发，也不恢复 WebSocket、gRPC、XHTTP、通用 TCP/TLS 代理服务端。
- 原版前端选中链式代理后，写入自定义 IP 列表的记录格式必须保持：`优选目标地址#节点名称$协议://代理地址`。原版生成表达式为 `preferredEndpoint#nodeName$chainProxyURL`。
- 订阅生成器保留原版 `$协议://` 元数据解析，并把代理参数编码进生成节点的路径，供下游兼容后端识别。Worker 本身不提供 `/video` 处理路由，也不执行代理转发。
- 普通优选 IP 记录仍沿用原版 `IP:端口#备注` / `IP#备注` 格式。保存时不重新格式化 ADD.txt，只保存原始文本。

## 6. 安全与功能边界

- TCP Socket 仅用于管理端单次代理可用性检测。
- 检测目标固定为 `cloudflare.com:443`。
- 不包含 VLESS/VMess/Trojan/Shadowsocks 等代理服务端入站处理，不包含 WebSocketPair 双向转发、gRPC/XHTTP 代理转发或通用 TCP/TLS 流量转发。
- 订阅生成中出现的 `/video/<编码参数>` 只是下游客户端节点配置，不是本 Worker 的服务端路由。

## 7. 测试说明

请同时查看 `TEST_REPORT.md`。本版本已完成 Node 语法检查、管理页内联脚本语法检查、ZIP 完整性检查，以及模拟 KV 环境下的 Profile 创建、改名、临时暂存、整体提交、TOKEN 稳定性和删除测试。真实 Cloudflare `request.fetcher.connect()` 的 TCP/TLS 代理握手仍需部署到支持该能力的 Cloudflare Worker 环境进行实测。

本前端必须搭配同一版本 Worker。不要只部署前端或只部署 Worker。
