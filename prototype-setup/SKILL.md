---
name: prototype-setup
description: Set up a self-contained frontend prototype (Vite with Svelte 5, Solid 2, React or another framework, strict TypeScript, vanilla CSS, Oxlint and Stylelint) in its own prototypes/<name>/ folder, without touching anything around it. Use when the user wants to start, scaffold or set up a prototype, or compare frameworks side by side.
---

# Prototype setup

Set up a prototype the user will build by dictating changes to an agent and watching hot reload in the browser. Nobody reviews the code, so the setup optimises for fast, safe change: strict types and linting catch the agent's mistakes, and vanilla CSS keeps styles inspectable in DevTools.

A prototype is always independent of what is around it. It lives in its own folder with its own dependencies, build tools and config, and it never mixes with or modifies the project it sits in.

Everything below describes the default setup. When the user asks for something different, do that and adapt the steps.

## Talk it through first

Ask only for what the user hasn't already said, one step at a time, in plain conversation:

1. **What are they prototyping?** Suggest a short kebab-case name from their answer. The prototype goes in `prototypes/<name>/` under the current working directory. If that folder already exists, suggest another name.
2. **Which framework?** Offer Svelte 5, Solid 2 and React, which have tested setups below, or several side by side. If the user wants something else, such as vanilla TypeScript or Vue, use the matching Vite template and adapt the steps. With several frameworks, create sibling folders named `<name>-<framework>` (for example `prototypes/kanban-svelte/`), each fully self-contained.
3. **Check git and confirm the plan.** Run `git rev-parse --show-toplevel`.
   - Inside a git repo: the default is to create a `prototype/<name>` branch, scaffold the prototype folder(s) there, make an initial commit of the prototype folder(s), and push `prototype/<name>` to `origin` so it can be fetched on other machines.
   - Not inside a git repo: tell the user, ask what they want to do, and do that.

Before creating the branch or writing any files, summarize the full plan — the branch name, prototype folder path(s), framework(s) and tools to scaffold, and the initial commit and push to `origin` — and ask the user if it sounds okay or if they want to change anything. Wait for confirmation before proceeding.

If you run into any git or setup issues along the way, stop, explain what happened, and ask the user how to resolve it with your best recommendation.

## Create the branch

Inside a git repo using the default workflow, create and switch to `prototype/<name>` before scaffolding:

```sh
git switch -c prototype/<name>
```

When comparing several frameworks side by side, keep all sibling folders on the same `prototype/<name>` branch.

## Set up each prototype

Use the skill's `assets/` folder for the files referenced below. Replace `<name>`, `<Name>` (human-readable title) and `<port>` wherever they appear.

The steps use pnpm. If the user prefers another package manager, use it instead in commands and scripts.

### 1. Choose a port

Start at 5173 and take the first port not already used by another prototype: check `server.port` in `prototypes/*/vite.config.*`. Each prototype keeps its own fixed port so several can run at once.

### 2. Scaffold

From the current working directory:

```sh
pnpm create vite@latest prototypes/<name> --template <template> --no-interactive --no-immediate
```

Templates: `svelte-ts`, `solid-ts` or `react-ts`. If the flags are rejected, check `pnpm create vite@latest --help` and use the current equivalents. Never scaffold into a folder that already has files.

### 3. Isolate before installing

Before running any install, create `prototypes/<name>/pnpm-workspace.yaml` containing:

```yaml
packages: []
```

Without it, pnpm finds a workspace or lockfile in a parent folder and installs into the host project instead. With it, the prototype is its own workspace root. With another package manager, make sure it treats the prototype as its own root in the same way.

### 4. Install

Inside the prototype folder:

```sh
pnpm install
pnpm add -D oxlint stylelint stylelint-config-recommended
```

Add the framework extras:

- Svelte: `pnpm add -D postcss-html` (lets Stylelint read `<style>` blocks)
- Solid: `pnpm add -D eslint-plugin-solid` (Solid's reactivity rules, run through Oxlint)

Then confirm nothing was written outside the prototype folder: no new `node_modules`, lockfile or other changes in any parent folder. In a git repo, `git status` should show nothing new outside the prototype. If anything leaked, remove it and fix the cause before continuing.

### 5. Replace the demo with a blank app

Delete the template's demo content: `src/assets/`, `src/lib/Counter.svelte`, and the template's global and component CSS files (`src/app.css`, `src/index.css`, `src/App.css`). Keep `public/` and the favicon.

Add the styles:

- Copy `assets/styles/index.css`, `assets/styles/tokens.css` and `assets/styles/base.css` to `src/styles/`.
- Import `./styles/index.css` once in the entry file (`src/main.ts`, `src/index.tsx` or `src/main.tsx`), replacing the old CSS import.

Set the `<title>` in `index.html` to `<Name>`.

Replace `App` with a minimal shell: a `<main class="app">` (`className` in React) with an `<h1>` showing `<Name>`, plus a few lines of component styles. In Svelte, styles go in the component's `<style>` block. In Solid and React, they go in a co-located `App.css` imported by `App`. Wrap component styles in `@layer components { … }`.

### 6. Configure the tools

**Vite:** in `vite.config.ts`, add `server: { port: <port>, strictPort: true }`. Keep the template's plugins.

**TypeScript:** the templates are strict by default. Keep them strict, and add `"strict": true` to `tsconfig.app.json` if it isn't already set there or inherited.

**Oxlint:** write `.oxlintrc.json`:

- Svelte: copy `assets/oxlint/svelte.json`. Oxlint lints `<script>` blocks only; `svelte-check` covers templates.
- Solid: copy `assets/oxlint/solid.json`.
- React: keep the template's `.oxlintrc.json`, which already has the React and hooks rules. If it is missing, copy `assets/oxlint/react.json`.

**Stylelint:** write `stylelint.config.js`:

```js
/** @type {import("stylelint").Config} */
export default {
  extends: ["stylelint-config-recommended"],
};
```

For Svelte, add `overrides: [{ files: ["**/*.svelte"], customSyntax: "postcss-html" }]`. The recommended config flags CSS mistakes without enforcing formatting.

**Scripts:** set these in `package.json`, keeping `dev`, `build` and `preview` from the template:

| Script | Svelte | Solid and React |
| --- | --- | --- |
| `check` | `svelte-check --tsconfig ./tsconfig.app.json && tsc -p tsconfig.node.json` | `tsc -b` |
| `lint` | `oxlint && stylelint "src/**/*.{css,svelte}"` | `oxlint && stylelint "src/**/*.css"` |
| `verify` | `pnpm check && pnpm lint` | `pnpm check && pnpm lint` |

### 7. Write the agent instructions

- Copy `assets/AGENTS.md` to the prototype folder. Fill in the placeholders (`<pm>` is the package manager command, `<component-styles>` is where component styles live) and keep only the framework section that applies, if any.
- Create `CLAUDE.md` in the prototype folder containing only the line `@AGENTS.md`. Claude Code reads `AGENTS.md` only when no `CLAUDE.md` exists in the folder or any parent, so this keeps the prototype's rules loading inside a host repo that has its own `CLAUDE.md`.
- Replace the template's `README.md` with a short one: the prototype's name, what it is for, and `pnpm dev` with its URL.

### 8. Check it works

Run `pnpm verify`; it must pass with no errors before you finish. Then start `pnpm dev` briefly to confirm the server starts on the chosen port, and stop it.

## Commit and push

Inside a git repo using the default workflow, once every prototype passes verification, stage only the new prototype folder(s), make an initial commit on `prototype/<name>`, and push it to `origin`:

```sh
git add prototypes/<name>
git commit -m "Scaffold <name> prototype"
git push -u origin prototype/<name>
```

## Finish

Tell the user:

- for each prototype, where it is and how to run it (`pnpm dev` inside the folder, `http://localhost:<port>`)
- the git status (the branch created, committed, and pushed to `origin`, or whatever alternative they chose)
- that their agent works best when started inside the prototype folder, so it picks up the prototype's `AGENTS.md`

Then ask what they want to build.

## Scope

- Change no existing host-project files; keep all scaffolded files inside `prototypes/<name>/` and stage only the prototype folder(s) when committing on `prototype/<name>`.
- Setup lays the foundation only. Libraries such as routers, state management or UI kits come later, when the prototype needs them.
