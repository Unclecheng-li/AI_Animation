# 橘望 IP 舞台 · 颜色设计规范（Color Design Master · v1）

> **定位**：本文件是频道**所有视频**的颜色设计最高依据，与排版规范、VTuber 规范、捏他库并列。
> **来源**：2026-12-20 大量检索权威资料（色彩学 / 艺术学 / 视觉传播学 / 影视色彩 / UI 与无障碍 / 日本テロップ实践）后写成，来源见文末。
> **为什么需要**：本项目现有规范里颜色规则只有零星几条（70:25:5、色义契约），**没有色板、没有映射表、没有深色主题规则、没有验收项**——实测 81 幕里单幕色相最多 13 个、每幕 10–36 个「调色板外」自造色、多个品牌色当文字用时对比度只有 2:1。颜色必须体系化。

---

## 0. 一句话总纲

**颜色不是装饰，是信息编码。** 一页里每种颜色都必须回答三个问题：
1. 它**代表什么**（语义）？
2. 它**占多大面积**（比例）？
3. 它**和背景差多少**（对比）？

答不上来的颜色就该删掉。

---

## 1. 色彩基础（所有规则的物理地基）

### 1.1 三个属性
- **色相 Hue**：红/橙/黄/绿/青/蓝/紫的家族归属
- **明度 Value / Lightness**：亮→暗（**决定可读性**）
- **彩度 Chroma / Saturation**：灰→纯（**决定情绪唤醒**）

> **关键结论（实证）**：情绪反应主要由**明度与彩度**决定，**色相的影响 surprisingly 弱**。
> 愉悦度 = 明度 + 彩度的正函数（明度影响更大）；唤醒度随彩度线性上升；支配感随彩度上升、随明度上升而下降。
> —— *Effects of Color on Emotions*（Valdez & Mehrabian 体系）
> **设计含义**：想让观众「冷静」就降彩度提明度；想「刺激」就提彩度。别指望换色相解决情绪问题。

### 1.2 色空间：为什么要用 OKLCH 思考
- **sRGB**：Web / 视频默认色域，但**不感知均匀**——同样数值变化在不同色相上看起来差异不同。
- **HSL**：数学方便但**感知失真**（同样 L 值，黄色比蓝色亮得多；渐变会发灰发脏；对比度不可预测）。
- **OKLCH**：`oklch(L C H)`，L 为感知明度、C 为彩度、H 为色相；**等 L 即等感知亮度**，渐变干净，对比度可预测，天然适合做色板与无障碍。
- **实操**：定色板时用 OKLCH 排列（保证同层级颜色亮度一致），落地仍写 sRGB hex（兼容性）。

### 1.3 显示与色域
- sRGB = BT.709，gamma ≈ 2.2，**Web 与视频交付默认**。
- Display P3 比 sRGB 广约 25%（红绿更深），Apple 设备与多数新手机/笔记本支持；CSS `color(display-p3 r g b)` 可用，但要给 sRGB 回退。
- **本项目交付一律 sRGB**（B 站/OBS 录屏链路），不要依赖广色域。

---

## 2. 配色结构：比例与数量（最容易出错的地方）

### 2.1 比例法则
| 法则 | 结构 | 适用 |
|---|---|---|
| **70 : 25 : 5**（日本テロップ界通行） | 70% 基础底色 / 25% 主信息色 / 5% 强调色 | 字幕、图文包装、**本项目舞台默认** |
| **60 : 30 : 10**（室内/平面设计通行） | 60% 主色 / 30% 辅色 / 10% 点缀 | 需要更强主色存在感时 |

> 两个法则**核心一致**：**必须有明确的主次层级**，主色占绝对多数，强调色只做点睛。
> 「全部都很亮 = 什么都没强调」是最常见的失败原因。

### 2.2 色数上限（硬性）
- **单页色相 ≤ 3–5 个**（不含无彩色黑白灰）；超过 5 个视觉就开始杂乱。
- 通用建议：**1–2 种字体 + 3–4 种颜色**（背景 / 文字 / 主色 / 强调色）。
- 同色相的深浅变化（tint / shade / tone）**不算**新增色相——用同色相做层级，而不是不断加新色相。

