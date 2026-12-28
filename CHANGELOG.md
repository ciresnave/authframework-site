# Changelog

Versions follow the portfolio rule: every pushed change bumps the version; pre-1.0 the second number is the
breaking-change number. The PM allocates the number at gate time.

## 0.1.7 - 2026-12-28

Number provisional until pm-assist confirms at the gate. Not breaking.

- Clears the Dependabot `domutils` and `css-what` alerts with an `overrides` entry for `svgo` (`css-select` 7.0.0, `css-what` ^8.1.0); `npm audit` reports 0 vulnerabilities. Drop the override once a `svgo` release does not need it.
- astro ^7.5.3, @playwright/test ^1.66.1, @types/node ^26.6.12, `.nvmrc` 26, lockfile refreshed. `engines.node` is now >=22.23.4, which astro 7.5 requires.

## 0.1.6 - 2026-12-16

Number provisional until pm-assist confirms at the gate. Not breaking.

- `/authant`: the AuthAnt one-page brand page (ROADMAP row 4 of the foundation site, decision 251 B; hosting route approved by pm-web 2026-12-16). It reads as the project's page on authframework.dev too; binding `authant.net` to it is a PM and CireSnave Cloudflare step, not done here. Reuses the build-time crates.io read and the claim tags; adds claim id `authant-brand`.

## 0.1.5 - 2026-12-14

Number provisional until pm-assist confirms at the gate. Not breaking.

- Hosting is Cloudflare Workers static assets, not Pages (PM ruling 2026-12-14): `wrangler.jsonc` added (assets `./dist`, 404 page, no-trailing-slash URLs, `previews`, custom domain `authframework.dev`); `docs/DESIGN.md`, `README.md` and the `_headers` comment updated. Not deployed.
- npm: astro 7.5.1, @astrojs/check 0.9.12, @playwright/test 1.66.0, @axe-core/playwright 4.14.1, plus transitive updates. typescript stays 6.0.3 (`astro check` refuses 7); @types/node stays on 22, the Node version the site builds with.
- CI: actions/setup-node v7.2.0; advisory CodeRipper `portfolio` job pinned to `0f858a83` (installs coderipper 0.48.27).

## 0.1.4 - 2026-11-18

Number provisional: waiting for the PM's allocation line before the merge.

- Install page (`/install`), from the recorded quickstart run in `docs/recordings/`: the commands, the README's program unchanged, what it printed (`Token is valid!` only; the permission line did not print, shown without a guess at why), and the README's own pinned dependency line failing to resolve. No crate version is written on the page. Two claim ids added (`install-*`); DESIGN Install row replaced.
- `tests/install.spec.ts` pins that: no `rc` version string other than the README's quoted pin, the recorded output present, and the redacted recording holds no home-directory path.

## 0.1.3 - 2026-11-18

Number provisional until the PM allocates it at the gate.

- Features page (`/features`): the protocol table, storage and web-integration flags and the SAML platform note, read at build time from the published tarball of the version the site names (`src/lib/tarball.ts`). The build fails if the tarball cannot be read or if a `src/` module path `PROTOCOLS.md` names is absent from it.
- `docs/DESIGN.md` Features rows updated: `FEATURE_FLAGS.md` is not in the rc217 tarball, so storage and web rows read `Cargo.toml` `[features]` and the SAML row reads `PROTOCOLS.md`. Four claim ids added (`features-*`).
- Install page still waits for a recorded quickstart run (this lane runs no cargo; asked the PM).

## 0.1.2 - 2026-11-16

- dependencies: astro 7.4.4 -> 7.4.7 (dependabot #4).

## 0.1.1 - 2026-11-16

CI only; number provisional until the PM stamps it at the gate (no version files touched).

- CI workflow: the advisory CodeRipper `portfolio` job moves to the shared workflow at coderipper c72a6e0 (0.47.5). No `.coderipper.toml` or rule-name references here, so the rule-id migration changed nothing.

## 0.1.0

- (fixed before merge) long advisory text no longer overflows at 360px wide.

- Astro scaffold per `docs/DESIGN.md`: home, maturity and security pages, a 404, and `src/config.ts` as the one
  place names live. Versions and the advisory list are read from crates.io and the GHSA API at build time; the
  build fails if either cannot be read.
- Four CI jobs on hosted runners (tree-freshness guard, `astro check`, `astro build`, Playwright + axe), actions pinned to SHAs.
- `tests/claims.spec.ts`: every fact element must carry a `data-claim` id from `src/claims.ts`, with a deliberately untagged control.
- Not yet: Features and Install pages (need the pinned version's tarball and a recorded quickstart run).
