# Work Log

## 2026-07-14

### Summary

- Added initial project documentation for the personal academic website.
- Documented the current Next.js, TypeScript, Tailwind CSS, static JSON data flow, main routes, development commands, styling conventions, and agent workflow.

### Files Touched

- `README.md`
- `WORK_LOG.md`

### Follow-ups / Known Risks

- `AGENTS.md` and `agent-modes/` are currently untracked and should be committed when ready.
- `pnpm lint` fails before source linting because `next lint` passes options incompatible with the installed ESLint version.
- `pnpm build` completes and prerenders all routes, but reports the same ESLint option incompatibility during its lint/type-check phase.

## 2026-07-14

### Summary

- Configured ESLint and Prettier for the Next.js 14 project.
- Aligned `eslint` and `eslint-config-next` versions with the installed Next.js major version.
- Added a Prettier check script and ignore file for generated output and dependencies.

### Files Touched

- `.eslintrc.json`
- `.prettierrc`
- `.prettierignore`
- `app/**/*.tsx`
- `app/globals.css`
- `components/**/*.tsx`
- `public/data/**/*.json`
- `next.config.js`
- `package.json`
- `pnpm-lock.yaml`
- `postcss.config.js`
- `README.md`
- `tailwind.config.js`
- `tsconfig.json`
- `WORK_LOG.md`

### Follow-ups / Known Risks

- `eslint@8.57.1` is deprecated upstream, but it is the compatible line for this Next.js 14 `next lint` setup.
- pnpm reported ignored build scripts for `unrs-resolver@1.11.1`; no action was required for linting or formatting setup.
- `pnpm lint`, `pnpm format:check`, and `pnpm build` now complete successfully.
- Current lint output includes non-blocking warnings for raw `<img>` usage and unstable `useMemo` dependencies in existing pages.

## 2026-07-14

### Summary

- Added an ESLint auto-fix command for safe lint fixes.
- Documented the new `pnpm lint:fix` workflow.

### Files Touched

- `package.json`
- `README.md`
- `WORK_LOG.md`

### Follow-ups / Known Risks

- `pnpm lint:fix` does not automatically resolve warnings that require code decisions, such as migrating raw `<img>` tags to `next/image` or restructuring `useMemo` dependencies.
