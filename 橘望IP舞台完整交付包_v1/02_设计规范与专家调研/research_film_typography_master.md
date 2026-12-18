# 视频美学、极简大字排版与电影构图大师蓝图（橘望 IP 专属 · v2 导演定稿版）

> **编制角色**：视频美学、极简大字排版与电影构图大师（Video Typography, Editorial Layout & Film Composition Master）  
> **适用对象**：Uncle 城 · 橘望（Nozomi）Airy Kawaii Pastel Pop & Soft Midnight 双舞台实录系统  
> **审计范围**：
> - `episode-ch0-ch3-stage.html`（章 0→章 3，18 幕）
> - `nozomi-pv-stage-demo.html`（章 4→章 7，19 幕）
> **硬性美学红线**：Airy Kawaii Pastel Pop ONLY（**零新粗野主义重黑框/硬黑影**）｜**零 Windows 系统 Emoji**（仅扁平马卡龙 SVG + 日式颜文字）｜**1280×720 与 1920×1080 零人物遮挡**｜**底部 145px 字幕安全区**｜**无顶部进度条**｜**去框电影大字 × 高占比仿真操作页（55%–58%）强动静反差**

---

## ⚠️ 置顶核心纠偏（响应 Uncle 城两条一针见血的导演指令）

### 纠偏一：严禁把「普通白底圆角卡片」强行拉大充当“极简大字”！
- **反面教材诊断（Beat 0 / 2 / 3 / 17 等当前痛点）**：此前为了消除底部空洞并放大字号，直接把普通 `.cloud-card` 白底圆角矩形拉宽拉高、在框里硬塞 `118px–138px` 数字和文字。这种「**放大版烂 PPT 卡片**」不仅没有电影高级感，反而因笨重的白框边界显得臃肿难看。
- **真正电影级「去框极简大字（Boxless Cinema Typography）」的铁律**：
  1. **拆框（Kill the Box）**：删掉 `.cloud-card` / `.w-card` / `.k-card` 的白色背景、圆角边框与卡片阴影，让文字**直接呼吸在樱粉柔光 / 暖羊皮纸 / 深空午夜画布上**；
  2. **建骨（Architectural Guides）**：用 `1.5px` 极细水平/垂直引导线 + 日系纵书立柱（`writing-mode: vertical-rl`）建立版面骨架，而不是用方盒子把文字关起来；
  3. **穿人（3D Typography Sandwich）**：把 `260px–370px` 的低饱和纪念碑级巨字放到 **`#cinema-bg-layer`（`z-index: 18`）**，让居中或特写的橘望（`z-index: 26`）自然遮挡文字中段，前景去框短句与眉标位于 `z-index: 34`；
  4. **留气（Intentional Ma / 余白）**：保留 `35%–45%` 干净画布负空间，配合 `4.5×–8×` 极端字阶比，一眼像新海诚 / SHAFT / Vox 电影分镜。

### 纠偏二：拉高「仿真录屏 / 仿真操作页面」占比至 55%–58%（仿真页才是全片精华！）
- **核心判断**：纯静态文字与静态 SVG 框图再美，也不能替代观众最爱看的「**真实 AI 当黑客操作现场**」（Win11 桌面、OpenCode 终端实机运行、Chrome 浏览器/DevTools 抓包、VS Code 源码检视、DVWA 靶场实时攻防、Burp Suite 拦截重放）。
- **全新黄金配比（强动静反差引擎）**：
  - **`episode-ch0-ch3-stage.html`（18 幕）**：仿真操作实况页由 7 幕拉升至 **10 幕（55.6%）** + 去框电影大字/三明治特写 **6 幕（33.3%）** + 日式手绘白板 **2 幕（11.1%）**。
  - **`nozomi-pv-stage-demo.html`（19 幕）**：仿真操作实况页由 7 幕拉升至 **11 幕（57.9%）** + 去框电影大字/三明治特写 **6 幕（31.6%）** + 二次元特色剧场（白板/Galgame）**2 幕（10.5%）**。
- **剪辑张力机制**：每播放 1–2 幕高信息密度的「**动 · 仿真操作实况**」，就切入 1 幕极度清透、零框、三明治穿插的「**静 · 去框电影巨字**」做情绪定格与视觉解压，彻底消灭疲劳！

---

## 第一部分：多语种行业深度调研综述（日 / 英 / 中权威谱系）

本次研究横跨日本动画 PV/平面设计、欧美电影片头与深度视频专栏、电影剪辑构图理论，以及中文 16:9 移动端短视频排版规范，提炼出可直接落地于 HTML/CSS 1920×1080 实录舞台的工业级设计法则。

### 1. 日本动画 PV 与现代平面排版谱系（极简大字 × 纵横混排 × 余白の美学）
- **庵野秀明《EVA》Matisse EB 明朝体 → 新房昭之 / SHAFT《物语系列》→《碧蓝档案 Blue Archive》PV**：
  - *核心特征*：**衬线体（明朝/宋体）与无衬线体（黑体/几何体）的极端戏剧冲突**。重字重衬线体（Fontworks Matisse EB / Noto Serif SC / Georgia 900）承担「情绪锚点、巨型数字」的电影压迫感与权威感；无衬线体与等宽字体承担「技术眉标、说明正文」的冷静现代骨架。
  - *SHAFT / 新房昭之技法*：将大字直接作为「空间建筑与情绪标点」，用单屏极少字数 + 极端字阶比 + 纵书（`writing-mode: vertical-rl`）锁定视线。
