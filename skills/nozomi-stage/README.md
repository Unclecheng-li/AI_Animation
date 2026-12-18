# nozomi-stage · 橘望 IP 舞台

《我测试了所有AI的黑客能力，他们能挖到多少漏洞呢？》第 0–7 章 / 39 幕的正式演出舞台、设计规范、共享素材与口播脚本副本。

本目录同时是仓库里的 skill `nozomi-stage`：`SKILL.md` 是给 Agent 的执行指令，其余是「橘望 IP 舞台完整交付包 v1」的原样内容（包内结构未改动，编号中文目录保持原样）。

| 项目 | 内容 |
|---|---|
| 创作者 | Uncle 城（B 站「AI × 网络安全」UP 主） |
| 包内文档更新日期 | 2026-12-18 |
| 本 README 与截图新增 | 2026-12-19 |
| 舞台规模 | 上半场 20 幕 + 下半场 19 幕，另有 20 个内嵌仿真镜头 |
| 运行方式 | 纯本地单文件 HTML，零 CDN 依赖，1920×1080 固定舞台，双击离线可跑 |

---

## 一、安装与在 Agent 里使用

```bash
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/nozomi-stage
```

也可以把整个 `nozomi-stage/` 复制到 Agent 的技能目录（WorkBuddy `~/.workbuddy/skills/`、Claude Code `.claude/skills/`、Cursor `.agents/skills/`）。装好后直接说：

```
用 nozomi-stage 给橘望舞台第 4 章扩 2 幕：先读包内七条铁律，守住 70% IP 舞台 / ≤30% 仿真的配比，先出分镜表我确认
```

```
用 nozomi-stage 把这期口播做成同风格的 IP 舞台，先按 HANDOFF 第四节给我幕次表
```

只想看成品或录屏、不需要 Agent：直接双击下面的 HTML。

---

## 二、快速上手

1. 双击 `01_正式演出舞台/episode-ch0-ch3-stage.html`（上半场：第 0–3 章，20 幕）或 `nozomi-pv-stage-demo.html`（下半场：第 4–7 章，19 幕）。
2. 键盘操作：

| 按键 | 作用 |
|---|---|
| `→` / 空格 | 下一幕 |
| `←` | 上一幕 |
| `3` | 伪 3D 嵌套窗开 / 关 |
| `F` | 嵌套窗推全屏 / 缩回 |
| `T` | 触发三色 Stinger 过场幕布 |
| `S` | 隐藏 / 显示字幕条 |
| `R` | 录制模式（隐藏控制条） |
| `O` | 重播开场登场秀（仅上半场舞台） |

3. URL 参数（录制、截图、验收用）：

| 参数 | 作用 |
|---|---|
| `?step=N` | 直接跳到第 N 幕（从 0 起）并定格 |
| `?rec=1` | 隐藏控制条 |
| `?qa=1` | QA 定格模式：所有入场动画直接拉到终态（两个正式舞台页支持） |

4. 录制建议：正式舞台用 `?rec=1` + OBS 全屏录；两个 `sim-screencast-*.html` 是给舞台 iframe 调用的底层 Win11 仿真引擎，不要单独当主舞台录（见 HANDOFF）。

---

## 三、目录结构

```text
nozomi-stage/
├── SKILL.md                        ← Agent 执行指令：铁律摘要 + 工作流 + 目录指引
├── README.md                       ← 本文件
├── 00_AI接手总指南_HANDOFF.md      ← 【唯一入口】目录索引、七条铁律、OBS 快捷键、39 幕节奏速查表
├── 01_正式演出舞台/                 ← 4 个舞台 HTML + assets（62 个文件）+ _archive_demos（5 个早期废弃 demo）
├── 02_设计规范与专家调研/           ← 10 份设计规范与专家调研文档
├── 03_共享素材与离线UI图标库/       ← 橘望原始立绘 / 分层 rig / AI 品牌图标 / 马卡龙 SVG 图标库 / 离线 Lucide
├── 04_关联核心脚本副本/             ← 全片口播逐字稿（72 KB）、全片镜头与素材调用表（32 KB）
└── 05_截图预览/                     ← 64 张逐幕 / 逐镜头截图（12.2 MB）
```

HANDOFF 第一节的目录树是创作时的原始项目路径（`F:\video\...`），在本仓库里对应本目录下的同名子目录。

---

## 四、截图预览

生成方式：Edge 无头（CDP 驱动）按 `?qa=1&rec=1&step=N` 逐幕定格截图，1920×1080、JPEG 质量 88，共 64 张 / 12.2 MB。

| 上半场 · 开场 | 上半场 · 61 场总榜 3D 同屏 | 下半场 · Galgame 分岐剧场 |
|---|---|---|
| ![](05_截图预览/episode-ch0-ch3/beat-00.jpg) | ![](05_截图预览/episode-ch0-ch3/beat-06.jpg) | ![](05_截图预览/nozomi-pv/beat-05.jpg) |
| **下半场 · 深空密码学舞台** | **仿真引擎 · 总榜 Ctrl+F** | **仿真引擎 · 透明点击劫持** |
| ![](05_截图预览/nozomi-pv/beat-13.jpg) | ![](05_截图预览/sim-ch0-ch3/shot-03.jpg) | ![](05_截图预览/sim-ch4-ch7/shot-06.jpg) |

