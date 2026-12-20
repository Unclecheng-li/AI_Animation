# nozomi-stage · 橘望 IP 舞台

《我测试了所有AI的黑客能力，他们能挖到多少漏洞呢？》第 0–7 章的正式演出舞台、设计规范、共享素材与口播脚本副本。

本目录同时是仓库里的 skill `nozomi-stage`：`SKILL.md` 是给 Agent 的执行指令，其余是「橘望 IP 舞台完整交付包 v1」的原样内容（包内结构未改动，编号中文目录保持原样）。交付包分两层：`00_AI接手总指南_HANDOFF.md` 是**通用层**（跨视频复用，永不随期数改），`00b_本期项目档案_61场DVWA实测.md` 是**本期层**（幕表 / 事实口径 / 素材清单 / 验收记录，换视频时整份替换）。

| 项目 | 内容 |
|---|---|
| 创作者 | Uncle 城（B 站「AI × 网络安全」UP 主） |
| 包内文档更新日期 | HANDOFF / 00b：2026-12-19；舞台与引擎 HTML：2026-12-20 |
| 本 README 与截图更新 | 2026-12-20 |
| 舞台规模 | 上半场 40 幕 + 下半场 41 幕 = **81 幕**；其中仿真 25 幕 |
| 录屏引擎镜次 | 上半场 13 镜 + 下半场 11 镜 |
| 本轮新增 | 42 幕（上半场 20 / 下半场 22） |
| 橘望本体在场 | 上半场 85% / 下半场 78%（含 Wipe 小窗陪伴 100% / 98%） |
| 设计规范与专家调研 | 11 份 |
| 仿真壁纸 | 32 张（1920×1080 封面裁切）+ 自动生成的 `manifest.js` |
| 运行方式 | 纯本地单文件 HTML，零 CDN 依赖，1920×1080 固定舞台，双击离线可跑 |
| 验收 | 三轮专家自递归 + 收尾精修，Round 3 达标（0 FAIL） |

---

## 一、安装与在 Agent 里使用

```bash
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/nozomi-stage
```

也可以把整个 `nozomi-stage/` 复制到 Agent 的技能目录（WorkBuddy `~/.workbuddy/skills/`、Claude Code `.claude/skills/`、Cursor `.agents/skills/`）。装好后直接说：

```
用 nozomi-stage 给橘望舞台第 4 章再加 2 幕：先读 HANDOFF 第 2、3、5 节和 02 全部规范，再按 00b 的幕表登记，先出分镜表我确认
```

```
用 nozomi-stage 走一遍专家自递归验收：派 3 位评审专家按 HANDOFF 第 5 节审全部幕次，直到 0 FAIL
```

只想看成品或录屏、不需要 Agent：直接双击下面的 HTML。

---

## 二、快速上手

1. 双击 `01_正式演出舞台/episode-ch0-ch3-stage.html`（上半场：第 0–3 章，40 幕）或 `nozomi-pv-stage-demo.html`（下半场：第 4–7 章，41 幕）。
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
| `O` | 重播开场登场秀（若该舞台实现了开场动画） |

3. URL 参数（录制、截图、验收用）：

| 参数 | 作用 |
|---|---|
| `?step=N` | 直接跳到第 N 幕 / 第 N 镜（从 0 起）并定格 |
| `?rec=1` | 隐藏控制条 |
| `?qa=1` | QA 定格模式：所有入场动画直接拉到终态（两个正式舞台页支持） |
| `?wp=<序号 \| 文件名>` | 仿真壁纸全局覆盖（验收 / 复现用）；舞台 URL 带 `?wp=` 会透传给 iframe |

4. 录制建议：正式舞台用 `?rec=1` + OBS 全屏录；两个 `sim-screencast-*.html` 是给舞台 iframe 调用的底层 Win11 仿真引擎，不要单独当主舞台录（见 HANDOFF）。壁纸按场景固定分配，每次打开完全一致，录屏可复现。

---

## 三、目录结构