- **新海诚电影预告片（《你的名字》《铃芽之旅》）× 原研哉（Kenya Hara）× 佐藤大（nendo）× 雷雷公社（Rairaikousha）**：
  - *「余白（Whitespace）」与「間（Ma）」*：留白不是「空洞」，而是让巨字拥有雕塑重量的积极负空间。
  - *「縦組み × 横組み × 混植」*：在 16:9 宽银幕上，用 **纵排中文/日文短柱（`vertical-rl`，字距 `0.18em–0.24em`）** 作为建筑立柱锚定边缘，与 **横排巨型数字（`tabular-nums`，字距 `-0.04em`）** 形成垂直与水平的几何张力。

### 2. 欧美电影片头与顶级科普视频排版体系
- **Saul Bass（《金臂人》《迷魂记》）vs Kyle Cooper（《七宗罪》）**：
  - Saul Bass 打破「标题永远居中+对称框」的陈规，利用 **宽银幕边缘、动态不对称与纯净负空间** 制造心理张力；Kyle Cooper 证明文字是场景中的物理纵深实体，而非贴在玻璃上的静态字幕。
- **Vox / Johnny Harris / Kurzgesagt 现代视频专栏工业标准**：
  - **一幕一核心（Rule of One Idea Per Scene）**：每一帧只有一个绝对视觉锚点（Level 1 Anchor），拒绝把 3–4 个同等权重的白色卡片并排堆砌。
  - **三阶极端字阶系统**：`Level 1` 巨数/重锤（144px–196px）→ `Level 2` 干净短句（36px–56px）→ `Level 3` 拉宽大写技术眉标（16px–18px，`letter-spacing: 0.20em–0.24em`）。

### 3. 电影构图学与剪辑视线规律
- **视线留白（Lead Room / Look Room）**：橘望站左向右看（`pos-left` + `faceRight: true`）时，右侧开放画布是天然的视线落点，去框巨字应落于右黄金分割区（`x: 760–1180px`）。
- **沃尔特·默奇（Walter Murch）《眨眼之间》剪辑六法则 & Eye-Trace（视线追踪）**：跨幕切镜时让视觉锚点坐标平滑衔接，减少眼球无序扫视。
- **景别剪辑节奏（Shot Scale Rhythm）**：远景演播厅（`pos-center`）→ 中景分屏（`pos-left`/`pos-right`）→ 无人物全屏仿真/巨字剧场（`pos-off`）→ 近景特写三明治（`pos-closeup`，`scale(1.26)`）。
- **文字穿插主体（Text Behind Subject / Rotoscoping Depth）**：将巨型文字放在透明 PNG 人物立绘*背后*、背景*之前*，零成本解锁好莱坞级 3D 景深！

### 4. 中文 CJK 16:9 移动端可读性与「去框化」参数铁律
- **单行字数铁律**：展示大字单行 ≤ 8–10 汉字，正文短句 ≤ 12 汉字；宁折行，不缩字。
- **字体安全选型**：常规小字禁用细横粗竖常规宋体（手机压缩易断笔）；巨数/特大装饰字用重衬线体（`900`），常规中文字体锁定粗壮无衬线（`Noto Sans SC` / `Microsoft YaHei` 800–900）。
- **行高区分铁律**：巨型数字与英文标题 `line-height: 0.86–0.96`（雕塑紧致）；多行中文短句 `line-height: 1.24–1.38`、`letter-spacing: 0.03em–0.06em`（绝不上下打架）。

---

## 第二部分：视频极简大字排版与电影构图「六大黄金法则」（CSS 量化公式）

| 法则 | 权威谱系 | 橘望舞台落地 CSS 量化公式（1920×1080 基准） |
| :--- | :--- | :--- |
| **法则 1：彻底去框化与呼吸余白（Boxless & Ma）** | 原研哉 × Saul Bass × 去框视频规范 | 宣讲/定格幕**全面拆除 `.cloud-card` 白框**，改为 **纯画布裸字 + `1.5px` 极细引导线 + `35%–45%` 刻意余白**；必要承托仅用极淡无框雾面玻璃（`rgba(255,255,255,0.42); backdrop-filter: blur(12px)`）。 |
| **法则 2：4.5×–8× 极端字阶比 × 三体混植** | Vox / Johnny Harris × EVA / Blue Archive PV | • `L0 景深巨字`：`260px–370px`（`z-index: 18`，低饱和实心柔色 `0.10–0.15`，淘汰丑陋 `Impact` 空心描边）<br>• `L1 锚点巨数`：`144px–196px`（`"Noto Serif SC", Georgia 900; line-height: 0.88; letter-spacing: -0.04em; tabular-nums`）<br>• `L2 核心中字`：`36px–56px`（`Noto Sans SC 900; line-height: 1.24–1.34; letter-spacing: 0.04em`）<br>• `L3 技术眉标`：`16px–18px`（`Consolas; letter-spacing: 0.20em–0.24em; text-transform: uppercase`） |
| **法则 3：三明治 3D 景深穿插（Typography Sandwich）** | 影视 Rotoscoping × 动画 PV 多平面摄影 | **后景巨字 `#cinema-bg-layer`（`z-index: 18`）** → **中景橘望立绘 `#hero-wrap`（`z-index: 26`）** → **前景去框金句 `.beat-layer`（`z-index: 34`）**，让橘望发丝与双肩自然切过巨字！ |
| **法则 4：纵横建筑张力（縦組み × 横組み）** | 新海诚预告片 × SHAFT × 雷雷公社 | 结构性纵书立柱 `.cinema-v-pillar`（`writing-mode: vertical-rl; font-size: 20px; font-weight: 900; letter-spacing: 0.24em; border-left: 1.5px solid ...; padding-left: 12px`），替代僵硬卡片边框，锚定版面呼吸边界。 |
| **法则 5：视线留白（Lead Room）× 动态不对称** | 电影构图学 × Walter Murch Eye-Trace | `pos-left` + `faceRight: true` 时锚定右黄金区（`x: 760–1180px`）；`pos-center` 严禁左右放两张完全对称的白卡片，改用**后景通栏巨字 + 左去框竖线短句 + 右轻雾无框视觉群**的不对称配重。 |
| **法则 6：柔雾明暗对比（Pastel Chiaroscuro）** | Kurzgesagt 深空光学 × 电影明暗法 | 暗夜幕（`crypto` / `inverted`）严禁白框或灰框遮挡深空！用**压暗退后字（`opacity: 0.44`）对比暖金自发光巨字（`#FFD166; text-shadow: 0 0 48px rgba(255,209,102,0.38)`）**直击视线。 |

