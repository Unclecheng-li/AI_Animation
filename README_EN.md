<div align="center">

# AI Animation Skills

**A collection of [Agent Skills](https://support.claude.com/en/articles/12512176-what-are-skills) for generating cool HTML animations with AI · 一套用 AI 生成炫酷 HTML 动画的 Skill 集合**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#contributing)
[![Skills count](https://img.shields.io/badge/Skills-18-orange?style=flat-square)](#skills-gallery)
[![Spec](https://img.shields.io/badge/Spec-SKILL.md-black?style=flat-square)](https://agentskills.io)

🌐 **中文版**: [`README.md`](README.md)

</div>

---

### Overview

This repository is a collection of **animation Skills** for AI agents such as WorkBuddy / Claude Code / Cursor. Each skill is a self-contained folder containing `SKILL.md` (agent instructions), `README.md` (human docs), `references/` (prompt references) and `assets/` (template HTML). Once installed, the AI agent auto-activates the matching skill based on your description and generates a complete single-file HTML animation.

One sentence is all it takes:
- 📊 **PPT-style presentations** — explainers, tech walkthroughs, video companions
- 📈 **Flowcharts / principle demos** — flowcharts, concept maps, comparisons, sequence diagrams, AI model visualizations
- 🌐 **Network protocol visualization** — TCP/IP, IPv4, Ethernet frames, routing, DHCP, and more
- 🏗️ **Dynamic architecture diagrams** — system architecture, flowcharts, sequence diagrams, data flow, state machines, with flowing animations + multi-format export
- 📝 **Scholar notes** — beautiful handwritten-notebook-style HTML study notes, two template styles
- 🎴 **Card theater** — sidebar narrative + 3D card carousel for protocol flows / product features / step-by-step explainers
- 🎬 **Video shot demos** — cinematic "one HTML per shot" demo animations: 29 rotating styles, camera pushes, WebAudio SFX — fullscreen-record it and it's a finished film
- 📱 **Phone UI demos** — a "real phone" performing a choreographed screen recording: lockscreen notifications, chats, settings, App screens shot by shot, HyperOS-grade motion + a 3D-posture phone actor
- 🗂️ **Stacked data cards** — argument cards pop in from the bottom while used ones stack to the left as a deck: line-drawing, count-ups, gauges and more cascade in on a millisecond timeline synced to the voiceover — fullscreen-record it and it's a finished cut
- 🖥️ **Windows 11 simulation** — a "real PC" rebuilt 1:1: Explorer, Start menu, system dialogs and the blue repair screen shot by shot, with a performing cursor leading the viewer and teaching markers layered on top
- 📐 **Swiss-style chart demos** — editorial-grade typography on paper-and-ink: every shot gets one content-matched visualization (timelines, loops, flow chains, heat matrices… 20 vocab types) with a single accent orange
- 🎞️ **UI2V motions library** — a full offline mirror of 1,262 GSAP motion packages (ui2v.com/motions, 641MB): lookup-by-shot-purpose indexes + a recipe for hanging paused timelines onto cue axes — plug-and-play visuals for demo pages
- 🎥 **Code-rendered MV library** — deterministic music-video references, a 90-second data-documentary implementation, and three Opus directing / motion-design / review workflows: every frame = f(time), preview identical to export
- 🎨 **Lemo-Opuscar style library** — 59 code-directed video styles spanning documentary, data, painting, East Asian traditions, print, type, cartoons, games and 3D, plus custom personal styles
- 🖌️ **Opus Video Skills** — watercolour/ink character animation and word-synced lyric MVs, plus kinetic typography + WebGL portfolio and product reels
- 🎞️ **HyperFrames render infrastructure** — deterministic MP4 from HTML, CSS, media and seekable animation, with compositions, Studio, variable batches and local/cloud rendering
- ✅ **FrameProof video QA** — blank frames, freezes, captions, audio, metadata and source mapping, with Fix Packets and baseline revision gates
- 🎭 **Nozomi IP stage** — an 81-beat anime-IP character stage with pseudo-3D co-stage simulation: 40 + 41 beats, an embedded Win11 engine (13 + 11 shots), seven visual red lines, a mandatory expert self-recursion review workflow, a 32-wallpaper simulation set and 110 per-beat screenshots

<div align="center">

**👇 Click a preview image to jump to the skill**

</div>

<table>
<tr>
<td width="25%" valign="top" align="center">
<a href="#ppt-animation"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/a6576e08-210b-4fda-867c-c0bd1a847d13" /></a>
<br/><a href="#ppt-animation"><strong>ppt-animation</strong></a>
<br/><sub>PPT slides / flip animations</sub>
</td>
<td width="25%" valign="top" align="center">
<a href="#flowchart"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/90414d79-80a5-47bc-bc5b-ee567160d021" /></a>
<br/><a href="#flowchart"><strong>flowchart</strong></a>
<br/><sub>Flowcharts / concept maps</sub>
</td>
<td width="25%" valign="top" align="center">
<a href="#network-protocol-viz"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/39d12d3d-3c15-4e83-b2f4-0186fc9e5e2e" /></a>
<br/><a href="#network-protocol-viz"><strong>network-protocol-viz</strong></a>
<br/><sub>Network protocols / packets</sub>
</td>
<td width="25%" valign="top" align="center">
<a href="#dynamic-archify"><img width="2537" height="1440" alt="image" src="https://github.com/user-attachments/assets/61e42d50-1dfb-487a-9e5a-29e956a10e7f" /></a>
<br/><a href="#dynamic-archify"><strong>dynamic-archify</strong></a>
<br/><sub>Architecture / sequence / dataflow</sub>
</td>
</tr>
<tr>
<td colspan="2" width="50%" valign="top" align="center">
<a href="#scholar-notes"><img width="2534" height="1440" alt="image" src="https://github.com/user-attachments/assets/e7bd4d61-37d3-4c5c-b47a-94114f609aa3" /></a>
<br/><a href="#scholar-notes"><strong>scholar-notes</strong></a>
<br/><sub>Handwritten notebook style</sub>
</td>
<td colspan="2" valign="top" align="center">
<a href="#card-theater"><img width="2560" height="1440" alt="card-theater" src="https://github.com/user-attachments/assets/51ace25a-fde6-45db-97f5-3c30582fb85f" /></a>
<br/><a href="#card-theater"><strong>card-theater</strong></a>
<br/><sub>Card theater / 3D card carousel</sub>
</td>
</tr>
<tr>
<td colspan="2" valign="top" align="center">
<a href="#phone-ui-demos"><img width="2560" height="1440" alt="phone-ui-demos" src="https://github.com/user-attachments/assets/653d8b46-fc07-43d9-bf36-4899dfc35c7b" /></a>
<br/><a href="#phone-ui-demos"><strong>phone-ui-demos</strong></a>
<br/><sub>Phone system UI / choreographed recordings</sub>
</td>
<td colspan="2" valign="top" align="center">
<a href="#video-shot-demos"><img width="2560" height="1440" alt="video-shot-demos" src="https://github.com/user-attachments/assets/ee93829f-91c5-48df-925e-342cd2be4557" /></a>
<br/><a href="#video-shot-demos"><strong>video-shot-demos</strong></a>
<br/><sub>Cinematic per-shot demo animations</sub>
</td>
</tr>
<tr>
<td colspan="2" valign="top" align="center">
<a href="#stacked-data-cards"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/ac863d4f-0d48-4c05-a0c2-2e28874a1c62" /></a>
<br/><a href="#stacked-data-cards"><strong>stacked-data-cards</strong></a>
<br/><sub>Stacked data cards / timeline argument animation</sub>
</td>
<td colspan="2" valign="top" align="center">
<a href="#win11-ui-demos"><img width="2560" height="1440" alt="win11-ui-demos" src="./skills/win11-ui-demos/assets/preview/main.png" /></a>
<br/><a href="#win11-ui-demos"><strong>win11-ui-demos</strong></a>
<br/><sub>Windows 11 simulation / cursor performance</sub>
</td>
</tr>
<tr>
<td colspan="4" valign="top" align="center">
<a href="#swiss-shot-demos"><img width="2560" height="1440" alt="swiss-shot-demos" src="./skills/swiss-shot-demos/assets/preview/main.png" /></a>
<br/><a href="#swiss-shot-demos"><strong>swiss-shot-demos</strong></a>
<br/><sub>Swiss-style chart demos / editorial typography</sub>
</td>
</tr>
<tr>
<td colspan="4" valign="top" align="center">
<a href="#ui2v-motions"><img width="2560" height="1440" alt="ui2v-motions" src="./skills/ui2v-motions/assets-preview/main.png" /></a>
<br/><a href="#ui2v-motions"><strong>ui2v-motions</strong></a>
<br/><sub>UI motion library / 1,262 GSAP motion packages</sub>
</td>
</tr>
<tr>
<td colspan="4" valign="top" align="center">
<a href="#code-mv-render"><img width="2560" height="1440" alt="code-mv-render" src="./skills/code-mv-render/assets/preview/worldexecute-cover.jpg" /></a>
<br/><a href="#code-mv-render"><strong>code-mv-render</strong></a>
<br/><sub>Code-rendered MV library / lyric MV + generative MV</sub>
</td>
</tr>
<tr>
<td colspan="2" valign="top" align="center">
<a href="#lemo-opuscar"><img alt="lemo-opuscar" src="./skills/lemo-opuscar/assets/preview/cover.jpg" /></a>
<br/><a href="#lemo-opuscar"><strong>lemo-opuscar</strong></a>
<br/><sub>59 code-directed styles / custom personal styles</sub>
</td>
<td colspan="2" valign="top" align="center">
<a href="#opus-video-skills"><img alt="opus-video-skills" src="./skills/opus-video-skills/assets/preview/painted-animation.jpg" /></a>
<br/><a href="#opus-video-skills"><strong>opus-video-skills</strong></a>
<br/><sub>Painted character MVs / kinetic-type reels</sub>
</td>
</tr>
<tr>
<td colspan="2" valign="top" align="center">
<a href="#hyperframes"><img alt="hyperframes" src="./skills/hyperframes/assets/preview/studio.jpg" /></a>
<br/><a href="#hyperframes"><strong>hyperframes</strong></a>
<br/><sub>HTML → MP4 / deterministic render infrastructure</sub>
</td>
<td colspan="2" valign="top" align="center">
<a href="#video-qa-frameproof"><img alt="video-qa-frameproof" src="./skills/video-qa-frameproof/assets/preview/dashboard.png" /></a>
<br/><a href="#video-qa-frameproof"><strong>video-qa-frameproof</strong></a>
<br/><sub>Post-render video QA / repair and revision gates</sub>
</td>
</tr>
<tr>
<td colspan="4" valign="top" align="center">
<a href="#nozomi-stage"><img width="1920" height="1080" alt="nozomi-stage" src="./skills/nozomi-stage/05_截图预览/episode-ch0-ch3/beat-00.jpg" /></a>
<br/><a href="#nozomi-stage"><strong>nozomi-stage</strong></a>
<br/><sub>Nozomi IP stage / 81 beats of character-led explainer + co-stage simulation</sub>
</td>
</tr>
</table>

---

### Skills Gallery

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `ppt-animation`

<a href="./skills/ppt-animation">
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/221ac125-02f7-4bac-b179-25085034ff67" />
</a>

**Category:** PPT slides / flip animations
**For:** video recording, tech explainers, teaching demos, live-stream courseware — anywhere you need "PPT page flips + elements easing in one by one".

`ppt-animation` generates PPT-style single-file HTML slide presentations. After each page flip, on-page elements ease in one after another. Ships with dark-tech, warm newspaper, clean white, cyberpunk red-orange, and gradient dark themes. Navigate with keyboard / scroll wheel / click; fits fullscreen playback and screen recording.

Highlights:
- 16:9 aspect ratio, fits fullscreen playback and recording
- Elements ease in sequentially after each flip (down to individual lines of text)
- 5 built-in themes: `dark-tech` / `warm-paper` / `clean-white` / `cyber-red` / `gradient-dark`
- Core concepts shown with graphical elements (charts, flow diagrams, sketches) — no external images needed
- Rebuild on top of an existing template (`演示以上内容 using assets/xxx.html as the template`)

<table>
<tr>
<td align="center" width="20%"><a href="./skills/ppt-animation/README.md#主题画廊"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/dbc2ddbc-3ec9-4d3e-892c-59e04f629124" /></a><br /><sub><code>dark-tech</code><br />Dark tech</sub></td>
<td align="center" width="20%"><a href="./skills/ppt-animation/README.md#主题画廊"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/939788e1-3a77-451f-84de-aa10fb2f4c4c" /></a><br /><sub><code>warm-paper</code><br />Warm newspaper</sub></td>
<td align="center" width="20%"><a href="./skills/ppt-animation/README.md#主题画廊"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/30601c48-32c4-42ab-86a3-2699a3e01a58" /></a><br /><sub><code>clean-white</code><br />Clean white</sub></td>
<td align="center" width="20%"><a href="./skills/ppt-animation/README.md#主题画廊"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/8829f50c-2162-4c7b-a8ea-aac458962112" /></a><br /><sub><code>cyber-red</code><br />Cyberpunk red-orange</sub></td>
<td align="center" width="20%"><a href="./skills/ppt-animation/README.md#主题画廊"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/e5cdadf4-b0fd-41d2-90d8-3f12e63e2ec8" /></a><br /><sub><code>gradient-dark</code><br />Gradient dark</sub></td>
</tr>
</table>

<sub>↑ The 5 themes — <a href="./skills/ppt-animation/README.md#主题画廊"><b>open the full gallery</b></a> for previews and use cases.</sub>

Links: [README](./skills/ppt-animation/README.md) · [SKILL.md](./skills/ppt-animation/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `flowchart`

<a href="./skills/flowchart">
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/0cefab32-b583-4342-b25d-39b5b8c4bf83" />
</a>

**Category:** Flowcharts / concept maps / principle demos
**For:** video explainers, tech walkthroughs, PPT illustrations — animated flowcharts, concept comparisons, and principle demos.

`flowchart` generates animated HTML for educational flowcharts and principle demos. Dark tech style with glowing nodes, flowing arrows, and data particles. Not just AI models — any concept, process, comparison, or interaction can be animated. Complements `dynamic-archify`: flowchart leans educational (beautiful + intuitive), dynamic-archify leans engineering (precise + exportable).

Highlights:
- 7 chart types: flowchart / concept map / principle demo / sequence diagram / comparison / timeline / system overview
- Full AI/ML model visualizations preserved (RNN / LSTM / GRU / MLP / Word2Vec / GPU)
- Dark tech style: deep background + blue/purple/orange gradient nodes + glow
- Flowing connection lines + data particles keep the page alive
- Three interaction modes: autoplay / manual stepping / hover highlight

<table>
<tr>
<td align="center" width="25%"><a href="./skills/flowchart/README.md#支持的图表类型"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/4c6fcc04-7b36-4a65-87a1-b6eb01949179" /></a><br /><sub><code>RNN</code><br />RNN flow</sub></td>
<td align="center" width="25%"><a href="./skills/flowchart/README.md#支持的图表类型"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/267231a2-2b93-4e55-bfb2-577c2a73927f" /></a><br /><sub><code>LSTM</code><br />LSTM flow</sub></td>
<td align="center" width="25%"><a href="./skills/flowchart/README.md#支持的图表类型"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/90645354-939c-444c-becd-2dd2a12b4f6d" /></a><br /><sub><code>GPU</code><br />Architecture</sub></td>
<td align="center" width="25%"><a href="./skills/flowchart/README.md#支持的图表类型"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/80bcb567-21a0-4e49-a51e-6723ace3eb1e" /></a><br /><sub><code>Flowchart</code><br />Attack chain / workflow</sub></td>
</tr>
</table>

<sub>↑ Selected previews — <a href="./skills/flowchart/README.md#支持的图表类型"><b>see the full chart type list</b></a>.</sub>

Links: [README](./skills/flowchart/README.md) · [SKILL.md](./skills/flowchart/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `network-protocol-viz`

<a href="./skills/network-protocol-viz">
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/c4ca2b15-08c4-4d2f-9277-cf53369f7884" />

</a>

**Category:** Network protocols / packet demos
**For:** networking courses, security education, tech talks — dynamically showing protocol interactions, packet structures, and routing.

`network-protocol-viz` generates dynamic HTML pages visualizing how network protocols work. The visualization mode is chosen automatically per protocol: packet/frame structures become layered rectangles with hover field notes; interactions become client/server sequence diagrams with flowing packets; routing becomes a topology with path animations. Play/pause/reset controls are always included.

Highlights:
- Supports TCP/IP / IPv4 / Ethernet frames / routing / switches / DHCP / HTTPS / PPP and more
- Three visualization modes: structure expansion / sequential interaction / topology forwarding
- Protocol layer color coding: physical (gray) / link (blue) / network (green) / transport (orange) / application (purple)
- Packets flow along paths with glowing trails
- Security-education mode: a disclaimer is added at the bottom automatically

<table>
<tr>
<td align="center" width="25%"><a href="./skills/network-protocol-viz/README.md#协议列表"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/d662e835-b5ef-4b10-8868-d5cb80e988ee" />
</a><br /><sub><code>TCP</code><br />PPP frame structure</sub></td>
<td align="center" width="25%"><a href="./skills/network-protocol-viz/README.md#协议列表"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/8df81e98-25d0-4260-b0b5-79de5ece3a15" /></a><br /><sub><code>IPv4</code><br />IPv4 datagram 3D</sub></td>
<td align="center" width="25%"><a href="./skills/network-protocol-viz/README.md#协议列表"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/467041cb-875f-44e1-b13c-6cab35b89f80" /></a><br /><sub><code>Routing</code><br />HTTPS app-layer crypto</sub></td>
<td align="center" width="25%"><a href="./skills/network-protocol-viz/README.md#协议列表"><img width="2531" height="1440" alt="image" src="https://github.com/user-attachments/assets/9f9c0069-30fc-479b-a40f-dc21c96659e6" /></a><br /><sub><code>HTTPS</code><br />DHCP ACK message</sub></td>
</tr>
</table>

<sub>↑ Selected protocols — <a href="./skills/network-protocol-viz/README.md#协议列表"><b>see the full protocol list</b></a>.</sub>

Links: [README](./skills/network-protocol-viz/README.md) · [SKILL.md](./skills/network-protocol-viz/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `dynamic-archify`

<a href="./skills/dynamic-archify">
<img width="2535" height="1440" alt="image" src="https://github.com/user-attachments/assets/a7d16dc3-a01b-4762-89e5-065ffb144be5" />
</a>

**Category:** Animated architecture / workflow / sequence / dataflow / state diagrams
**For:** technical docs, system design reviews, security analysis, CI/CD visualization — professional diagrams (with flowing animations + multi-format export).

`dynamic-archify` generates professional single-file HTML diagrams with inline SVG, dark/light theme switching, flowing connection lines, and glowing particles moving along paths. Accepts natural language descriptions or pasted Mermaid code and lays everything out from scratch. Five diagram types are supported: architecture, workflow, sequence, dataflow, and state machine. Ships with a Node.js renderer + JSON Schema validation, plus a manual SVG mode for environments without Node.

Highlights:
- 5 diagram types: `architecture` / `workflow` / `sequence` / `dataflow` / `lifecycle`
- Automatic flowing animations: CSS `stroke-dasharray` flow + SVG particles along paths, speed auto-tuned per connection type
- Dark/light theme toggle (persisted to `localStorage`, respects `prefers-color-scheme`)
- One-click export: PNG / JPEG / WebP / SVG / animated GIF / WebM video
- Accepts Mermaid input, auto-maps it to a diagram type and relayouts
- CSS variable color system with semantic component types (frontend/backend/database/cloud/security/queue/external)

<table>
<tr>
<td align="center" width="20%"><a href="./skills/dynamic-archify/README.md#支持的图表类型"><img width="2537" height="1440" alt="image" src="https://github.com/user-attachments/assets/e2ce7b4f-356a-4f99-93d1-bd391eafbea2" /></a><br /><sub><code>architecture</code><br />System architecture</sub></td>
<td align="center" width="20%"><a href="./skills/dynamic-archify/README.md#支持的图表类型"><img width="2533" height="1440" alt="image" src="https://github.com/user-attachments/assets/b2435e86-04b3-4825-83b8-122fd8c6490a" /></a><br /><sub><code>workflow</code><br />Workflow</sub></td>
<td align="center" width="20%"><a href="./skills/dynamic-archify/README.md#支持的图表类型"><img width="2535" height="1440" alt="image" src="https://github.com/user-attachments/assets/d8acd7f3-7a93-4c4d-a4b9-a42e6264b909" /></a><br /><sub><code>sequence</code><br />Sequence</sub></td>
<td align="center" width="20%"><a href="./skills/dynamic-archify/README.md#支持的图表类型"><img width="2537" height="1440" alt="image" src="https://github.com/user-attachments/assets/e400f2a4-2eb6-4be5-ac6b-18c49b353060" /></a><br /><sub><code>dataflow</code><br />Data flow</sub></td>
<td align="center" width="20%"><a href="./skills/dynamic-archify/README.md#支持的图表类型"><img width="2536" height="1440" alt="image" src="https://github.com/user-attachments/assets/26dcdd9e-0c93-40a8-a7fc-42032f0e68a7" /></a><br /><sub><code>lifecycle</code><br />State machine</sub></td>
</tr>
</table>

<sub>↑ The 5 diagram types — <a href="./skills/dynamic-archify/README.md#支持的图表类型"><b>see full details</b></a>.</sub>

Links: [README](./skills/dynamic-archify/README.md) · [SKILL.md](./skills/dynamic-archify/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `scholar-notes`

<a href="./skills/scholar-notes">
<img width="2538" height="1440" alt="image" src="https://github.com/user-attachments/assets/bcdacd28-6e36-4d72-b493-8aee513630b3" />
</a>

**Category:** Handwritten notebook-style HTML
**For:** tech notes, vulnerability analysis, security research, knowledge summaries, class notes — turning technical content into beautiful notebook-style pages.

`scholar-notes` generates handwritten-notebook-style single-file HTML study notes. Two template styles: Style A (cream lined paper + spiral binding + tape/coffee-stain decorations, for general tech notes) and Style B (leather cover + metal ring binding + page-flip interaction, for attack-chain analyses and vulnerability notes). Rich built-in components: flowcharts, comparison boxes, attack chains, code blocks, sticky notes, and more. All icons use flat UI libraries (Lucide / Remix Icon) — emoji are banned.

Highlights:
- Two template styles: `Style A` (scholar notebook / single-page scroll) / `Style B` (journal leather book / flip interaction)
- Handwriting-feel fonts: Kalam + Patrick Hand + Zeyada / Ma Shan Zheng
- Rich components: flowcharts / comparison boxes / attack chains / code blocks / sticky notes / warning boxes / concept cards
- Color coding: red = warning/emphasis, blue = info/terms, green = safe/positive, purple = tech/code
- Strict quality constraints: no emoji, content fits the cover, checklist self-review

<table>
<tr>
<td align="center" width="50%"><a href="./skills/scholar-notes/README.md#两种风格"><img width="2540" height="1440" alt="image" src="https://github.com/user-attachments/assets/5eff500a-3653-4a98-bdcf-1896a5721621" /></a><br /><sub><code>Style A</code><br />Scholar notebook</sub></td>
<td align="center" width="50%"><a href="./skills/scholar-notes/README.md#两种风格"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/45fd6706-4cf1-4206-9159-d921213da1ca" /></a><br /><sub><code>Style B</code><br />Journal leather book</sub></td>
</tr>
</table>

<sub>↑ The two styles — <a href="./skills/scholar-notes/README.md#两种风格"><b>see full details</b></a>.</sub>

Links: [README](./skills/scholar-notes/README.md) · [SKILL.md](./skills/scholar-notes/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `card-theater`

<a href="./skills/card-theater">
<img width="2560" height="1440" alt="card-theater preview" src="https://github.com/user-attachments/assets/834e8f89-abff-4a20-82cf-bdeb1f0c5756" />
</a>

**Category:** Sidebar narrative + 3D card carousel
**For:** protocol flow demos, product feature tours, step-by-step explainers — narrative-style presentations with "sidebar commentary + 3D card carousel + mode switching".

`card-theater` generates demo animation HTML with a sidebar narrative plus a 3D card carousel. The left narrative column explains step by step while the right glass-morphism cards arrange in Coverflow / track / scroll layouts. Supports mode switching (dynamically inserting/removing cards), highlighter effects, and watermark icons. Five built-in templates: scroll 3D tilt, Apple aurora track, classic Coverflow, watermark edition, and focus edition.

Highlights:
- 5 built-in templates: `scroll-3d-tilt` / `apple-aurora-track` / `coverflow-classic` / `coverflow-watermark` / `coverflow-focus`
- Sidebar narrative: title + commentary + key points, synced with card switching
- Mode switching: dynamically insert/remove cards (e.g. transport mode ↔ tunnel mode) with transitions
- Highlighter: key fields of the selected card play a stroke-marking animation
- 3D interaction: Coverflow rotation / track panning / scroll paging / mouse tilt
- Navigate with ← → keys, mouse wheel, or clicks

<table>
<tr>
<td align="center" width="20%"><img width="2526" height="1440" alt="scroll-3d-tilt" src="https://github.com/user-attachments/assets/4191ddf3-7b9d-4f35-9ed3-ad4162da5c12" /></td>
<td align="center" width="20%"><img width="2560" height="1440" alt="apple-aurora-track" src="https://github.com/user-attachments/assets/09b2d9bc-c3a1-4914-9fb5-e9315cd4986a" /></td>
<td align="center" width="20%"><img width="2560" height="1440" alt="coverflow-classic" src="https://github.com/user-attachments/assets/d7ac9061-43b1-4f81-8ba7-bf4892015abe" /></td>
<td align="center" width="20%"><img width="2560" height="1440" alt="coverflow-watermark" src="https://github.com/user-attachments/assets/da0c020b-889a-4453-ba86-9b722442bbfc" /></td>
<td align="center" width="20%"><img width="2560" height="1440" alt="coverflow-focus" src="https://github.com/user-attachments/assets/ac9722fd-74e2-4cc9-b379-3223afd4063b" /></td>
</tr>
<tr>
<td align="center"><sub><code>scroll-3d-tilt</code><br />Scroll 3D tilt</sub></td>
<td align="center"><sub><code>apple-aurora-track</code><br />Apple aurora track</sub></td>
<td align="center"><sub><code>coverflow-classic</code><br />Classic Coverflow</sub></td>
<td align="center"><sub><code>coverflow-watermark</code><br />Watermark edition</sub></td>
<td align="center"><sub><code>coverflow-focus</code><br />Focus edition</sub></td>
</tr>
</table>

<sub>↑ The 5 templates — <a href="./skills/card-theater/README.md#5-种模板"><b>see full details</b></a>.</sub>

Links: [README](./skills/card-theater/README.md) · [SKILL.md](./skills/card-theater/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `phone-ui-demos`

<a href="./skills/phone-ui-demos">
<img width="2560" height="1440" alt="phone-ui-demos preview" src="https://github.com/user-attachments/assets/653d8b46-fc07-43d9-bf36-4899dfc35c7b" />
</a>

**Category:** Phone system UI / choreographed recording animations
**For:** product feature demos, App onboarding, course explainers, brand videos — anywhere you need "a real phone performing a carefully choreographed screen recording".

`phone-ui-demos` turns any content into a phone-system-UI-style web animation: a fully detailed phone center stage (punch-hole camera, side keys, antenna bands, screen glare, status bar), with content delivered shot by shot through lockscreen notifications, chats, settings pages, control center, and App screens. The whole series shares one HyperOS/MIUI design language (big radii + frosted glass + dynamic wallpaper gradients), and the phone is an actor with 3D posture — swaying, leaning in, rotating to landscape, shaking on stamps, spinning away at screen-off. Ships with 8 production-grade sample shots (an AI tutor "Kexue" product demo) + a starter skeleton.

Highlights:
- phoneTo 3D posture system: six degrees of freedom driving a "living phone", ≥2 3D moves per shot; the signature App-open morph transition (icon's exact position/size/radius → full screen)
- Background mega-captions: voiceover copy rendered as 58px+ gradient headlines flanking the phone, 11 entrance effects (glow-rise / per-char wave / slam / flip…) rotating per shot
- Content translation map: points → lockscreen notifications, dialogue → chat bubbles (typing indicator), data → rings & sliders, flows → settings lists, comparisons → action sheets, wrap-ups → screen-off brand card
- Continuity rules: one ambience for the whole series, entrance animation only in shot 1, later shots inherit the previous posture — 8 standalone HTMLs feel like one continuous recording
- Cinematic player: virtual-clock black-screen start / clickable segmented progress / ← → shot switching / muted-by-default speaker toggle
- Zero-dependency single files: all icons inline SVG, wallpapers pure CSS gradients, SFX WebAudio-synthesized — double-click to run offline

<table>
<tr>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="lockscreen notifications" src="https://github.com/user-attachments/assets/653d8b46-fc07-43d9-bf36-4899dfc35c7b" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="app open transition" src="https://github.com/user-attachments/assets/5140d795-191d-4cab-a256-15b7fc6d02da" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="socratic dialogue" src="https://github.com/user-attachments/assets/4fbda860-93f3-4e0d-9fbe-4af9aeea6845" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="knowledge nebula" src="https://github.com/user-attachments/assets/84922771-761b-4ef2-bf3d-f76ec041ea79" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="landscape dashboard" src="https://github.com/user-attachments/assets/8cdc8cfc-68e8-40d1-9c85-b49c90678cb5" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="screen-off finale" src="https://github.com/user-attachments/assets/eea3d8d7-70e1-4586-9f90-bcf281d443f5" /></td>
</tr>
<tr>
<td align="center"><sub><code>Lockscreen</code><br />3D entrance</sub></td>
<td align="center"><sub><code>App open</code><br />signature morph</sub></td>
<td align="center"><sub><code>Socratic chat</code><br />stamp + shake</sub></td>
<td align="center"><sub><code>Knowledge nebula</code><br />drill-down graph</sub></td>
<td align="center"><sub><code>Landscape dash</code><br />rz:-90 rotation</sub></td>
<td align="center"><sub><code>Screen-off</code><br />3D spin-out finale</sub></td>
</tr>
</table>

<sub>↑ 6 of 8 system scenes — <a href="./skills/phone-ui-demos/README.md"><b>open the full component library & specs</b></a> (8 runnable production samples).</sub>

Links: [README](./skills/phone-ui-demos/README.md) · [SKILL.md](./skills/phone-ui-demos/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `video-shot-demos`

<a href="./skills/video-shot-demos">
<img width="2560" height="1440" alt="video-shot-demos preview" src="https://github.com/user-attachments/assets/ee93829f-91c5-48df-925e-342cd2be4557" />
</a>

**Category:** Cinematic per-shot demo animations
**For:** video companion demos, screen-recording as finished films, tech write-up reenactments, product launch visuals — anywhere needing "one HTML per shot, rotating styles, camera moves, synced SFX".

`video-shot-demos` turns a video's storyboard into web animations you can fullscreen-record as finished footage: one shot = one standalone HTML. The whole series shares a cinematic player chassis (black-screen start + virtual clock + hover-to-reveal HUD + pause/replay), while every shot is created in a completely different visual style. Ships with two complete production example sets (`glm-5.3-range-test`, a 29-shot security-lab reenactment, and `doubao-paper-detective`, an 11-shot paper-reading sponsored video — 40 styles, zero repeats), 15 character emotion sprites, a WebAudio synthesized SFX engine, a camera scheduling system (push/pull/pan/follow + letterbox slow-mo), and a headless screenshot QA tool.

Highlights:
- Cinematic player: black-screen "start playback" intro; the hijacked virtual clock keeps CSS animations and JS cues in perfect sync — clean, glitch-free screen recordings
- Camera language: opening pull-back / key-moment push-in / follow shots / Ken Burns slow push / impact slams; slow-mo segments auto-dress with letterbox bars + vignette + millisecond counter
- WebAudio SFX: zero audio files, 6 primitives (pop/whoosh/swipe/type/ding/thud); camera moves automatically get a whoosh
- 40-style library (two example collections, 29 + 11): every style ships with font pairings, suitable content types, and a production-grade reference page — no two consecutive shots share a style
- Duo commentary cast: AnAn (15 emotions) + Shery (20 emotions, the "dummy" tsukkomi); ≥2 appearances per page (mid-shot sprite-swapping flash + finale), with Shery quipping → AnAn following up 1.2s later on highlight pages
- Caption bars aligned sentence-by-sentence with the voiceover script, keywords highlighted; source footnotes for data, cross-page score continuity
- Headless screenshot QA: fast-forward the virtual clock to any millisecond and capture frames to hunt for overlaps, occlusions, and animation glitches

<table>
<tr>
<td align="center" width="20%"><img width="2560" height="1440" alt="vintage newspaper headline" src="https://github.com/user-attachments/assets/ee93829f-91c5-48df-925e-342cd2be4557" /></td>
<td align="center" width="20%"><img width="2560" height="1440" alt="carnival slot machine" src="https://github.com/user-attachments/assets/cce72cdc-b63b-4c2e-ac90-cd25defff624" /></td>
<td align="center" width="20%"><img width="2560" height="1437" alt="pixel platformer" src="https://github.com/user-attachments/assets/1724eb62-98a6-488c-9353-9229d8cfbe35" /></td>
<td align="center" width="20%"><img width="2560" height="1440" alt="interrogation corkboard" src="https://github.com/user-attachments/assets/c2bce877-db80-44a9-993a-897432c58ae1" /></td>
<td align="center" width="20%"><img width="2560" height="1440" alt="airport security" src="https://github.com/user-attachments/assets/6906eeeb-e202-46cb-a3a2-b51d6eb9137e" /></td>
</tr>
<tr>
<td align="center"><sub><code>Vintage newspaper</code><br />Shocking numbers</sub></td>
<td align="center"><sub><code>Carnival slots</code><br />★ Camera showcase</sub></td>
<td align="center"><sub><code>Pixel platformer</code><br />★ Camera showcase</sub></td>
<td align="center"><sub><code>Interrogation board</code><br />Evidence chains</sub></td>
<td align="center"><sub><code>Airport security</code><br />Blocking & compliance</sub></td>
</tr>
</table>

<sub>↑ 5 of 40 styles (first collection) — <a href="./skills/video-shot-demos/README.md"><b>open the full style library</b></a> (two example sets, 40 runnable production pages).</sub>

Links: [README](./skills/video-shot-demos/README.md) · [SKILL.md](./skills/video-shot-demos/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `stacked-data-cards`

<a href="./skills/stacked-data-cards">
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/76ad63cf-e2b7-4153-b21e-cd19c3387c77" />
</a>

**Category:** Stacked data cards / timeline argument animation
**For:** data-argument segments in videos, research finding showcases, opinion stacks, counterintuitive reveals — anywhere you need "cards as arguments, data as evidence, auto-playing in sync with the voiceover".

`stacked-data-cards` generates auto-playing stacked argument-card animation HTML. Centered on a dark stage, white data cards pop in from the bottom one by one; as each new card enters, the previous ones stack to the left as a shrinking, tilting deck. Inside each card, data components (line-drawing charts, count-ups, gauges, comparison bars, data tables, icon card grids) cascade in on a millisecond timeline, with the total runtime precisely synced to the voiceover — and the whole deck can slide off-screen to hand over to the next shot. Zero dependencies, zero interaction: fullscreen-record it and it's a finished cut.

Highlights:
- Three-state card mechanics: `upcoming → active → stacked` — used cards pile up on the left, giving arguments a sense of accumulation
- Millisecond timeline: a `TIMING` constant table synced to voiceover phrasing; per-card dwell time is tunable, with the last animation finishing ≥1.5s before the cut
- Data component library: SVG trim-paths line drawing / count-up numbers / ring gauges / comparison bars / tables with in-cell mini bars / icon card grids / verdict banners / source corner-notes
- WebAudio-synthesized low thud punctuates key reveals — zero audio files, silently degrades when autoplay is blocked
- Theming via variables: change a single `--accent` to re-skin the whole scene (orange-red / blue / green / purple)
- Zero-dependency single file: no CDN, no external images — double-click to run offline

<table>
<tr>
<td align="center" width="33%"><a href="./skills/stacked-data-cards/README.md"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/40cd0e6e-14f2-4168-ab8c-3b645d66eb58" /></a><br /><sub><code>template</code><br />Starter skeleton</sub></td>
<td align="center" width="33%"><a href="./skills/stacked-data-cards/README.md"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/747cbddd-97ea-48e5-9d9c-d1f732c3b099" /></a><br /><sub><code>Example A</code><br />Orange-red · trend argument</sub></td>
<td align="center" width="33%"><a href="./skills/stacked-data-cards/README.md"><img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/781f3c90-3fda-4a18-b84c-84d3dd9d3a41" /></a><br /><sub><code>Example B</code><br />Blue-violet · data reveal</sub></td>
</tr>
</table>

<sub>↑ Starter skeleton + 2 production examples — <a href="./skills/stacked-data-cards/README.md"><b>see full details</b></a> (examples run as-is).</sub>

Links: [README](./skills/stacked-data-cards/README.md) · [SKILL.md](./skills/stacked-data-cards/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `win11-ui-demos`

<a href="./skills/win11-ui-demos">
<img width="2560" height="1440" alt="win11-ui-demos preview" src="./skills/win11-ui-demos/assets/preview/main.png" />
</a>

**Category:** Windows 11 simulation / cursor performance
**For:** PC tutorial videos, software walkthroughs, system-knowledge explainers, security-awareness content — anywhere you need "a real Windows 11 PC operating itself".

`win11-ui-demos` produces pixel-faithful Windows 11 simulation animations: a Bloom-wallpaper desktop, acrylic taskbar, Explorer windows drilling down level by level, error dialogs, and the blue automatic-repair screen — 17 component classes rebuilt with Light Fluent's exact values. A fully visible cursor (arc flight → hover → click → double-click) leads the viewer through every step, while teaching markers (question badges, red capacity bars, poof deletes) layer explanations on top of the real UI. Ships with 21 production shots (the simulation subset of a Wukong-Security C-drive-cleaning sponsored video) + a full simulation-kit template.

Highlights:
- Win11 simulation kit: desktop / taskbar / five-part Explorer / Start menu / context menu / dialogs / toasts / WinRE screen, with exact values (#f3f6fb windows, #0067c0 accent, acrylic blur 18px)
- Cursor performance: curTo arc flights + clickFx feedback + double-click rhythm — a system demo without a cursor is just screenshots
- Three-way sync on view switches: tab title, breadcrumb address bar, and status-bar item count update together
- Teaching layer kept separate from the replica layer: question badges pop one by one, poof deletes, pulsing red capacity bars — a light "teacher's hand" that never covers the UI
- Authentic system copy: 0xc0000142 error codes, the real low-storage notification text, › breadcrumbs
- Causal-chain storytelling: reckless delete → error dialogs → blue-screen repair
- GIF mascot reactions (the chubby shark) at emotional beats; every page carries the "UI rebuilt for demo" disclaimer

<table>
<tr>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="drive full" src="./skills/win11-ui-demos/assets/preview/shot-01.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="start menu" src="./skills/win11-ui-demos/assets/preview/shot-04.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="blue repair" src="./skills/win11-ui-demos/assets/preview/shot-05.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="root tour" src="./skills/win11-ui-demos/assets/preview/shot-15.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="dual windows" src="./skills/win11-ui-demos/assets/preview/shot-17.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="recycle bin" src="./skills/win11-ui-demos/assets/preview/shot-19.png" /></td>
</tr>
<tr>
<td align="center"><sub><code>Drive full</code><br />cursor double-click</sub></td>
<td align="center"><sub><code>Start menu</code><br />delete warning chain</sub></td>
<td align="center"><sub><code>Blue repair</code><br />WinRE percentage</sub></td>
<td align="center"><sub><code>Root tour</code><br />question badges</sub></td>
<td align="center"><sub><code>Dual windows</code><br />side-by-side Explorer</sub></td>
<td align="center"><sub><code>Recycle bin</code><br />3-step interaction</sub></td>
</tr>
</table>

<sub>↑ 6 of 21 simulation shots — <a href="./skills/win11-ui-demos/README.md"><b>open the full simulation kit</b></a> (21 runnable production samples).</sub>

Links: [README](./skills/win11-ui-demos/README.md) · [SKILL.md](./skills/win11-ui-demos/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `swiss-shot-demos`

<a href="./skills/swiss-shot-demos">
<img width="2560" height="1440" alt="swiss-shot-demos preview" src="./skills/swiss-shot-demos/assets/preview/main.png" />
</a>

**Category:** Swiss-style chart demos / editorial typography
**For:** knowledge-course videos, tech retrospectives, product launches, security explainers — anywhere needing the restrained aesthetic of "paper & ink + one content-matched visualization per shot"; also the systematic cure for AI's default dark-and-shiny demos.

`swiss-shot-demos` produces Swiss / International Typographic Style shot demos: paper-grey base, charcoal ink, hairline rules, a 7-step grayscale ladder (lightness *is* data), and a single accent orange per page — editorial-grade typography with Inter at display sizes on a 12-column grid. The core method is **chart-first**: ask "what chart is this?" for every voiceover line, then pick from 20 vocab types (big-number counters, hairline bar charts, timelines, loop rings, flow chains, swimlanes, state machines, split comparisons, nested frames, heat matrices, dot arrays, tally lists, ink-terminal cards…), with the main graphic filling ≥55% of the frame. Glow/neon/gradient effects are banned outright. Ships with 68 production shots (a complete AI-pentest tutorial) + a starter template with the Swiss system preinstalled.

Highlights:
- One canonical Swiss token set: paper `#F0EFEB` / ink `#1C1C1A` / grayscale L1–L7 / a single accent orange `#F5572F` highlighting exactly one hero per page
- 20-entry content→chart vocabulary, all pure CSS/SVG, zero external chart libraries
- A hard ban list that vetoes the entire dark-and-shiny family (glow, blooms, gradients, scanlines, bouncing)
- Three entrance verbs — pop / fade / draw (SVG stroke) — with fast-in-fast-out easing; beat animations always cue+tws, freezable
- Built-in QA freeze hook: append `#auto,t=ms` to the URL to auto-start and freeze at any moment for headless screenshots
- Production discipline: cue times derived from absolute voiceover offsets, a number whitelist (no invented figures), no faked terminal output

<table>
<tr>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="AI loop" src="./skills/swiss-shot-demos/assets/preview/shot-01.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="meltdown timeline" src="./skills/swiss-shot-demos/assets/preview/shot-05.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="dot collision" src="./skills/swiss-shot-demos/assets/preview/shot-06.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="nested frame" src="./skills/swiss-shot-demos/assets/preview/shot-12.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="split compare" src="./skills/swiss-shot-demos/assets/preview/shot-40.png" /></td>
<td align="center" width="16.6%"><img width="2560" height="1440" alt="heat matrix" src="./skills/swiss-shot-demos/assets/preview/shot-49.png" /></td>
</tr>
<tr>
<td align="center"><sub><code>AI loop ring</code><br />shot-0-1 five acts</sub></td>
<td align="center"><sub><code>Meltdown timeline</code><br />four darkening steps</sub></td>
<td align="center"><sub><code>Dot collision</code><br />15 → 50+ tripling</sub></td>
<td align="center"><sub><code>Nested frame</code><br />host ⊃ guest VM</sub></td>
<td align="center"><sub><code>Split compare</code><br />CTF vs range</sub></td>
<td align="center"><sub><code>Heat matrix</code><br />grayscale = data</sub></td>
</tr>
</table>

<sub>↑ 6 of 20 chart vocab types — <a href="./skills/swiss-shot-demos/README.md"><b>open the full chart vocabulary</b></a> (68 runnable production samples).</sub>

Links: [README](./skills/swiss-shot-demos/README.md) · [SKILL.md](./skills/swiss-shot-demos/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `ui2v-motions`

<a href="./skills/ui2v-motions">
<img width="2560" height="1440" alt="ui2v-motions preview" src="./skills/ui2v-motions/assets-preview/main.png" />
</a>

**Category:** UI motion library / plug-and-play visuals for demos
**For:** video demo pages, product pages and landing pages that need high-quality UI motion (chart entrances, list scrolls, card flips, typographic编排, count-ups, timeline reveals…) — a warehouse of motions the AI can look up by "what you're trying to say".

`ui2v-motions` is a **full offline mirror** of the `illli-studio/motions` repository behind ui2v.com (2026-10-05, 9,669 files / 641MB, zero-miss verified): **1,262 motion packages**, each a single-file HTML plus one *paused* GSAP timeline (1,150 of them 1920×1080). Paused-by-default is a feature — the caller owns the pacing, which is exactly the same architecture as this repo's demo skills (virtual clock / cue axis): map the whole motion across a voiceover span with `TL.time(p*duration)`, or seek sentence by sentence. Ships with a 25-category lookup-by-purpose overview, a 1,262-row use table, and per-master short lists.

Highlights:
- 1,262 packages fully offline (registry-item.json metadata everywhere); look up by purpose: purpose overview + programmable CSV + per-master short lists
- Paused GSAP timelines share the demo chassis architecture; ready-made integration recipe (whole-span mapping or per-line seeking)
- Four hard constraints documented: localize GSAP (43 packages bundle a copy), no iframes, pause on entry, scale 720p ×1.5
- Red lines: terminal packages contribute frames only (no fake output), never copy sample figures, re-skin to host tokens, verify licensing at the source before publishing
- Official CLI and bilingual docs included

<table>
<tr>
<td align="center" width="16.6%"><a href="./skills/ui2v-motions/01_动效库/itelmn/hero-badge-earn/index.html"><img width="2560" height="1440" alt="badge earn" src="./skills/ui2v-motions/assets-preview/shot-badge.png" /></a></td>
<td align="center" width="16.6%"><a href="./skills/ui2v-motions/01_动效库/itelmn/agent-immune-codex-workflow/index.html"><img width="2560" height="1440" alt="workflow" src="./skills/ui2v-motions/assets-preview/main.png" /></a></td>
<td align="center" width="16.6%"><a href="./skills/ui2v-motions/01_动效库/itelmn/agent-immune-screenflow/index.html"><img width="2560" height="1440" alt="screenflow" src="./skills/ui2v-motions/assets-preview/shot-screenflow.png" /></a></td>
<td align="center" width="16.6%"><a href="./skills/ui2v-motions/01_动效库/itelmn/claw-game-release/index.html"><img width="2560" height="1440" alt="game release" src="./skills/ui2v-motions/assets-preview/shot-release.png" /></a></td>
<td align="center" width="16.6%"><a href="./skills/ui2v-motions/01_动效库/itelmn/hero-deploy-pipeline/index.html"><img width="2560" height="1440" alt="deploy pipeline" src="./skills/ui2v-motions/assets-preview/shot-pipeline.png" /></a></td>
<td align="center" width="16.6%"><a href="./skills/ui2v-motions/01_动效库/itelmn/hero-chat-bubbles/index.html"><img width="2560" height="1440" alt="chat bubbles" src="./skills/ui2v-motions/assets-preview/shot-chat.png" /></a></td>
</tr>
<tr>
<td align="center"><sub><code>hero-badge-earn</code><br />badge reveal</sub></td>
<td align="center"><sub><code>codex-workflow</code><br />workflow choreography</sub></td>
<td align="center"><sub><code>agent-screenflow</code><br />screen flow demo</sub></td>
<td align="center"><sub><code>claw-game-release</code><br />release cover</sub></td>
<td align="center"><sub><code>hero-deploy-pipeline</code><br />pipeline flow</sub></td>
<td align="center"><sub><code>hero-chat-bubbles</code><br />chat bubbles</sub></td>
</tr>
</table>

<sub>↑ 6 of 1,262 motion packages — <a href="./skills/ui2v-motions/README.md"><b>open the lookup indexes & integration recipe</b></a>.</sub>

Links: [README](./skills/ui2v-motions/README.md) · [SKILL.md](./skills/ui2v-motions/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `code-mv-render`

<a href="./skills/code-mv-render">
<img width="2560" height="1440" alt="code-mv-render preview" src="./skills/code-mv-render/assets/preview/worldexecute-cover.jpg" />
</a>

**Category:** Code-rendered MV library / music-video render engineering
**Best for:** making a full-length, audio-backed, frame-deterministic music video (lyric MV / generative MV) — when you want the "frame = f(song time), preview identical to export" engineering methodology rather than single-page demo clips.

`code-mv-render` collects two deterministic open-source music-video references and the self-built 90-second “CVE 100K” data documentary. It now also distils **opus-js-animations / claude-motion-design / claude-motion** into directing, motion-design and visual-review workflows, covering the full chain from brief, sound and timeline to final MP4 inspection.

Highlights:
- One principle, two implementations: **every frame is a function of song time** (`renderFrame(t)`), so browser preview and headless-Chrome export are identical frame by frame
- Reusable methodology: color-as-state palettes, centralized cue tables, **block-adaptive sub-frame motion blur** (12 static / 36 camera / 108–324 whip), preview = export
- Production-grade **flash safety** (WCAG 2.3.1 self-check) + audio-sync / single-frame-jump checks + contact-sheet regression
- Both projects export 1080p60 / 4K60; plus a 90-second data film, three Opus workflows and nine reference guides
- Clear license boundary: code MIT, silhouettes CC BY-NC-SA, **song & lyrics not in the repos** (bring your own, follow the original authors' guidelines)

<table>
<tr>
<td align="center" width="60%"><img width="2560" height="1440" alt="world.execute(me); cover" src="./skills/code-mv-render/assets/preview/worldexecute-cover.jpg" /><br /><sub><code>world-execute-me-lyric-mv</code><br />three-ink plates / chat UI & character silhouettes</sub></td>
<td align="center" width="40%"><img width="2560" height="1440" alt="pdoom" src="./skills/code-mv-render/assets/preview/pdoom-fig04.jpg" /><br /><sub><code>pdoom-video</code><br />line-art scene + word-synced typography</sub></td>
</tr>
</table>

<sub>↑ Frame captures of both projects — <a href="./skills/code-mv-render/README.md"><b>open the details & licensing notes</b></a>.</sub>

Links: [README](./skills/code-mv-render/README.md) · [SKILL.md](./skills/code-mv-render/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `lemo-opuscar`

<a href="./skills/lemo-opuscar">
<img alt="lemo-opuscar preview" src="./skills/lemo-opuscar/assets/preview/cover.jpg" />
</a>

**Category:** Code-directed video style library / custom personal styles
**Best for:** short films, MVs, documentary/data videos in an established look, or adapting a style into a brand/IP-specific visual language.

A documentation-layer collection of Lemo-Opuscar's 59 styles, selection guidance and production contract. The upstream uses Claude Opus 5.5 as director, drawing frames with Canvas/WebGL and handling narration, score and mix; install the full upstream plugin for actual production.

Highlights:
- 59 styles in 11 families: documentary, evidence, painting, East Asian traditions, print, type, information, cartoons, games, cinema and 3D
- Select by evidence and storytelling needs before reading the upstream `STYLE.md`; do not infer a look from its name alone
- Adapt an existing style or start from scratch: proposal → style frame → 15–30 s demo → approve before saving
- Preview stills credited to LemoLab / CC BY 4.0; code/docs MIT, third-party assets checked separately

Links: [README](./skills/lemo-opuscar/README.md) · [SKILL.md](./skills/lemo-opuscar/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `opus-video-skills`

<a href="./skills/opus-video-skills">
<img alt="opus-video-skills preview" src="./skills/opus-video-skills/assets/preview/painted-animation.jpg" />
</a>

**Category:** Painted character videos / kinetic-typography reels
**Best for:** watercolour/ink character shorts, MVs and word-synced lyric videos, plus portfolio, project and product reels.

Two Opus 5.5 code-video workflows: `painted-animation` (p5.js + p5.brush) and `kinetic-reel` (Canvas 2D + three.js/WebGL). Both share pure functions of time, contact-sheet review, parallel frame rendering and FFmpeg export.

Highlights:
- The painted route focuses on acting, key poses, emotional arcs and word-by-word karaoke
- The reel route focuses on type/HUD, visual mechanisms, shape-continuity transitions and a score driven by shared timeline data
- Review every shot, scrub key actions, inspect 1:1 details, then check the final MP4
- Upstream templates/renderers are not vendored; MIT with John Heibel's derived-work notices preserved

Links: [README](./skills/opus-video-skills/README.md) · [SKILL.md](./skills/opus-video-skills/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `hyperframes`

<a href="./skills/hyperframes">
<img alt="hyperframes preview" src="./skills/hyperframes/assets/preview/studio.jpg" />
</a>

**Category:** HTML → MP4 render infrastructure
**Best for:** multiple compositions, media/captions, variable batches, Studio editing and consistent local/cloud rendering.

HyperFrames integration and composition contracts. It is a general render foundation rather than a fixed look or an Opus-specific tool, suitable for data videos, product films and code-rendered MVs.

Highlights:
- Root `index.html` + `compositions/` + `assets/`; paused GSAP timelines are seeked by the renderer
- `lint → check → snapshot → preview → render`; automated checks never replace looking at frames
- Local, Docker, variable-batch and Lambda/Cloud Run paths, with online boundaries made explicit
- Apache-2.0; documentation and previews only, without vendoring the CLI, Studio or official skills

Links: [README](./skills/hyperframes/README.md) · [SKILL.md](./skills/hyperframes/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `video-qa-frameproof`

<a href="./skills/video-qa-frameproof">
<img alt="video-qa-frameproof preview" src="./skills/video-qa-frameproof/assets/preview/dashboard.png" />
</a>

**Category:** Post-render video QA / source mapping / revision gates
**Best for:** accepting code- or agent-generated MP4s, locating the smallest repair, and blocking new or regressed defects in PRs/CI.

FrameProof scanning, repair and baseline workflows. The core scanner is renderer-agnostic; optional Render Manifests map frame intervals back to source and produce findings, Fix Packets, SARIF, JUnit and other outputs.

Highlights:
- Blank frames, freezes, captions, audio/silence/loudness, codec/aspect/FPS/duration checks
- Manifest assertions for motion, text, visibility, audio and safe areas, with source locations
- Reports do not replace human frame review; rerender with the same inputs and verify the final MP4 after repairs
- MIT; no vendored CLI, Studio or agent skill, and no claim that this general tool is Opus-specific

Links: [README](./skills/video-qa-frameproof/README.md) · [SKILL.md](./skills/video-qa-frameproof/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

#### `nozomi-stage`

<a href="./skills/nozomi-stage">
<img width="1920" height="1080" alt="nozomi-stage preview" src="./skills/nozomi-stage/05_截图预览/episode-ch0-ch3/beat-00.jpg" />
</a>

**Category:** Anime IP character stage / pseudo-3D co-stage simulation / OBS screen-recorded film
**Best for:** staging a long video around a virtual character (IP sprites) — voiceover explainers, benchmark leaderboards, ACG-style gags, and screen recordings where the character and the simulated desktop share the frame.

Ships the 81-beat production stage for 《我测试了所有AI的黑客能力，他们能挖到多少漏洞呢？》 ("I tested every AI's hacking ability", chapters 0–7): 40 beats for the first half, 41 for the second, plus a 24-shot embedded Windows 11 simulation engine (13 + 11). Everything is offline and self-contained at a locked 1920×1080, so you can double-click and record with OBS. The same folder carries the reusable HANDOFF guide, the per-episode archive `00b`, the seven visual red lines, 11 design/research specs, 32 simulation wallpapers with an auto-generated manifest, Nozomi's layered sprite rig, 79 AI brand icons + 22 agent/IDE logos and an offline Lucide icon library.

Highlights:
- Two-layer package: `00_AI接手总指南_HANDOFF.md` is reusable across videos and never changes per episode; `00b_本期项目档案_<期数>.md` is swapped wholesale for each new video
- Ratio budget: real simulation follows the creator's instruction (default 25–35%; this episode 25 beats = 30.9%), the rest is IP stage, frameless cinematic mega-type, ACG gags and hand-drawn whiteboards — Nozomi stays on screen 85% (first half) / 78% (second half)
- Simulation shares the frame with the character: a pseudo-3D tilted nested window stands beside her, and every full-screen shot gets a bottom-left Wipe reaction PIP
- Keyboard stage control: `→` / `←` to step beats, `F` to push the nested window full-screen, `3` for pseudo-3D, `T` for the Stinger, `R` for clean recording; `?step=N&rec=1&qa=1` freezes any beat for screenshots and QA, `?wp=` overrides the simulation wallpaper
- Mandatory expert self-recursion review: three independent reviewers grade every beat PASS / improve / FAIL, at least two rounds, and the only exit is zero FAIL in the same round (this episode passed in round 3 with all P0 defects cleared)
- Deterministic wallpapers: 32 wallpapers are assigned by scene number (`idx = (scene × 5 + 2 + engine offset) % 32`), so every run and every recording is reproducible
- Reusable benchmark beats: Galgame branching theatre, night-manga `ガーン！`, RTA runaway express, deep-space crypto byte flipping, MomoTalk theatre
- Includes 110 per-beat / per-shot 1920×1080 screenshots with a full beat index; third-party assets (Blue Archive official sprites, AI brand icons) have their copyright boundaries flagged in the README

<table>
<tr>
<td align="center" width="33%"><img alt="Galgame branching theatre" src="./skills/nozomi-stage/05_截图预览/nozomi-pv/beat-07.jpg" /><br /><sub>Second half, beat 7 · Galgame branching theatre</sub></td>
<td align="center" width="33%"><img alt="61-run leaderboard in pseudo-3D" src="./skills/nozomi-stage/05_截图预览/episode-ch0-ch3/beat-13.jpg" /><br /><sub>First half, beat 13 · 61-run leaderboard, pseudo-3D</sub></td>
<td align="center" width="33%"><img alt="Deep-space crypto stage" src="./skills/nozomi-stage/05_截图预览/nozomi-pv/beat-21.jpg" /><br /><sub>Second half, beat 21 · deep-space crypto byte flipping</sub></td>
</tr>
</table>

Links: [README](./skills/nozomi-stage/README.md) · [SKILL.md](./skills/nozomi-stage/SKILL.md)

---

<!-- ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ -->

### Installation

| # | Method | Best for | Pin a version? |
|---|--------|----------|----------------|
| A | [`skills` CLI (`npx`)](#option-a--skills-cli-npx) | Any agent, one-liner install, pick skills on demand | ✅ via tag URL |
| B | Git Clone + manual copy | Local development / hacking | ✅ via commit |
| C | GitHub Releases `.zip` | CI / production, fixed versions | ✅ via release tag |

#### Option A · `skills` CLI (npx)

```bash
# Install all skills (recommended)
npx skills add https://github.com/Unclecheng-li/AI_Animation

# Install a single skill
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/ppt-animation
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/flowchart
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/network-protocol-viz
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/dynamic-archify
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/scholar-notes
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/card-theater
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/video-shot-demos
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/stacked-data-cards
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/win11-ui-demos
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/swiss-shot-demos
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/ui2v-motions
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/code-mv-render
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/lemo-opuscar
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/opus-video-skills
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/hyperframes
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/video-qa-frameproof
npx skills add https://github.com/Unclecheng-li/AI_Animation/tree/main/skills/nozomi-stage
```

> **Installs the latest `main` by default.** The CLI reads each skill's latest `SKILL.md` straight from the source tree.

#### Option B · Git Clone

```bash
git clone https://github.com/Unclecheng-li/AI_Animation.git
# Copy skills/<skill-name> into your agent's skills directory
```

#### Option C · GitHub Releases

Grab a `.zip` from the [Releases page](https://github.com/Unclecheng-li/AI_Animation/releases), unzip, and copy to your agent's skills directory.

### Compatibility

| Agent / Runtime | Skill directory | Status |
|---|---|---|
| **WorkBuddy** | `~/.workbuddy/skills/<name>/` | ✅ Tested |
| **Claude Code** | `.claude/skills/<name>/` | ✅ Compatible |
| **Cursor** | `.agents/skills/<name>/` | ✅ Compatible |
| **Codex CLI** | `.codex/skills/<name>/` | ✅ Compatible |
| **Gemini CLI** | extension manifest | ✅ Compatible |

> The `SKILL.md` format is agent-agnostic — if your agent supports the Skills spec, just copy the folder into the right directory.

### Quick Start

After installing, simply tell your AI agent:

```
Make a ppt-animation presentation about the "HTTP protocol", dark-tech theme, 5 pages
```

```
Use flowchart to demonstrate how LSTM works
```

```
Use network-protocol-viz to visualize the TCP three-way handshake
```

```
Use dynamic-archify to draw a microservice architecture diagram with flowing animations
```

```
Turn the above into scholar notes, Style A
```

```
Use card-theater to demonstrate IPsec data flow, with mode switching (transport mode / tunnel mode)
```

```
Use video-shot-demos to turn this video's voiceover script into per-shot demo animations, one HTML per shot, output to demo/
```

```
Use phone-ui-demos to turn this App's features into a phone-recording-style demo animation — show me the storyboard first
```

```
Use stacked-data-cards to turn these three arguments into a stacked data-card animation, 25 seconds total, orange-red theme, deck slides out at the end
```

```
Use win11-ui-demos to turn this Windows tutorial's operations into cursor-driven simulation animations — show me the storyboard first
```

```
Use swiss-shot-demos to turn this video's voiceover script into demo animations: Swiss style, chart-first — show me the chart-selection storyboard first
```

```
Pick 2-3 ui2v-motions packages suited to a "three-way comparison" and show me; then wire the chosen one onto my demo page's cue axis
```

```
Use nozomi-stage to extend the Nozomi stage with 2 new beats for chapter 4 — read HANDOFF sections 2, 3 and 5 plus all specs in 02 first, keep the IP-stage-first ratio, and show me the storyboard before coding
```

### Directory Structure

```text
ai-animation-skills/
├── skills/
│   ├── SKILL_TEMPLATE.md        ← Standard template for new skills
│   ├── ppt-animation/
│   │   ├── SKILL.md             ← Agent instructions (core)
│   │   ├── README.md            ← Human-readable docs
│   │   ├── references/          ← Prompt references
│   │   └── assets/              ← Template HTML files
│   ├── flowchart/
│   │   ├── SKILL.md
│   │   ├── README.md
│   │   ├── references/
│   │   └── assets/
│   ├── network-protocol-viz/
│   │   ├── SKILL.md
│   │   ├── README.md
│   │   ├── references/
│   │   └── assets/
│   ├── dynamic-archify/
│   │   ├── SKILL.md
│   │   ├── README.md
│   │   ├── renderers/           ← 5 diagram renderers
│   │   ├── schemas/             ← JSON Schema validation
│   │   ├── examples/            ← Example JSON
│   │   └── assets/              ← Templates + GIF export libs
│   ├── scholar-notes/
│       ├── SKILL.md
│       ├── README.md
│       ├── assets/              ← Style A + Style B templates
│       ├── references/          ← Layout lib + component handbook + checklist
│       └── examples/            ← Style A/B examples (8)
│   ├── card-theater/
│       ├── SKILL.md
│       ├── README.md
│       ├── assets/              ← 5 template HTMLs
│       └── references/          ← Prompt references
│   ├── video-shot-demos/
│       ├── SKILL.md             ← Workflow + delivery checklist
│       ├── README.md
│       ├── references/          ← Player/camera/SFX/style-library/character specs
│       ├── assets/              ← Starter skeleton template.html
│       │   └── examples/        ← Two production sets (glm 29 shots + doubao 11 shots, each with character sprites & icons)
│       └── scripts/             ← Headless screenshot QA tool
│   ├── phone-ui-demos/
│       ├── SKILL.md             ← Storyboard-confirmation workflow + checklist
│       ├── README.md
│       ├── references/          ← Player/phone-stage/bg-captions/system-components specs
│       └── assets/              ← Starter skeleton + kexue 8-shot production example
│   ├── stacked-data-cards/
│       ├── SKILL.md             ← Three-state card mechanics + timeline rules + generation spec
│       ├── README.md
│       ├── references/          ← Prompt references + component handbook
│       └── assets/              ← Starter skeleton template.html + 2 production examples (orange/blue)
│   ├── win11-ui-demos/
│       ├── SKILL.md             ← Cursor-performance philosophy + cp workflow
│       ├── README.md
│       ├── references/          ← win11-kit specs / simulation-patterns playbook
│       └── assets/              ← Simulation-kit template + 21-shot example + previews
│   ├── swiss-shot-demos/
│       ├── SKILL.md             ← chart-first philosophy + cp workflow
│       ├── README.md
│       ├── references/          ← swiss-system tokens / chart-vocabulary / production-spec
│       └── assets/              ← Swiss starter template + 68-shot example + previews
│   ├── ui2v-motions/
│       ├── SKILL.md             ← pick→integrate recipe + hard constraints
│       ├── README.md / _先看这里.md (mirror guide)
│       ├── 01_动效库/itelmn/    ← 1,262 motion packages (641MB full mirror)
│       ├── 02 CLI & docs / 03 indexes / 04 preview / 05 crawl logs
│       └── assets-preview/      ← frame captures
│   ├── code-mv-render/
│       ├── SKILL.md             ← pick workflow + shared principles + reusable parts + red lines
│       ├── README.md
│       ├── references/          ← upstream MV / motion / engine / Opus workflows / CVE case
│       ├── templates/           ← MV engine / transitions / export / still QA
│       ├── examples/            ← 90-second CVE data documentary
│       └── assets/preview/      ← upstream and self-built frame captures
│   ├── lemo-opuscar/
│       ├── SKILL.md / README.md ← 59-style selection + upstream install + customization
│       ├── references/          ← style index / custom-style guide
│       └── assets/preview/      ← upstream art and stills (LemoLab / CC BY 4.0)
│   ├── opus-video-skills/
│       ├── SKILL.md / README.md ← painted videos + kinetic reels
│       ├── references/          ← deterministic production and QA contract
│       └── assets/preview/      ← two upstream contact sheets
│   ├── hyperframes/
│       ├── SKILL.md / README.md ← HTML → MP4 infrastructure
│       ├── references/          ← composition / CLI / rendering contract
│       └── assets/preview/      ← Studio and data-video previews
│   ├── video-qa-frameproof/
│       ├── SKILL.md / README.md ← final-video scan / repair / baseline workflow
│       ├── references/          ← file & source-aware scans / revision gates
│       └── assets/preview/      ← Studio and source-mapping previews
│   ├── nozomi-stage/
│       ├── SKILL.md / README.md ← Nozomi IP stage: seven red lines + expert review workflow + 81-beat index + 110 screenshots
│       ├── 00_AI接手总指南_HANDOFF.md + 00b_本期项目档案_61场DVWA实测.md ← reusable guide + per-episode archive
│       ├── 01_正式演出舞台/      ← 40 + 41 beats, embedded simulation engine (13 + 11 shots), archived demos
│       ├── 02_设计规范与专家调研/ ← 11 design specs and expert research docs
│       ├── 03_共享素材与离线UI图标库/ ← sprite rig / AI icons / pastel SVG / offline Lucide
│       ├── 04_关联核心脚本副本/  ← voiceover transcript + shot & asset call sheet
│       └── 05_截图预览/          ← 110 per-beat / per-shot screenshots
├── web_animation/               ← Original example HTML (historical archive)
├── UI/                          ← UI design reference images
├── prompt.md                    ← Prompt template collection
├── package.json
├── CONTRIBUTING.md
└── README.md
```

### Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). New animation skills are welcome!

### License

MIT — for educational use only.
