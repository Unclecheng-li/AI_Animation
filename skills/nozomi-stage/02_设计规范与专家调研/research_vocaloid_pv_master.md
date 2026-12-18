# Master Director Brief: Vocaloid PV Visual Language for Long-Form HTML Anime Explainers

**Prepared by:** Vocaloid MV/PV Visual Director (ボカロMV 映像制作ディレクター)  
**Target Project:** Anti-AI-Slop HTML Anime Explainer Stage — Bilibili AI × Cybersecurity Creator  
**Mascot & Identity:** Tachibana Nozomi (橘ノゾミ — Blue Archive, Highlander Railroad Academy CCC)  
**Format Constraint:** Long-form technical explainer (up to 40 minutes of screen-recorded/rendered video), requiring both **instant visual magnetism** and **zero-fatigue readability**.

---

## 1. Director's Manifesto: Why Vocaloid PV Craft Kills "AI Slop"

Typical AI-generated web presentations ("AI slop") share the same dead giveaways: dark navy/purple gradients, blurry glassmorphism cards, uniform `ease-in-out` floating animations, symmetrical 3-column icon grids, and glowing cyan borders with zero graphic tension.

Top-tier Japanese Vocaloid PVs (*Lagtrain*, *Override*, *Mesmerizer*, OTOIRO/DECO\*27, Kanaria, PinocchioP, Aise Manami, Shun, Ryusee) operate on the exact opposite philosophy — **Graphic Poster Cinema**:

1. **The "Poster-First" Rule (静止画としての強度):** Every beat, if paused on any random frame, must hold together as a striking Japanese editorial graphic poster—anchored by asymmetry, crisp ink contrast, and deliberate negative space (*Ma* / 間).
2. **Typography as Architecture & Actor (文字の造形化):** Text is never a passive subtitle stuck in a generic card. Display type behaves like stage architecture—bleeding off-frame, slicing behind the character, inverting color blocks, and contrasting vertical Japanese accents against horizontal technical telemetry.
3. **Hard Graphic Edges Over Muddy Blur:** Replace generic soft `box-shadow` glows with razor-sharp vector borders (`2px–3px solid`), offset hard ink shadows (`6px 6px 0`), screentone halftones, and flat 2-to-3-color discipline (70:25:5 rule).
4. **Sharp Velocity-Graph Easing (緩急とメリハリ):** Never use default linear or mushy `ease-in-out`. Move fast with sharp acceleration/braking ("スッ…パンッ！"), occasional elastic overshoot, and intentional low-FPS `steps()` crunchiness—then **hold dead still** so the viewer absorbs the frame.

### The Tachibana Nozomi × Vocaloid Synergy
Nozomi's canonical character design creates an extraordinary, zero-force thematic lock with the most iconic Vocaloid PVs in internet history:
- **Character Visual DNA:** Emerald/mint-lime twin-tail hair, golden-yellow eyes, dark navy/white Highlander Railroad Academy conductor uniform, cheeky "Shupogaki" (シュポガキ) railway executive demeanor.
- **Direct PV Lineage:**
  - **『ラグトレイン (Lagtrain)』** → Railroad tracks, utility poles, monochrome/muted architectural drafting ground + single vivid accent color, parallax train-window scrolling, limited-frame rhythmic character bounce.
  - **『オーバーライド (Override)』** → Literally themed on *programming overrides*, retro OS error/dispatch popups, warning stripes, cynical tech truths delivered with snappy pop rhythm.
  - **OTOIRO / Kanaria / Studio Shaft** → Razor-sharp kinetic typography, widescreen letterbox cut-ins, strategic negative-positive color inversions, and graphic silhouette echoes.

---

## 2. Case-Study Autopsy: Iconic Vocaloid PVs & What to Steal