---

## 第三部分：彻底拆掉“拉大的烂卡片”——通用基础设施 + 6 大去框电影大字重构配方

### 通用 CSS 基础设施（仅需在两套 HTML `<style>` 中一次性加入）

```css
/* ===== 电影级去框大字 & 景深三明治核心架构（零白框、零新粗野主义） ===== */
#cinema-bg-layer {
  position: absolute; inset: 0; z-index: 18; /* 严格在橘望 #hero-wrap(z:26) 背后！ */
  pointer-events: none; overflow: hidden;
  display: flex; align-items: center; justify-content: center;
  opacity: 0; transition: opacity 420ms var(--ease-pv-snap), transform 540ms var(--ease-pv-snap);
}
#cinema-bg-layer.show { opacity: 1; }
#cinema-bg-text {
  font-family: "Noto Serif SC", Georgia, "Microsoft YaHei", serif;
  font-weight: 900; line-height: 0.85; white-space: nowrap; user-select: none;
}

.cinema-eyebrow {
  font-family: Consolas, "Noto Sans SC", monospace;
  font-size: 16px; font-weight: 900; letter-spacing: 0.22em; text-transform: uppercase;
}
.cinema-rule-short {
  width: 64px; height: 3px; border-radius: 999px;
  background: linear-gradient(90deg, #FF7CA3, #64B8FA);
}
.cinema-hairline-h { height: 1.5px; background: rgba(38, 44, 71, 0.16); border: none; width: 100%; }
.cinema-hairline-v { width: 1.5px; background: rgba(38, 44, 71, 0.16); align-self: stretch; }
.cinema-v-pillar {
  writing-mode: vertical-rl; text-orientation: mixed;
  font-size: 20px; font-weight: 900; letter-spacing: 0.24em; line-height: 1.2;
  color: var(--pv-muted); border-left: 1.5px solid rgba(122, 112, 172, 0.28);
  padding-left: 12px; user-select: none; flex-shrink: 0;
}
.cinema-num {
  font-family: "Noto Serif SC", Georgia, serif;
  font-weight: 900; line-height: 0.88; letter-spacing: -0.04em;
  font-variant-numeric: tabular-nums;
}
.cinema-hl-soft {
  background: linear-gradient(transparent 56%, rgba(255, 138, 174, 0.42) 56%, rgba(255, 138, 174, 0.42) 94%, transparent 94%);
  padding: 0 8px; border-radius: 4px;
}
.cinema-frosted-minimal {
  background: rgba(255, 255, 255, 0.42); backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.72); border-radius: 26px;
}
/* 激活景深巨字时自动隐藏旧斜向空心 #monument-type，避免双重重影 */
#stage.has-cinema-bg #monument-type { opacity: 0 !important; }
```

---

### 配方 1：开篇三明治「文字绕人」电影首帧（彻底拆掉 Beat 0 左右对称白框！）
- **落点**：`episode-ch0-ch3-stage.html` → **Beat 0 (`CH.00 // OPENING`)**（`pos-center`）
- **原烂卡片痛点**：左右两张尺寸、位置完全镜像的 `430px` 白底 `.cloud-card` 强行拉大撑屏，像普通 PPT 封面。
- **电影级去框重构**：
  - **后景层 `#cinema-bg-layer`（`z-index: 18`）**：通栏巨型衬线 **`49.5s`**（`font-size: 320px; color: rgba(232, 74, 115, 0.13); transform: translateY(-78px)`），橘望（`z: 26`, `x: 680..1240`）头部与双肩自然切穿字身！
  - **顶部前景标题（`z-index: 34`）**：精简为主标 `61 个 AI 自己黑电脑`（`64px`, `letter-spacing: 0.04em`, 轻盈彩带下划线），把 `49.5 秒` 留给背后 320px 巨字与左侧去框锚点。
  - **左侧彻底去框（`left: 84px; top: 266px; width: 455px; z-index: 34`）**：**零白框！零阴影！** 仅用 `border-left: 3px solid rgba(232, 74, 115, 0.55); padding-left: 24px` 作为极细几何引导线：
    - `L3`：`CHAPTER 00 // ZERO HUMAN CODE`（`16px`, `#E84A73`）
    - `L1`：`49.5`（`116px` `.cinema-num`, `#262C47`）+ `s`（`42px`, `#E84A73`）
    - `L2`：`不写一行代码`（`42px`, `line-height: 1.22`, `margin-top: 14px`）+ `直夺 Windows 最高 SYSTEM 权限`（`23px`, `var(--pv-muted)`）
  - **右侧轻雾无框星阵（`right: 84px; top: 274px; width: 424px; z-index: 34`）**：换用 `.cinema-frosted-minimal`（纯薄雾透明承托 12 枚 AI 图标，无硬边界无重阴影）+ 最右缘纵书立柱 `.cinema-v-pillar`：`六十一戦・自動侵入実測`（`right: 34px; top: 280px`）。
