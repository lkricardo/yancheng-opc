# 盐城 OPC 最终提交材料清单

赛事：开放引力 OPC 先锋挑战赛（盐城站）
项目：一人公司赚钱指挥台（已报名提交，可编辑至 2027-01-10 18:00）
提交窗口：2027-01-04 至 2027-01-10 18:00；报名截止 2027-01-08 18:00

## 硬规则对照

| 要求 | 落实方式 | 状态 |
|---|---|---|
| 至少一项核心功能通过开放盐城 OPC 社区平台调用模型 | Demo「AI 评估理由」「AI 行动拆解」经 OpenAI 兼容接口调用平台模型（页尾配置 Endpoint/Model/Token） | 代码就绪，待本人登录平台领 Token 后实测 |
| 可演示 Demo | `index.html` 单页应用，GitHub Pages 在线体验 | 待建仓发布 |
| 脱敏模型调用记录 | 页面日志区记录时间/模型/功能/耗时/状态，一键导出 `model-call-logs.json` | 功能就绪，待真实调用产生记录 |
| 至少 2 条测试记录 | `docs/test-records.md` 模板（评估理由 + 行动拆解各 1 条） | 待接入后填写 |
| 密钥不入仓 | Token 只存浏览器 localStorage；仓库无任何密钥 | ✅ |
| AI 参与如实标注 | README 与 Demo 页尾均标注；离线降级明确标注 | ✅ |

## 提交时要填的链接（建仓后）

1. GitHub 仓库：`https://github.com/lkricardo/yancheng-opc`（public）
2. 在线 Demo（GitHub Pages）：`https://lkricardo.github.io/yancheng-opc/`
3. PPT：按 `docs/ppt-outline.md` 8 页制作，接入后补真实调用记录截图（第 6/7 页）
4. 演示视频（如表单要求）：录屏走一遍 评估 → AI 理由 → 行动拆解 → 管道 → 账本 → 导出日志

## 本人操作步骤（Anderson）

1. 登录开放盐城 OPC 社区平台，领取模型 Token，记下平台给的 Endpoint 与 Model 名（不要发到聊天里）。
2. 打开在线 Demo，页尾填三件套 → 保存 → 测试连接，看到「平台模型响应」即接入成功。
3. 各跑一次「AI 评估理由」和「AI 行动拆解」，导出调用记录 JSON，截图留存。
4. 把结果填入 `docs/test-records.md`（或把截图/JSON 给 Muse 代填，勿含 Token）。

## 风险与预案

- 平台接口若禁止浏览器跨域（CORS）：改用本地打开 `index.html` 演示，或加一个极简本地代理转发；提交材料中说明调用方式并附脱敏日志。
- 平台 Endpoint/Model 命名与预期不同：配置区三件套全可改，无需改代码。
- 截止前复查：仓库 public、Pages 可访问、项目页链接更新、材料无密钥。
