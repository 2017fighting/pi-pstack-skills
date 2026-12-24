# pi-pstack-skills

[pstack](https://github.com/cursor/plugins/tree/main/pstack) skills adapted for [pi](https://github.com/badlogic/pi-mono). The workflow content comes from upstream pstack by Lauren Tan (MIT). This repo keeps the harness-agnostic skills, removes Cursor-only features, and maps subagent calls to pi's `subagent` tool.

## Contents

45 skills under `skills/`:

| Group | Skills |
|---|---|
| Mode | `poteto-mode` with `worker.md` and 17 playbooks under `playbooks/` |
| Principles | 24 `principle-*` skills |
| Parallel and audit | `arena`, `swarm`, `interrogate`, `show-me-your-work`, `figure-it-out` |
| Understand and design | `how`, `why`, `pstack-teach`, `architect`, `correct`, `blast-radius` |
| Build and verify | `pstack-tdd`, `benchmark-checklist` |
| Writing | `technical-writing`, `unslop` |
| Prompt helpers | `bro`, `in-your-own-words`, `sharpen`, `reframe` |
| Language rules | `typescript-best-practices` |

Playbooks included: Bug fix, Feature, Investigation, Perf issue, Hillclimb, Runtime forensics, Trace forensics, Refactoring, Prototype, Visual parity, Authoring a skill, Eval, Autonomous run, Session pickup, Pause safely, Multi-phase plan, Opening a PR.

## Install with chezmoi

Add this entry to `~/.local/share/chezmoi/.chezmoiexternals/skills.yaml`:

```yaml
# 2017fighting/pi-pstack-skills — pstack skills adapted for pi.
.agents/skills/pi-pstack:
  type: archive
  url: https://github.com/2017fighting/pi-pstack-skills/archive/refs/heads/main.tar.gz
  refreshPeriod: 168h
  stripComponents: 2
  include:
    - "pi-pstack-skills-main/skills/**"
```

Then run:

```sh
chezmoi apply --refresh-externals=always
```

pi discovers every directory that contains a `SKILL.md` under `~/.agents/skills/`, so the skills appear as `/skill:<name>` commands.

## Use in pi

Start a non-trivial task with the mode skill:

```text
/skill:poteto-mode fix the scroll drift in the run list. repro first, then fix and verify.
```

Call other skills directly when you want one:

```text
/skill:architect design this before coding
/skill:interrogate review this branch
/skill:how how do we cancel runs?
```

`poteto-mode` and the action skills carry `disable-model-invocation: true`, so pi only runs them when you type `/skill:<name>`. The 24 principles and `typescript-best-practices` do not carry the flag, so pi can select them from their descriptions while you work. Remove the flag from any other skill if you want it auto-selected.

Skills refer to each other by name in bold. Each name is a sibling folder, so `../<name>/SKILL.md` from the current skill file is the full text to read when a step calls another skill.

## Differences from upstream pstack

See [`docs/pi-adapter.md`](docs/pi-adapter.md). Cursor-only skills are not included: `setup-pstack`, `poteto-help`, `make-bot-ui`, `automate-me`, `reflect`, `recall`, `ketchup`, `ketchup-video`, `no-prose`, `no-comments`, `create-verification-skill`, `maintain-verification-skill`, `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart`. Cursor-only playbooks are also dropped: Babysit, Shipping, Autopilot-full, Autopilot-stack, Worktree cleanup.

## License

MIT. Original work Copyright (c) 2026 Lauren Tan, from pstack in [cursor/plugins](https://github.com/cursor/plugins). See `LICENSE`.