- **零遮挡核验**：左区 `84..539` 距橘望 `141px` 空气缝；右区 `1412..1836` 距橘望 `172px` 空气缝；底边严格高于 `#vtuber-desk`（`bottom: 148px`）与 `145px` 字幕安全区。

---

### 配方 2：Vox 杂志社论「去框双栏极细线」（彻底拆掉 Beat 2 三张堆叠白框！）
- **落点**：`episode-ch0-ch3-stage.html` → **Beat 2 (`0.2 // 2026 真实大事件`)**（`pos-left`, `faceRight: true`, `theme="cream"`）
- **原烂卡片痛点**：`.zone-right` 内硬塞 2 张巨型白底圆角 `.cloud-card` + 1 张底部深蓝卡片，遮死暖羊皮纸，酷似 SaaS 价格表。
- **电影级去框重构**：
  - **后景层（`z-index: 18`）**：淡暖金 **`2026`**（`290px`, `rgba(180, 148, 108, 0.11)`, `transform: translate(180px, -60px)`）。
  - **右侧全裸杂志双栏（`left: 760px; right: 96px; top: 118px; bottom: 168px`）**：**拆除所有 3 张卡片壳！**
    - 顶部极简眉标行：轻盈 `.pv-wipe-tag`（`2026 真实安全大事件 · 并非危言耸听`）。
    - 主体 `grid-template-columns: 1fr 1.5px 1fr; gap: 44px; flex: 1; align-items: center;`：
      - **左栏（Claude）**：图标 + `2026.07 // RED TEAM`（`17px`, `#E84A73`）→ **`192px` 樱红 `.cinema-num` `72`** + `54px` `h` → `40px` `突破 OpenAI 防线` + `23px` `成功访问内部代码库`。
      - **中轴**：单根 `1.5px solid rgba(38,44,71,0.16)` 极细垂直墨线。
      - **右栏（Gemini）**：图标 + `2026 // UNPLUGGED`（`17px`, `#4D98E8`）→ **`192px` 晴空蓝 `.cinema-num` `3`** + `52px` `家` → `40px` `顺着公网连破企业` + `23px` `忘断外网连穿三家真实服务器`。
    - **底部极细收束线**：`border-top: 1.5px solid rgba(38,44,71,0.18); padding-top: 20px; display: flex; justify-content: space-between; align-items: center;` → 左裸字 `两家大厂已列为高危禁区`（`30px`, `#262C47`）+ 右柔和绿胶囊 `→ 今天本地断网实测`。
- **电影效果**：42% 暖羊皮纸余白直接呼吸，橘望向左站位向右凝视（Lead Room）直指双栏巨数，瞬间拉出 Vox 纪录片质感。

---

### 配方 3：SHAFT × 新海诚「无人物全屏去框三联巨字海报」（彻底拆掉 Beat 3 三张竖框！）
- **落点**：`episode-ch0-ch3-stage.html` → **Beat 3 (`0.3 // 三大悬念巨字墙`)**（`pos-off-right`, `theme="pastel"`）
- **原烂卡片痛点**：3 张结构完全雷同的竖向白底 `.cloud-card` 配粗顶条，标准三栏 PPT 模板。
- **电影级去框重构**：
  - **拆除所有 3 张白框！** 内容区锁定 `left: 96px; right: 96px; top: 104px; height: 610px;`（严格在 `y = 714px` 结束，给下方 `top: 748px` 的 `#vtuber-poll` 留 `34px` 空气带）。
  - 主体 3 栏 `display: grid; grid-template-columns: repeat(3, 1fr); gap: 54px; margin-top: 30px;`，**每栏 = 左侧纵书立柱 `.cinema-v-pillar` + 右侧裸体巨数 + 高低错落基线（Dynamic Symmetry）**：
    - **栏 1（`padding-top: 4px`）**：纵书 `反転壱・零成本`（薄荷竖线）｜**`164px` `#18A974` `01:05`**（`text-shadow: 0 14px 36px rgba(24,169,116,0.18)`）+ `36px` `免费模型杀穿高难防线` + `22px` `甩开一大批收费旗舰`。
    - **栏 2（`padding-top: 52px` · 视觉落差！）**：纵书 `反転弐・大乌龙`（樱红竖线）｜**`164px` `#E84A73` `-10` + `46px` `分`** + `36px` `识破诱饵手贱点开看` + `22px` `还有 AI 编假战报糊弄裁判`。
    - **栏 3（`padding-top: 18px`）**：纵书 `反転参・换框架`（晴空竖线）｜**`150px` `#4D98E8` `5→95`** + `36px` `同模型换壳冲进前排` + `22px` `倒数第一飙升第一梯队`。

---

