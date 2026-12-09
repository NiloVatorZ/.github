# Contributing to NiloVatorZ

Thank you for your interest in contributing to **NiloVatorZ**! Whether you are improving a web platform, refining an AI/computer-vision pipeline, documenting a STEAM curriculum, or designing hardware enclosures, we value clear, human-first engineering.

Please read our [Code of Conduct](./CODE_OF_CONDUCT.md) before participating.

---

## Before You Start

1. **Check existing issues & discussions** to see if someone is already working on the problem or proposal.
2. **Open an issue first** for major features or architectural changes using our issue forms so we can align on scope and UX before you invest time coding.
3. **Keep sensitive disclosures private**: Never post security vulnerabilities in public issues or pull requests—follow [`SECURITY.md`](./SECURITY.md).

---

## Development Workflow

1. **Fork & Clone** the target repository (or create a branch if you are an organization member).
2. **Branch Naming** — Create a focused branch from the default branch using one of these prefixes:
   - `feat/<short-topic>` — New features or capabilities
   - `fix/<short-topic>` — Bug fixes
   - `docs/<short-topic>` — Documentation, curricula, or README updates
   - `chore/<short-topic>` — Tooling, CI, or dependency maintenance
   - `refactor/<short-topic>` — Code improvements without behavior changes
3. **Commit Messages** — Use [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat(shebr): add bilingual filter state persistence`
   - `fix(checkin): handle GPS permission denial gracefully`
   - `docs(readme): clarify Supabase local setup steps`
4. **Keep PRs Focused** — Prefer small, single-purpose pull requests over large mixed changesets.

---

## Quality, UX & Verification Expectations

Every contribution across NiloVatorZ repositories should uphold:

- **UX-First Thinking:** Interfaces and developer docs should be clear, accessible, and free of unnecessary complexity.
- **Bilingual Awareness (where applicable):** For user-facing Arabic/English products (such as Shebr), verify both `RTL` (`ar`) and `LTR` (`en`) layouts do not break or clip text.
- **Brand Integrity:** When referencing brand assets or colors, follow the official NiloVatorZ color system (`#0066FF`, `#00C853`, `#FF1E1E`, `#000000`, `#FFFFFF`) and never alter logo proportions or append "Technologies" to `NiloVatorZ`.
- **Checks Pass Locally:** Run the repository's linter, typechecker, tests, and build before opening your pull request.
- **No Secrets or Credentials:** Never commit `.env` files, API keys, service role tokens, or private datasets.

---

## Pull Request Review Process

1. Fill out the [Pull Request Template](./PULL_REQUEST_TEMPLATE.md) completely, including screenshots or recordings for any UI change.
2. Link any related issues (`Closes #123`).
3. Ensure automated CI checks pass.
4. Maintainers will review your PR, suggest any refinements, and merge once approved.

Welcome to the ecosystem—let's build the future together!
