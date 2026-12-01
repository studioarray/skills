# <Name> prototype

A frontend prototype. The user dictates changes and watches them hot reload at `http://localhost:<port>`.

## Working here

- Keep changes inside this folder. Looking at the surrounding project for reference is fine.
- Keep the app runnable after each change; the user is watching the browser.
- There is no router by default; use `URLSearchParams` and `history.replaceState` for URL query state.
- This standalone app is never production, so keep prototype controls visible in `<pm> build` previews. If a dev-only check is explicitly wanted, use `import.meta.env.DEV` instead of `process.env.NODE_ENV`.
- Keep commits on this prototype's throwaway branch and push to `origin` so it can be fetched on other machines.

## Stack

<framework>, Vite, strict TypeScript, <package-manager>. Oxlint and Stylelint.

## Commands

- `<pm> dev`: dev server on port <port>
- `<pm> verify`: type check and lint

This is throwaway code — skip tests, extra error handling, and unnecessary abstractions — while still running `<pm> verify` after each change and fixing any errors before reporting back.

## Styles

Styles start as vanilla CSS:

- Tokens: custom properties in `src/styles/tokens.css`. The values are a starting point.
- Cascade layers: declared in `src/styles/index.css` as `tokens`, `base`, `components`.
- Component styles: <component-styles>, inside `@layer components { … }`.

<!-- Keep only the section for this prototype's framework, if there is one. -->

## Svelte 5

- This is Svelte 5. Use runes (`$state`, `$derived`, `$effect`, `$props`) and Svelte 5 syntax (`onclick`, snippets), not Svelte 4's `export let`, `$:`, `on:click` or slots.
- `<pm> check` runs `svelte-check`, which also covers templates.

## Solid 2

- This is Solid 2.0. The linter flags 1.x APIs that were removed or renamed.
- Components run once, and destructuring props breaks reactivity, so read them as `props.name`.
