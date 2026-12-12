# who-asked

An agent skill for assessing whether a task or body of work is grounded in a user need and stays within its scope. Use it before taking on a proposed task, while evaluating a design or debugging approach, and during or after code review.

When no written requirement exists, `who-asked` can state an inferred need and its provisional assessment together for confirmation. It treats speculative abstractions, drive-by refactors, unsupported optimizations, and imagined edge cases as evidence-seeking red flags. It is for task assessment, planning, and review; it does not direct implementation.

Pair it with `grill-with-docs` before implementation to clarify requirements and assess a verifiable MVP plan.

## Install

### Codex

```powershell
# from a checkout of this repo
New-Item -ItemType Junction -Path "$env:USERPROFILE\.codex\skills\who-asked" -Target (Get-Location)
```

### Claude Code

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\who-asked" -Target (Get-Location)
```

### OpenCode

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.config\opencode\skills\who-asked" -Target (Get-Location)
```

Or copy the folder into any skills directory your agent reads.

## Layout

```
who-asked/
├── SKILL.md              # the skill
├── agents/openai.yaml    # Codex entry point metadata
├── README.md
└── LICENSE
```

## License

MIT