### 2.3 三类角色
- **主色（Base/Dominant）**：决定基调，占最大面积
- **辅色（Secondary）**：承载次级信息、分类
- **点缀色（Accent）**：只给最重要的 1–2 个信息点，**面积必须小**

---

## 3. 色彩和谐方案（色相环上的取法）

| 方案 | 取法 | 性格 | 视频用途 |
|---|---|---|---|
| **类似色 Analogous** | 色相环相邻 | 柔和、统一、安全 | 主场叙事、同一章节内的连续幕 |
| **互补色 Complementary** | 色相环正对面 | 强烈对比、互相激活 | 强调「正 vs 邪」「通过 vs 失败」「安全 vs 危险」 |
| **分割互补 Split-complementary** | 互补色两侧各取一 | 对比但更柔和、不刺眼 | **本项目最推荐**：既有对比又不打架 |
| **三角 Triadic** | 间隔约 120° | 活泼、丰富 | 分类图（≤3 类）、榜单前三 |
| **四角 Tetradic** | 双互补 | 最丰富也最易失控 | 仅在超大信息量页使用，需严格控面积 |

> 学术提醒：Itten 的「和谐」理论被后续研究指出**过度简化**（只看色相类别），实际和谐还取决于明度与彩度关系（Ostwald：同黑/白量、同彩度或同色相含量才和谐）。**不要只按色相环取色就以为和谐了。**

### 3.1 色彩对比的七种（Itten）
1. **明度对比**（最有用）：亮暗差 → 决定可读性与层级
2. **色相对比**：纯色相并置
3. **彩度对比**：纯色 vs 灰
4. **互补对比**：最强视觉冲击
5. **同时对比**：相邻色互相诱导（灰在蓝上显暖）——**大面积底色会改变邻近小色块的外观**
6. **面积对比**：小面积高彩度 vs 大面积低彩度
7. **温度对比**：暖前进、冷后退 —— 暖色做前景/强调，冷色做背景

---

## 4. 色彩语义契约（本项目核心，跨页必须一致）

> 研究支持：颜色被大脑处理的速度**快于文字与细节图像**，能在几百毫秒内触发情绪反应；**颜色与含义一旦绑定就不能改**。

**全片锁定色义，任何页面不得挪用：**

| 语义 | 颜色 | 用在哪 |
|---|---|---|
| 高危 / 攻击成功 / 反转 / 错误 | **信号红** `#E84A73` | 漏洞、失败、扣分、警报 |
| 机制 / 指令 / 规则 / 警告 | **琥珀金** `#F5A623` | 命令、规则、提示 |
| 理性 / 定义 / 注释 / 技术正文 | **深藏青** `#262C47` | 正文、注释、定义 |
| 通过 / 安全 / 成功 | **翡翠绿** `#38C98F` | 通关、成功、安全 |
| 辅助信息 / 次要 | **灰紫** `#666484` | 副标、注释 |
| 失效 / 被淘汰 | **灰色删除线** | 划掉的内容 |

**违规示例（必须禁止）**：同一页里红色既表示「危险」又表示「强调重点」；绿色既表示「成功」又表示「分类 2」。

---

## 5. 对比度与可读性（硬指标，全部可量化）

### 5.1 WCAG 标准（Web Content Accessibility Guidelines）
| 场景 | 最低对比度 |
|---|---|
| 正文文字 | **≥ 4.5 : 1** |
| 大字（≥18pt/24px，或 ≥14pt/18.66px 且加粗） | **≥ 3 : 1** |
| 增强级（AAA）正文 | ≥ 7 : 1 |

计算：`(L1 + 0.05) / (L2 + 0.05)`，L 为相对亮度，范围 1:1 ~ 21:1。

### 5.2 本项目令牌实测（浅底 `#FDF7FC`）
| 颜色 | 对比度 | 结论 |
|---|---|---|
| 正文墨色 `#262C47` | **12.97 : 1** | ✅ 任何字号 |
| 次要 `#666484` | **5.34 : 1** | ✅ 正文可用 |
| 信号红 `#E84A73` | **3.51 : 1** | ⚠️ **仅大字**（≥24px 粗体），小字不合格 |
| 青蓝 `#4D98E8` | 2.85 : 1 | ❌ 不可做文字 |
| 晴空蓝 `#64B8FA` | 2.03 : 1 | ❌ |
| 翡翠绿 `#38C98F` | 2.00 : 1 | ❌ |
| 琥珀金 `#F5A623` | 1.92 : 1 | ❌ |