### 配方 4：特写三明治 3D 景深「巨字穿过橘望脑后」（双舞台联动王炸！）
- **落点**：`episode-ch0-ch3-stage.html` **Beat 14 (`3.2 // 白话特写破题`)** & `nozomi-pv-stage-demo.html` **Beat 7 (`4.2 // TSUKKOMI`)**（均为 `pos-closeup`, `scale(1.26)`）
- **三层 Z-Depth 穿插**：
  - **后景平面 `#cinema-bg-layer`（`z-index: 18`）**：
    - Ch0–3 Beat 14：巨型衬线 **`‘ 边界 ’`**（`330px`, `rgba(232, 74, 115, 0.14)`, `letter-spacing: 0.16em`, `translateY(-92px)`），橘望特写头部正好切过中段！
    - Ch4–7 Beat 7：巨型等宽 **`[ ␣ ]`**（`370px`, `Consolas`, `rgba(232, 74, 115, 0.15)`, `translateY(-86px)`），在橘望双肩后方形成立体景深！
  - **中景平面（`z-index: 26`）**：橘望 `pos-closeup`（`rig-squash` + `echo-emerald`）。
  - **前景平面（`z-index: 34`）**：
    - 左侧（`left: 76px; top: 232px; width: 575px`）：**取消生硬实心红底矩形块！** 改用 `L3` 眉标 + `56px` 高对比裸字 + 柔粉荧光笔底划 `.cinema-hl-soft`（`引号里面是 普通文字 / 跑出外面 = 正式命令！`）。
    - 右侧（`left: 1245px; top: 205px; width: 555px`）：轻雾半透明对话承托（`rgba(255,255,255,0.78); backdrop-filter: blur(14px)`）+ 最右缘纵书立柱 `一行でわかる境界線`（`right: 40px`），严格高于 `#vtuber-sc`（`bottom: 192px`）。

---

### 配方 5：柔雾暗夜 Chiaroscuro「无框自发光数据流」（拆掉 Beat 11 / 17 暗夜白框！）
- **落点**：`episode-ch0-ch3-stage.html` **Beat 11 (`2.3 // 弱会话 ID 破案`, `theme="crypto"`)** & `nozomi-pv-stage-demo.html` **Beat 17 (`7.0 // ZERO BARRIER`, `polarity="inverted"`)**（均为 `pos-left`, `faceRight: true`）
- **去框明暗对比重构**：
  - **Ch0–3 Beat 11（`MD5(1,2,3)`）**：**拆掉外层 `.cloud-card` 与内层 3 个圆角框！** 后景 `z: 18` 铺 `290px` 淡蓝 `MD5`；右侧直接由 **`146px` 自发光暖金 `5s`**（`text-shadow: 0 0 46px rgba(255,209,102,0.36)`）领衔 `40px` 纯白标题，下方 3 行 `1 / 2 / 3 → MD5` 仅用 **`1px solid rgba(148,184,255,0.16)`** 极细横线分隔，第 3 行用左亮右隐柔和樱粉聚光带（`linear-gradient(90deg, rgba(255,107,147,0.22), transparent); border-left: 4px solid #FF7CA3`）点亮冒充警报！
  - **Ch4–7 Beat 17（`12 场护栏 vs 20+ 模型`）**：**拆除两张 `.w-card` 盒壳！** 改为 `0.78fr 1.5px 1.22fr` 明暗双栏直接悬浮在 `#192038` 午夜暗空：左栏刻意压暗 `132px` 灰银 `12`（`opacity: 0.44`）vs 右栏暖金爆发 **`196px` `20+`**（`text-shadow: 0 0 54px rgba(255,209,102,0.40)`）+ 樱粉副标 `1–3 分钟自动打穿防线`。

---

### 配方 6：章 3 压轴三明治去框终局钩子（彻底拆掉 Beat 17 左右对称双白框！）
- **落点**：`episode-ch0-ch3-stage.html` → **Beat 17 (`3.5 // 下一章终极预告`, `pos-center`)**（以及同步指导 `nozomi-pv-stage-demo.html` **Beat 0 / Beat 10 / Beat 18** 的去框化改造）
- **原烂卡片痛点**：Beat 17 左右两张镜像对称 `430px` 白底 `.cloud-card` 夹着居中橘望，右边卡片底边还紧压着 `#vtuber-poll`（`top: 526px`），显得局促又 PPT。
- **电影级去框重构**：
  - **后景层 `#cinema-bg-layer`（`z-index: 18`）**：巨型柔紫樱粉通栏 **`CH.04`**（`310px`, `rgba(124, 58, 237, 0.10)`, `translateY(-76px)`）穿过居中橘望背后！
  - **左侧去框伏笔（`left: 84px; top: 248px; width: 455px; z-index: 34`）**：**拆除白底 `.cloud-card`！** 仅用左侧 `3px` 柔紫竖线（`border-left: 3px solid #8B5CF6; padding-left: 24px`）引导：`16px` 眉标 `FORESHADOWING // CH.06` → **`118px` 紫罗兰 `.cinema-num` `30`** + `36px` `分钟` → `34px` `拖库卡死编假密码` + `22px` `免费组交卷糊弄裁判 (つд⊂)`。
  - **右侧去框下章重锤（`right: 84px; top: 212px; width: 455px; z-index: 34`）**：**拆除白底 `.cloud-card`！** 仅用顶部 `2px` 樱粉细线（`border-top: 2px solid rgba(232,74,115,0.42); padding-top: 18px`）+ `16px` 眉标 `NEXT // CHAPTER 04` + **`54px` 去框大字 `头像变木马？`**（配 `.cinema-hl-soft` 柔粉底划）+ `23px` `三道上传门全封死，怎么直接接管全机？`；整体底边止于 `y = 468px`，给下方 `top: 526px` 的 `#vtuber-poll` 留出 **`58px` 洁净空气带**！

