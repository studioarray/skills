# <Name> prototype

A throwaway frontend prototype. The user dictates changes and watches them hot reload at `http://localhost:<port>`. Nobody reviews the code, so optimise for fast, correct changes and an app that always runs.

These instructions apply to everything in this folder and take precedence over instructions from any parent folder.

## Boundaries

- Work only inside this folder. Never read config from, install into or modify anything outside it.
- Keep the app runnable after every change. Avoid long broken states; the user is watching the browser.
- Add a dependency only when the current change needs it, prefer what the platform already does, and tell the user when you add one.

## Stack

<framework>, Vite, strict TypeScript, pnpm. Vanilla CSS. Oxlint, Oxfmt and Stylelint.

## Commands

- `pnpm dev`: dev server on port <port>
- `pnpm format`: format everything
- `pnpm verify`: type check, lint and format check

After every change, run `pnpm format` and then `pnpm verify`, and fix every error before reporting back. Don't silence a rule or loosen TypeScript to make an error go away; fix the code.

## CSS

- Vanilla CSS only. No Tailwind, CSS-in-JS, CSS Modules or UI kits that bring their own styling.
- Design tokens live in `src/styles/tokens.css` as custom properties. Use them instead of hard-coded values, and add a new token there when you need one.
- Cascade layers are declared in `src/styles/index.css`: `tokens`, `base`, `components`. Put component styles inside `@layer components { … }`.
- Use native nesting, `:has()`, container queries and other modern CSS freely.
- Keep class names readable, because the user inspects styles in DevTools. Name classes after the component and its parts (for example `.card`, `.card-title`).

<!-- Keep only the section for this prototype's framework. -->

## Svelte 5

- Use runes: `$state`, `$derived`, `$effect`, `$props`, `$bindable`.
- Don't use Svelte 4 syntax: no `export let`, no `$:` statements, no `on:click` (use `onclick`), no slots (use snippets and `{@render}`).
- Put shared state in `.svelte.ts` modules that export `$state` objects.
- Component styles go in the component's `<style>` block, which Svelte scopes automatically.
- `pnpm check` runs `svelte-check`, which also reports accessibility and reactivity warnings. Fix them.

## Solid 2

- This is Solid 2.0. Use 2.0 APIs; the linter flags removed or renamed 1.x APIs.
- Components run once. Reactivity comes from reading signals inside JSX, memos and effects.
- Never destructure props; read them as `props.name`.
- Use `<For>`, `<Show>` and the other control-flow components instead of `.map()` and ternaries in JSX.
- Use `class`, not `className`.
- Component styles go in a co-located `Component.css` file imported by the component.

## React

- Function components and hooks only. Follow the rules of hooks.
- Keep state as local as possible and lift it only when components need to share it.
- Component styles go in a co-located `Component.css` file imported by the component.