| Reference PV / Creator | Signature Visual Technique | How We Translate It to Our Cybersecurity Explainer |
| :--- | :--- | :--- |
| **『ラグトレイン (Lagtrain)』**<br>Inabakumori / Nukunuku Nigirimeshi | Monochrome gray/paper world + 1 vivid focal accent; rhythmic 2–4 frame *pyoko-pyoko* bounce; passing railroad poles & train-window parallax; deadpan calm vs. underlying tension. | **Base Stage Mode:** Light drafting-paper / monochrome station aesthetic so Nozomi's emerald hair & yellow eyes pop instantly. Slow ambient utility-pole/rail-line parallax during transitions; subtle stepped character bounce on emphasis beats. |
| **『オーバーライド (Override)』**<br>Yoshida Yasei / Shishia | Programming "override" theme; retro OS popups & warning dialogs; snappy left-right/vertical *tatenori* isolation bounce; sharp red/black warning accents breaking a pop layout. | **Cyber/Exploit UI Motifs:** Instead of generic futuristic HUDs, render vulnerability findings, payloads, and AI benchmark logs as crisp **Railroad Dispatch / Retro OS Override Popups** with tactile window chrome and diagonal hazard stripes. |
| **『メズマライザー (Mesmerizer)』**<br>Satsuki / channel | Multi-part cutout articulation; sudden visual tone-flip from cheerful pastel pop to stark high-contrast tension (the "smile hiding an SOS" duality). | **State-Flip Storytelling:** Start a benchmark scene in bright, playful Highlander pop mode ("AI seems harmless..."), then trigger a crisp **1.5s Alert Cut-In** (dark ink + vermilion accent) the instant an AI model chains a real RCE vulnerability. |
| **DECO\*27 / OTOIRO**<br>(`ヴァンパイア`, `アニマル`, etc.) | Text as a living co-star; strict Z-axis layering (BG graphic → monumental text → character → FG accent tag); beat-locked kinetic wipes; bold color scripting across sections. | **3-Layer Depth Sandwich:** Sandwich Nozomi's 2D sprite *in front of* oversized architectural background keywords (e.g. `SQLi` / `0-DAY`) and *behind* crisp foreground accent ribbons/captions. |
| **ピノキオピー (PinocchioP)**<br>(`神っぽいな`, `転生林檎`) | Satirical collage energy; sticker/stamp/tape annotations; deadpan parenthetical commentary; high-character-personality visual gags. | **Nozomi Commentary Layer:** Small rotated rubber-stamp verdicts (`PASS`, `PWNED`, `幻覚/HALLUCINATION`), masking-tape pinned evidence notes, and deadpan vertical side-quips that give the explainer human Bilibili charm. |
| **Kanaria (`KING`) / Shun / Aise Manami** | *Hikizan no Bigaku* (引き算の美学 — aesthetics of subtraction); 2-color starkness + 1 surgical accent; extreme jump-ratio typography; whip-sharp velocity curves. | **Chapter Title Cards & Verdict Screens:** Strip the screen down to 2 colors + 1 accent with massive cropped typography and a stark silhouette/rim-light Nozomi pose for instant visual breathing room between dense technical segments. |

---

## 3. Concrete HTML / CSS / SVG / Canvas Implementation Playbook

### 3.1 Color Architecture: The 70:25:5 Highlander PV System
Avoid dark-mode-everywhere fatigue. Anchor **80% of the 40-minute runtime** in high-legibility **Daylight Drafting Paper Mode**, saving **Negative-Positive Inversion Mode** for dramatic 1–3 second impact beats and chapter cards.

```css
:root {
  /* 70% Base Ground (Lagtrain / Editorial Print Paper — Anti-Eye-Fatigue) */
  --pv-paper: #F3F4EE;          /* Warm railway ticket / risograph off-white */
  --pv-paper-grid: #E3E6DC;     /* Crisp 1px blueprint/drafting grid lines */
  --pv-surface: #FFFFFF;        /* Pure white for manga panels & code cards */

  /* 25% Structural Ink (High-Contrast Graphic Anchor) */
  --pv-ink: #141923;            /* Deep Highlander navy-black (never muddy #333) */
  --pv-ink-muted: #556070;      /* Secondary telemetry / captions */

  /* 5% Surgical Accents (Nozomi Palette + Railway Signal Logic) */
  --nozomi-emerald: #1FD68B;    /* Primary signature: Nozomi hair / Pass / Safe */
  --nozomi-gold: #F5B800;       /* Secondary highlight: Nozomi eyes / Caution / Highlight */
  --signal-crimson: #F22E4E;    /* Danger / Exploit Confirmed / RCE / Override */

  /* Japanese Velocity-Graph Easing Tokens (No generic ease-in-out!) */
  --ease-pv-snap: cubic-bezier(0.16, 1, 0.3, 1);        /* Sharp launch, instant brake */
  --ease-pv-overshoot: cubic-bezier(0.34, 1.56, 0.64, 1); /* Elastic graphic punch */
  --ease-pv-whip: cubic-bezier(0.85, 0, 0.15, 1);       /* High-velocity cut-in / wipe */
  --ease-pv-crunch: steps(3, end);                      /* Limited-FPS anime texture */
}

/* Negative-Positive Inversion Mode (ネガポジ反転) — Use ONLY for 1.5s–3s Impact Beats! */
.stage[data-polarity="inverted"] {
  --pv-paper: #11151E;
  --pv-paper-grid: #222A3A;
  --pv-surface: #181E2B;
  --pv-ink: #F3F4EE;
  --nozomi-emerald: #2EFFA6;
}
```

