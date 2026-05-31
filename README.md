# Pause-to-Think — CodeBuddy Plugin

**Trait-driven cognitive framework for design collaboration with LLMs.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/tengyic/pause2think)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![CodeBuddy Plugin](https://img.shields.io/badge/CodeBuddy-Plugin-purple)](https://www.codebuddy.ai)

---

## What It Does

Pause-to-Think replaces conventional task-driven AI execution with **trait-driven cognition**. When you describe an idea, the AI doesn't rush to a solution — it pauses to extract your design's core traits, generates genuinely divergent options from first principles, and validates every option against physics, engineering, cost, and safety.

## Quick Install

### From CodeBuddy Marketplace
```bash
/plugin marketplace add tengyic/pause2think
/plugin install pause-to-think
```

### From Local Directory
```bash
git clone https://github.com/tengyic/pause2think.git
/plugin install /path/to/pause-to-think
```

### Manual Install (Skill only)
Copy the `skills/` folder to `.codebuddy/skills/pause-to-think/` in your project or home directory.

## How to Use

Just describe your idea naturally. The skill triggers on phrases like:
- "Design a..."
- "I want to invent..."
- "Create a device for..."
- "Engineer a solution..."
- "产品设计..."
- "帮我设计..."

**Example:**
> "I want a silent automatic shoe polisher under $80 that doesn't use water."

The AI will guide you through 8 steps: Extract Traits → Confirm → Generate Options → Verify → Compare → Select → Refine → Execute.

## Features

| Feature | Description |
|---------|-------------|
| **Trait-Driven** | Focuses on what your design must DO, not just tasks |
| **First-Principles** | Generates solutions from physical principles, not just examples |
| **Autonomous Pausing** | AI pauses to clarify when needed — no prompt engineering required |
| **4D Validation** | Every option checked against Physics, Engineering, Cost, Safety |
| **Trait Anchor** | Never forgets your core requirements, even in long conversations |
| **SI Unit Standardization** | All physical quantities automatically converted to SI units |

## Plugin Structure

```
pause-to-think/
├── .codebuddy-plugin/
│   ├── plugin.json          # Plugin manifest
│   └── marketplace.json     # Marketplace listing
├── skills/
│   └── pause-to-think/
│       └── SKILL.md         # Skill definition & instructions
├── references/
│   ├── system_prompt_full.md    # Complete system prompt
│   └── trait_manipulation.md    # Protocol examples & unit tables
├── BENCHMARK.md             # Evaluation guide
└── README.md                # This file
```

## Publishing to GitHub

1. Fork or create a new repo on GitHub
2. Push this entire directory to the repo
3. Update `plugin.json` and `marketplace.json` with your actual GitHub URL
4. Tag a release: `git tag v1.0.0 && git push --tags`
5. Users can then install via: `/plugin marketplace add YOUR_USERNAME/pause-to-think`

## Publishing to CodeBuddy Marketplace

After pushing to GitHub:
1. Your plugin is automatically discoverable when users add your repo as a marketplace
2. For official marketplace listing, contact CodeBuddy team or submit via the plugin marketplace portal

## License

MIT — feel free to use, modify, and share.
