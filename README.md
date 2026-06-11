# Ghost Writer

A Claude Code skill that writes in the style of famous historical ghostwriters.

Currently available: **胡乔木 (Hu Qiaomu)** — Mao Zedong's secretary and chief propagandist.
Planned: Robert Sherwood (FDR), Arthur Schlesinger Jr. (JFK).

## Install

```bash
npx skills add <owner>/ghost-writer
```

## Usage

Invoke the skill in Claude Code and follow the prompts:

1. Select a ghostwriter (e.g., 胡乔木)
2. Describe what you want to write — topic, purpose, audience, tone, format, length
3. Receive content written in that ghostwriter's characteristic style

### Example

> Write a speech about rural education reform in Hu Qiaomu's style, targeting party cadres at a provincial work conference. Measured but firm tone, ~800 words.

## Structure

```
skills/ghost-writer/
├── SKILL.md              # Interactive writing workflow
├── references/           # Style profiles (~700 lines each)
└── examples/             # 12 curated excerpts with stylistic commentary
```

## License

MIT for all original content (workflow design, style analysis, writing templates, commentary).

The excerpts in `examples/` are short quotations from published works, included for
educational and analytical purposes under fair use / fair dealing provisions.
