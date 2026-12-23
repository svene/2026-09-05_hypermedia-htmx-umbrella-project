# Analysis Baseline

AI-facing tracking file (see `docs/ai/` — kept separate from the user-facing
docs in `docs/`, moved here 2026-09-12). The commit each project was at **when
the `docs/*.md` files were last written**. When a project gains new commits
later, diff from the hash recorded here to see what the umbrella docs still
need to catch up on.

- Analysis date: **2026-12-23** (one new row, `hypermedia-quarkus-jablona-demo`:
  the person app with Java templates in Jablona — new catalog entry, comparison
  rows and `docs/History.md` Phase 9. The other rows were not swept.)
- Previous analysis date: **2026-12-11** (8 rows moved: every Hono-using project merged
  a Hono 4 → 5 upgrade (PR #1 each) — `hono` pinned to 5.0.1, `@hono/bun` for
  `serveStatic`, `moduleResolution: "bundler"`, `node:22` Docker build stages;
  reflected as "Hono 5" in the `docs/Variants.md` stack lines and in
  `docs/Learnings.md` #10. `hypermedia-quarkus-browser-hono` also gained a
  pointer to `svene/2026-12-06_tta`, now home of the general rules — noted in
  its `docs/Variants.md` status line. The 5 pure-Java pattern projects and the
  docs project had no new commits.)
- Previous analysis date: **2026-09-12** (baseline re-synced to each project's current
  HEAD; the 2026-09-06 Thymeleaf build-out and the 2026-09-07 per-project
  `playwright/` additions (WP-T12) are reflected — neither changes doc-relevant
  content beyond what the umbrella docs already cover. The full WP22 rename —
  all 11 `ssfe-*`/`hda-*` repos, WP-T13 through WP-T23, plus every follow-up
  fix found during the post-WP22 review (missed `SSFE-Patterns` subtitles,
  stale copy-pasted README titles, a leftover `HDA` acronym, a stale
  `JSX`→`Hono` wording fix) — is reflected. Re-ran this `update-docs` sweep
  2026-09-12 and found 9 of the 13 rows had a stale hash left over from a
  follow-up commit that landed after that row was last bumped; all pure
  renames/internal-path/wording fixes, already covered by the doc updates
  made in the same turns — no new doc-relevant content, just caught-up hashes.
  Also reflects the plain-JTE variant's build-out (2026-09-12, with Claude):
  the last remaining `docs/ai/wip.md` TODO, bringing `hypermedia-patterns-jte-htmx`
  from a 2-page WIP demo up to the full `s01/s03/s04/s05` course — `docs/Variants.md`,
  `docs/Variant-Comparison.md`, `docs/History.md` and `docs/Learnings.md` updated
  accordingly — and its follow-up integration into
  `2026-05-02_hypermedia-htmx-patterns-docs` (2026-09-12, with Claude): a new
  `00_JTE` sidebar entry ahead of `01_JTE-VC`, `extract-jte-snippets.js`, and 4
  pages, plus `docs:start`/`docs:end` markers + Docs back-links added to
  `hypermedia-patterns-jte-htmx` itself — `docs/Variants.md`'s jte-htmx entry
  and its docs-project entry (the latter was already stale, missing
  Thymeleaf/Qute coverage) both corrected). Re-ran this `update-docs` sweep
  again right after — all 13 rows already at their true current HEAD, zero
  new commits anywhere, nothing to update)
- All projects analysed on branch `main` unless noted.
- Project name = GitHub repo name under `github.com/svene/` (see
  [../Variants.md](../Variants.md) for links). The throwaway spike
  `2026-05-01_springboot-hono-docs` (local-only, superseded) is not tracked here.

| Project | Branch | Commit at analysis | Date | Subject |
|---|---|---|---|---|
| `2025-08-23_hypermedia-patterns-jte-htmx` | main | `b14c8ee` | 2026-09-12 | Built out the full `s01/s03/s04/s05` course, then added `docs:start`/`docs:end` markers + Docs back-links for the new docs-site integration (with Claude) |
| `2025-08-23_hypermedia-patterns-jte-vc-htmx` | main | `edbc335` | 2026-09-12 | WP-T14 — renamed from `…_ssfe-patterns-jte-vc-htmx` |
| `2025-08-23_hypermedia-patterns-thymeleaf-htmx` | main | `bb43829` | 2026-09-12 | WP-T21 follow-up — fixed 5 back-references to the renamed docs project (readme + 4 javadocs) |
| `2025-12-21_hypermedia-patterns-quarkus-qute-htmx` | main | `6169029` | 2026-09-12 | Follow-up sweep — fixed a missed `SSFE-Patterns` display subtitle in `s03d04mpalayout.html` |
| `2025-12-27_hypermedia-patterns-hono-htmx` | main | `d255d07` | 2026-12-11 | Hono 5 (PR #1): `hono` 5.0.1, `serveStatic` from `@hono/bun` 1.0.1 |
| `2025-12-31-springboot-hono-poc` | main | `8c79dee` | 2026-12-11 | Hono 5 (PR #1): `hono` 5.0.1, `serveStatic` from `@hono/bun` 1.0.1 |
| `2026-01-24_hypermedia-dynapage-demo` | main | `7a52c93` | 2026-12-11 | Hono 5 (PR #1): `hono` 5.0.1, `serveStatic` from `@hono/bun` 1.0.1 |
| `2026-03-07_springboot-graalvm-jsx-poc` | main | `b5dbe6b` | 2026-12-11 | Hono 5 (PR #1): `hono` 5.0.1 pinned, lock files regenerated |
| `2026-03-09_hypermedia-springboot-graalvm-hono-demo` | main | `5a8258d` | 2026-12-11 | Hono 5 (PR #1): `hono` 5.0.1 in the GraalJS `ssr.js` bundle; Docker build stage on `node:22` |
| `2026-03-15_hypermedia-quarkus-graalvm-hono-demo` | main | `3073f00` | 2026-12-11 | Hono 5 (PR #1): `hono` 5.0.1 for the SSR bundle run in GraalJS |
| `2026-05-02_hypermedia-htmx-patterns-docs` | main | `70d5605` | 2026-09-12 | Added the plain-JTE variant — `00_JTE` sidebar entry, `extract-jte-snippets.js`, 4 pages (with Claude) |
| `2026-09-03_hypermedia-springboot-browser-hono` | main | `8da0f5c` | 2026-12-11 | Hono 5 (PR #1): `hono` 5.0.1 in the browser bundle; Docker build stage on `node:22` |
| `2026-09-03_hypermedia-quarkus-browser-hono` | main | `73363ba` | 2026-12-11 | Hono 5 (PR #1); earlier, README/docs point to `svene/2026-12-06_tta` for the general rules |
| `2026-12-23_hypermedia-quarkus-jablona-demo` | main | `5b20652` | 2026-12-23 | New variant: the person app on Jablona 0.1.0; four bugs of the original fixed, Apache 2.0 license |

## Refreshing the docs after upstream changes

This whole procedure is automated by the `update-docs` skill
(`.claude/skills/update-docs/SKILL.md`) — invoke it to sweep every project in
this table. The manual steps it follows, for one project (from that project's
working copy):

```sh
git log --oneline <recorded-hash>..HEAD
```

Anything listed is new since the analysis. Update `Variants.md` /
`History.md` / `Variant-Comparison.md` / `Learnings.md` as needed, then bump the
row above (hash, date, subject) and the analysis date.

To re-capture every hash at once, from a directory holding all the checkouts:

```sh
for d in */; do
  printf '%s\t' "${d%/}"
  git -C "$d" log -1 --format='%h%x09%cs%x09%s'
done
```