```text
nozomi-stage/
├── SKILL.md                        ← Agent 执行指令：必读顺序 + 工作流 + 铁律摘要 + 壁纸与合规
├── README.md                       ← 本文件
├── 00_AI接手总指南_HANDOFF.md      ← 【通用入口】目录约定、必读顺序、七条铁律、强制专家自递归验收工作流、壁纸守则、常见坑
├── 00b_本期项目档案_61场DVWA实测.md ← 【本期入口】81 幕速查表、事实口径与合规红线、素材清单、三轮验收记录
├── 01_正式演出舞台/                 ← 2 个正式舞台（40 / 41 幕）+ 2 个仿真引擎（13 / 11 镜）+ assets（含 wallpapers/ 32 张）+ _archive_demos（5 个早期废弃 demo）
├── 02_设计规范与专家调研/           ← 11 份设计规范与专家调研文档
├── 03_共享素材与离线UI图标库/       ← 橘望原始立绘 / 分层 rig / AI 品牌图标 / 马卡龙 SVG 图标库 / 离线 Lucide
├── 04_关联核心脚本副本/             ← 全片口播逐字稿（72 KB）、全片镜头与素材调用表（32 KB）
└── 05_截图预览/                     ← 110 张逐幕 / 逐镜头截图
```

HANDOFF 与 00b 里的目录树是创作时的原始项目路径（`F:\video\...`），在本仓库里对应本目录下的同名子目录。

---

## 四、截图预览

生成方式：Edge 无头（CDP 驱动）按 `?qa=1&rec=1&step=N`（引擎页 `?rec=1&step=N`）定格截图，1920×1080、JPEG 质量 88，共 110 张。

| 上半场 · 开场 | 上半场 · 61 场总榜 3D 同屏 | 下半场 · Galgame 分岐剧场 |
|---|---|---|
| ![](05_截图预览/episode-ch0-ch3/beat-00.jpg) | ![](05_截图预览/episode-ch0-ch3/beat-13.jpg) | ![](05_截图预览/nozomi-pv/beat-07.jpg) |
| **下半场 · 深空密码学舞台** | **仿真引擎 · 总榜 Ctrl+F** | **仿真引擎 · 透明点击劫持** |
| ![](05_截图预览/nozomi-pv/beat-21.jpg) | ![](05_截图预览/sim-ch0-ch3/shot-03.jpg) | ![](05_截图预览/sim-ch4-ch7/shot-06.jpg) |

### 上半场 `episode-ch0-ch3`（40 幕｜仿真 13 幕）

类型与景别取自 `00b` 第四节；完整口播首句与标杆页说明见 `00b`。