**铁律**：品牌色**只能做大色块、描边、图标、大字**，**禁止做小字/正文**；需要用品牌色写小字时，必须用**加深版**（如深绿 `#0E7C52` on `#E8FBF3` = 4.85:1 ✅）。

### 5.3 图与地（Figure & Ground）
- 文字与背景的**明度差**必须足够；**绝不在花哨背景上叠半透明浅灰小字**。
- 背景越花，前景文字越要靠**明度差**（而不是色相差）拉开。

---

## 6. 色盲友好（不能只靠颜色传意）

- 约 8% 男性有色觉缺陷（红绿色盲最常见）。
- **红绿高饱和并置**是最危险的组合（本项目多幕存在，见第 12 节）。
- 分类色优先用 **Okabe-Ito 八色**（Color Universal Design）：`#E69F00 #56B4E9 #009E73 #F0E442 #0072B2 #D55E00 #CC79A7 #000000`；连续量用 viridis / cividis。
- **冗余编码**：颜色 + 形状 / 图标 / 文字标签 / 位置，**绝不只靠颜色区分**。

---

## 7. 深色 / 反转主题配色

依据 Material Design 暗色主题原则：
- **基底**：深灰 `#121212` 一类（纯黑只用于 OLED 省电）；本项目用 `#192038`
- **对比**：深色表面 + 纯白正文 ≥ 15.8 : 1
- **深度**：层级越高表面**越亮**（elevation overlay）
- **降饱和**：主色在深色上要**降饱和**才能保证 4.5:1（深色上高饱和色会「发光刺眼」）
- **限制彩色面积**：大面积用深色表面，只留**少量**（浅的、降饱和的、亮的、高饱和的）强调色

**本项目暗色主题实测**：正文 15.38:1 ✅、次要 8.52:1 ✅、翡翠绿 `#4ADE80` 9.23:1 ✅ —— 暗色主题反而比浅色更安全。

---

## 8. 视频专属的颜色设计（区别于平面/UI）

### 8.1 Color Script（色彩脚本）
- 皮克斯等动画工作室用 **color script**：一整部片每个场景画一帧小图，用来规划**全片色彩与情绪的走向**（"读起来像乐谱"）。
- **本项目必须做**：把 81 幕按顺序排出色块条，检查**相邻幕的色彩反差**与**章节内的统一性**——避免连续 5 幕同色板导致疲劳，也避免每幕乱换导致拼贴感。

### 8.2 色彩叙事
- 颜色承担叙事功能：**标记角色、标记时间线、标记情绪**（影视调色共识）。
- **色板切换 = 模式切换**：进入「深度剖析」切暖羊皮纸，观众形成条件反射；**但一次切换必须驻留完整一段（≥25–60 秒）**，不能讲一个点就换皮。

### 8.3 材质与节奏
- 长视频防疲劳靠**材质轮换**（舞台 / 真录屏 / 白板 / 梗图切片），色彩只做辅助。
- 每 5–7 分钟一章，章首可换功能色板 + BGM。

### 8.4 仿真窗与舞台的色彩关系
- 仿真窗内部是**真实系统配色**（深色终端、Chrome 浅色、Windows 壁纸），**不要为了配合舞台去改它的配色**（会破坏拟真）。
- 舞台侧负责**承托**：舞台底色应与仿真窗主色**拉开明度**（舞台浅 / 仿真深，或反之），让嵌套窗自然「浮」起来。

---

## 9. 传播与平台

- **缩略图/封面**：先做**清晰分离**，再用颜色强化情绪与主题；与平台 UI 底色（浅灰/深灰）**拉开对比**；色彩数量要少。
- 实证：缩略图**色彩丰富度 × 亮度**与点击率呈 **U 型关系**——「低彩 + 低亮」或「高彩 + 高亮」更有效，中间状态最差。
- **移动端小窗**：正文 ≥24px、关键信息在 360px 宽预览下仍清晰（颜色对比不足在小屏上会放大）。

