<div align="center">

```
   ╔═══════════════════════════════════════════════════════════════╗
   ║                                                               ║
   ║    ░██████  ░██   ░██ ░██     ░██     ░██     ░██             ║
   ║   ░██   ░██ ░██   ░██ ░██     ░██     ░██     ░██             ║
   ║   ░██        ░██ ░██  ░██     ░██     ░██     ░██             ║
   ║   ░██  █████  ░████   ░██     ░██     ░██     ░██             ║
   ║   ░██     ██   ░██    ░██     ░██     ░██     ░██             ║
   ║   ░██    ░██   ░██    ░██     ░██     ░██     ░██             ║
   ║    ░██████    ░██     ░████████░████████░████████             ║
   ║                                                               ║
   ║          C R I C K E T   ·   3 D   ·   C O D E X              ║
   ║                                                               ║
   ╚═══════════════════════════════════════════════════════════════╝
```

### 🧪 The Codex experiment — same brief, different agent 🤖

*A cinematic browser gully-cricket sandbox, scaffolded by OpenAI Codex.*

<br>

[![Three.js](https://img.shields.io/badge/Three.js-r184-000000?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![cannon-es](https://img.shields.io/badge/cannon--es-0.20-FF6B35?style=for-the-badge&logo=javascript&logoColor=white)](https://pmndrs.github.io/cannon-es/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Built with Codex](https://img.shields.io/badge/Built_with-OpenAI_Codex-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/codex)

<br>

[**🧠 The Brief**](#-the-original-prompt) · [**📐 Physics Codex**](#-the-physics-codex) · [**🤖 Claude Twin**](https://github.com/Vasudev-Majhi/Gully-Cricket-3D) · [**🚀 Quick Start**](#-quick-start)

</div>

---

## 🎬 What Is This?

This repo is **one half of a dual-agent experiment**: the exact same creative brief (`PROMPT.md`) was handed to two different coding agents to compare how each one interprets a cinematic, atmospheric, physics-driven brief with locked constraints.

<div align="center">

| 🤖 Agent | 📂 Repo | 🏗️ Stage |
|:---:|:---|:---|
| **OpenAI Codex** | 🧪 **Gully-Cricket-3D-Codex** *(you are here)* | Scaffolded baseline + physics codex |
| **Claude Code** | 🏏 [Gully-Cricket-3D](https://github.com/Vasudev-Majhi/Gully-Cricket-3D) | Full cinematic build |

</div>

> Both repos start from identical `PROMPT.md`, identical `PHYSICS.md` constraints, and identical tech-stack locks. **What diverges is everything else.**

---

## 🌇 The Vision

A narrow Indian residential gully during **golden hour**. Two-story apartments. Laundry on the line. An aunty on the balcony, a stray dog napping, an uncle reading the newspaper. A parked Activa. The smell of dust and chai.

You are the batsman. Press <kbd>SPACE</kbd>, the ball is bowled. Press <kbd>S</kbd> for a sixer, <kbd>F</kbd> for a four. Hit the window — glass shatters, aunty screams, dog barks.

**Cinematic, not prototype-y.** Golden-hour HDRI, ACES tone mapping, subtle bloom. The mood is everything.

---

## 🎮 Controls (Per the Brief)

<div align="center">

| Key | Action | Outcome |
|:---:|:---|:---|
| <kbd>SPACE</kbd> | 🎯 Bowl the ball | Cricket ball arrives in ~1.2 s |
| <kbd>S</kbd> | 💥 Swing for a **SIXER** | High arc — aim for the window |
| <kbd>F</kbd> | 🚀 Swing for a **FOUR** | Flat, fast, low |
| <kbd>C</kbd> | 🎥 Cinematic orbit camera | Establishing shot of the gully |
| *miss / late* | 🥲 **MISTIMED** | Ball barely moves |

</div>

> 🔒 **Input model is locked.** S/F swing keys are intentional and tested — center-pivot swings only produce reliable variety through key choice, not timing. See `PHYSICS.md`.

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Vasudev-Majhi/Gully-Cricket-3D-Codex.git
cd Gully-Cricket-3D-Codex

# Install
npm install

# Run dev server
npm run dev
```

Then open `http://localhost:5173` and try not to break things on the first ball.

```bash
npm run build       # production bundle → dist/
npm run preview     # serve dist/ locally
```

---

## 🛠️ Tech Stack (LOCKED)

<div align="center">

```
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│   🎨  RENDERING       Three.js r170+                            │
│       ├─ WebGLRenderer · antialias · shadowMap                 │
│       ├─ outputColorSpace = SRGBColorSpace                     │
│       ├─ toneMapping = ACESFilmicToneMapping (exposure ≈ 1.0)  │
│       ├─ HDRI from /assets/hdri/sunset.hdr                     │
│       └─ EffectComposer + UnrealBloomPass (0.3 / 0.4 / 0.9)    │
│                                                                │
│   ⚙️   PHYSICS        cannon-es 0.20                            │
│       ├─ gravity (0, -9.82, 0)                                 │
│       ├─ ball: Sphere · mass 0.16 · restitution 0.6            │
│       ├─ bat: kinematic Box · pendulum swing on Z-axis         │
│       └─ window: static box with collide listener              │
│                                                                │
│   ⚡  TOOLING        Vite 8 · Vanilla JS · Tailwind CDN (HUD)   │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

</div>

> ❌ NO TypeScript · NO React · NO frameworks · NO ammo.js · NO mobile controls. Single innings, single `main.js`, single mission.

---

## 📐 The Physics Codex

This repo carries the **canonical physics document** — [`PHYSICS.md`](./PHYSICS.md) — which records every tuned value, every painful gotcha, and every "we tried that, here's why it doesn't work."

A taste of what's inside:

```js
// THE BALL
shape:        CANNON.Sphere(0.12)        // real radius 0.036, bumped for visibility
mass:         0.16 kg                    // real cricket ball
restitution:  0.6
launch:       pos (0, 1.0, -10)  vel (0, 6, 8)   // vy=6 is mandatory
                                                 // or ball hits ground before bat

// THE BAT
shape:        CANNON.Box(0.2, 0.85, 0.25)   // batDepth=0.25 to prevent tunneling
type:         KINEMATIC (mass 0)
rotation:     around Z-axis (NOT Y — that's a turnstile)
swing speed:  swingProgress += dt * 4    // full swing ~0.78s

// OUTCOMES (key-driven, not timing-driven)
SIXER  (S):   scale 1.00 → ~27 m/s @ 35° → 60–80 m carry, ~2.5s hang
FOUR   (F):   scale 0.55 → ~15 m/s flat   → 30–50 m
MISTIMED:    scale 0.15 → 3–5 m/s dribble
```

### 🧪 Critical Gotchas (read these before "fixing" anything)

| Gotcha | Why it bites |
|:---|:---|
| 🌀 **Rotating bat around Y** | Turnstile — bat spins on its own length, never sweeps the ball |
| 🎯 **Bat at x=0.3 vs ball at x=0** | Ball passes 0.25 m to the side, no collision, ever |
| 🪶 **batDepth = 0.04** | ~5 ms collision window → tunneling → ghost balls |
| 🪂 **vy too low** | Ball falls to ground before reaching the bat |
| 🔄 **+forward impulse** | Pushes ball INTO batsman, not toward field |
| 👁️ **Real-radius ball (0.036)** | Invisible at 10 m. Bump to 0.12. |

> 🧠 These were earned through testing. Preserve the ratios when you tune. Where `PROMPT.md` and `PHYSICS.md` disagree, **`PHYSICS.md` wins**.

---

## 📜 The Original Prompt

The exact creative brief handed to Codex lives in [`PROMPT.md`](./PROMPT.md). Highlights:

> *"A cinematic, visually polished first-person batting experience. The gully should feel ALIVE and Indian — two/three-story apartments, an aunty sprite on a balcony, a stray dog sleeping, a parked Activa scooter, an uncle reading a newspaper, a kid on a bicycle, laundry hanging between buildings. Golden hour lighting. Warm, nostalgic color grading."*

> *"Do NOT try to build everything in one shot. That produces broken code. Iterate feature by feature, committing after each success."*

The build rules for the agent — what to lock down, what to never deviate from — are in [`AGENTS.md`](./AGENTS.md).

---

## 📁 Project Layout

```
Gully-Cricket-3D-Codex/
├── 📜 index.html             # Entry point
├── 🎮 src/
│   ├── main.js               # Game scaffold
│   ├── counter.js            # (legacy Vite template)
│   └── style.css
├── 🎨 public/                # Static assets
├── 🎁 shared-assets/         # Cross-repo asset pool
├── 📋 AGENTS.md              # Codex agent build rules
├── 📐 PHYSICS.md             # ⭐ Tuned physics codex
├── 📜 PROMPT.md              # Original creative brief
├── 📦 package.json
└── 📖 README.md              # ← you are reading this
```

---

## 🤖 Why "Codex"?

This isn't just a name — it's a **two-meaning tag**:

1. 🧪 **Codex the agent** — OpenAI's coding agent that scaffolded this repo from the brief.
2. 📐 **Codex the document** — `PHYSICS.md`, the meticulously tuned reference of what works and what doesn't.

Both meanings matter. The agent built the structure; the document carries the hard-won knowledge that any future agent (or human!) needs to keep the game's feel intact.

---

## 🆚 Compare With the Twin

<div align="center">

### 👀 Diff the two implementations and watch two AI agents make different design calls

| | Codex Build *(here)* | Claude Build *(twin)* |
|---|:---:|:---:|
| 🔗 Repo | [Gully-Cricket-3D-Codex](https://github.com/Vasudev-Majhi/Gully-Cricket-3D-Codex) | [Gully-Cricket-3D](https://github.com/Vasudev-Majhi/Gully-Cricket-3D) |
| 📐 Carries `PHYSICS.md` | ✅ canonical reference | ❌ inherits from this repo |
| 📋 Agent rules file | `AGENTS.md` | `CLAUDE.md` |
| 🤖 Agent | OpenAI Codex | Anthropic Claude Code |

</div>

---

## 🎯 Roadmap (Codex variant)

- [x] Scaffolded Three.js + cannon-es + Vite setup
- [x] Physics codex (`PHYSICS.md`) finalized
- [x] Build rules (`AGENTS.md`) locked
- [ ] First-person batting scene
- [ ] Cinematic gully assembly
- [ ] Shattering window + NPC reactions
- [ ] Three-camera system (FP / chase / orbit)

---

## 🙏 Credits

- 🏏 Brief & physics tuning: **Vasudev Majhi**
- 🤖 Scaffolding agent: **OpenAI Codex**
- 🌅 HDRI: golden-hour outdoor capture
- 🛺 Vibes: every Indian gully at 6 PM

---

<div align="center">

### 🧪 Same prompt. Different agent. Same gully.

*Built by Codex. Tuned by the codex.*

[![Star this repo](https://img.shields.io/github/stars/Vasudev-Majhi/Gully-Cricket-3D-Codex?style=social)](https://github.com/Vasudev-Majhi/Gully-Cricket-3D-Codex)
[![See the Claude twin](https://img.shields.io/badge/Sister_repo-Gully--Cricket--3D-D97757?style=flat-square)](https://github.com/Vasudev-Majhi/Gully-Cricket-3D)

</div>
