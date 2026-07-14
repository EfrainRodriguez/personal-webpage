# Personal Webpage

Personal academic website for Efrain Rodriguez, built with Next.js, TypeScript, and Tailwind CSS. The site presents academic profile information, publications, reviewer activity, professional experience, distinctions, courses, tutorials, and projects.

## Stack

- Next.js 14 with the App Router
- React 18
- TypeScript with strict mode enabled
- Tailwind CSS 3
- pnpm lockfile for dependency management
- Static JSON content served from `public/data`

## Project Structure

```text
app/                  Route pages and global styles
components/           Shared UI components
public/data/          Editable site content in JSON files
public/images/        Profile, journal, and course images
agent-modes/          Reusable agent workflows for planning and implementation
AGENTS.md             Repository instructions for coding agents
```

## Main Routes

- `/` - Home page with profile, navigation, and social links.
- `/education` - Academic background timeline.
- `/publications` - Publications with filtering, sorting, journal metadata, citations, and Scimago badges.
- `/reviewer` - Peer review activity joined from journals and reviews data.
- `/experience` - Professional experience timeline.
- `/awards` - Distinctions, recognitions, and scholarships.
- `/courses` - Current and past teaching activity.
- `/tutorials` - Tutorials, guides, videos, articles, and repositories.
- `/projects` - Research and development initiatives.

## Data Model

Most page content is edited through JSON files in `public/data`:

- `profile.json` - Name, title, bio, email, and social links.
- `education.json` - Degrees, institutions, thesis data, advisors, and descriptions.
- `publications.json` - Articles, conference papers, book chapters, DOI links, and citation counts.
- `journals.json` - Journal metadata, publisher information, cover images, categories, and Scimago HTML.
- `reviews.json` - Reviewer activity keyed by `journalId`.
- `experience.json` - Professional roles and technologies.
- `awards.json` - Distinctions and recognitions.
- `courses.json` - Teaching activity and course metadata.
- `tutorials.json` - Learning resources and links.
- `projects.json` - Research and development projects.

The current implementation fetches these files from the browser with paths like `/data/profile.json` and stores them in component state.

## Development

Install dependencies:

```bash
pnpm install
```

Run the development server:

```bash
pnpm dev
```

Build for production:

```bash
pnpm build
```

Start the production server after building:

```bash
pnpm start
```

Run linting:

```bash
pnpm lint
```

Apply safe ESLint auto-fixes:

```bash
pnpm lint:fix
```

Format files with Prettier:

```bash
pnpm format
```

Check formatting without writing changes:

```bash
pnpm format:check
```

ESLint uses `next/core-web-vitals` from `.eslintrc.json`. Prettier uses `.prettierrc` and skips generated/dependency output through `.prettierignore`.

## Styling

Global theme tokens live in `app/globals.css`. The root layout forces the `blue` theme class on the document element, using CSS custom properties consumed by Tailwind color aliases in `tailwind.config.js`.

Shared UI patterns:

- `components/PageHeader.tsx` provides the sticky page header and back navigation.
- `components/SocialLinks.tsx` renders social links, including sanitized inline SVG icons from `profile.json`.

## Agent Workflow

This repository includes `AGENTS.md` and reusable agent modes under `agent-modes/`:

- `plan-mode.md` - Research and produce an implementation plan without writing code.
- `generate-mode.md` - Expand a plan into detailed implementation instructions.
- `implement-mode.md` - Execute an existing implementation plan step by step.

For meaningful behavior changes, keep this README aligned with the app and update `WORK_LOG.md` with the date, summary, files touched, and known follow-ups.

## Notes For Future Changes

- Prefer editing JSON files in `public/data` for content-only updates.
- Keep route pages consistent with existing card, filter, and timeline patterns unless intentionally redesigning the site.
- If adding a route, update the home navigation in `app/page.tsx` and document it here.
- If changing data shapes, update the relevant TypeScript types in the route component and document the JSON contract here.