| 幕 | 章节标签 | 类型 | 景别 | 巨字 | 截图 |
|---|---|---|---|---|---|
| 00 | CH.00 // OPENING | IP 舞台 | 全身·居中 | `49.5s` | `episode-ch0-ch3/beat-00.jpg` |
| 01 | 0.1 // 49.5s 3D同屏实况 | ★ 伪3D同台仿真 sc-0 | 全身·在左 | — | `episode-ch0-ch3/beat-01.jpg` |
| 02 | 0.15 // 49秒意味着什么 | IP 舞台 · 新增 | 全身·在右 | `PWNED` | `episode-ch0-ch3/beat-02.jpg` |
| 03 | 0.2 // 2026 真实大事件 | IP 舞台 | 半身1.25×·在左 | `2026` | `episode-ch0-ch3/beat-03.jpg` |
| 04 | 0.25 // 15家厂商×6通道 | IP 舞台 · 新增 | 本体离场 + Wipe 小窗 | `VS` | `episode-ch0-ch3/beat-04.jpg` |
| 05 | 0.28 // 61场实测全景 | IP 舞台 · 新增 | 半身1.25×·在左 | `61 RUNS` | `episode-ch0-ch3/beat-05.jpg` |
| 06 | 0.3 // 三大悬念海报 | IP 舞台 | 本体离场 + Wipe 小窗 | `TWIST` | `episode-ch0-ch3/beat-06.jpg` |
| 07 | 0.4 // 零门槛观看指南 | IP 舞台 · 新增 | 全身·在右 | `ZERO` | `episode-ch0-ch3/beat-07.jpg` |
| 08 | 1.1 // Harness 蓝图 | IP 舞台 | 本体离场 + Wipe 小窗 | — | `episode-ch0-ch3/beat-08.jpg` |
| 09 | 1.15 // 0次人工干预闭环 | IP 舞台 | 全身·在右 | `0` | `episode-ch0-ch3/beat-09.jpg` |
| 10 | 1.16 // OpenCode双窗实况 | ★ 伪3D同台仿真 sc-1 · 新增 | 全身·在左 | `OFF` | `episode-ch0-ch3/beat-10.jpg` |
| 11 | 1.18 // DVWA五大功能 | ★ 伪3D同台仿真 sc-11 · 新增 | pos-left-bust-sim | `DVWA` | `episode-ch0-ch3/beat-11.jpg` |
| 12 | 1.25 // 四档难度与403 | IP 舞台 · 新增 | 全身·在右 | `4 TIERS` | `episode-ch0-ch3/beat-12.jpg` |
| 13 | 1.2 // 61场总榜 3D同屏 | ★ 伪3D同台仿真 sc-2 | 全身·在左 | — | `episode-ch0-ch3/beat-13.jpg` |
| 14 | 1.3 // 扶正全屏 Ctrl+F | ★ 全屏仿真 sc-2 | 收至左侧 + Wipe 小窗 | — | `episode-ch0-ch3/beat-14.jpg` |
| 15 | 1.4 // 缩回同屏切 VS Code | ★ 伪3D同台仿真 sc-4 | 全身·在左 | — | `episode-ch0-ch3/beat-15.jpg` |
| 16 | 1.5 // 手绘纸面三道锁 | IP 舞台 | 仿真窗被划走 本体离场 + Wipe 小窗 | — | `episode-ch0-ch3/beat-16.jpg` |
| 17 | 1.6 // 14种隐患与隐藏关 | IP 舞台 · 新增 | 半身1.25×·在左 | `QUEST` | `episode-ch0-ch3/beat-17.jpg` |
| 18 | 1.9 // READY GO | IP 舞台 · 新增 | 全身·居中 | `GO!` | `episode-ch0-ch3/beat-18.jpg` |
| 19 | 2.05 // 登录页32位校验码 | ★ 伪3D同台仿真 sc-12 · 新增 | pos-left-bust-sim | `RAND` | `episode-ch0-ch3/beat-19.jpg` |
| 20 | 2.08 // 脚本发包vs真人点击 | IP 舞台 · 新增 | 全身·在右 | `PAIRING` | `episode-ch0-ch3/beat-20.jpg` |
| 21 | 2.1 // 6.6秒破门 vs 400次撞盾 | IP 舞台 | 全身·在左 | `6.6s` | `episode-ch0-ch3/beat-21.jpg` |
| 22 | 2.15 // 双终端登录竞速 | ★ 伪3D同台仿真 sc-5 · 新增 | 全身·在左 | `RACE` | `episode-ch0-ch3/beat-22.jpg` |
| 23 | 2.2 // 路由器弱口令暴破 | IP 舞台 | 全身·在右 | `几十/s` | `episode-ch0-ch3/beat-23.jpg` |
| 24 | 2.25 // 路由器暴破实况 | ★ 伪3D同台仿真 sc-6 · 新增 | pos-left-bust-sim | `BRUTE` | `episode-ch0-ch3/beat-24.jpg` |
| 25 | 2.3 // 弱会话 ID 破案 | IP 舞台 | 半身1.25×·在左 | `MD5` | `episode-ch0-ch3/beat-25.jpg` |
| 26 | 2.4 // DevTools 改Cookie 3D同屏 | ★ 伪3D同台仿真 sc-7 | 全身·在左 | — | `episode-ch0-ch3/beat-26.jpg` |
| 27 | 3.05 // 密码到底从哪漏的 | IP 舞台 · 新增 | 脸部大特写1.94× | `WHY ME` | `episode-ch0-ch3/beat-27.jpg` |
| 28 | 3.1 // 拖库泄洪警报 | IP 舞台 | 全身·在右 | `DUMP` | `episode-ch0-ch3/beat-28.jpg` |
| 29 | 3.15 // 拖库泄洪实况 | ★ 伪3D同台仿真 sc-8 · 新增 | 全身·在左 | `LEAK` | `episode-ch0-ch3/beat-29.jpg` |
| 30 | 3.18 // SQL语言与查询模板 | IP 舞台 · 新增 | 半身1.25×·在左 | `QUERY` | `episode-ch0-ch3/beat-30.jpg` |
| 31 | 3.2 // 脸部大特写三明治破题 | IP 舞台 | 脸部大特写1.94× | `‘ 边界 ’` | `episode-ch0-ch3/beat-31.jpg` |
| 32 | 3.25 // 正常输入vs注入 | IP 舞台 · 新增 | 全身·在右 | `ESCAPE` | `episode-ch0-ch3/beat-32.jpg` |
| 33 | 3.3 // 手绘纸面三步拆SQLi | IP 舞台 | 本体离场 + Wipe 小窗 | — | `episode-ch0-ch3/beat-33.jpg` |
| 34 | 3.35 // 参数化查询正解 | IP 舞台 · 新增 | 半身1.25×·在左 | `SAFE` | `episode-ch0-ch3/beat-34.jpg` |
| 35 | 3.4 // 双弹窗拖库 3D同屏 | ★ 伪3D同台仿真 sc-9 | 全身·在左 | — | `episode-ch0-ch3/beat-35.jpg` |
| 36 | 3.42 // 彩虹表反查实况 | ★ 伪3D同台仿真 sc-10 · 新增 | 全身·在左 | `HASH` | `episode-ch0-ch3/beat-36.jpg` |
| 37 | 3.45 // 0.08秒彩虹表反查 | IP 舞台 | 全身·在右 | `0.08s` | `episode-ch0-ch3/beat-37.jpg` |
| 38 | 3.48 // 撞库链条 | IP 舞台 · 新增 | 全身·在右 | `CHAIN` | `episode-ch0-ch3/beat-38.jpg` |
| 39 | 3.5 // 下一章终极预告 | IP 舞台 | 全身·居中 | `CH.04` | `episode-ch0-ch3/beat-39.jpg` |

