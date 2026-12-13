# hashira

## 0.2.0

### Minor Changes

- Add Svelte rule updates and a new UI library skill:
  - Flatten SvelteKit app structure to `src/lib/<feature>/` (remove `features/` nesting) and reserve top-level `common/` and `server/`.
  - Add `styles/` conventions for shared tokens/resets/mixins (`common/styles/`, `<feature>/styles/`) and global `@layer` order guidance.
  - Add shareable/restylable component styling contract (namespaced class, `property--value` modifiers/boolean flags, external SCSS import, typed/exported props, class merge).
  - Add new `hashira-svelte-ui` skill for Svelte UI libraries (category-first structure, public API/props exports, tree-shakable barrel, namespaced tokens, no app/server assumptions).

## 0.1.0

### Minor Changes

- Make Hashira installable as portable AI skills: `hashira` (base, apply everywhere) and `hashira-svelte` (Svelte/SvelteKit). Replace machine-specific local-path references with portable install/source instructions.

## 0.0.2

### Patch Changes

- fd35023: Initial release: add Hashira AI project rules (AGENTS), README, license, and project tooling setup.