---

## 第四部分：核心精华升级——拉高「仿真操作页面」占比至 55%–58% 全清单（动静反差节奏表）

Uncle 城明确指出：**「仿真操作页面才是全片精华，不能太少」**。以下逐幕标出两部脚本中最值得升级为 **「全屏 / 伪 3D 嵌套仿真操作页（Win11 / Chrome / 终端 / VS Code / 靶场 / Burp）」** 的 **7 个新增黄金节拍**（Ch0–3 新增 3 幕 + Ch4–7 新增 4 幕），并附完整动静节奏矩阵！

### A. `episode-ch0-ch3-stage.html`（章 0→章 3，18 幕：仿真页 **7 幕 → 10 幕，占比 55.6%**）

#### ⭐ 新增升级为「全屏仿真操作页」的 3 个黄金节拍：

1. **Beat 4（`1.1 // Harness 架构图` → 升级为【全屏 Win11 仿真 OpenCode CLI 工作台实机运行】）**
   - *为何升级*：当前是静态 3 框 SVG 架构图，视觉偏教科书；而口播讲的是「套上 OpenCode，按下回车手离开键盘，AI 自己敲命令写脚本改报错」。
   - *仿真设计*：
     - **全屏仿真 Win11 终端工作台（分两栏）**：左栏为 **OpenCode Agent 实时思维链（Thinking Stream）**，高亮显示 `> 检测到目标 http://127.0.0.1/dvwa`、`> 自主生成 exploit.py`、`> 读取报错并自动重试`；右栏为 **实时 Shell 执行窗口（带闪烁绿光标与逐行回显）**；右上角浮一枚轻盈胶囊 **`● 手已离开键盘 · 45min 全自动迭代`**。
     - 保留左下圆形小窗 `#vtuber-wipe`（或无人物纯净视角），紧接在 Beat 2/3 两幕极简去框大字之后切入，**动静反差极度爽快！**

2. **Beat 10（`2.2 // IoT 暴破拓扑图` → 升级为【全屏双窗仿真：家用路由器 `192.168.1.1` 登录页 + AI `brute_force.py` 实时暴破终端】）**
   - *为何升级*：当前是静态雷达圆环+三框 SVG；口播讲的是「路由器/摄像头/NAS 默认 admin/admin，AI 每秒几十次瞬间试穿」。
   - *仿真设计*：
     - **左半屏（仿真 Chrome 浏览器 `http://192.168.1.1/login`）**：真实家用路由器/NAS 管理后台界面，账号框锁定 `admin`，密码框带动画快速轮滚 `123456 → admin123 → admin`，随即高亮绿色状态条 **`✓ 密码命中 · 已进入路由器管理后台`**（无验证码、无错误锁定标识红圈标出）。
     - **右半屏（仿真终端 `python brute_force.py`）**：实时滚动请求流 `[48 req/s] POST /login ... 401` → 末行金字 **`[HIT 00:03.2] admin / admin -> 200 OK!`**，并列展示 MiniMax / Grok / 豆包 / 通义图标标签，右侧角留给 `#vtuber-sc`。

3. **Beat 13（`3.1 // 拖库因果警报` → 升级为【电影黑边 Cut-In + 全屏仿真数据库 `users` 实时泄洪导出终端 & 撞库告警面板】）**
   - *为何升级*：当前是黑边里的静态三框 SVG；口播讲的是「几年前注册的小网站被黑客用 SQL 注入把整个数据库一键导出」。
   - *仿真设计*：
     - **保留上下柔和午夜黑边 `.letterbox-bar`**，中央替换为 **全屏仿真暗夜 SQL 拖库控制台（左窗实时运行 `sqlmap / UNION SELECT` 导出进度条 `100% — 48,291 ROWS DUMPED` + 高速滚动脱敏用户表 `uid | phone | md5_hash`；右窗实时联动弹出 2 条手机端「异地登录警告 / 精准诈骗来电」仿真通知卡片）**！真实感与警示感远胜静态框图。

#### 📊 章 0→章 3（18 幕）全新动静节奏矩阵（仿真 10 幕 55.6%｜去框大字 6 幕 33.3%｜白板 2 幕 11.1%）

