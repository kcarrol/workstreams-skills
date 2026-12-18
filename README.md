---
title: Workstreams skills
---

# Workstreams skills

> **Moved to [fathym/workstreams-skills](https://github.com/fathym/workstreams-skills).** This copy is archived.

Nine Markdown skills for working with an AI agent from the first customer report through release. Use one on its own or pass the results from one stage to the next.

This is a snapshot to try, not the full set. [fAI](https://www.fathym.com/fai) serves the full Workstreams skills inside Claude Code, Codex and other AI tools.

The useful part comes on the second pass. If you decide today that an empty export should be disabled, tomorrow's agent can spot the old plan that still promises an empty file.

## Try it in one prompt

Give an agent with web access the following prompt, or paste [the finalize skill](skills/workstreams-finalize/SKILL.md) into a chat along with the scenario.

```text
Read https://raw.githubusercontent.com/kcarrol/workstreams-skills/main/skills/workstreams-finalize/SKILL.md
and use it to answer “Can we ship phase 1? What should the next session know?”

Phase 1 requires disabling export at zero rows and showing a reason.
Build A passed both tests. Candidate B changed the tooltip. No results yet for B.
Decision D1 says disable export at zero. Phase 2 still expects a zero-row CSV.
The help page says export always works. Return a handoff in chat only.
```

[See how the team got here and compare your result](EXAMPLE.md), or run `review` or `finalize` on the same case [as files](example/).

## Pick a starting point

| Stage | Skill | Give it | Get back |
| --- | --- | --- | --- |
| Intake | [intake-review](skills/workstreams-intake-review/SKILL.md) | Meeting notes or feedback | Findings routed to existing or new work |
| Thoughts | [thought](skills/workstreams-thought/SKILL.md) | An open question | A hypothesis with sources and counterevidence |
| Thoughts | [thought-review](skills/workstreams-thought-review/SKILL.md) | A note and your judgment | Feedback tied to specific claims |
| Specs | [create](skills/workstreams-create/SKILL.md) | An agreed outcome | A phased spec with acceptance checks |
| Specs | [iterate](skills/workstreams-iterate/SKILL.md) | Feedback or a new decision | A revised plan that preserves prior decisions |
| Specs | [review](skills/workstreams-review/SKILL.md) | A proposed plan | Readiness by phase and unresolved blockers |
| Creation | [execute](skills/workstreams-execute/SKILL.md) | One approved phase | A change, verification results and decision log |
| Creation | [test](skills/workstreams-test/SKILL.md) | A candidate and criteria | A repeatable QA report |
| Creation | [finalize](skills/workstreams-finalize/SKILL.md) | A result and its evidence | A release recommendation and updates for future work |

## Use them in a project

Download this repository with **Code → Download ZIP** and unpack it. Copy the skill folders you want into your agent's skills directory. For example, from the unpacked folder, choose one command for your project and replace the example path. These commands skip existing files.

```sh
# Codex
mkdir -p /path/to/project/.agents/skills && cp -Rn skills/workstreams-* /path/to/project/.agents/skills/

# Claude Code
mkdir -p /path/to/project/.claude/skills && cp -Rn skills/workstreams-* /path/to/project/.claude/skills/
```

On Windows, in PowerShell (these also skip existing files):

```powershell
# Codex
robocopy skills C:\path\to\project\.agents\skills /E /XC /XN /XO

# Claude Code
robocopy skills C:\path\to\project\.claude\skills /E /XC /XN /XO
```

Start a fresh session in your project and ask “Use workstreams-review on our export spec. Which phase can we start, and what evidence is missing?” You can also point an agent directly at any local SKILL.md.

Keep the spec, decisions and test results together, and give the next session those records. If your project has no place for them yet, the skills use [a simple layout](CONVENTIONS.md): a folder per workstream with its phases, an append-only `DECISIONS.md` and an append-only `TEST-RUNS.md`. The [example folder](example/) is kept that way, so you can point your agent at it. The skills supply instructions. Your agent supplies file access, tools and permissions. If you're working in chat, save the handoff yourself. Remove sensitive details before sharing examples.

## Origin

A personal, [MIT-licensed](LICENSE) adaptation of the nine skills described in [Fathym Workstreams](https://www.fathym.com/workstreams). This snapshot distills the skills fAI serves into portable instructions. It runs without fAI, an issue tracker or a specific project layout. It does not sync with upstream releases.
