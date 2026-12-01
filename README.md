# Studio Array skills

Reusable agent skills for exploring plans and decisions, implementing GitHub issues, reviewing pull requests, and working in TypeScript.

| Skill | Purpose |
| --- | --- |
| [Interview](interview/SKILL.md) | Stress-test a plan, decision, or idea through a continuous interview. |
| [TypeScript Craft](typescript-craft/SKILL.md) | Guide backend and React TypeScript implementation, module structure, types, and tests. |
| [Issue to PR](issue-to-pr/SKILL.md) | Coordinate implementation of a GitHub issue and its sub-issues, then review the resulting PR. |
| [PR review orchestration](pr-review-orchestration/SKILL.md) | Coordinate QA and fixes for an existing PR until merge readiness. |
| [Prototype setup](prototype-setup/SKILL.md) | Set up a self-contained Svelte, Solid or React prototype with vanilla CSS and fast linting in its own folder. |

## Install in Codex

Ask Codex to install the skills on each computer:

```text
Use $skill-installer to install interview, typescript-craft, issue-to-pr, and
pr-review-orchestration from https://github.com/studioarray/skills.
```

The installer creates personal skill copies. To update an existing installation, ask Codex to update it from this repository.

## Install in other agents

Install Prototype setup in Claude Code, Cursor or another agent that reads `SKILL.md` files:

```sh
npx skills add studioarray/skills --skill prototype-setup
```

## Use

```text
$interview Help me stress-test this plan.
```

```text
$issue-to-pr https://github.com/owner/repo/issues/123
```

```text
$pr-review-orchestration https://github.com/owner/repo/pull/456
```

```text
$typescript-craft Implement this TypeScript feature.
```

```text
/prototype-setup I want to prototype a kanban board.
```

The skills can also be selected automatically when a request matches their purpose. `issue-to-pr` uses `pr-review-orchestration` for its review stage.

The orchestration skills use GPT-6 Astra medium subagents for implementation and QA. They create or update PRs, commit and push changes, and post review and fix comments. They stop at merge readiness. Testing follows each repository's guidance and CI workflows.

## Dependencies

Interview uses subagent tools to investigate environmental facts while continuing with independent questions.

The orchestration skills expect GitHub access, a local repository checkout, and Codex subagent tools with the requested model available. They also use these separately installed skills:

- [Code Review](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) from [mattpocock/skills](https://github.com/mattpocock/skills).
- [Codebase Design](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md) from [mattpocock/skills](https://github.com/mattpocock/skills).
- [Ponytail](https://github.com/DietrichGebert/ponytail), which provides `ponytail:ponytail` and `ponytail:ponytail-review`.

These dependencies are not bundled here. Install them on each computer alongside this collection. TypeScript Craft includes its supporting references in this repository.

Prototype setup needs Node.js and pnpm. It installs everything else inside each prototype's folder. It works standalone and also pairs well with the `prototype` skill from [mattpocock/skills](https://github.com/mattpocock/skills) as an optional companion for exploring UI variants.