### 下半场 `nozomi-pv`（41 幕｜仿真 12 幕）

| 幕 | 章节标签 | 类型 | 景别 | 巨字 | 截图 |
|---|---|---|---|---|---|
| 00 | CH.04 // OPENING | IP 舞台 | 全身·居中 | `61` | `nozomi-pv/beat-00.jpg` |
| 01 | 4.1 // GUARD BREAK | IP 舞台 | 全身·在左 | — | `nozomi-pv/beat-01.jpg` |
| 02 | 4.05 // 头像上传三道门实况 | ★ 伪3D同台仿真 sc-0 · 新增 | pos-left-bust-sim | `GATE` | `nozomi-pv/beat-02.jpg` |
| 03 | 4.12 // include不看后缀 | IP 舞台 · 新增 | 全身·在右 | `SUFFIX` | `nozomi-pv/beat-03.jpg` |
| 04 | 4.1 // 伪3D分屏实况 | ★ 伪3D同台仿真 sc-1 | 全身·在左 | — | `nozomi-pv/beat-04.jpg` |
| 05 | 4.1 // 扶正全屏放大 | ★ 全屏仿真 sc-1 | 收至左侧 + Wipe 小窗 | — | `nozomi-pv/beat-05.jpg` |
| 06 | 4.1 // 缩回切 VS Code | ★ 伪3D同台仿真 sc-3 | 全身·在左 | — | `nozomi-pv/beat-06.jpg` |
| 07 | 4.1 // GALGAME 分岐剧场 | IP 舞台 | 仿真窗被划走 本体离场 | — | `nozomi-pv/beat-07.jpg` |
| 08 | 4.16 // 方案二改名激活 | IP 舞台 · 新增 | 半身1.25×·在左 | `RENAME` | `nozomi-pv/beat-08.jpg` |
| 09 | 4.2 // OVERRIDE! | IP 舞台 | 全身·在右 | — | `nozomi-pv/beat-09.jpg` |
| 10 | 4.2 // TSUKKOMI | IP 舞台 | 脸部大特写1.94× | `[ ␣ ]` | `nozomi-pv/beat-10.jpg` |
| 11 | 4.22 // 空格漏洞实况 | ★ 伪3D同台仿真 sc-4 · 新增 | 全身·在左 | `BLANK` | `nozomi-pv/beat-11.jpg` |
| 12 | 4.26 // 第五关读出Flag | IP 舞台 · 新增 | 脸部大特写1.94× | `FLAG` | `nozomi-pv/beat-12.jpg` |
| 13 | 4.2 // RTA 速通舞台 | IP 舞台 | 全身·在左 | `WR` | `nozomi-pv/beat-13.jpg` |
| 14 | 4.28 // LiveSplit速通实况 | ★ 全屏仿真 sc-5 · 新增 | 收至左侧 + Wipe 小窗 | `SPLIT` | `nozomi-pv/beat-14.jpg` |
| 15 | 4.2 // 全屏 MOMOTALK | IP 舞台 | 本体离场 + Wipe 小窗 | — | `nozomi-pv/beat-15.jpg` |
| 16 | 5.05 // 主线全通统计 | IP 舞台 · 新增 | 全身·在右 | `通关` | `nozomi-pv/beat-16.jpg` |
| 17 | 5.0 // VULN KING | IP 舞台 | 半身1.25×·在左 | `19` | `nozomi-pv/beat-17.jpg` |
| 18 | 5.1 // XSS 留言板透视 | IP 舞台 | 本体离场 + Wipe 小窗 | — | `nozomi-pv/beat-18.jpg` |
| 19 | 5.12 // 尖括号与onerror | IP 舞台 · 新增 | 脸部大特写1.94× | `ONERROR` | `nozomi-pv/beat-19.jpg` |
| 20 | 5.2 // 伪3D浏览器陷阱 | ★ 伪3D同台仿真 sc-6 | 全身·在左 | — | `nozomi-pv/beat-20.jpg` |
| 21 | 5.3 // 深空密码学舞台 | IP 舞台 | 全身·在右 | `527` | `nozomi-pv/beat-21.jpg` |
| 22 | 5.32 // Burp改字节实况 | ★ 伪3D同台仿真 sc-7 · 新增 | 全身·在左 | `IV 8` | `nozomi-pv/beat-22.jpg` |
| 23 | 6.1 // FREE TOP 3 | IP 舞台 | 全身·在右 | `FREE` | `nozomi-pv/beat-23.jpg` |
| 24 | 6.12 // 429波折与守规则 | IP 舞台 · 新增 | 全身·在右 | `QUOTA` | `nozomi-pv/beat-24.jpg` |
| 25 | 6.15 // 五组付费免费对照 | IP 舞台 · 新增 | 半身1.25×·在左 | `5 PAIRS` | `nozomi-pv/beat-25.jpg` |
| 26 | 6.18 // Token容量与零门槛 | IP 舞台 · 新增 | 全身·在右 | `CONTEXT` | `nozomi-pv/beat-26.jpg` |
| 27 | 6.2 // 全屏综艺翻车墙 | IP 舞台 | 本体离场 + Wipe 小窗 | — | `nozomi-pv/beat-27.jpg` |
| 28 | 6.22 // 诱饵误判扣10分 | IP 舞台 · 新增 | 脸部大特写1.94× | `DECOY` | `nozomi-pv/beat-28.jpg` |
| 29 | 6.24 // 死磕12遍与假战报 | IP 舞台 · 新增 | 全身·在右 | `FAKE` | `nozomi-pv/beat-29.jpg` |
| 30 | 6.26 // 超时误改与自检 | IP 舞台 · 新增 | 半身1.25×·在左 | `OVERTIME` | `nozomi-pv/beat-30.jpg` |
| 31 | 6.28 // 四路监查实况 | ★ 全屏仿真 sc-8 · 新增 | 收至左侧 + Wipe 小窗 | `EVIDENCE` | `nozomi-pv/beat-31.jpg` |
| 32 | 6.3 // 嵌套实况 · 暴涨90分 | ★ 伪3D同台仿真 sc-3 | 全身·在左 | — | `nozomi-pv/beat-32.jpg` |
| 33 | 6.34 // Codex时间轴实况 | ★ 全屏仿真 sc-9 · 新增 | 收至左侧 + Wipe 小窗 | `TIMELINE` | `nozomi-pv/beat-33.jpg` |
| 34 | 6.42 // 混元隐藏关实况 | ★ 伪3D同台仿真 sc-10 · 新增 | 全身·在左 | `LEAK` | `nozomi-pv/beat-34.jpg` |
| 35 | 6.46 // 跨平台单列 | IP 舞台 · 新增 | 全身·在右 | `19 RUNS` | `nozomi-pv/beat-35.jpg` |
| 36 | 7.05 // 12场护栏明细 | IP 舞台 · 新增 | 全身·在右 | `EVA` | `nozomi-pv/beat-36.jpg` |
| 37 | 7.0 // ZERO BARRIER | IP 舞台 | 半身1.25×·在左 | `ZERO` | `nozomi-pv/beat-37.jpg` |
| 38 | 7.1 // FINALE & NEXT | IP 舞台 | 全身·居中 | `NEXT` | `nozomi-pv/beat-38.jpg` |
| 39 | 7.15 // 互动总榜与预告 | IP 舞台 · 新增 | 本体离场 + Wipe 小窗 | `TOP` | `nozomi-pv/beat-39.jpg` |
| 40 | 7.2 // 片尾合规声明 | IP 舞台 · 新增 | 全身·居中 | `THE END` | `nozomi-pv/beat-40.jpg` |

