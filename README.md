# dsh-firefly-pet

> 流萤桌宠：住在 DeepSeek Harness 桌面上的透明小窗。她会聊天、会碎碎念、会看着你干活，也会记得你们聊过什么。

**中文** | [English](#english)

<p align="center">
  <img src="assets/preview.png" width="260" alt="流萤桌宠待机">
</p>

<table>
  <tr>
    <td align="center" width="25%"><img src="assets/shot-action.png" width="200"><br><sub><b>单击</b>：随机换一个动作</sub></td>
    <td align="center" width="25%"><img src="assets/shot-notify.png" width="200"><br><sub><b>任务播报</b>：带会话标签</sub></td>
    <td align="center" width="25%"><img src="assets/shot-whisper.png" width="200"><br><sub><b>碎碎念</b>：定时自己说一句</sub></td>
    <td align="center" width="25%"><img src="assets/shot-balance.png" width="200"><br><sub><b>余额</b>：右键查看账户余额</sub></td>
  </tr>
</table>

## 为什么是她

大部分桌宠是「会动的图片」。这个想做的是**一个知道你在干什么、但不会打断你的伙伴**：

| 原则 | 具体做法 |
|---|---|
| **不打断你** | 播报有节流：两条至少隔 6 秒，同一类 20 秒内不重复；正在聊天时一律静默；碎碎念默认 5 分钟才一句 |
| **记得住** | 对话记忆持久化（最近 8 轮），好感度随聊天变化，重启后都还在 |
| **只待在你的桌面** | 人设、记忆、好感度都在本地 `~/.dsh`；聊天走宿主自己的模型服务，不填 API Key，也没有任何遥测 |

## 功能

| 功能 | 说明 |
|---|---|
| **待机** | 常驻一张待机 GIF，右键「换一只」可切换 |
| **单击动作** | 随机播一个动作 GIF，播完淡出回到待机（不硬切） |
| **聊天** | 双击宠物（或右键「聊天」）打开输入框，回复以气泡流式显示；记忆存在 `~/.dsh/dsh-firefly-pet/memory.json` |
| **好感度** | 每 5 轮对话让模型给这段相处打分（-10 ~ +10），换算成 ±1.0 累加；右下角 `LV.` 角标实时更新，右键「好感度」查看 |
| **碎碎念** | 每 5 分钟自己说一句（46 条台词 + 模型润色），右键「说句话」可立即触发 |
| **任务播报** | 监听 DSH 会话事件：思考 / 调工具 / 任务清单 / 一轮结束，用一句短话播报，并标注是哪个会话在干活 |
| **余额** | 右键「看余额」，走 DSH 账号服务（`deepseek-account`） |
| **拖动 / 位置记忆** | 拖到哪下次就在哪；透明区域点击穿透，不挡桌面操作 |

## 安装

**DSH 桌面应用**：设置 → 插件 → 搜索 `dsh-firefly-pet` → 安装（装完重启应用）。

**命令行**：

```sh
dsh plugin --profile desktop add dsh-firefly-pet
```

需要 DSH Desktop 自带的 Electron 运行时（`~/.dsh/electron`）。找不到时桌宠不会出现，
日志里会有明确提示；可以先装 `dsh-pet` 之类的插件让它落一份，或设置环境变量
`FIREFLY_ELECTRON_PATH`。

**兼容性**：支持 DSH `0.2.1-rc.3` ~ `0.3.x`（含预发布）；更旧的 DSH 请用 `0.2.0`。
在 DSH 0.3.0-rc.2 上已验证可正常加载与运行。

## 好感度怎么算

聊天是会有回应的——不是数值面板上的滑条，而是她真的会因为聊得好而更亲近。

- 每 **5 轮**对话触发一次评估（`affectionEvalEvery` 可调）；
- 评分由**独立的评审提示词**完成，不带角色人设，避免她自己给自己加分；
- 评分范围 `-10 ~ +10`，换算成实际变化 `÷ 10`，即每次最多 ±1.0；
- 分数以浮点存储，显示时四舍五入：`60.6` 显示为 `LV.61`；
- 数据在 `~/.dsh/dsh-firefly-pet/affection.json`，含当前好感和累计轮次。

想关掉：配置里 `"affectionEnabled": false`。

## 配置

用户配置在 `~/.dsh/dsh-firefly-pet/config.json`（不存在则用包内默认值）：

```jsonc
{
  "gifDir": ".../assets/gifs",       // 素材目录，默认包内
  "gif": "流萤_狐狸_躺.gif",           // 启动时的待机图
  "size": 220,                        // 宠物边长(px)
  "marginX": 24, "marginY": 16,       // 默认距屏幕右下角的留白
  "roleplayPath": ".../assets/roleplay.md",
  "roleplayMaxChars": 20000,          // 人设截断上限
  "whisperEnabled": true,             // 碎碎念开关
  "whisperIntervalSec": 300,          // 碎碎念间隔
  "whisperPolish": true,              // 用模型润色台词（false = 0 成本直出）
  "whisperBubbleMs": 9000,            // 碎碎念气泡停留
  "affectionEnabled": true,           // 好感度开关
  "affectionInitial": 50,             // 初始好感度
  "affectionMax": 999,                // 上限
  "affectionEvalEvery": 5,            // 每几轮对话评估一次
  "chatModel": { "provider": "", "model": "" }  // 留空 = 跟随当前会话模型
}
```

### 素材池

两个 JSON 放在 `~/.dsh/dsh-firefly-pet/`，**不写就用包内默认**：

- `idle-gifs.json` —— 待机池，右键「换一只」只列这些
- `click-gifs.json` —— 动作池，单击随机播；支持给单张配时长：
  ```json
  [{ "file": "流萤_鼬_跳_x5_5s.gif", "ms": 5000 }, "流萤_小恐龙_喷火.gif"]
  ```

台词库在包内 `assets/whisper-lines.json`，可以直接替换。

## 已知限制

- **仅 Windows**：Electron 查找与窗口行为按 Windows 写的，macOS/Linux 未适配；
- 只支持桌面模式，没有网页 overlay 形态；
- 余额只支持 `deepseek-account`（无 API Key 的账号服务）；
- 任务播报只在「最后发过消息的那个会话」上工作，不是多会话聚合；
- 素材是 4 张 GIF，1-bit 透明，边缘没有抗锯齿。

## 开发

```sh
dsh plugin --profile desktop add link:C:/path/to/dsh-firefly-pet   # 软链安装
dsh plugin --profile desktop remove dsh-firefly-pet                # 卸载
```

宿主半侧 `lib/index.js`（对话 / 播报 / 碎碎念 / 好感度 / 余额），桌面半侧
`runtime/helper/`（Electron 主进程 + 渲染端）。改宿主代码需要重新挂载插件；
只改 helper 也要重启插件才会生效。

## English

A transparent, always-on-top desktop pet for DeepSeek Harness.

- **Chat** through the host's own model service (`ctx.llm`) — no API key needed;
  the persona lives in `assets/roleplay.md`.
- **Affinity**: every 5 chat rounds a separate judge prompt scores the exchange
  (-10..+10), which adds ±1.0 to an affinity value shown as an `LV.` badge in the
  corner. Persisted to `~/.dsh/dsh-firefly-pet/affection.json`.
- **Click** the pet to play a random action animation; **double-click** to chat.
- **Idle chatter** every 5 minutes (46 built-in lines, polished by the model),
  or trigger one from the right-click menu.
- **Task narration**: listens to `session/event` and says a short line for
  thinking / tool calls / todo updates / turn end, tagged with the session title.
- **Balance**: right-click → 看余额 (works with the `deepseek-account` provider).

Requires DSH Desktop (uses the shared Electron runtime at `~/.dsh/electron`).
Windows only for now.

## License

MIT. Bundled artwork is fan-made content for the character Firefly
(*Honkai: Star Rail*); rights belong to their respective owners.
