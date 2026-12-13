<div align="center">
  <img src="assets/banner.jpg" alt="Calliope Press — Mousai Atelier 05" width="100%">
</div>

<h1 align="center">Calliope Press · Content Studio</h1>

<p align="center"><b>Turn one idea into publishable content — without the AI aftertaste and without inventing a single personal story.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/calliope-press"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-calliope--press-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=calliope-press"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=calliope-press">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=calliope-press">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=calliope-press) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=calliope-press"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=calliope-press"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=calliope-press"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Calliope Press is a standalone Agent Skill for the complete text-content pipeline: topic selection, research, outline, draft, structural edit, de-AI polish, and platform-specific adaptation. Every stage has a checkable completion condition.

- Topic options: three or four genuinely different angles with titles, outlines, trade-offs, and workload.
- Research notes that save sources, dates, summaries, and usable passages while you work.
- An outline with one promise, one tension, and three to five beats; every beat has evidence or is marked as opinion.
- A three-pass de-AI edit that handles facts, rhythm, and point of view without changing meaning.
- One source adapted separately for each platform — not the same text pasted five times.

## Who it is for

**Good fit:** Content creators, independent media operators, product and marketing people, and experts who need to turn specialist knowledge into readable articles.

**Not a fit:** Academic papers and literature reviews, pure visual layout and poster design, ad buying and technical SEO audits, or work that requires inventing interviews or customer cases.

## What you get

- A brief with audience, outcome, format, constraints, and success signal.
- A research note with a source and date for every claim.
- A draft that survives structural editing and a read-aloud test.
- A final version with the AI tells removed but the facts intact.
- Platform versions that each stand on their own.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/calliope-press.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/calliope-press/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/calliope-press?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/calliope-press/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R calliope-press ~/.claude/skills/calliope-press

# Codex
mkdir -p ~/.codex/skills
cp -R calliope-press ~/.codex/skills/calliope-press

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R calliope-press .opencode/skills/calliope-press
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Give me three Xiaohongshu topic options with titles and outlines.
- This draft sounds too much like AI. Remove the AI tells without changing the facts.
- Turn this article into a spoken Douyin script.

The first confirms audience and outcome before offering options. The second builds a do-not-change list before editing. The third extracts one core promise and rewrites it into short, speakable lines.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Calliope Press · Content Studio 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Calliope Press skill to ...”. Then confirm that the installed folder is named `calliope-press`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Clarify audience and outcome | Brief | Six fields complete; outcome is observable |
| 2. Propose topics | Three or four options | Angles differ in one sentence |
| 3. Research | `research-notes` | Every evidence block has a source and date |
| 4. Outline | Outline | Removing a beat would break the promise |
| 5. Draft | `draft-v1` | No empty opening or repeated paragraphs |
| 6. Structural edit | `draft-v2` | Every section serves the promise |
| 7. De-AI polish | Final | Facts unchanged; read-aloud smooth |
| 8. Platform adaptation | Platform versions | Each version works independently |
| 9. Title check | Titles | Promise is paid off early in the piece |

## Quality gates

- One piece makes one promise and keeps it.
- Claims have sources; opinions are labeled as opinions.
- No invented personal experience, interview, or customer case.
- The final draft passes a read-aloud test.
- Platform versions respect each platform's length and rhythm.

## Common failure modes

- A generic opening that could belong to any article.
- Research notes that cannot be traced back to a source.
- Polishing that makes the prose smoother but changes a fact.
- Five platform posts that are the same text with different line breaks.

## Repository layout

```text
calliope-press/
├── SKILL.md                         # Auto-trigger entry and nine-stage workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                          # AGPL-3.0
├── assets/
│   ├── banner.jpg                   # 1600×500 series banner
│   ├── demo.png                     # 1792×1024 key visual
│   ├── demo.mp4                     # 15-second, 720p demo (with audio)
│   └── demo.webp                     # 15-second autoplay WebP (20 fps)
├── references/
│   ├── content-workflow.md           # Brief, topics, research, outline, draft
│   ├── deai-and-edit.md              # Three-pass de-AI edit and meaning-preserving cuts
│   └── platform-playbook.md          # Platform specs, one-source-many-edits, hook checks
└── examples/
    ├── prompts.md                    # Six prompts that route here
    └── outline.example.md            # Fictional outline template
```

## Independence

This repository is one self-contained folder. It has no runtime dependencies and no paid API. When search is unavailable it degrades to interviews, checklists, and clearly labeled assumptions.

## Customization

You can change:

- Adjust length and rhythm in `references/platform-playbook.md` for the platforms you actually publish on.
- Add your least favorite clichés to the banned-phrase list in `references/deai-and-edit.md`.
- Replace the fields and beat count in `examples/outline.example.md`.

Keep these invariants:

- Keep the `name`, single-line `description`, and `license: AGPL-3.0` frontmatter.
- Keep the rules against invented personal experience and fact-changing polish.
- Keep platform rewrites separate; do not paste one block everywhere.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [**Calliope Press** (this project)](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/calliope-press/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/calliope-press&max=100&columns=14" alt="Calliope Press contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/calliope-press/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/calliope-press/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=calliope-press) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/calliope-press&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/calliope-press&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/calliope-press&type=Date" alt="Star history of calliope-press" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：內容 Agent Skill · 選題 · 寫稿 · 去 AI 味 · 多平台改寫（點開展開）</summary>

**繁中**：內容技能、內容 Agent Skill、選題、調研、寫稿、口播腳本、小紅書選題、公眾號文章、抖音、去 AI 味、潤稿、一稿多平台、爆款標題、開頭鉤子

**English**: content agent skill · topic research · article drafting · spoken-video script · hook writing · de-AI editing · cross-platform adaptation · xiaohongshu · wechat articles

</details>