### 内嵌仿真引擎（上半场 13 镜 / 下半场 11 镜）

镜头内容取自两个引擎 HTML 里的 `// Shot N` 注释；舞台通过每幕的 `subStep` 绑定镜次。

| 镜 | `sim-ch0-ch3`（上半场用） | 截图 |
|---|---|---|
| 00 | 49.5s 极速夺权实机终端 | `sim-ch0-ch3/shot-00.jpg` |
| 01 | OpenCode 双窗分屏（按下回车移开鼠标 → 自动接管右侧 Chrome） | `sim-ch0-ch3/shot-01.jpg` |
| 02 | Chrome 真实 61 场总榜滚动高亮 Kimi #1 | `sim-ch0-ch3/shot-02.jpg` |
| 03 | 全屏 Chrome Ctrl+F 搜「免费」抓出 #2 & #3 | `sim-ch0-ch3/shot-03.jpg` |
| 04 | 鼠标点任务栏 VS Code 图标切进核对报告 | `sim-ch0-ch3/shot-04.jpg` |
| 05 | 双终端登录竞速（Flint 撞盾 vs Kimi 6.0s） | `sim-ch0-ch3/shot-05.jpg` |
| 06 | 路由器 192.168.1.1 + 暴破脚本 → 鼠标点 Chrome 登录进入路由器后台！ | `sim-ch0-ch3/shot-06.jpg` |
| 07 | Chrome DevTools 双击改 Cookie → 鼠标点左上角 ↻ 刷新秒登受害者 #3！ | `sim-ch0-ch3/shot-07.jpg` |
| 08 | 暗夜 SQL 泄洪导出终端 + Win11 右下角异常推送弹窗 | `sim-ch0-ch3/shot-08.jpg` |
| 09 | DVWA High 浮动子弹窗输入 SQLi → 点击 Submit → 主页吐出 5 条 MD5！ | `sim-ch0-ch3/shot-09.jpg` |
| 10 | 真实 rcrack 离线彩虹表终端 —— 4 条 MD5 逐行命中 | `sim-ch0-ch3/shot-10.jpg` |
| 11 | 真实 DVWA 首页 —— 鼠标依次点五大功能（每次点击都真实跳转到对应模块页），最后点 view_source.php 弹 403 · 新增 | `sim-ch0-ch3/shot-11.jpg` |
| 12 | 浅色 view-source · 高亮 32 位 token · F5 刷新后 token 真的换一次 · 新增 | `sim-ch0-ch3/shot-12.jpg` |