---

## 10. 常见配色错误清单（逐条对照）

| # | 错误 | 症状 | 修法 |
|---|---|---|---|
| 1 | **色数过多** | 一页 6–13 个色相，看着杂乱无重点 | 砍到 3–5 个，其余用同色相深浅 |
| 2 | **全部高饱和** | 「都很亮 = 什么都没强调」 | 70:25:5，只留一个强调色 |
| 3 | **红绿高饱和对撞** | 互相争抢、色盲不可读 | 换 Okabe-Ito 或加形状/标签冗余 |
| 4 | **没有主色** | 颜色各占各的，看不出基调 | 明确主色并让它占 ≥60% |
| 5 | **调色板外自造色** | 各幕各写各的 hex，全片不统一 | 只从令牌色板取色 |
| 6 | **色义漂移** | 红色在不同页代表不同意思 | 锁定色义契约，跨页一致 |
| 7 | **品牌色做小字** | 对比度 2:1，看不清 | 品牌色只做大块/大字，小字用加深版 |
| 8 | **深浅主题各用一套色** | 暗色页刺眼或发灰 | 暗色用降饱和版 + 提亮表面 |
| 9 | **廉价渐变** | 粗渐变线条/发光滤镜像 AI 画的 | 用 1.6px 单色细线等干净处理 |
| 10 | **只靠颜色传意** | 色盲观众读不到 | 加形状/图标/文字冗余 |
| 11 | **背景花 + 浅灰小字** | 看不见 | 靠明度差拉开，不靠色相差 |
| 12 | **每幕乱换色板** | 廉价拼贴感 | 章内统一，切换只在章首并驻留足够时长 |

---

## 11. 本项目色板（令牌表 · 唯一取色来源）

### 11.1 浅色主场（pastel / 默认）
| 角色 | 令牌 | 值 | 用途 |
|---|---|---|---|
| 纸面底色 | `--pv-paper` | `#FDF7FC` | 页面底 |
| 正文墨色 | `--pv-ink` | `#262C47` | 正文、标题（12.97:1） |
| 次要文字 | `--pv-muted` | `#666484` | 注释、副标（5.34:1） |
| 信号红（危险/反转） | `--signal-crimson` | `#E84A73` | **仅大字/大块** |
| 翡翠绿（成功） | `--nozomi-emerald` | `#38C98F` | **仅大块/图标**，文字用 `#0E7C52` |
| 琥珀金（机制/指令） | `--nozomi-gold` | `#F5A623` | **仅大块/描边**，文字用 `#B45309` |
| 青蓝（辅助） | `--schale-blue` | `#4D98E8` | 仅大块/图标 |
| 晴空蓝（点缀） | `--sky-soft` | `#64B8FA` | 仅装饰 |
| 卡片边 | `--card-border` | `rgba(122,112,172,0.20)` | 细线 |

### 11.2 深色 / 反转（inverted）
`--pv-paper #192038`｜`--pv-ink #F8FAFC`（15.38:1）｜`--pv-muted #B0BDD8`（8.52:1）｜`--nozomi-emerald #4ADE80`（9.23:1）

### 11.3 密码学深空（crypto）
`--pv-ink #F8FAFC`（13.57:1）｜`--pv-muted #A9BCE0`（7.41:1）｜表面 `rgba(30,42,78,0.90)`

### 11.4 手绘白板（sketchbook）
`--pv-paper #FCFBF5`｜`--pv-ink #2E3652`｜`--pv-muted #646E8A`

### 11.5 文字安全版（品牌色的加深版，专供小字）
| 原色 | 文字安全版 | 对比度 |
|---|---|---|
| 翡翠绿 `#38C98F` | **`#0E7C52`**（配 `#E8FBF3` 底 4.85:1） | ✅ |
| 琥珀金 `#F5A623` | **`#B45309`** | ✅ |
| 信号红 `#E84A73` | **`#BE123C`** | ✅ |
| 青蓝 `#4D98E8` | **`#1D4ED8`** | ✅ |

> **硬规定**：新增颜色必须先登记进本表并注明语义与用途，**不许在单幕里自造 hex**。

---


