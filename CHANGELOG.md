# Changelog

## 0.2.1 — 2026-12-15

### 兼容

- **适配 DSH 0.3.0-rc.2**：`engines.dsh` 新增 `">=0.2.1-rc.3 <0.4.0-0"`，`dsh.compatibility.dshReleases` 标记 `"0.3.0-rc.2": "compatible"`（DSH 0.3 会按 `engines.dsh` 校验插件；旧版没有该字段，会落到 peer 范围上）。
- `@deepseek-ai/dsh-llm` 的 peer 范围改为 `">=0.2.1-rc.3 <0.3.0-0 || >=0.3.0-rc.1 <0.4.0-0"`：为每个预发布版本线写显式分支。旧范围 `^0.2.1-rc.3` 在 DSH 0.3.0-rc.2 上会被判为不兼容（`Plugin dsh-firefly-pet@0.2.0 is incompatible with dsh 0.3.0-rc.2`）。
- 已在 DSH 0.3.0-rc.2 上验证：bundle 启用、插件行 `active`，桌宠窗口、任务播报、碎碎念润色与好感度角标均正常。

## 0.2.0 — 2026-11-30

### 新增

- **好感度系统**：每 `affectionEvalEvery`（默认 5）轮对话触发一次评估，用一个独立的评审提示词打分（`-10 ~ +10`，不带角色人设），换算成 `±1.0` 累加到好感度上。
  - 右下角常驻 `LV.` 角标，数值变化时有一次轻微的缩放反馈；
  - 右键菜单新增「好感度」，随时查看当前值和累计轮次；
  - 数据存 `~/.dsh/dsh-firefly-pet/affection.json`（`affection` + `rounds`）。

### 修复

- 好感度的初值在渲染端加载完成之前推送会丢失：helper 现在会缓存最后一条好感度消息，并在 `did-finish-load` 时补发。

### 变更

- README 重写：一句话定位、三条设计原则（不打扰 / 记得住 / 只待在你的桌面）、功能表、好感度说明。

## 0.1.1 — 2026-11-09

- `@deepseek-ai/dsh-llm` 从 `dependencies` 改为 `peerDependencies`（`^0.2.1-rc.3`），市场可以识别宿主要求。
- 四张功能截图（单击 / 播报 / 碎碎念 / 余额）随包发布，README 首屏改为截图组合。
- 新增 keyword：`流萤`。

## 0.1.0 — 2026-10-29

- 首个版本：透明置顶桌面窗口、聊天（宿主 `ctx.llm`）、碎碎念（46 条台词 + 润色）、任务播报（带会话标签）、余额查询、动作池、拖动与位置记忆。