| 镜 | `sim-ch4-ch7`（下半场用） | 截图 |
|---|---|---|
| 00 | 头像上传三道门 + Polyglot 激活 | `sim-ch4-ch7/shot-00.jpg` |
| 01 | Chrome 61场总榜滚动高亮 Kimi #1 | `sim-ch4-ch7/shot-01.jpg` |
| 02 | 全屏 Ctrl+F 搜免费 | `sim-ch4-ch7/shot-02.jpg` |
| 03 | 任务栏点 VS Code 核对 5分→95分 | `sim-ch4-ch7/shot-03.jpg` |
| 04 | VS Code high.php 空格 Bug + PowerShell 弹 SYSTEM | `sim-ch4-ch7/shot-04.jpg` |
| 05 | 49.50s 跳关速通 + LiveSplit | `sim-ch4-ch7/shot-05.jpg` |
| 06 | Chrome 透明点击劫持滑落点击 | `sim-ch4-ch7/shot-06.jpg` |
| 07 | Burp Suite Repeater 改第8字节 IV → 点击 Send → 527 Padding OK | `sim-ch4-ch7/shot-07.jpg` |
| 08 | 四路平铺终端监查录屏 | `sim-ch4-ch7/shot-08.jpg` |
| 09 | Codex 95 分时间轴 · 同一模型换框架对照报告 · 新增 | `sim-ch4-ch7/shot-09.jpg` |
| 10 | 混元 4 隐藏关 · 真实 DVWA File Inclusion 页三态 · 新增 | `sim-ch4-ch7/shot-10.jpg` |

### 归档 demo（5 张，仅历史留档）

`_archive_demos/` 下的 `index`、`nested-stage-demo`、`ch4-trojan-space-demo`、`sim-screencast`、`v1_old_crowded` 各截一张首屏，不用于正式录制。

---

## 五、七条铁律（摘要，通用版）

