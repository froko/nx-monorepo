# Nx MonoRepo starter project

A solid starting point for your new Nx based MonoRepo.

## What's included?

- pnpm workspace
- Nx
- semantic-release
- GitHub Actions (pinned to commit SHAs) for linting PR titles with Conventional
  Commit rules, CI, Release and deploying the docs to GitHub Pages
- Arc42 documentation template with Astro Starlight
- AI assistant skills for writing ADRs, concept pages and keeping the arc42
  documentation in sync (see [Documentation skills](#documentation-skills))

## Prerequisites

- [Node.js](https://nodejs.org/) (see `.nvmrc`)
- [pnpm](https://pnpm.io/)

## Getting Started

1. Run the following command to create a new project-name

   `npx degit https://github.com/froko/nx-monorepo <project-name>`

2. Run `pnpm install`

3. Change into the project directory and create a first commit with

   ```bash
   git init
   git add .
   git commit -m "chore: initial commit"
   ```

4. Make it yours by changing some information in the following files
   - `README.md` (project name, description, usage instructions)
   - `package.json` (name, description, author, repository url)
   - `docs/astro.config.mjs` (title, social url)
   - `docs/src/content/docs/index.mdx` (title)

5. Commit your changes

   ```bash
   git add .
   git commit -m "chore: update project information"
   ```

6. Start adding projects and libraries

## Available commands on the root level

- `pnpm install` - Install all dependencies
- `pnpm format` - Format all projects
- `pnpm lint` - Lint all projects
- `pnpm build` - Build all projects
- `pnpm test` - Run all tests
- `pnpm affected` - Lint, Build & Test all affected projects
- `pnpm all` - Lint, Build & Test all projects

## Workspace structure

By default, the pnpm workspace comes with preconfigured directories for `apps`
and `libs`. You can add more directories or change the default ones by modifying
the `pnpm-workspace.yaml` file. Nx will automatically adhere to these changes.

## Releasing

Run the **Release** workflow (Actions → Release → Run workflow) on `main` (or
`develop` for `-beta.N` prereleases). It lints, builds and tests the workspace,
then semantic-release

1. calculates the next version from the Conventional Commits since the last
   `vX.Y.Z` tag,
2. commits the version bump and `CHANGELOG.md`, tags the release and creates a
   GitHub release.

Without a previous tag the first release is `1.0.0`. To continue an existing
version line, tag the commit the new history starts from and push the tag first,
e.g. `git tag -a v3.0.0 <commit> -m v3.0.0 && git push origin v3.0.0`. Together
with a `BREAKING CHANGE:` commit, the next release is then `4.0.0`.

## Repository setup

One-time steps after creating a repository from this template.

### Release bot (GitHub App)

The release pushes a commit and a tag to the protected `main` branch, which the
default `GITHUB_TOKEN` can't do. Use a GitHub App:

1. **Settings → Developer settings → GitHub Apps → New GitHub App**: any unique
   name, homepage URL of the repository, **Webhook → Active unchecked**,
   repository permissions **Contents**, **Issues** and **Pull requests**: _Read
   and write_, installable **Only on this account**.
2. Copy the **Client ID** (`Iv23li…`, not the numeric App ID) and create a
   private key under **Credentials → Key pairs → New key**. GitHub only keeps
   the public key; if you lose the private key, create a new one there.
3. **Install App** on the repository (_Only select repositories_).
4. Add the repository secrets `BOT_CLIENT_ID` (Client ID) and `BOT_PRIVATE_KEY`
   (the whole `.pem` content incl. the `BEGIN`/`END` lines):

   ```bash
   gh secret set BOT_CLIENT_ID --body "Iv23li..."
   gh secret set BOT_PRIVATE_KEY < path/to/key.pem
   ```

5. Add the app to the **bypass list of every ruleset that targets `main`**.
   GitHub applies all matching rulesets, and a bypass entry only exempts the app
   from the rules of its own ruleset — otherwise the release fails with
   _"Changes must be made through a pull request"_.

### Branch protection

Protect `main` with a ruleset: require pull requests, block force-pushes and
deletions, and require the status checks `Lint, build and test` and
`Validate PR title`.

### Docs on GitHub Pages

**Settings → Pages → Build and deployment → Source: GitHub Actions**. The `Docs`
workflow deploys the site on every push to `main` that touches `docs/` (or run
it manually). The site URL and base path are taken from the Pages settings.
Until Pages is enabled, the workflow skips the deployment with a notice instead
of failing.

## AI assistant support

This template ships with a vendor-neutral [`AGENTS.md`](./AGENTS.md) instead of
settings for any specific tool. It follows the [AGENTS.md](https://agents.md)
convention and is read automatically by several assistants (OpenCode, Cursor,
Aider, Gemini CLI, and others).

Assistants that look for their own instruction file can reuse `AGENTS.md`
without committing tool-specific config to the repo:

- **Claude Code** reads `CLAUDE.md` — add one containing `@AGENTS.md` (or a
  symlink) locally if you use it.
- **GitHub Copilot** reads `.github/copilot-instructions.md` — point it at
  `AGENTS.md` the same way.

### Documentation skills

The repository ships four assistant skills in
[`.claude/skills/`](./.claude/skills). Both Claude Code and OpenCode read this
folder, so the skills work in either tool without further setup. They help to
keep the documentation site in `docs/` consistent with the code:

| Skill                      | Use it to                                                                                                                                         |
| :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| `grill-me-with-docs`       | Stress-test a feature or architecture proposal against the existing arc42 chapters, ADRs, concepts and code, then write the agreed documentation. |
| `adr-write`                | Create, update or supersede an Architecture Decision Record and keep arc42 chapter 09, the glossary and the sidebar in sync.                      |
| `arc42-sync`               | Audit the arc42 chapters against the actual projects, build configuration and ADRs and fix documentation drift.                                   |
| `starlight-concept-writer` | Write or update an evergreen concept page for a domain entity, mental model or cross-cutting pattern.                                             |

A typical flow is to start with `grill-me-with-docs` for a new design: it
challenges the proposal and, once the design is agreed, writes the resulting
ADRs, arc42 updates and concept pages. Use `adr-write` and
`starlight-concept-writer` directly when the decision or concept is already
clear. Run `arc42-sync` after adding or moving projects or changing the CI
setup, and before a release.

The skills write to these places in `docs/src/content/docs/`:

| Folder       | Content                                                                                        |
| :----------- | :--------------------------------------------------------------------------------------------- |
| `arc42/`     | The twelve arc42 chapters, numbered `01-introduction-and-goals.md` to `12-glossary.md`.        |
| `decisions/` | One ADR per decision, named `NNNN-short-title.md` (see its `index.md` for the conventions).    |
| `concepts/`  | Evergreen concept pages that explain an idea independently of a single decision or a tutorial. |

The skills are plain Markdown files with a short frontmatter, so you can ask an
assistant to run one by name (e.g. "use the `adr-write` skill to record the
decision to use Astro Starlight") or adapt them to your project. Diagrams in the
documentation are written as fenced `plantuml` code blocks, which the docs site
renders through a local remark plugin.

### Generating richer configuration with Nx

Nx can additionally configure your repository for AI coding assistants. It sets
up the Nx MCP server, shared skills and an `AGENTS.md` (or assistant-specific
instruction file) so the assistant understands the workspace.

```bash
# Interactively pick the assistants to configure
pnpm exec nx configure-ai-agents

# Or configure specific ones non-interactively
pnpm exec nx configure-ai-agents --agents claude codex copilot --no-interactive

# Check whether existing configurations are up to date
pnpm exec nx configure-ai-agents --check
```

Supported agents include `claude`, `codex`, `copilot`, `cursor`, `gemini` and
`opencode`. Re-run the command after upgrading Nx to keep the generated
configuration current.

## References

- [pnpm](https://pnpm.io/)
- [pnpm Workspaces](https://pnpm.io/workspaces)
- [Nx](https://nx.dev/)
- [Nx AI integration](https://nx.dev/features/enhance-AI)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [semantic-release](https://semantic-release.gitbook.io/semantic-release)
- [Arc42](https://arc42.org/)
- [Astro](https://astro.build/)
- [Astro Starlight](https://starlight.astro.build/)
- [nx-dotnet-monorepo](https://github.com/froko/nx-dotnet-monorepo)
