# 盐城 OPC 最终提交材料清单

赛事：开放引力 OPC 先锋挑战赛（盐城站）
项目：一人公司赚钱指挥台（已报名提交，可编辑至 2027-01-10 18:00）
提交窗口：2027-01-04 至 2027-01-10 18:00；报名截止 2027-01-08 18:00

## 硬规则对照

| 要求 | 落实方式 | 状态 |
|---|---|---|
| 至少一项核心功能通过开放盐城 OPC 社区平台调用模型 | Demo「AI 评估理由」「AI 行动拆解」经 OpenAI 兼容接口调用平台模型（页尾配置 Endpoint/Model/Token） | 2026-12-25 已创建令牌 `yancheng-opc`（值不入仓），Endpoint `https://opencsg.com/aigateway/v1`，模型 `deepseek-v4.1-flash-1214`，Demo 已配置 localStorage；浏览器直连 CORS 拦截（Failed to fetch，173/66ms）自动降级，同模型在线体验 2 次真实生成成功（各约2分钟），本地代理转发为解决方案 |
| 可演示 Demo | `index.html` 单页应用，GitHub Pages 在线体验 | 已发布 https://lkricardo.github.io/yancheng-opc/ |
| 脱敏模型调用记录 | 页面日志区记录时间/模型/功能/耗时/状态，一键导出 `model-call-logs.json` | 已产生 2026-12-25 两条直连记录（CORS 失败+降级） |
| 至少 2 条测试记录 | `docs/test-records.md`（评估理由 + 行动拆解 + 在线体验验证） | 2026-12-25 已填真实结果 |
| 密钥不入仓 | Token 只存浏览器 localStorage；仓库无任何密钥 | ✅ |
| AI 参与如实标注 | README 与 Demo 页尾均标注；离线降级明确标注 | ✅ |

## 提交时要填的链接（建仓后）

1. GitHub 仓库：`https://github.com/lkricardo/yancheng-opc`（public）
2. 在线 Demo（GitHub Pages）：`https://lkricardo.github.io/yancheng-opc/`
3. PPT：按 `docs/ppt-outline.md` 8 页制作，接入后补真实调用记录截图（第 6/7 页）
4. 演示视频（如表单要求）：录屏走一遍 评估 → AI 理由 → 行动拆解 → 管道 → 账本 → 导出日志

## 实测进展（2026-12-25）

1. ✅ 平台已创建访问令牌 `yancheng-opc`（令牌值不记录、不入仓）；Endpoint `https://opencsg.com/aigateway/v1`，模型 `deepseek-v4.1-flash-1214`。
2. ✅ Demo 页尾三件套已配置并保存至浏览器 localStorage。
3. ⚠️ 浏览器直连两项 AI 功能均被 CORS 拦截：`Failed to fetch`（173ms / 66ms），页面自动降级离线模板并标注。
4. ✅ 同模型在平台「在线体验」2 次真实生成成功（各约 2 分钟），证明令牌与模型可用。
5. 待办：本地代理转发后重跑两项功能导出成功日志；PPT 补截图；录演示视频。

## 风险与预案

- 平台接口禁止浏览器跨域（CORS，已实测确认）：用极简本地代理转发至 `https://opencsg.com/aigateway/v1`，Demo Endpoint 改填本地代理地址；提交材料说明调用方式并附脱敏日志与在线体验成功记录。
- 平台 Endpoint/Model 命名与预期不同：配置区三件套全可改，无需改代码。
- 截止前复查：仓库 public、Pages 可访问、项目页链接更新、材料无密钥。