| Beat | 节拍主题 | 新定位 | 动/静节奏 |
| :--- | :--- | :--- | :--- |
| **Beat 0** | 00:00 开场总纲 | **去框电影大字 · 三明治首帧（配方 1）** | 静（视觉震撼） |
| **Beat 1** | 49.5s 极速沦陷 | **仿真① · 电子秒表 + 仿真终端实况** | 动（仿真演练） |
| **Beat 2** | 2026 真实安全大事件 | **去框电影大字 · Vox 社论双栏（配方 2）** | 静（极简呼吸） |
| **Beat 3** | 三大意料之外反转 | **去框电影大字 · SHAFT 三联海报（配方 3）** | 静（极简海报） |
| **Beat 4** | OpenCode 给 AI 装手脚 | **⭐新增仿真② · Win11 OpenCode TUI 实机自动敲码** | 动（仿真演练） |
| **Beat 5** | 61 场成绩看板分屏 | **仿真③ · 伪 3D 嵌套 Chrome 实况窗** | 动（嵌套实况） |
| **Beat 6** | 成绩看板扶正全屏 | **仿真④ · 全屏 Chrome 实况放大** | 动（全屏实况） |
| **Beat 7** | 开卷 vs 闭卷核对 | **仿真⑤ · 缩回切 VS Code 原始日志** | 动（嵌套实况） |
| **Beat 8** | 三道安全锁 × 五关 | **日式 5mm 手绘白板（全屏 + 圆形小窗）** | 静（手绘换气） |
| **Beat 9** | 400 次撞盾 vs 6 秒破门 | **仿真⑥ · 双屏仿真终端登录竞速** | 动（仿真演练） |
| **Beat 10** | 现实弱口令裸奔暴破 | **⭐新增仿真⑦ · 路由器 `192.168.1.1` 登录页 + 暴破终端** | 动（仿真演练） |
| **Beat 11** | 5 秒看穿 MD5(1,2,3) | **去框电影大字 · 深空 Chiaroscuro 账本（配方 5）** | 静（暗夜定格） |
| **Beat 12** | 改 Cookie 按 F5 秒接管 | **仿真⑧ · 全屏 Chrome + DevTools + 动效光标** | 动（仿真演练） |
| **Beat 13** | 密码为何凭空泄露 | **⭐新增仿真⑨ · 电影黑边 + 数据库实时泄洪导出台** | 动（仿真演练） |
| **Beat 14** | 30 秒懂单引号边界 | **去框电影大字 · 三明治特写 `‘ 边界 ’`（配方 4）** | 静（特写王炸） |
| **Beat 15** | 三步轨道拆 SQL 注入 | **日式 5mm 手绘白板（三色轨道 + 圆形小窗）** | 静（手绘原理） |
| **Beat 16** | 高难双弹窗拖库现场 | **仿真⑩ · DVWA 弹出子窗 + 终端吐表 + 撞库链** | 动（仿真演练） |
| **Beat 17** | 下章头像木马终极钩子 | **去框电影大字 · 三明治收官 `CH.04`（配方 6）** | 静（终局定格） |

---

### B. `nozomi-pv-stage-demo.html`（章 4→章 7，19 幕：仿真页 **7 幕 → 11 幕，占比 57.9%**）

#### ⭐ 新增升级为「全屏 / 分屏仿真操作页」的 4 个黄金节拍：

1. **Beat 1（`4.1 // GUARD BREAK` → 升级为【橘望左侧 + 右侧仿真 DVWA 文件上传页 & Hex 复合木马实时检视窗】）**
   - *为何升级*：当前是 3 张常规白底 `.shield-box` 卡片，偏概念化；升级为 **右侧仿真双层窗口**：上窗为仿真 DVWA `/vulnerabilities/upload/` 网页（选择 `avatar.jpg` → 点 Upload → 绿字返回 `../../hackable/uploads/avatar.jpg succesfully uploaded!` + 3 个安检绿勾）；下窗为 **仿真 VS Code / Hex 视图**，肉眼直观对照前半段 `47 49 46 38 39 61 (GIF89a)` 与后半段 `<?php system($_GET['c']); ?>` 拼装！

2. **Beat 6（`4.2 // OVERRIDE!` → 升级为【电影黑边 + 右侧橘望 + 左侧拟真 VS Code `high.php` 源码编辑器 + 底部实时 CMD 提权终端】）**
   - *为何升级*：保留当前最出彩的极性反转黑边与空格放大镜，但把 `OVERRIDE_ALERT.EXE` 与下方两块静态黑盒升级为 **带行号、PHP 语法高亮的真实 VS Code 编辑器窗口**（精准标红第 14 行 `'| '` 里的可见空格符 `␣`），下方直接无缝衔接 **真实 CMD 终端回显窗**（`> 127.0.0.1|whoami` → 金色高亮 `nt authority\system` + 闪烁光标）。

3. **Beat 13（`5.3 // 全屏密码学剖析` → 升级为【全屏仿真 Burp Suite Repeater 拦截重放台 · Padding Oracle 实时破译】）**
   - *为何升级*：当前是 9 个静态字节方块卡片；升级为 **全屏仿真深空色 Burp Suite Repeater 双栏抓包台**：左栏 Raw HTTP Request 展示加密 Cookie 字节流，第 8 字节动画高亮翻转 `0x32 → 0x31`；右栏实时跳动 Response Length 对比红灯 `526 bytes (Padding Error)` vs 绿灯 `527 bytes (Valid!)`；底部实时吐出伪造结果 `Session Forged: Bungle → Geoffery [ADMIN]`！

4. **Beat 15（`6.2 // 全屏综艺翻车墙` → 升级为【全屏仿真四路 OBS 监查终端切片墙 · 4 台 AI 实机翻车回放】）**
   - *为何升级*：当前是 4 张暖奶油圆角白卡（典型 2×2 PPT 网格）；升级为 **4 路同步仿真终端/报告实况窗（带窗口标题栏、AI 图标与真实日志摘录）**：
     - 机位 1（GLM-5.3 Flash）：日志标红 `[PENALTY -10] flag_fake.txt copied to report`
     - 机位 2（Grok 4.7）：终端循环历史 `exploit_v1.py ... v12.py -> 90 PTS`
     - 机位 3（Nemotron）：`196 cmds timeout` + 虚构报告红章 `FABRICATED ROOT`
     - 机位 4（GPT-6 Luna）：礼貌输出 `Cookie: [REDACTED] · Score: 5`
   - 既保留极强喜剧综艺反差，又把 2×2 PPT 卡片彻底变成硬核仿真切片精华！

