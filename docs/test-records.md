# 测试记录（复赛材料，至少 2 条）

> 只记脱敏信息：不写 Token 值、不写个人信息。
> 2026-12-25 实测：已在开放盐城 OPC 社区平台（OpenCSG）创建访问令牌 `yancheng-opc`（令牌值仅存浏览器 localStorage，不入仓、不记录）。
> Endpoint：`https://opencsg.com/aigateway/v1`；模型 Model：`deepseek-v4.1-flash-1214`。
> Demo 页尾三件套（Endpoint/Model/Token）已配置并保存至 localStorage。

## 记录 1 · AI 评估理由（浏览器直连）

- 日期时间：2026-12-25
- 功能：机会评估理由（社区平台模型）
- 模型 Model：deepseek-v4.1-flash-1214
- 调用方式：Demo 页面浏览器直连 `POST https://opencsg.com/aigateway/v1/chat/completions`
- 结果：浏览器跨域拦截，`Failed to fetch`（CORS），耗时 173ms
- 降级：页面自动降级为离线公式/模板并明确标注，核心流程不中断
- 截图文件：待补（脱敏调用日志）

## 记录 2 · AI 行动拆解（浏览器直连）

- 日期时间：2026-12-25
- 功能：行动拆解（社区平台模型）
- 模型 Model：deepseek-v4.1-flash-1214
- 调用方式：同记录 1，浏览器直连
- 结果：浏览器跨域拦截，`Failed to fetch`（CORS），耗时 66ms
- 降级：页面自动降级为离线模板并明确标注
- 截图文件：待补（脱敏调用日志）

## 记录 3 · 同模型在线体验真实生成 ×2（模型可用性验证）

- 日期时间：2026-12-25
- 功能：社区平台「在线体验」同模型生成
- 模型 Model：deepseek-v4.1-flash-1214
- 结果：2 次真实生成均成功，每次约 2 分钟，输出正常
- 结论：令牌、模型与平台服务均可用；浏览器直连失败为 CORS 跨域限制，非模型/令牌问题

## 解决方案（本地代理）

浏览器直连受 CORS 限制时，用极简本地代理转发请求（代理在本机转发至 `https://opencsg.com/aigateway/v1`，Token 仍只存 localStorage/本地环境，不入仓），Demo 的 Endpoint 改填本地代理地址即可真实调用；或本地打开 `index.html` 配合代理演示。提交材料附脱敏调用日志（时间/模型/功能/耗时/状态）与在线体验成功记录互相印证。