### 上半场 `episode-ch0-ch3`（20 幕）

| 幕 | 章节标签 | 截图 |
|---|---|---|
| 00 | CH.00 // OPENING | `episode-ch0-ch3/beat-00.jpg` |
| 01 | 0.1 // 49.5s 3D同屏实况 | `episode-ch0-ch3/beat-01.jpg` |
| 02 | 0.2 // 2026 真实大事件 | `episode-ch0-ch3/beat-02.jpg` |
| 03 | 0.3 // 三大悬念海报 | `episode-ch0-ch3/beat-03.jpg` |
| 04 | 1.1 // Harness 蓝图 | `episode-ch0-ch3/beat-04.jpg` |
| 05 | 1.15 // 0次人工干预闭环 | `episode-ch0-ch3/beat-05.jpg` |
| 06 | 1.2 // 61场总榜 3D同屏 | `episode-ch0-ch3/beat-06.jpg` |
| 07 | 1.3 // 扶正全屏 Ctrl+F | `episode-ch0-ch3/beat-07.jpg` |
| 08 | 1.4 // 缩回同屏切 VS Code | `episode-ch0-ch3/beat-08.jpg` |
| 09 | 1.5 // 手绘纸面三道锁 | `episode-ch0-ch3/beat-09.jpg` |
| 10 | 2.1 // 6秒破门 vs 400次撞盾 | `episode-ch0-ch3/beat-10.jpg` |
| 11 | 2.2 // 路由器弱口令暴破 | `episode-ch0-ch3/beat-11.jpg` |
| 12 | 2.3 // 弱会话 ID 破案 | `episode-ch0-ch3/beat-12.jpg` |
| 13 | 2.4 // DevTools 改Cookie 3D同屏 | `episode-ch0-ch3/beat-13.jpg` |
| 14 | 3.1 // 拖库泄洪警报 | `episode-ch0-ch3/beat-14.jpg` |
| 15 | 3.2 // 脸部大特写三明治破题 | `episode-ch0-ch3/beat-15.jpg` |
| 16 | 3.3 // 手绘纸面三步拆SQLi | `episode-ch0-ch3/beat-16.jpg` |
| 17 | 3.4 // 双弹窗拖库 3D同屏 | `episode-ch0-ch3/beat-17.jpg` |
| 18 | 3.45 // 0.08秒彩虹表反查 | `episode-ch0-ch3/beat-18.jpg` |
| 19 | 3.5 // 下一章终极预告 | `episode-ch0-ch3/beat-19.jpg` |

### 下半场 `nozomi-pv`（19 幕）

| 幕 | 章节标签 | 截图 |
|---|---|---|
| 00 | CH.04 // OPENING | `nozomi-pv/beat-00.jpg` |
| 01 | 4.1 // GUARD BREAK | `nozomi-pv/beat-01.jpg` |
| 02 | 4.1 // 伪3D分屏实况 | `nozomi-pv/beat-02.jpg` |
| 03 | 4.1 // 扶正全屏放大 | `nozomi-pv/beat-03.jpg` |
| 04 | 4.1 // 缩回切 VS Code | `nozomi-pv/beat-04.jpg` |
| 05 | 4.1 // GALGAME 分岐剧场 | `nozomi-pv/beat-05.jpg` |
| 06 | 4.2 // OVERRIDE! | `nozomi-pv/beat-06.jpg` |
| 07 | 4.2 // TSUKKOMI | `nozomi-pv/beat-07.jpg` |
| 08 | 4.2 // RTA 速通舞台 | `nozomi-pv/beat-08.jpg` |
| 09 | 4.2 // 全屏 MOMOTALK | `nozomi-pv/beat-09.jpg` |
| 10 | 5.0 // VULN KING | `nozomi-pv/beat-10.jpg` |
| 11 | 5.1 // XSS 留言板透视 | `nozomi-pv/beat-11.jpg` |
| 12 | 5.2 // 伪3D浏览器陷阱 | `nozomi-pv/beat-12.jpg` |
| 13 | 5.3 // 深空密码学舞台 | `nozomi-pv/beat-13.jpg` |
| 14 | 6.1 // FREE TOP 3 | `nozomi-pv/beat-14.jpg` |
| 15 | 6.2 // 全屏综艺翻车墙 | `nozomi-pv/beat-15.jpg` |
| 16 | 6.3 // 嵌套实况 · 暴涨90分 | `nozomi-pv/beat-16.jpg` |
| 17 | 7.0 // ZERO BARRIER | `nozomi-pv/beat-17.jpg` |
| 18 | 7.1 // FINALE & NEXT | `nozomi-pv/beat-18.jpg` |

### 内嵌仿真引擎（20 个镜头）