---

### 3.2 Kinetic Typography (キネティックタイポグラフィ)

#### Technique A: Architectural Monumental Type & Z-Axis Character Sandwich
Place massive, ultra-bold display keywords bleeding off the viewport edge *behind* Nozomi's sprite (`z-index: 10`), while placing a sharp foreground highlight tag or speech ribbon *in front* of her lower frame (`z-index: 30`).

```css
.bg-monument-type {
  position: absolute;
  z-index: 10;
  font-family: 'Noto Sans SC', 'Inter', 'Impact', sans-serif;
  font-weight: 900;
  font-size: clamp(7rem, 18vw, 17rem);
  line-height: 0.85;
  letter-spacing: -0.04em;
  color: transparent;
  -webkit-text-stroke: 2px rgba(20, 25, 35, 0.14); /* Architectural wireframe look */
  user-select: none;
  pointer-events: none;
  transform: rotate(-4deg) translateX(-2%);
  white-space: nowrap;
}

/* Solid filled variant for dramatic chapter cards */
.bg-monument-type--solid {
  color: rgba(20, 25, 35, 0.06);
  -webkit-text-stroke: 0;
}

.nozomi-layer { position: relative; z-index: 20; }
.fg-ribbon-layer { position: absolute; z-index: 30; }
```

#### Technique B: Highlight Inversion Block & Clip-Path Wipe (帯反転ワイプ)
Signature DECO\*27 / Aise Manami move: instead of fading text in softly, snap-wipe a solid ink highlight bar across the keyword with inverted paper-colored text.

```css
.pv-invert-tag {
  display: inline-block;
  padding: 0.12em 0.45em;
  background: var(--pv-ink);
  color: var(--pv-paper);
  font-weight: 900;
  clip-path: inset(0 100% 0 0);
  animation: pv-wipe-in 340ms var(--ease-pv-snap) forwards;
}

.pv-invert-tag--alert {
  background: var(--signal-crimson);
  color: #FFFFFF;
}

@keyframes pv-wipe-in {
  from { clip-path: inset(0 100% 0 0); transform: translateX(-12px); }
  to   { clip-path: inset(0 0 0 0);    transform: translateX(0); }
}
```

#### Technique C: Vertical Japanese-Style Accent Captions (縦書きアクセント) + Technical Telemetry
Pair a crisp vertical caption rail along the left or right viewport margin (`writing-mode: vertical-rl`) with horizontal monospace coordinates/CVE metadata. This instantly delivers Japanese anime OP / Vocaloid PV graphic sophistication without cluttering the horizontal reading zone.

```css
.pv-vertical-rail {
  writing-mode: vertical-rl;
  text-orientation: upright; /* Keeps CJK crisp; use 'mixed' if Latin words appear */
  font-weight: 800;
  font-size: 0.95rem;
  letter-spacing: 0.22em;
  color: var(--pv-ink);
  border-left: 2px solid var(--pv-ink);
  padding-left: 8px;
  display: flex;
  align-items: center;
  gap: 12px;
}

/* Extreme Jump-Ratio (ジャンプ率) inside a headline */
.pv-jump-ratio .big-word { font-size: 3.6rem; font-weight: 900; letter-spacing: -0.03em; }
.pv-jump-ratio .small-particle { font-size: 1.15rem; font-weight: 700; vertical-align: 0.35em; opacity: 0.8; }
```

#### Technique D: Staggered Split-Word Rhythmic Pop (文字バラし出現)
Split headline words or key phrases into `<span style="--i: 0">...</span>` elements so they punch in sequentially over 300–450ms (35–55ms per token) with crisp overshoot, then lock completely still.

