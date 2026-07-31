# claude-skill-brand-discovery-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![GitHub stars](https://img.shields.io/badge/stars-GitHub-orange) ![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-blue) ![Skill version 1.0](https://img.shields.io/badge/skill-v1.0-orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (236,632 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**Turn scattered brand knowledge into a structured, resumable interview and a practical master brandbook.**

For founders, brand strategists, agencies, and teams creating or repositioning a brand with Claude Code.

## 🎯 Why

Brand knowledge often lives in a founder's head, across disconnected documents, or inside unresolved stakeholder disagreements.

Generic questionnaires produce generic answers. Long interviews lose context between sessions. Thin claims survive because nobody asks for evidence, tradeoffs, or real examples.

This skill runs an adaptive eight-module discovery process and persists progress to disk. It separates present evidence from aspiration, preserves disagreement, and produces `90_SYNTHESIS.md` for briefing designers, writers, employees, and collaborators.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/brand-discovery-plus && curl -fsSL https://raw.githubusercontent.com/claude-skill-brand-discovery-plus/claude-skill-brand-discovery-plus/main/skill/SKILL.md -o ~/.claude/skills/brand-discovery-plus/SKILL.md
```

Single file. Zero dependencies. It plugs into your existing Claude Code workflow.

## 💬 Usage

Open Claude Code inside your project and ask:

```text
Help me run a multi-session brand discovery for Acme Analytics.

Participants: Maya Chen and Luis Romero
Output directory: /absolute/path/to/project/brand-identity
```

Claude checks for existing work, reports the active module and remaining work, then asks:

```text
Current module: Purpose / Why
Status: ready to begin
Remaining: 8 modules

Continue here, or switch module?
```

The interview asks one question at a time, probes selectively, records substantive evidence, and can resume after a later session.

Expected files:

```text
brand-identity/
├── state.json
├── modules/
│   ├── 10_purpose-why.md
│   ├── 20_positioning.md
│   ├── 30_audience-niche.md
│   ├── 40_personality-archetype.md
│   ├── 50_voice-tone.md
│   ├── 60_narrative-story.md
│   ├── 70_founder-tension.md
│   └── 90_SYNTHESIS.md
└── founders/
    ├── maya-chen.md
    └── luis-romero.md
```

## 🔄 What we changed vs upstream

- Clarifies activation boundaries, explicitly excluding logo, visual identity, campaign, or short-copy-only requests.
- Adds a canonical directory structure for state, module, synthesis, and optional founder files.
- Makes session recovery safer by validating state, reconstructing missing checkpoints, and preserving files when conflicts occur.
- Tightens fresh-start requirements by requiring participant names and an absolute in-project output directory.
- Refines interview guidance to be less mechanical, with selective 5 Whys, flexible laddering, and explicit handling of paused modules.

## 📜 License

Released under the [MIT License](LICENSE).

The upstream MIT license and attribution are preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).