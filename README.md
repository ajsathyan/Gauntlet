# <img src="docs/assets/gauntlet.svg" width="40" height="40" alt="" align="middle"> Gauntlet

**Software factories should automate bounded execution, not the judgment of what good looks like.**

Gauntlet is my personal workflow for building software with Codex.

[How I use it today](#how-i-use-it-today) · [Try it](#try-it)

## I built a software factory. Then deleted most of it.

I wanted to see how much of software development I could automate, from defining a feature to shipping it.

In July 2026, Gauntlet broke each feature into tickets and assigned them to AI agents to build and review.

<details>
<summary>The original dashboard</summary>

![Gauntlet’s July dashboard showing 11 agents at work.](docs/assets/dashboard.png)

*July’s dashboard, rendered with its original sample data.*

</details>

**I couldn’t rely on the models to define “done.”** The requirements they wrote weren’t always sharp enough to meet the quality bar I was used to.

All the scaffolding I’d built to keep the agents on track relied on a definition of done they could change without telling me. Once the automated loop got going, the agents could do considerably more or less than made sense.

## Was Gauntlet worth the extra work?

I benchmarked Codex with and without Gauntlet on eight tasks that July.

**With Gauntlet, the agents used 76% more tokens and took more than twice as long, with no improvement in the pass rate.**

<details>
<summary>What I compared</summary>

| July 2026 · GPT-5.6 Sol | Codex alone | Codex with Gauntlet |
|---|---:|---:|
| Tasks × attempts per task | 8 × 2 | 8 × 2 |
| Attempts passing every hidden check | 3 of 16 | 3 of 16 |
| Total time across all attempts | 5 h 03 min | 10 h 23 min |
| Input and output tokens, including cached input | 195.4 million | 343.3 million |

</details>

By September, I’d scrapped the ticket system, the Python program, the installer and the command line tool.

**What I kept was my way of working.**

## How I use it today

Gauntlet is now [a page of instructions](router/AGENTS.md) and [six skills](skills/) that run on Codex.

I spend time up front defining the requirements and agreeing on what “done” means. If that changes, I want to know before the work continues.

Gauntlet takes over the execution. It coordinates agents, tests critical user flows and edge cases, verifies the finished work against the requirements and commits each change separately.

**It stops at verified local commits.** I decide when to push, open a pull request, merge or deploy.

I prefer a short final response covering assumptions, decisions, what changed and what’s still unverified.

<details>
<summary>What I leave to Gauntlet</summary>

- [Design](skills/design/SKILL.md) checks the requirements against the way I want the product to work and the project’s design guides.
- [Orchestrate](skills/orchestrate/SKILL.md) divides independent work between agents and keeps one responsible for the result.
- [Test Design](skills/test-design/SKILL.md) selects a Lite, Balanced or Full suite based on what could break for users.
- [Verify](skills/verify/SKILL.md) checks the finished work against what we agreed on.
- [Land](skills/land/SKILL.md) handles the GitHub steps I ask for.
- [Ship](skills/ship/SKILL.md) follows a rollout when asked and reports what it can verify in production.

</details>

## Try it

To try [Orchestrate](skills/orchestrate/SKILL.md) without installing anything, paste this into Codex in a project you know:

```text
Use https://github.com/ajsathyan/Gauntlet/blob/main/skills/orchestrate/SKILL.md to review my last commit. Have one agent trace what changed and another check what the tests cover. Tell me what I still need to try myself. Don’t edit anything.
```

## Install Gauntlet

Paste this into Codex:

```text
Install or update Gauntlet for Codex from https://github.com/ajsathyan/Gauntlet (main). Follow the README installation notes. Preserve my personal setup, flag conflicts and verify the install.
```

<details>
<summary>Installation notes for agents</summary>

- Use the six-skill, local-commit version. If the source still assigns automatic merge authority, stop.
- In `~/.codex/AGENTS.md`, replace only the complete Gauntlet block with [the router](router/AGENTS.md), markers included. Append it once if absent. Stop on malformed or duplicate markers. Preserve everything outside it.
- Copy only each [skill’s](skills/) `SKILL.md` into `~/.codex/skills/<name>/`. Create missing directories. Preserve custom edits, unrelated files and hooks. On upgrades, retire only unchanged Gauntlet-owned files verified against the previous version. Ask about uncertain ownership.
- Check the installed block and skills against the source. Tell me to reload Codex. GitHub steps use `git` and `gh`. Instructions don’t replace repository protections.

</details>

<details>
<summary>Remove Gauntlet</summary>

```text
Use https://github.com/ajsathyan/Gauntlet to identify and remove only Gauntlet’s marked instructions and matching skill files. Preserve everything else. Ask about any customized files.
```

</details>

[Akhil J Sathyan](https://ajsathyan.com) · [Contributing](AGENTS.md) · [MIT](LICENSE)
