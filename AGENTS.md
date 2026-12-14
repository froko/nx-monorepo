# AI assistant instructions

Vendor-neutral guidance for AI coding assistants working in this repository.
This file follows the [AGENTS.md](https://agents.md) convention and is read
automatically by several assistants (OpenCode, Cursor, Aider, Gemini CLI, and
others). Tools that look for their own instruction file (e.g. Claude Code's
`CLAUDE.md` or GitHub Copilot's `.github/copilot-instructions.md`) can point to
this file instead of duplicating its contents.

For full project documentation, see [`README.md`](./README.md).

## Workspace layout

- `apps/` — deployable applications
- `libs/` — internal libraries consumed within the repo
- `docs/` — the Astro Starlight documentation site

`apps/*`, `libs/*` and `docs` are registered in `pnpm-workspace.yaml`. To use
other folders, register them there; Nx picks them up automatically.

## Release process

Releases are fully automated by `semantic-release` (`.releaserc`) in the
manually triggered `Release` workflow (`.github/workflows/release.yml`):

1. The workflow lints, builds and tests the whole workspace.
2. `semantic-release` calculates the next version from the Conventional Commits
   since the last `vX.Y.Z` tag (`main` → release, `develop` → `-beta.N`
   prerelease). Without any tag, the first release is always `1.0.0`; to
   continue an existing version line, tag the corresponding commit (e.g.
   `v3.0.0`) and push the tag before the first release.
3. The version bump (`package.json`) and `CHANGELOG.md` are committed, the tag
   is pushed and a GitHub release is created.

Never edit the `version` in `package.json` by hand. Use `feat:`/`fix:` for
minor/patch releases and a `BREAKING CHANGE:` footer (or `!`) for major
releases. Commit types like `docs`, `build`, `ci` and `chore` do not trigger a
release on their own.

## Conventions

- This is an Nx + pnpm monorepo with an Astro docs site.
- The docs (`docs/`) are deployed to GitHub Pages under a base path (e.g.
  `/<repository>`). Sidebar links in `astro.config.mjs` get the base path
  automatically; links in content and in the home page's hero actions do not —
  use relative links there. The docs' `lint` target checks their formatting.
- Commit messages and PR titles follow
  [Conventional Commits](https://www.conventionalcommits.org/) (PR titles are
  validated by the `Lint PR` workflow). Protect `main` with a ruleset and merge
  through pull requests (squash or rebase).
- GitHub Actions are pinned to full commit SHAs with the version as a comment —
  keep it that way when adding or updating actions. Do not use the
  `pull_request_target` trigger: GitHub blocks it in public repositories by
  default; use `pull_request`. Avoid dependency caches in the release workflow.
- Common tasks: `pnpm build`, `pnpm test`, `pnpm lint`, `pnpm format` (each maps
  to an `nx run-many` target).