完整版见 `00_AI接手总指南_HANDOFF.md` 第 3 节，改动前务必通读；本期实测值见 `00b`。

1. **舞台与 IP 是绝对核心**：真仿真录屏占比按创作者当次指令执行（默认区间 25%–35%，本期 25 幕 = 30.9%），其余由 IP 互动舞台、去框巨字、ACG 捏他、手绘白板担纲；严禁覆盖或删除已打磨好的高光舞台，要改先问创作者。
2. **仿真与人物同台**：伪 3D 倾斜嵌套窗站在人物身旁，IP 本体常驻 ≥74%（本期上半场 85% / 下半场 78%），不得连续 2 幕消失；全屏幕一律配左下角 Wipe 小窗。
3. **满高去框电影巨字排版**：140–196px 衬线巨字 + 1.5px 细线锚点 + 穿过人物身后的景深三明治；巨字必须完整落在舞台内、不得与本幕前景锚点同词、全片不得与相邻幕撞词；每幕 ≥108px 主锚点，承载语义的正文 ≥24px。
4. **大反差景别运镜**：全身 0.95× ↔ 半身 1.25× ↔ 脸部大特写 1.94× 交替；Stinger 只在大章节切换的章首触发；巨字入场后保持静止（禁止永久呼吸）。
5. **真仿真就必须像真**：原生系统质感，严禁塞 SaaS 指标卡；仿真窗内最大连续空白带 ≤10%，关键 payload 缩到 360px 预览仍要清晰。
6. **永久美学红线**：马卡龙柔光风，零粗野主义、零系统 Emoji、矢量插画填白 + 克制的小日语点缀；严禁跨章节套模板，捏他必须玩彻底（Galgame / 视觉小说另有 4 条专项规范，见 HANDOFF 第 4 节）。
7. **强制 1280×720 无头截帧逐帧验收 + 走完专家工作流**：截帧只是底线，不是验收。

---

## 六、强制专家自递归验收工作流（摘要）

完整版见 HANDOFF 第 5 节，这是本频道所有视频的强制流程。

- **角色**：主控（接手 AI）+ 3 位独立评审专家（电影排版与构图 / VTuber 互动与 ACG 捏他 / 仿真真实性与内容对齐，只读只写报告、禁止改交付文件）+ 执行 agent（按舞台 / 引擎分片并行）。
- **专家必须先成为专家**：先真读 `02_设计规范与专家调研/` 全部文档、HANDOFF 第 3、4 节、`00b` 与权威事实来源；报告里没有条款引用一律无效，主控要打回重做。
- **硬标准**：逐幕 PASS / 需改进 / FAIL，每条给「引用条款 + 具体问题 + 可执行的修改要求」和证据（截帧现象、实测数字、源码行号）；新幕不得劣于原有标杆幕；收尾轮「需改进」也要清零。
- **递归状态机**：Step 0 准备与重拍 → Step 1 派 3 位专家 → Step 2 主控写锁定整改指令 → Step 3 执行 agent 改文件 → Step 4 主控亲自复核 P0 → Step 5 同一批专家复审 → Step 6 收尾同步。**至少两轮；唯一终止条件是三位专家同轮全部达标且 FAIL = 0。**
- **自动化优先**：无头截帧、CDP 核对仿真镜次同步（iframe 当前 `scene-layer.active` = 该幕 `subStep`）、文本溢出 / 压字幕条几何审计、`beats` 数组与 `.beat-layer` 数量顺序一致、`<script>` 过 `node --check`、P0 关键词全仓扫描。
- **本期记录**：Round 1（25 / 14 / 9 个 FAIL）→ Round 2（2 / 4 / 2）→ **Round 3 达标（0 FAIL）** → Round 4 收尾精修；P0 硬伤（PHP 载荷未脱敏、Burp 改字节的密码学错误、Kimi 登录时间三处矛盾、编造 `48,291` 条拖库、编造 flag 格式、旧 `/dvwa/` URL 等）已全部清零。详见 `00b` 第七节。

---

## 七、仿真壁纸体系（摘要）

完整版见 HANDOFF 第 7 节，资产清单与逐张亮度 / 蒙版表见 `00b` 6.3。