### 11.6 扩展色登记（2026-12-20 配色统一后正式登记 · 禁止再新增）

> 以下颜色是全片实际在用的**同色相扩展**，已按语义登记。**新增颜色必须先在此登记**，不许在单幕里自造。

| 类别 | 色值 | 说明 |
|---|---|---|
| **文字安全版** | `#0E7C52` `#B45309` `#BE123C` `#1D4ED8` | 品牌色加深版，专供小字/正文（保证 ≥4.5:1） |
| **同色相浅底（tint）** | `#FFFBEB`（琥珀）`#E3F2FF`（蓝）`#E8FBF3`（绿）`#FFE4EE`（粉）`#E8F3FF` `#FFF6FB` | 只做卡片/标签底色，不做文字 |
| **樱粉装饰色阶** | `#FF9EB5` `#FF7CA3` `#FF5C85` `#FF6B93` `#FF6E9A` `#F48FB1` `#FFB3C6` | 漫符、粒子、装饰描边；**不做文字** |
| **琥珀浅阶** | `#FFD166` | 图标/徽章点缀 |
| **绿装饰阶** | `#5CE1A8` `#1FD68B` `#0B7A4E` | 终端高亮、图标 |
| **主题背景层** | `#FDF5FB` `#F4EAF9` `#E7EEF9`（pastel）｜`#FAF7F0` `#F3ECE0` `#E9DFCE`（cream）｜`#F2FCF7` `#E5F8F0` `#DCF1FA`（mint） | 只做氛围层底色 |
| **深色表面 / 墨色阶** | `#464564` `#141923` `#24293D` `#0D0E12` `#1E294D` `#161E3B` `#273052` `#323D66` `#1D2644` | 深色主题表面、终端底 |
| **中性灰阶** | `#DADCE0` `#A8BEE2` | 分割线、次要描边 |

---

## 12. 量化验收清单（每页交付前逐条打勾）

- [ ] 单页色相 **≤ 5 个**（不含黑白灰）？
- [ ] 有明确**主色**且占面积 ≥ 60%？
- [ ] 强调色只有 1 个、面积 < 10%？
- [ ] 所有颜色都来自**令牌色板**（无自造 hex）？
- [ ] 色义与契约一致（红=危险、绿=成功、金=机制…），没有挪用？
- [ ] 所有**正文**对比度 ≥ 4.5:1，**大字** ≥ 3:1？（品牌色做小字 = 不合格）
- [ ] 背景花的地方，文字靠**明度差**拉开？
- [ ] 没有高饱和红绿并置（或已加形状/标签冗余）？
- [ ] 深色主题用降饱和版 + 提亮表面？
- [ ] 相邻幕色彩有反差、章节内统一（对过 color script）？
- [ ] 仿真窗内部配色没被改（保持拟真）？
- [ ] 360px 宽预览下文字仍清晰？

---

## 13. 来源（权威资料）

**色彩和谐与理论**
- AIC（国际色彩学会）《Colour Harmony》综述 — https://www.aic-color.org/resources/Documents/jaic_v1_review.pdf
- Itten 七种对比研究（Part II）— https://aic11.wildapricot.org/resources/Documents/jaic_v33_10.pdf
- 《The Seven Color Contrasts of Johannes Itten》— https://papers.cumincad.org/data/works/att/c1e2.content.pdf
- CMU《Findings on Color: A Summary of Literature Search on Color for Computer Interfaces》— http://reports-archive.adm.cs.cmu.edu/anon/usr0/ftp/usr/anon/home/ftp/itc/CMU-ITC-088.pdf
- 《Theory of Colour Harmony and Its Application》— https://pdfs.semanticscholar.org/5c08/1d3d539b7cac07e52a577c0ae1e99600307d.pdf

**影视 / 动画色彩**
- Pixar Color Script（Finding Nemo 官方说明）— https://www.pixar.com/finding-nemo
- MoMA《Colorscript: The Incredibles》— https://www.moma.org/audio/playlist/192/2575
- Khan Academy《Color scripts》— https://www.khanacademy.org/computing/pixar/art-of-lighting/introduction-to-virtual-lighting/v/colorscripts
- 《PIXAR's Colorscripts: Chromatic Analyses Using Sens|Org|Int Model》— http://129.74.246.54/stacks/journals/ccsj/ccsj-294.pdf
- Yale《Learning and Applying Color Styles From Feature Films》— https://graphics.cs.yale.edu/sites/default/files/filmstyle_1_submit.pdf
- 《Mise En Scene Elements: Color In Film》— https://filmlifestyle.com/mise-en-scene-elements-color-in-film/