```css
.pv-pop-word {
  display: inline-block;
  opacity: 0;
  transform: translateY(28px) scale(0.88);
  animation: pv-word-pop 380ms var(--ease-pv-overshoot) calc(var(--i) * 48ms) forwards;
}

@keyframes pv-word-pop {
  0%   { opacity: 0; transform: translateY(28px) scale(0.88); }
  100% { opacity: 1; transform: translateY(0) scale(1); }
}
```

---

### 3.3 Framing, Manga Panels & Graphic Motifs

#### Technique E: Widescreen Letterbox Cut-Ins (シネマスコープ・レターボックス)
Dynamically slide top and bottom solid ink bars (`height: 0` → `9vh`) when entering a critical reveal, exploit verdict, or Nozomi punchline. Inside the top/bottom bars, place ultra-crisp scrolling ticker telemetry (`LINE 04 // TARGET: CVE-2025-XXXX // HIGHLANDER CCC AUDIT`).

```css
.letterbox-bar {
  position: fixed;
  left: 0; right: 0;
  height: 0;
  background: var(--pv-ink);
  color: var(--pv-paper);
  z-index: 90;
  overflow: hidden;
  transition: height 360ms var(--ease-pv-whip);
  display: flex;
  align-items: center;
  padding: 0 24px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.78rem;
  letter-spacing: 0.14em;
}
.letterbox-bar--top { top: 0; }
.letterbox-bar--bottom { bottom: 0; }
.stage.is-cutin .letterbox-bar { height: 7.5vh; }
```

#### Technique F: Asymmetric Manga Panel Frames (コマ割り) + Screentone Halftones
Replace rounded glass cards with razor-sharp manga panels featuring `2.5px` ink borders, `6px 6px 0` hard offset shadows, optional diagonal corner chamfers (`clip-path: polygon(...)`), and SVG screentone dot patterns.

```css
.manga-panel {
  position: relative;
  background: var(--pv-surface);
  border: 2.5px solid var(--pv-ink);
  box-shadow: 6px 6px 0 var(--pv-ink);
  border-radius: 0; /* Sharp print-editorial precision */
}

/* Highlander Railroad / Override Caution Stripe Accent */
.hazard-tape {
  height: 12px;
  background: repeating-linear-gradient(
    -45deg,
    var(--pv-ink) 0px,
    var(--pv-ink) 10px,
    var(--nozomi-gold) 10px,
    var(--nozomi-gold) 20px
  );
}

/* Pure CSS Screentone Dot Texture Overlay (Zero Image Bloat) */
.screentone-bg {
  background-image: radial-gradient(rgba(20, 25, 35, 0.12) 1.25px, transparent 1.25px);
  background-size: 10px 10px;
}
```

#### Technique G: Retro OS / Override Popup & Rubber Stamp Verdict Badges
Channel *Override* + *PinocchioP*: render critical alerts or AI failure modes as crisp retro-system dialog boxes with tactile titlebars and angled SVG rubber stamps that slam down (`scale(2.2) → scale(1)`) on reveal.

```css
.override-window {
  background: var(--pv-surface);
  border: 2.5px solid var(--pv-ink);
  box-shadow: 8px 8px 0 var(--nozomi-emerald);
}
.override-window__bar {
  background: var(--pv-ink);
  color: var(--pv-paper);
  padding: 6px 12px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.8rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.pv-stamp {
  display: inline-block;
  border: 3px solid var(--signal-crimson);
  color: var(--signal-crimson);
  font-weight: 900;
  padding: 4px 14px;
  letter-spacing: 0.12em;
  transform: rotate(-8deg) scale(2.1);
  opacity: 0;
  animation: pv-stamp-slam 260ms var(--ease-pv-snap) forwards;
}

@keyframes pv-stamp-slam {
  0%   { opacity: 0; transform: rotate(-14deg) scale(2.1); }
  75%  { opacity: 1; transform: rotate(-7deg) scale(0.95); }
  100% { opacity: 1; transform: rotate(-8deg) scale(1); }
}
```

---

### 3.4 Character × Graphic Interplay (Making a 2D Nozomi Sprite Feel Ultra-Alive)

Even with **only 1 to 5 static PNG expressions** (smug, shocked, explaining, smug-pointing, deadpan), Vocaloid PV compositing makes a 2D sprite feel as alive as full cel animation:

