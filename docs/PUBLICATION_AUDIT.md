# Publication and security audit

Audit of the private source repository's snapshot (default branch, 115 commits) before this public copy was created
on 19 Dec 2026. The public repository was built from a clean export of the source tree (`git archive`), so it has a
fresh history and shares no commits, branches or remotes with the source. The source repository was only read.

## Method

1. Full-history scan (every added line in every commit, all branches) with regular expressions for: provider key
   formats (Anthropic, OpenAI-style, Google, GitHub, AWS, Resend, Netlify), private-key headers, connection strings with
   embedded passwords, high-entropy tokens, key=value secrets, emails and Indian mobile numbers.
2. History file-name scan for committed `.env` files, keys, dumps, backups, spreadsheets, audio and local database files.
3. Triage of every hit by file and context (values were not printed in reports).
4. Content review of the working tree to decide what to publish, rewrite or exclude.
5. On the public copy: `detect-secrets` (all files), the project's own secret and server-code-in-bundle checks
   (`npm run verify`), a targeted scan for owner identity, domains, hosting identifiers and personal names, image
   metadata check, `npm audit`, and a production-dependency license listing.

## Findings

| # | Finding | Severity | Resolution |
| --- | --- | --- | --- |
| 1 | No provider API key, token, private key or credentialed connection string found in any commit | none | no rotation required on this evidence |
| 2 | Only committed `.env*` file in history is `.env.example` (placeholders) | none | kept, rewritten with neutral hosts |
| 3 | Owner's business mailbox and name appear in site config and in two internal docs | medium (personal data) | removed; neutral `support@kartha.example`; docs excluded |
| 4 | Production domain, DNS inventory and migration log (registrar, nameservers, email records) | high if published | excluded; domain replaced by `kartha.example` everywhere |
| 5 | Commercial documents: pricing and margin analysis, launch decisions, legal review, language review | high if published | excluded |
| 6 | Operational reports: production hardening, Exotel readiness and failover, go-live notes, health reports, backlog, audit notes naming the hosting setup and a real pilot clinic | high if published | excluded; replaced by newly written docs derived from the code |
| 7 | Agent instruction files and local start scripts with internal workflow and environment detail | low | excluded |
| 8 | A pilot clinic's name was used as a fixture in tests and docs | medium | replaced by a fictional name in code and tests |
| 9 | Marketing pages with pricing, draft legal terms and the demo-request form | medium | excluded; minimal home page and neutral site config instead |
| 10 | Test fixtures: emails, phone numbers, connection strings | low | reviewed: all synthetic (`example.com`/`.example`, reserved-looking numbers, localhost); one personal-looking name changed |
| 11 | Git authorship in source history uses a personal email | low | not carried over: history not copied |
| 12 | Dependency advisories: 1 high (`tar`, dev tooling) | high (dev only) | fixed with an npm `overrides` entry (tar 8.1.10); tests, build and verify re-run |
| 13 | Dependency advisories: 12 moderate in build/dev chains | moderate | open; documented in SECURITY.md; only fix offered is a major downgrade |
| 14 | `UNLICENSED` project, LGPL-3.0 `sharp-libvips` (optional binary used by Astro image tooling), MPL-2.0 `lightningcss`, OFL fonts | info | no license added for this project (owner decision); third-party licenses are permissive or file-level copyleft and unmodified |

## Results on the public copy

| Check | Result |
| --- | --- |
| `astro check` (type checking) | 0 errors, 0 warnings |
| `vitest run` | 733 passed, 6 skipped (real-PostgreSQL tests need a local server), 0 failed |
| `astro build` | 12 pages built |
| `scripts/verify-build.mjs` | all checks passed (metadata, links, bundles free of server code, secret patterns over 190 files) |
| `detect-secrets` | 25 files flagged, all false positives reviewed (local default `postgres:postgres@127.0.0.1`, placeholder `'mock'`/`'simulator'` values, UI strings, test fixtures) |
| Identity / infrastructure term scan | clean |
| `npm audit` | 0 high or critical; 12 moderate (see above) |
| Linting | not run: the project has no linter configured and none was added |

The baseline before sanitising was 755 passed / 6 skipped. The difference is the 22 tests of the removed marketing
copy file; no security or behaviour test was removed or weakened.

## Second pass before publication (19 Dec 2026)

Re-run independently on a fresh clone of the snapshot, not copied from the table above:

| Check | Result |
| --- | --- |
| `npm ci` then `npm run verify` | exit 0: `astro check` 0 errors and 0 warnings (1 hint), 733 tests passed and 6 skipped in 29 files, 12 pages built, post-build checks passed |
| Targeted identifier scan (phone-number tails, hosting and provider identifiers, the production domain and tunnel host, real clinic names, personal email addresses) | no hits in code, tests, configuration or `docs/`; the only matches were code terms such as `ExoPhone`. The README names the founder and links the public website (mykartha.com) and GitHub profile on purpose |
| Pattern scan for provider key formats, private-key headers and credentialed connection strings | only synthetic test fixtures (`sk-ant-must-not-leak`, `user:pw@`, `SECRETPW`) |
| Email and phone scan outside reserved domains | none; every address uses `example` or `.example` and every number is a fictional test value |
| Tracked files by type | no `.env` other than `.env.example`, no dumps, spreadsheets, audio or archives; images are the site icons and the screenshots added for this README (PNG metadata checked: image data only) |
| Mermaid diagrams (all 6, parsed and rendered with `mermaid`) | one diagram in `docs/ARCHITECTURE.md` failed to parse (a `;` inside a message) and was fixed |
| Relative links and anchors in all markdown files | 31 checked, 0 broken |
| Screenshots | taken from a local run against a throwaway in-memory database with fictional data; no production system was opened |

## Not covered / limits

- Regex and entropy scanning can miss a secret in an unusual format. `gitleaks` and `trufflehog` were not available
  in the audit environment. Re-run one of them in CI.
- The audit cannot see provider or hosting dashboards, so it cannot say whether any credential was ever shared by
  another route (chat, email, screenshots) or whether keys have been rotated.
- Third-party service behaviour (Exotel, DLT, Anthropic, Gemini, Resend, Google) was not exercised.
- No penetration test or independent review was done.

## Decisions left to the owner

1. Choose a license (none is added here, so no open-source license is granted).
2. Confirm or remove the README paragraph about one pilot clinic.
3. Secret scanning, push protection and private vulnerability reporting are switched on through the GitHub API when
   the repository is published; confirm in the repository's Security settings.
