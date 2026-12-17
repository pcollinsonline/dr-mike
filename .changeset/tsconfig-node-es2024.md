---
'dr-mike': minor
---

`dr-mike/tsconfig/node` (and `node-effect`) now sets `target` and `lib` to `ES2024` (was `ES2022` / `ES2023`), mirroring upstream. Node 22, the oldest supported version, implements ES2024, so `engines` is unchanged. ES2024 APIs like `Object.groupBy` and `Promise.withResolvers` now type-check without extra `lib` entries, and projects that emit JavaScript will get ES2024 output.

The README's Svelte example now loads the Svelte config with `@sveltejs/load-config`, so it works on SvelteKit 3, which no longer has a `svelte.config.js`.