**心理与情绪**
- 《Effects of Color on Emotions》（明度/彩度主导）— https://scholar.archive.org/work/jxrwyj6ykjaohhbz4enwlij5da/access/wayback/http://crystalkwok.github.io/images/timeline/effect%20of%20colors%20on%20emotions.pdf
- PNAS《An ecological valence theory of human color preference》— https://www.pnas.org/doi/pdf/10.1073/pnas.0906172107
- 《The psychology of art and emotional experience: theme-color-emotion framework》— https://pdfs.semanticscholar.org/3ed9/0ae2440cdd0c92f37491e34b30ee820d922b.pdf
- 《Colors and Learner's Gender Evoke Different Emotional and Cognitive Effects in Multimedia Learning》— https://onlinelibrary.wiley.com/doi/full/10.1155/2022/1235732

**注意力与传播**
- 《Influence of dynamic content on visual attention during video advertisements》（眼动实证：尺寸/亮度/颜色/杂乱度）— https://www.emerald.com/insight/content/doi/10.1108/EJM-10-2020-0764/full/pdf
- 《Impacts of Color Coding on Programming Learning in Multimedia Learning》— https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2021.773328/full
- Itti/Koch 显著度模型 — http://people.csail.mit.edu/tjudd/WherePeopleLook/Docs/wherepeoplelook.pdf
- 《Color as a Cognitive and Cultural Tool》— https://journal.uitm.edu.my/index.php/IJAD/article/download/8187/5015/35905
- 缩略图视觉属性与观看率 — http://www.byungwan.com/papers/Thumbnails.pdf

**无障碍与对比度**
- Section508《Making Color Usage Accessible》（WCAG 1.4.3）— https://www.section508.gov/create/making-color-usage-accessible/
- WebAIM WCAG 2 Checklist — https://webaim.org/standards/wcag/WCAG2Checklist.pdf
- Okabe-Ito 色盲友好色板 — https://figcanvas.com/blog/okabe-ito-palette-hex-rgb-wong-prism
- 《Accessible Color Sequences for Data Visualization》— https://arxiv.org/html/2107.02270v3

**UI / 深色主题 / 色空间**
- Material Design《Dark theme》— https://m2.material.io/design/color/dark-theme.html
- Material Design《The color system》— https://m2.material.io/design/color/the-color-system.html
- Material Design《Data visualization》— https://m2.material.io/design/communication/data-visualization.html
- OKLCH 感知均匀 — https://colorbox.io/oklch-vs-hsl
- Apple《Understanding and optimizing for Wide Color Gamut Displays》— https://devstreaming-cdn.apple.com/videos/wwdc/2016/712ugi7vg8jznn3pc3u/712/712_working_with_wide_color.pdf

**日本テロップ / 配色实践**
- 《テロップデザインの基本と実践テクニック完全ガイド》（70:25:5）— https://www.blue-moon.jp/telop-design-complete-guide/
- 《トンマナ定義書》（70-25-5 の法則）— https://omniweb.jp/m134/
- 富士フイルム《統一感のある配色に仕上げるには》— https://www.fujifilm.com/fb/ja/support/colorprint/howto/design/seminar-03
- 《色の組み合わせは3原則で失敗ゼロ》— https://www.furi-ten.com/how-to-make-color-combinations-look-stylish/

**常见错误**
- Adobe《7 Common color theory mistakes》— https://www.adobe.com/express/learn/blog/common-color-theory-mistakes
- 《7 Color Theory Mistakes That Ruin Your Web Design》— https://colori.app/7-color-theory-mistakes-that-ruin-your-web-design-and-how-to-fix-them/
- Stanford HCI《Color》（色数上限）— https://hci.stanford.edu/courses/cs194h/2023/wi/readings/restricted/upd_color.pdf