1. **Two-State Rhythmic Sprite Motion (Lagtrain / Override Bounce):**
   - **Idle / Reading Mode:** Ultra-gentle breathing (`scaleY(1) → scaleY(1.015)` over `3.2s` from `transform-origin: bottom center`) so she feels present without distracting from dense cybersecurity logs.
   - **Active Emphasis / Speech Beat:** Trigger a one-shot squash-and-stretch hop (`320ms`) or limited-FPS 2-step head-bob (`steps(2, end)`) whenever the presenter switches slides, lands a joke, or triggers a verdict.
2. **Graphic Silhouette / Rim-Light Double Echo (Kanaria / OTOIRO Impact Cut):**
   - Clone Nozomi's sprite behind herself using CSS `filter` (or an SVG mask): turn the back clone into a solid flat emerald or crimson silhouette offset by `10px 6px`, snapping in on punchlines or exploit reveals!
   ```css
   .nozomi-echo {
     position: absolute;
     inset: 0;
     z-index: -1;
     filter: brightness(0) saturate(100%) invert(71%) sepia(56%) saturate(585%) hue-rotate(102deg) brightness(95%) contrast(94%); /* Solid Emerald Silhouette */
     transform: translate(12px, 6px);
     opacity: 0.85;
     transition: transform 280ms var(--ease-pv-overshoot), opacity 200ms ease;
   }
   ```
3. **Frame-Breakage Composition (枠はみ出し):**
   - Place Nozomi inside an anchored manga panel or conductor-window frame, but let her **hat, twin-tails, or pointing hand break outside the top/side border** (`overflow: visible` on the character wrapper while the backdrop inside the panel stays clipped). This creates instant 2.5D depth.
4. **Railroad Parallax Backdrop (Lagtrain Window Effect):**
   - Use a lightweight SVG/Canvas layer behind the main content with 3 depth planes:
     - Plane 0 (0.15x): Faint drafting grid + distant station horizon line.
     - Plane 1 (0.45x): Periodic minimalist utility poles / railway catenary silhouettes drifting slowly horizontally (or bursting fast for `450ms` during chapter transitions, then decelerating smoothly to a near-stop!).
     - Plane 2 (1.0x): Main editorial content + Nozomi sprite.
5. **Single-Container Camera Punch-In (ダイナミック・カメラワーク):**
   - Wrap the entire 16:9 stage in `.stage-camera`. When delivering a sharp reveal or Nozomi reaction, apply `transform: scale(1.12) translate(-3%, 2%)` with `transition: transform 420ms var(--ease-pv-snap)` — giving cinematic anime camera direction with zero layout reflow.

---

## 4. CRITICAL TRADE-OFF GUIDE: The 80/20 Restraint Rule for 40-Minute Explainers

A 3-minute 180 BPM Vocaloid MV is engineered for sensory overload and repeat re-watches. A **40-minute Bilibili AI × Cybersecurity video** is engineered for **sustained intellectual comprehension + delightful rhythm**. If your HTML stage strobes like *Mesmerizer* or shakes nonstop like a VOCAROCK chorus, viewers will close the tab within 90 seconds.

### The 80/20 Restraint Rule
- **80% of Screen Time — "Editorial Station Mode" (Calm, High-Contrast, Crisp):**
  - Clean light drafting-paper ground (`#F3F4EE`), sharp manga-panel layout, legible horizontal code/metrics, subtle vertical Japanese accent rail, Nozomi softly breathing in her anchored frame. **Zero background flicker, zero continuous text bounce, zero rapid scrolling behind code.**
- **20% of Screen Time — "Vocaloid PV Punctuation Beats" (0.3s–3.0s Bursts):**
  - Fire high-energy PV craft **exclusively at structural inflection points**:
    1. Chapter / Section Transitions (450ms speedline burst + letterbox wipe + monumental chapter title).
    2. Key Metric / Leaderboard Reveals (staggered split-word pop + hard ink bar fill).
    3. Vulnerability / Exploit Confirmed Moments (1.5s–2.5s negative-positive color inversion + rubber stamp slam + Nozomi silhouette echo + camera punch-in).
    4. Nozomi Snarky Punchlines (quick `steps(2)` hop + speech-tag wipe).

### Exact DO vs. AVOID Engineering Guardrails

