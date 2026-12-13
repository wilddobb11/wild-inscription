# Project status and handover

Last updated: 2026-12-12. This file is the single place to resume the project from scratch: a new computer, a new contributor or a new AI session. Keep it current when something ships or a decision changes.

## Where things stand

- **Urgent: the published site returns 404 (seen 2026-12-12).** Every path under https://wilddobb11.github.io/wild-inscription/ answers "There isn't a GitHub Pages site here". The repository is public, the Pages API reports the site as `built`, GitHub's status page reports Pages as operational, and the last Deploy run (manual, 2026-12-05, commit `d26e8d9`) succeeded. The cause is unknown. Next steps: look for a notice from GitHub (email and the repository's Settings → Pages), run the Deploy workflow again, and contact GitHub Support if it stays down.
- **Hosting (pre-launch):** GitHub Pages at the address above, deployed by GitHub Actions (`.github/workflows/deploy.yml`) on every push to `main`. The site last passed live browser tests on 2026-12-03.
- **Editing:** Pages CMS (https://app.pagescms.org, free plan) is installed on this repo and edits `data/products.json` and `data/settings.json`. Each save is a commit that triggers a deploy.
- **Verified live on 2026-12-01:** price edit, hiding a product, new product with photo, and the failure path (duplicate name → deploy blocked, site kept the previous version, issue "La página no se publicó" opened, recovered after fixing). Details are in the "Brainstorming record" of `docs/superpowers/specs/2026-11-30-catalog-cms-design.md`.
- **Catalog:** 42 products, 1 hidden, 7 visible ones without a price.
- **Testing:** unit tests, browser tests on five profiles (desktop Chrome, Pixel 7, Firefox, WebKit, iPhone 14), axe accessibility checks and Lighthouse budgets. The `Quality` workflow (`.github/workflows/quality.yml`) runs them on every pull request. See [testing-plan.md](testing-plan.md) for priorities and [testing-log.md](testing-log.md) for results.
- **Dependencies:** Dependabot proposes weekly updates for npm and GitHub Actions; the owner merges them.

## Pending work

Tracked as GitHub issues: https://github.com/wilddobb11/wild-inscription/issues

| # | Item | Priority |
|---|---|---|
| (no issue) | Restore the published site (see "Where things stand") | Urgent |
| [#6](https://github.com/wilddobb11/wild-inscription/issues/6) | Replace placeholder contact data (WhatsApp `573000000000`, email, city, socials) | Launch blocker |
| [#7](https://github.com/wilddobb11/wild-inscription/issues/7) | Verify GPS stripping with a real phone photo | High |
| [#8](https://github.com/wilddobb11/wild-inscription/issues/8) | Hand over editing to the editor (invite, guide, hide prototypes) | High |
| [#9](https://github.com/wilddobb11/wild-inscription/issues/9) | Launch phase: Cloudflare Pages + custom domain | Next phase |
| [#10](https://github.com/wilddobb11/wild-inscription/issues/10) | Optional: email the editor when a deploy fails | Optional |
| [#11](https://github.com/wilddobb11/wild-inscription/issues/11) | Minor polish backlog from code reviews | Low |
| [#12](https://github.com/wilddobb11/wild-inscription/issues/12) | Later: evaluate Astro | Later |

Manual checks that need the owner's devices, also listed in the testing plan: a real order through WhatsApp, how WhatsApp handles a long `wa.me` link, real Safari and Android phones, and a screen reader pass.

## Key decisions (summary)

The full reasoning is in the design spec and its Brainstorming record.

- Real store site: customer text in Spanish, prices in integer COP.
- Checkout is WhatsApp-only: cart → pre-written message → `wa.me`. No forms, no backend, no email orders.
- The catalog is edited by a non-programmer through Pages CMS (invited by email, no GitHub account).
- Vanilla ES modules with zero runtime dependencies. Dev-only tooling: ESLint, Prettier, `tsc` checkJs, `node --test`, Playwright, axe, Lighthouse CI.
- Deploys are gated: photo cleanup → `npm run check` → build `_site/` (hidden products and tooling files removed) → deploy. A failure keeps the last good version and opens an issue. Browser tests and Lighthouse run on pull requests only, so deploys stay fast.
- Hosting phases: (1) pre-launch on GitHub Pages (owner accepted the terms risk); (2) launch on Cloudflare Pages together with the custom domain; (3) maybe Astro later.
- The repo doubles as a portfolio: case-study README, MIT license for code, photos/logo/brand reserved.
- Commits use the GitHub noreply email (`358526829+wilddobb11@users.noreply.github.com`).

## Setting up on a new computer

1. Install Git, Node.js ≥ 22 and the GitHub CLI; run `gh auth login`. Pushing changes to workflow files also needs `gh auth refresh -s workflow`.
2. `git clone https://github.com/wilddobb11/wild-inscription.git && cd wild-inscription`
3. `git config user.name "Wild"` and `git config user.email "358526829+wilddobb11@users.noreply.github.com"`
4. `npm ci`, then `npm run check` (must pass) and `npm run serve` (preview at http://localhost:8000/).
5. For the browser tests: `npx playwright install chromium firefox webkit` once, then `npm run test:e2e`.
6. Optional: the two photo-cleanup tests are skipped without ImageMagick. On Windows they can be run in WSL with ImageMagick and Node installed.

Everything else lives on GitHub: the site, workflows, CMS config, docs and issues. Pages CMS runs in the browser.

## Working with an AI assistant (Claude Code)

The repo's `CLAUDE.md` has the project guidance. These owner preferences live in local Claude settings, so restore them on a new machine:

- **Language rule (all projects; put it in `~/.claude/CLAUDE.md`):** replies shown to the owner in the terminal are in Spanish. Everything produced (code, identifiers, comments, commits, docs, pages, artifacts) is in English. A project may define an exception; for this one, the site's customer-facing text stays Spanish.
- **AI role:** the AI codes the whole site, production-ready, and asks for the decisions and data it needs. The owner decides and supplies photos, contact data and account actions. Changes go through branches and pull requests that the owner merges; the AI never merges.
- **Verification:** run `npm run check` and look at the page in a browser before calling anything done.
- **Brainstorming record:** after a meaningful decision, append a short English Q&A entry (no code) to the "Brainstorming record" at the end of the design spec.
