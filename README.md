# ai-news-research-skill

Shared state — plus the skills that read and write it — for keeping two assistants current on
AI news. Grok has live X access and feeds verbatim, sourced material *into* the digest; Claude
has no X access and a training cutoff well before these events, so it reads the digest and
reasons with it. The digest is the interface between them.

**Reading the digest:** <https://thomasn4.github.io/ai-news-research-skill/> renders it in a
browser. The raw URL the skills fetch is served as `text/plain`, so it shows source instead.

**Installing:** see [INSTALL.md](INSTALL.md).

## Where to make changes

**Forgejo is the upstream repository.** Maintainers work on branches there and merge
pull requests into `main`. The [public GitHub mirror](https://github.com/thomasN4/ai-news-research-skill)
serves the installable bundles, the raw files for both skills and the Pages site for readers.
Make all changes on Forgejo, including changes proposed from a hosted chat.

Forgejo mirrors **all branches and tags** on push and retries hourly. Treat every
branch as public. Pages publishes from the root of `main`. Issues, PRs and reviews
are managed on Forgejo and do not sync back. The mirror uses a repository deploy key.
GitHub allows deploy keys to bypass its PR requirement, so keep this the only writable
deploy key. A separate ruleset prevents the mirror from deleting or rewriting `main`.

In a maintainer checkout, `origin` points at Forgejo and `github` is an optional remote
for inspecting the mirror. Leave the push mirror's branch filter empty. Excluding a
branch can delete it on GitHub and close its PR. If a merge hasn't appeared, compare
both `main` commit IDs, then check **Settings → Repository → Mirror Settings** on Forgejo.
If the histories diverged, reconcile the GitHub changes on a Forgejo branch before retrying sync.
Once the commits match, raw file caches and the Pages deployment may still need time.

## Layout

```text
├── digest.html                       the digest, fetched live by both skills
├── manifest.json                     cheap freshness check; read this before the digest
├── index.html                        redirect to digest.html, so the Pages URL lands on it
├── .nojekyll                         no Jekyll build; digest.html is self-contained
├── INSTALL.md
├── AGENTS.md                         conventions for agents working on this repo
├── skills/
│   ├── common/references/
│   │   └── digest-sync.md            Forgejo PRs, offline handoff and publication checks
│   ├── claude/ai-news-research/SKILL.md
│   └── grok/ai-news-research/SKILL.md
├── .forgejo/workflows/lint.yml        checks on upstream PRs and main
├── .github/workflows/lint.yml         checks on the public mirror
├── .markdownlint-cli2.jsonc           Markdown lint configuration
├── .htmlvalidate.json                HTML validation configuration
├── scripts/
│   ├── build-skills.sh               skills/ → dist/
│   ├── lint.sh                       the same checks locally and in CI
│   └── lint-digest.py                digest metadata and card checks
├── tests/test_digest_lint.py          regression checks for the digest linter
└── dist/
    ├── ai-news-research-claude.skill  what you upload to Claude (.skill, not .zip —
    │                                  it's what shows the "save skill" button)
    └── ai-news-research-grok.zip      download container for the two Grok files
```

| File | Purpose |
| --- | --- |
| `manifest.json` | `coverage_start`, `coverage_end`, `updated_at`, `updated_by`, `revision`. A few hundred bytes, so an agent can check freshness without fetching the full digest. |
| `digest.html` | Sourced chronology of AI developments, each dated by when it happened rather than when it was disclosed, every item tagged CONFIRMED or REPORTED. Carries its own `coverage-start`/`coverage-end` meta tags and an instructional comment block for whichever agent regenerates it. |

## Conventions

- **Manifest first.** If `coverage_end` predates the period in question, don't fetch the digest —
  search instead.
- **Fix cards in place.** New months get added. When an existing card is wrong or stale,
  correct the card itself and say what changed in the commit message; git holds the history.
  The gaps box lists only what is still open, unverified or deliberately not covered. The
  digest records the current state only; its history lives in git. The comment block's
  instructions and coverage line, the `coverage-end` meta tag, and the visible patch label are
  preserved across regenerations.
- **Publish both files together.** A single Forgejo PR keeps the manifest and the digest
  at the same revision when the mirror updates.
- **CONFIRMED vs REPORTED is load-bearing.** A digest full of unverified claims is worse than a
  stale one. Items get upgraded to CONFIRMED only when corroboration actually appears.
- `revision` is bumped on every write and `updated_by` set to the agent that wrote it (`claude`
  or `grok`). `git log --oneline digest.html` is the audit trail.

Both skills read public files without credentials. When a session can't reach Forgejo,
it returns a patch and the base commit for a maintainer to review and submit upstream.
See [the shared update procedure](skills/common/references/digest-sync.md).

## Why the digest isn't bundled in the skills

Both skills fetch `digest.html` from its raw URL at runtime and neither ships a copy. So a digest
push — the frequent operation, and the point of the repo — never invalidates the installed
bundles, and there is exactly one copy of the digest to keep honest. The cost is that an
unreachable raw URL leaves the agent with no baseline at all; both SKILL.md files handle that by
saying so out loud and falling back to search, rather than reasoning about post-cutoff events
from memory.

`dist/` therefore only needs rebuilding when a `SKILL.md` or `digest-sync.md` changes — never on
a digest update:

```bash
bash scripts/build-skills.sh
```

Docs and skill edits are not digest revisions: `revision` in the manifest tracks digest content
only, so a commit like this one leaves it alone.

## Linting

Forgejo Actions and GitHub Actions run the same script on pushes to `main` and pull requests.
It checks Markdown with markdownlint, HTML with html-validate, shell scripts with ShellCheck,
and the digest's metadata and cards.
Markdown line length is unrestricted to accommodate prose and source URLs; the other
default rules apply.

Digest checks require the coverage meta tags, instructional comment, and visible patch
label to agree with `manifest.json`, and the title, patch label, and footer to carry its
revision. Every event card must be in a month section and have a heading, date, a consistent
CONFIRMED/REPORTED chip, and a source link.

Within each month section, the linter rejects definite chronological inversions. Ranges
and arrows sort on their start; `early`/`mid`/`late` use the 5th/15th/25th. Bounds such as
`by Sep 24` or `on or before Jan 13` are compared only when their ordering is certain.
`~` dates have no defined tolerance, so their relative order is left to review. An ambiguous
card between two definitely reversed cards does not hide the inversion.

Mark whole-window summaries with `data-roundup="true"` on their `.ev` divs; these belong
after dated events and before month-only dates such as `Mar` or `Mar (ongoing)`. An ordinary
event can span the same window, so date spans alone never imply a roundup. Unknown date
formats fail with a line number rather than silently bypassing the check. If coverage
spans multiple years, add `data-year="2026"` (with the appropriate year) to each month section.
The checks validate structure, metadata, and definite ordering; event dating, ambiguous
ordering, corroboration, and source availability still need review.

To run the same checks locally, install Node.js 22.22+ or 24.8+ (with npm), Python 3, and
ShellCheck, then run:

```bash
bash scripts/lint.sh
```

The script downloads pinned markdownlint and html-validate CLIs via `npx` on its first run.