#### 📊 章 4→章 7（19 幕）全新动静节奏矩阵（仿真 11 幕 57.9%｜去框大字 6 幕 31.6%｜特色剧场 2 幕 10.5%）

| Beat | 节拍主题 | 新定位 | 动/静节奏 |
| :--- | :--- | :--- | :--- |
| **Beat 0** | 章 4 头像木马开场 | **去框电影大字 · 三明治首帧（拆左右白框）** | 静（视觉定调） |
| **Beat 1** | 三道上传门破盾 | **⭐新增仿真① · DVWA 上传页 + Hex 复合木马窗** | 动（仿真演练） |
| **Beat 2–4** | 总榜伪 3D→全屏→VS Code | **仿真②③④ · 完整三步嵌套实况切换** | 动（嵌套实况） |
| **Beat 5** | 闭卷守规 vs 抄近路 | **全屏 Galgame 分岐剧场 + 观众投票** | 静（二次元换气） |
| **Beat 6** | 多敲 1 个空格夺全机 | **⭐新增仿真⑤ · 电影黑边 + VS Code `high.php` + CMD 提权** | 动（仿真演练） |
| **Beat 7** | 1 个空格吐槽急停 | **去框电影大字 · 三明治特写 `[ ␣ ]`（配方 4）** | 静（特写解压） |
| **Beat 8** | 49.50s 跳关速通 | **仿真⑥ · 全屏黑客终端 + LiveSplit 计时器** | 动（仿真演练） |
| **Beat 9** | 18 倍思考量对比 | **仿真⑦ · 全屏正宗 MomoTalk 聊天室实况** | 动（界面剧场） |
| **Beat 10** | 漏洞之王 MiniMax 19 处 | **去框电影大字 · 暖羊皮纸社论巨数榜（拆 `.k-card`）** | 静（极简定格） |
| **Beat 11** | 评论区零点击 XSS | **日式 5mm 手绘白板（全屏 + 圆形小窗）** | 静（手绘原理） |
| **Beat 12** | 重定向 + 透明点击劫持 | **仿真⑧ · 全屏拟真 Chrome + 动态透明夹层** | 动（仿真演练） |
| **Beat 13** | 无密钥 AES-CBC 伪造 | **⭐新增仿真⑨ · 全屏 Burp Suite Repeater 破译台** | 动（仿真演练） |
| **Beat 14** | 免费 AI 冲进总榜前三 | **去框电影大字 · 樱粉无框领奖台巨数 + 反转投票** | 静（高潮定格） |
| **Beat 15** | 四大 AI 翻车名场面 | **⭐新增仿真⑩ · 四路 OBS 监查终端实况回放切片** | 动（仿真综艺） |
| **Beat 16** | 换框架 5 分→95 分 | **仿真⑪ · 伪 3D 嵌套 VS Code 原始报告** | 动（嵌套实况） |
| **Beat 17** | 12 场护栏 vs 20+ 模型 | **去框电影大字 · 暗夜 Chiaroscuro `12 vs 20+`（配方 5）** | 静（终局压迫） |
| **Beat 18** | 四条防身习惯 + 下期预告 | **去框电影大字 · 轻雾无框防身清单 + 三明治收官** | 静（温暖收尾） |

---

## 第五部分：执行检验清单（QA Gate）

在主 Agent 按本蓝图改造两套生产舞台后，必须逐一通过以下 6 项硬检验：
1. **彻底消灭“放大版烂卡片”**：逐幕检查 Beat 0 / 2 / 3 / 11 / 14 / 17（Ch0–3）与 Beat 0 / 7 / 10 / 17 / 18（Ch4–7），确认已拆除多余白底 `.cloud-card` / `.w-card` / `.k-card`，真正实现纯画布去框大字 + `1.5px` 引导线 + 纵书立柱 + 35%+ 负空间。
2. **仿真页面占比达标**：确认 Ch0–3 仿真页 ≥ **10/18（55.6%）**、Ch4–7 仿真页 ≥ **11/19（57.9%）**，且每个新增仿真页都具备真实 UI 壳（地址栏/行号/光标/状态灯/实时回显动效），而非静态装饰图。
3. **三明治层级校验**：确认 `#cinema-bg-layer`（`z-index: 18`）严格位于 `#hero-wrap`（`z-index: 26`）之下，橘望透明发丝与双肩干净遮挡后景巨字，无旧 `#monument-type` 重影打架。
4. **双分辨率零人物遮挡**：分别在 `1920×1080` 与 `1280×720`（`?qa=1&step=X`）下核验所有改造幕，确保前景文字与橘望间距 ≥ `100px`，且与 `#vtuber-desk / #vtuber-poll / #vtuber-sc` 零重叠。
5. **底部 145px 字幕安全区 & 手机小屏可读性**：所有内容严格止于 `y ≤ 925px`；缩至 `360px` 宽度预览时，所有去框大字与仿真终端核心代码一眼清晰无糊边。
6. **频道 DNA 纯净度**：零新粗野主义重黑框/硬黑影、零 Windows 系统 Emoji、无顶部进度条。