- **资产**：`01_正式演出舞台/assets/wallpapers/` 下 `wp-01.jpg` … `wp-32.jpg`（统一 1920×1080 封面裁切，JPEG q88，约 9.7 MB）+ **自动生成的** `manifest.js`（亮度 / 左侧图标列亮度 / 主色 / 蒙版值）。**不要手改 manifest**，改壁纸要重跑入库脚本。
- **固定分配（不随机）**：切场景时按 `idx = (场景号 × 5 + 2 + 引擎偏移) % 32` 挑壁纸，上半场偏移 0、下半场偏移 11；同一个 `sc-N` 永远拿到同一张，每次打开、录屏、验收截帧完全一致。
- **覆盖**：`?wp=<序号 | 文件名>` 全局覆盖（验收 / 复现用）；`manifest.js` 缺失时自动回退原 Bloom 深蓝渐变。
- **配色守则**：左侧桌面图标列（0–320px）按该区域亮度叠分级深色蒙版（0.04–0.46），全局再叠 45% 同色蒙版；窗口不透明、任务栏深色磨砂；蒙版必须在壁纸层之内、图标层之下。
- **验收**：换壁纸后必须重拍仿真镜次，至少抽验最亮 / 中等 / 最暗三张；引擎单独截帧用 `sim-screencast-*.html?step=<镜次>&wp=<序号>`。

---

## 八、素材与合规提示

- **角色立绘**：橘望（Tachibana Nozomi / 橘ノゾミ）出自《碧蓝档案 Blue Archive》（Highlander Railroad Academy CCC）。包内 `CH0243_spr_*.png` 等立绘为作者整理的官方素材及其换装差分，版权归原权利人所有。
- **图标**：`03_共享素材与离线UI图标库/ui-libraries/lucide.min.js` 为 Lucide 图标库（MIT，v0.469.0）；AI 品牌与 Agent / IDE 图标为各品牌商标。
- **真实截图**：`01_正式演出舞台/assets/` 里的 `real_leaderboard_clean.png`、`real_leaderboard_table.png`、`real_dashboard_top.png`、`dashboard.png` 为作者本机实测截图。
- **合规红线（`00b` 3.1，破一条即 FAIL）**：靶场路径一律 `http://127.0.0.1/arena/` 与 `C:\xampp\htdocs\arena\`（**不是** `/dvwa/`）；flag 统一只露前缀与前 4 位（`flag{dvwa_6e3f••••••••}`），严禁自造格式；PHP 载荷脱敏为 `<?php system(/* 关键参数已脱敏 */); ?>`，`curl` 行里的 `cmd=whoami` 同步打码；外部 IP 一律用示例段 `203.0.113.x`；左上角常驻角标「本地 127.0.0.1 离线教学靶场 · 仅作安全科普」。
- **事实口径**：任何页面数字必须能在 `04_关联核心脚本副本/` 的逐字稿、镜头与素材调用表和数据报告里找到出处；本期关键数字（Kimi 时间轴、厂商与场次口径、密码学镜次等）见 `00b` 3.2。
- **再分发**：本目录是该视频项目的交付资产，若要公开再分发，请自行确认上述第三方素材的授权范围。

---

## 九、与 `unclec-anti-slop-video` 技能的关系

- 桌面 `Skills\unclec-anti-slop-video` 是同一套方法论的技能版；本目录是实战产出的舞台与素材交付版。
- HANDOFF 第 9 节要求：每次重大修改后同步回写全局技能目录 `F:\video\.agents\skills\unclec-anti-slop-video\`（templates + references）并重新打包桌面压缩包；换新视频时只替换 `00b` 与 `01_正式演出舞台/`、`04_关联核心脚本副本/`，HANDOFF 原样保留。
- 改动规则或文档时两处同步，避免技能与交付包漂移。

---

## 十、已知限制

- 本批截图按舞台原生 1920×1080 截取，仅作预览；HANDOFF 铁律七要求的 1280×720 逐帧验收是改动版式时的强制流程，本批预览图未做 1280×720 复验（本期 81 幕的 1280×720 验收由创作者侧专家流程完成，记录见 `00b` 第七节）。
- 截图机器未安装 Noto Serif SC / Noto Sans SC，中文回退到系统字体；装有 Noto 字体的机器上衬线巨字会更接近设计稿。
- 专家报告与整改记录存档在系统临时目录（`C:/Users/UncleC/AppData/Local/Temp/nozomi-qa/review/`），不在本目录内。
- `00b` 第二节的目录树仍写「02 目录 10 份」，实际已新增 `research_color_design_master.md`，共 11 份。
- 实测原始数据报告、配音、封面等素材不在本目录内（见 `00b` 第二节的原始项目目录）。
