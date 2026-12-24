# pi adapter

Upstream pstack is written for Cursor. This file records how each Cursor-specific piece was mapped to pi. Skills that had no harness-specific text were copied unchanged, apart from removing `disable-model-invocation` from the 24 principles.

## Name mapping

| Cursor | pi |
|---|---|
| `/name` command | `/skill:name` command |
| Run another skill by name | Read `../<name>/SKILL.md` relative to the current skill file |
| `Task` subagent, `subagent_type: generalPurpose` | `subagent` tool, `agent: "worker"` or `agent: "scout"` |
| `subagent_type: poteto-agent` | `subagent` tool with the `worker.md` kickoff line |
| `readonly: true` | `agent: "scout"` or `agent: "reviewer"` |
| `run_in_background: true`, several spawns in one message | One `subagent` call with `tasks: [...]` |
| `environment: "cloud"` | `worktree: true` |
| `AskQuestion` | `ask_user_question` |
| Todo list tool | Plan list in the reply, updated as phases complete |
| Cursor `/loop` | `pretty_task_loop_create` or a background task |
| `~/.cursor/rules/pstack-models.mdc`, per-role model slugs | Omit `model` so the role inherits the pi session model, unless the operator names one |
| `agent-transcripts/` under `~/.cursor/projects/` | pi session record under `~/.pi/agent/sessions/` |
| `create-skill` built-in | Read pi's skill docs or an existing `SKILL.md` |

## Per-skill changes

| Skill | Change |
|---|---|
| `poteto-mode` | Replaced subagent, model, and todolist sections with the pi `subagent` tool. Removed `/deslop`, `cursor-team-kit`, Babysit, and Shipping references. Trimmed the playbook list to the included files. |
| `playbooks/*` | Replaced Cursor model slugs, control skills, `agent-transcripts/` paths, `/loop`, and `AskQuestion`. Removed Cursor cloud agent wording. |
| `arena`, `swarm`, `interrogate` | Spawn through pi's `subagent` tool. Model seats are optional and omitted by default. Worktree isolation replaces Cursor cloud environments. |
| `show-me-your-work` | Audit reads the pi session record. Cross-model review uses a fresh `reviewer` subagent; a second model is passed only when the operator names one. |
| `how`, `pstack-teach` | Read-only recon uses `agent: "scout"`. `pstack-teach` reads `../how/SKILL.md` and `../why/SKILL.md`. |
| `figure-it-out` | Todolist wording switched to a plan list. |
| `typescript-best-practices` | Removed Cursor's `paths:` field and `disable-model-invocation` so pi selects it by description. |

## Renamed to avoid collisions

`tdd` and `teach` already exist in the mattpocock skill sets installed alongside this one, and pi keeps the first discovered skill of a given name. They are renamed `pstack-tdd` and `pstack-teach` here.

## Not ported

These skills depend on Cursor-only surfaces or on infrastructure this repo does not ship:

- `setup-pstack`: writes `~/.cursor/rules/pstack-models.mdc`.
- `poteto-help`, `make-bot-ui`: Cursor plugin and webhook tooling.
- `automate-me`, `reflect`, `recall`, `ketchup`, `ketchup-video`: Cursor transcript paths and `-mode` skill conventions.
- `no-prose`, `create-verification-skill`, `maintain-verification-skill`: write `.cursor/rules` or `.cursor/skills` paths.
- `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart`: heavy external toolchains (TLA+, Lean) left for a separate install.
- `no-comments`: depends on the `comment-sicko` Cursor subagent type.
- Playbooks `babysit`, `shipping`, `autopilot-full`, `autopilot-stack`, `worktree-cleanup`: depend on Cursor cloud agents, `cursor-team-kit` control skills, or `poteto-mode/scripts/` files that were not ported.
