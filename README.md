# Hi, I'm SJLH 👋

I build **script-driven creative tooling** — the kind that turns "do it by hand 200 times" into
a pipeline. Mostly Windows + Python, mostly After Effects / Premiere / Illustrator, with one
obsession: **silent failures**, where every API call reports success and the output is wrong.

> 用脚本把「手动做两百遍」变成流水线。重点在 After Effects / Premiere / Illustrator 自动化，
> 以及那些「API 全部返回成功、画面却是错的」静默失败。

---

## 项目 / Projects

### 🎬 Motion & video automation

| Repo | What it does |
|---|---|
| [**ae-mg-animation-kit**](https://github.com/SJLH2004/ae-mg-animation-kit) | Script-drive After Effects to build a whole flat-graphics MG explainer: storyboard → per-shot comps → headless render → spec-compliant H.264. Ships **37 silent-failure pitfalls** and 6 runnable scripts. `Python · After Effects` |
| [**aftereffects-automation**](https://github.com/SJLH2004/aftereffects-automation) | Python ↔ After Effects 2023 bridge: inject JSX, return results as JSON, render headless with aerender, encode with ffmpeg — plus 15 pitfalls that explain every silent failure. `Python · After Effects` |
| [**heritage-infovis-mg-kit**](https://github.com/SJLH2004/heritage-infovis-mg-kit) | Heritage infographic poster → vector assets → scripted AE motion piece: PSD layer extraction, Illustrator trace, camera-driven exhibition-board animation (60–90 s), original score/foley mixing, delivery checks. `Python · AE + Illustrator` |
| [**ae-template-retrofit-kit**](https://github.com/SJLH2004/ae-template-retrofit-kit) | Retrofit an existing AE template (copy/images/timeline/grade) by config, then verify the render against spec. `Python · After Effects` |
| [**premiere-autocut**](https://github.com/SJLH2004/premiere-autocut) | Drive Premiere Pro from Python to build timelines from a shot list — with a self-built CEP bridge, proxy workflow, and Motion inspect/reset tools. `Python · Premiere` |
| [**video-score-composer**](https://github.com/SJLH2004/video-score-composer) | Compose an original score locked to the picture's motion. Synthesised from oscillators — no samples, no licensing risk. `Python · numpy` |

### 🖼 Vector & illustration

| Repo | What it does |
|---|---|
| [**illustrator-vector-kit**](https://github.com/SJLH2004/illustrator-vector-kit) | Turn a bitmap or a natural-language description into a natively editable Illustrator `.ai` file — real layers, paths, text frames. `Python · Illustrator` |
| [**psd-native-text-kit**](https://github.com/SJLH2004/psd-native-text-kit) | Turn bitmap text baked into a layered PSD into real, editable Photoshop text layers — created inside Photoshop itself, positions calibrated against the actual render. Optional whole-poster base mode, mixed-layer text erase (`keep_pixel`) and locked font sizes (`size_override`). `Python · Photoshop` |
| [**psd-layer-split-rebuild**](https://github.com/SJLH2004/psd-layer-split-rebuild) | Turn a flat illustration or poster into a layered PSD — one element per layer, native editable text — with the Live2D PSD methodology and Photoshop automation pitfalls. `Methodology · Photoshop` |
| [**poster-hybrid-kit**](https://github.com/SJLH2004/poster-hybrid-kit) | Hybrid infographic poster pipeline: HTML/CSS layout + vector graphics + native editable Photoshop text — one command produces a data-accurate A3 PSD. `Python · PS + Browser` |
| [**poster-vector-trace-kit**](https://github.com/SJLH2004/poster-vector-trace-kit) | Rebuild the geometric layout of a bitmap poster as clean editable vector line art at 1:1 (AI + SVG) via Illustrator's technical-drawing trace — OCR-guided text erase first, headless preview check after. `Python · Illustrator` |

### 🔍 Local-first tooling

| Repo | What it does |
|---|---|
| [**clip-search-kit**](https://github.com/SJLH2004/clip-search-kit) | Semantic search over a folder of video footage: find "that bowing shot" by describing it, with transcript search and a local web UI. `Python · whisper + CLIP` |
| [**local-text-offload**](https://github.com/SJLH2004/local-text-offload) | Offload mechanical batch text work to a local Ollama model — zero marginal cost, content never leaves the machine. `Node · Ollama` |
| [**windows-pc-doctor**](https://github.com/SJLH2004/windows-pc-doctor) | Evidence-first Windows triage and repair: read-only health sweep, driver-residue cleanup, update blocking, Store fixes. `PowerShell · Python` |

### 📐 Specs & standards

| Repo | What it does |
|---|---|
| [**cn-doc-delivery-spec**](https://github.com/SJLH2004/cn-doc-delivery-spec) | Delivery spec for Chinese formal documents: faithful to the source, format-preserving, third-person, editable artifacts. `Spec` |
| [**visual-style-spec**](https://github.com/SJLH2004/visual-style-spec) | An executable visual style guide: three picture styles, colour-grading instincts, palette rules, ticket/stamp poster conventions. `Spec` |
| [**red-ai-video-audit**](https://github.com/SJLH2004/red-ai-video-audit) | Compliance audit kit for AI short videos on Party-history / revolutionary themes: clause-by-clause verdict matrix, content red lines, P0/P1/P2 remediation list, and a stdlib AI-frame-ratio calculator. `Spec · Python` |

---

## What I care about

- **Evidence before action.** Read the full error message, not just the event ID. Rank causes by
  probability with the actual number attached.
- **Read-only first.** Any tool that touches a user's machine should start with queries and ask
  before it mutates anything.
- **Write down the silent failures.** A bug where the API says "success" and the picture is wrong
  costs hours; documenting the symptom → cause → fix once saves them forever.

## Toolbox

`Python` · `PowerShell` · `Node.js` · `After Effects / Premiere / Illustrator (ExtendScript)` ·
`ffmpeg` · `numpy / Pillow` · `whisper / CLIP` · `Ollama` · `GitHub Actions`

---

<sub>Most repos ship a self-test that runs without the proprietary app — if CI is green, the
non-GUI half is verified. Issues and PRs are welcome.</sub>
