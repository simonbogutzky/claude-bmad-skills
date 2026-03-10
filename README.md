# claude-bmad-skills

Two Claude Code skills generated from BMAD's Quick Flow workflows using the Skill Creator. They replicate the Quick Spec and Quick Dev workflows in a self-contained, token-efficient format — no BMAD installation required to run them.

For background on how these were built and benchmarked, see the Medium article: [The Same Feature, Three Ways](https://medium.com/@simonbogutzky/the-same-feature-three-ways-what-35-9k-b2c3b7a0a912)

---

## Skills

### quick-spec

Creates an implementation-ready technical specification through a structured 4-step process.

**Steps:** understand → investigate → generate → review

**Triggers automatically on:**
- "create a quick spec"
- "spec this out"
- "help me spec a feature"
- "write a tech spec"
- "spec this feature"

**Output:** A complete tech spec with ordered implementation tasks, acceptance criteria in Given/When/Then format, testing strategy, and dependency mapping.

---

### quick-dev

Implements a software feature or change end-to-end through a structured 6-step process.

**Steps:** mode detection → context gathering → execute → self-check → adversarial review → resolve findings

**Triggers automatically on:**
- "implement this"
- "quick-dev"
- "dev this spec"
- "build this feature"
- "implement this quick spec"
- "proceed with implementation"

**Output:** Working, tested code with a self-review and adversarial code review completed before closing out.

---

## Installation

1. Download the `.skill` file for the skill you want
2. Extract the archive
3. Place the extracted folder into your `.claude/skills/` directory:

```
your-project/
└── .claude/
    └── skills/
        ├── quick-spec/
        │   ├── SKILL.md
        │   └── steps/
        └── quick-dev/
            ├── SKILL.md
            └── steps/
```

4. Restart your Claude Code session — the skill is picked up automatically

---

## BMAD Installation

Not required. All workflow logic is embedded in the skill files.

A BMAD installation is optional if you want the correct agent persona and addressing from a BMAD configuration file.

---

## Token Benchmarks

Measured on the same initial prompt, Claude Sonnet 4.6, existing iOS SwiftUI codebase:

| Approach | Tokens | Est. Cost (Sonnet 4.6) |
|---|---|---|
| Claude Code Plan Mode | 35,900 | ~$0.22 |
| Quick Spec Skill | 32,500 | ~$0.20 |
| Quick Dev Skill | 43,700 | ~$0.26 |
| **Skill total** | **76,200** | **~$0.46** |
| BMAD Quick Spec (standard) | 69,200 | ~$0.42 |
| BMAD Quick Dev (standard) | 48,700 | ~$0.29 |
| **BMAD standard total** | **117,900** | **~$0.71** |

_Cost estimates assume 75% input / 25% output token split._

---

## Requirements

- [Claude Code](https://code.claude.com) with skills support enabled
- Claude Sonnet 4.6 or compatible model

---

## License

MIT
