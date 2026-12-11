# as-requested

An agent skill that keeps AI coding agents inside the user's actual request: the smallest change that satisfies it, no speculative features, no drive-by refactors, and no debugging nobody asked for.

> 做使用者要求的那件事，仅此而已。不加戏、不顺手重构、不擅自 debug。

## Why

Agents over-deliver by default: a one-line fix turns into a twelve-file refactor, an unreported warning becomes an investigation, a simple change grows config options "for later". This skill makes scope discipline a rule with an explicit exit condition.

## What it does

- Defines **done** in one line before any edit
- Applies a YAGNI gate: no new config, params, abstractions, or dependencies without asking
- Restricts debugging to what was actually reported (or what your own check exposed)
- Ties verification to the narrowest existing check — no harness-building
- Ends with a fixed report: `Changed` / `Verified` / `Not done`
- Names the only three exceptions where widening scope is correct (security, data loss, broken code you must touch)

## Install

### Codex

```powershell
# from a checkout of this repo
New-Item -ItemType Junction -Path "$env:USERPROFILE\.codex\skills\as-requested" -Target (Get-Location)
```

### Claude Code

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\as-requested" -Target (Get-Location)
```

### OpenCode

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.config\opencode\skills\as-requested" -Target (Get-Location)
```

Or copy the folder into any skills directory your agent reads.

## Layout

```
as-requested/
├── SKILL.md              # the skill
├── agents/openai.yaml    # Codex entry point metadata
├── README.md
└── LICENSE
```

## Related work

Similar projects worth reading: [ponytail](https://github.com/DietrichGebert/ponytail), [boring-engineering](https://github.com/alvindemesadev/boring-engineering), [minimal-change](https://github.com/harsh25jai/minimal-change), [nooverkill](https://github.com/rikfish163-rgb/nooverkill), [stop-that-shit](https://github.com/lennney/stop-that-shit).

This one is scoped to two things the others mostly skip: **not debugging what was not asked about**, and an explicit **report contract** that shows what was deliberately left out.

## License

MIT