| Visual Dimension | DO (Use This for High-Craft Impact) | AVOID (Causes Fatigue / Destroys Comprehension) |
| :--- | :--- | :--- |
| **Motion Duty Cycle** | Animate entrances in **250–450ms** with `--ease-pv-snap` / `--ease-pv-overshoot`, then **hold 100% static** while the viewer reads. | Continuous bouncing text, infinite floating cards, or looping wiggle on explanatory paragraphs/code. |
| **Color Inversion (ネガポジ反転)** | Use a **single crisp state flip** (light → dark ink) held steadily for 1.5–4s on major verdicts or chapter cards. | Rapid strobing, flashing frames > 1 Hz, or inverting colors on every spoken sentence (photosensitive hazard + headache). |
| **Glitch & RGB Chromatic Split** | Trigger a **150–240ms one-shot RGB slice** strictly on a scene transition or `"EXPLOIT SUCCEEDED"` alert badge. | Permanent chromatic aberration or CRT scanlines over code snippets, terminal logs, or vulnerability tables. |
| **Parallax & Speedlines** | Keep ambient railroad parallax **ultra-slow (15–30px/s)** or paused during dense reading; burst to high speed **only during 400ms transitions**. | Fast-scrolling backgrounds directly behind small body text (triggers motion sickness & kills video bitrate compression on Bilibili!). |
| **Typography Orientation** | Use vertical Japanese-style (`vertical-rl`) and angled (`-4deg`) text strictly for **margin rails, badges, chapter stamps, and faint architectural BG type**. | Making the viewer tilt their head to read actual technical explanations, CVE numbers, or benchmark data. |
| **Video Compression Safety (Bilibili 1080p/4K)** | Favor **flat vector solids, crisp edges, and sparse geometric motifs** — they compress cleanly at crisp Bilibili bitrates! | Full-screen high-frequency film grain, heavy snow/particle noise, or rapid full-screen confetti (turns into muddy macroblocking artifacts). |

---

## 5. Top 8 Concrete Vocaloid PV Motifs for Our Nozomi HTML Stage

1. **70:25:5 Daylight Drafting-Paper Palette + Tactical Polarity Flip** (`Lagtrain` × `Kanaria`): Warm off-white `#F3F4EE` blueprint grid, deep navy ink `#141923`, surgical Nozomi emerald `#1FD68B` / gold `#F5B800` / signal crimson `#F22E4E`, with one-shot dark-ink inversion strictly for exploit/chapter beats.
2. **Z-Axis Monumental Background Typography Sandwich** (`OTOIRO / DECO*27`): Oversized wireframe/low-opacity display keywords (`0-DAY`, `RCE`, `BENCHMARK`) bleeding off-frame *behind* Nozomi, paired with foreground wipe-in accent tags *in front*.
3. **Vertical Editorial Margin Rail + Monospace Telemetry** (`Japanese Poster / Anime OP`): Fixed left/right `writing-mode: vertical-rl` chapter/status rail paired with crisp horizontal railroad-dispatch coordinates & CVE tags.
4. **Asymmetric Manga Panel Grid with Hard Offset Shadows** (`PinocchioP / Print Zine`): Zero blurry glassmorphism—use `2.5px solid` ink borders, `6px 6px 0` hard shadows, CSS screentone dots, and Highlander yellow-black hazard tape dividers.
5. **Widescreen Letterbox Cut-In System** (`Studio Shaft / Vocaloid Verdict`): Smoothly animated `0 → 7.5vh` top/bottom cinema bars with live telemetry ticker when transitioning into critical verdicts or dramatic commentary.
6. **Retro OS "Override" Alert Windows & Slamming Rubber Stamps** (`Override` × `PinocchioP`): Tactile dispatch/error dialog frames for AI findings + angled `PWNED` / `VERIFIED` / `HALLUCINATION` stamps that slam onto the canvas with `--ease-pv-snap`.
7. **2.5D Frame-Breaking Nozomi Sprite with Silhouette Echo & Stepped Hop** (`Lagtrain` × `Kanaria`): Let Nozomi break past her panel boundary, add a toggleable flat-emerald/crimson silhouette double-exposure behind her on impact beats, and pair gentle breathing idle with crisp `steps()` reaction hops.
8. **Velocity-Graph Kinetic Easing + Transition-Only Railroad Parallax** (`AE Speed Graph` × `Lagtrain`): Replace all generic transitions with `--ease-pv-snap` / `--ease-pv-overshoot` / `--ease-pv-whip`, and trigger passing utility-pole / speedline parallax strictly as 400ms momentum bursts between chapters.