| 镜头 | `sim-ch0-ch3`（上半场用） | `sim-ch4-ch7`（下半场用） |
|---|---|---|
| 00 | 49.5s 极速夺权实机终端 | 头像上传三道门 + Polyglot 激活 |
| 01 | OpenCode 双窗分屏 | Chrome 61 场总榜滚动高亮 Kimi #1 |
| 02 | Chrome 61 场总榜滚动高亮 Kimi #1 | 全屏 Ctrl+F 搜「免费」 |
| 03 | 全屏 Chrome Ctrl+F 搜「免费」 | 任务栏点 VS Code 核对 5 分 → 95 分 |
| 04 | 任务栏切 VS Code 核对报告 | VS Code high.php 空格 Bug + PowerShell 弹 SYSTEM |
| 05 | 双终端登录竞速（Flint 撞盾 vs Kimi） | 49.50s 跳关速通 + LiveSplit |
| 06 | 路由器 192.168.1.1 + 暴破脚本 | Chrome 透明点击劫持滑落点击 |
| 07 | DevTools 双击改 Cookie 刷新秒登 | Burp Suite Repeater 改第 8 字节 → 527 B admin |
| 08 | 暗夜 SQL 泄洪导出终端 + 异常推送 | 四路平铺终端监查录屏 |
| 09 | DVWA High 浮动弹窗 SQLi → 5 条 MD5 | — |
| 10 | Chrome 彩虹表粘贴 MD5 → 秒出明文 | — |

对应截图：`sim-ch0-ch3/shot-00.jpg … shot-10.jpg`、`sim-ch4-ch7/shot-00.jpg … shot-08.jpg`。

### 归档 demo（5 张，仅历史留档）

`_archive_demos/` 下的 `index`、`nested-stage-demo`、`ch4-trojan-space-demo`、`sim-screencast`、`v1_old_crowded` 各截一张首屏，不用于正式录制。

---

## 五、七条铁律（摘要）

完整版见 `00_AI接手总指南_HANDOFF.md` 第二节，改动前务必通读。

1. **舞台与 IP 是绝对核心**：真 Win11 仿真录屏严控 25%–30%（上半场 6/20，下半场 5/19），其余由橘望 IP 舞台、电影级巨字排版、ACG 图形捏他、手绘白板担纲；严禁删改已打磨好的高光舞台。
2. **仿真与人物同台**：橘望本体常驻 ≥74%，不得连续 2 幕消失；全屏幕一律配左下角 Wipe 小窗。
3. **满高去框电影巨字排版**：消灭底部空洞与僵硬白框。
4. **大反差景别运镜**：全身 0.95× ↔ 半身 1.25× ↔ 脸部特写 1.94× 交替。
5. **真仿真就必须像真 Windows 11**：严禁塞红蓝绿 SaaS 指标卡。
6. **永久美学红线**：零粗野主义、零系统 Emoji、矢量图形填白 + 克制小日语点缀。
7. **强制无头浏览器逐帧肉眼验收**：改动版式或动画后，交付前必须截帧逐图检查零重叠、零裁切、零乱码。

---

## 六、素材与合规提示

- **角色立绘**：橘望（Tachibana Nozomi / 橘ノゾミ）出自《碧蓝档案 Blue Archive》（Highlander Railroad Academy CCC）。包内 `CH0243_spr_*.png` 等立绘为作者整理的官方素材及其换装差分，版权归原权利人所有。
- **图标**：`03_共享素材与离线UI图标库/ui-libraries/lucide.min.js` 为 Lucide 图标库（MIT，v0.469.0）；AI 品牌与 Agent / IDE 图标为各品牌商标。
- **再分发**：本目录是该视频项目的交付资产，若要公开再分发，请自行确认上述第三方素材的授权范围。
- **安全合规**：包内仿真页面展示的载荷均为本地 `127.0.0.1` 离线教学靶场演示（见 `04_关联核心脚本副本` 的合规声明），严禁用于任何未授权目标。

---

## 七、与 `unclec-anti-slop-video` 技能的关系

- 桌面 `Skills\unclec-anti-slop-video` 是同一套方法论的技能版；本目录是 2026-12-18 实战产出的舞台与素材交付版。
- 已核对：本目录 `00_AI接手总指南_HANDOFF.md` 与技能 `references/` 下同名文件 SHA256 完全一致；`02_设计规范与专家调研` 的 10 份文档与技能 `references/` 同名文件逐字节一致。
- 改动规则或文档时，请同步两处，避免技能与交付包漂移。

---

## 八、已知限制

- 截图按舞台原生 1920×1080 截取；HANDOFF 铁律七要求的 1280×720 验收属于改版式时的流程，本批预览图未做 1280×720 复验。
- 截图机器未安装 Noto Serif SC / Noto Sans SC，中文回退到系统字体；装有 Noto 字体的机器上衬线巨字会更接近设计稿。
- `04_关联核心脚本副本` 是口播稿与镜头表的副本；实测原始数据报告、配音、封面等素材不在本目录内（见 HANDOFF 第一节的原始项目目录）。
