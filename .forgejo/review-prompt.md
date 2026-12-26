# Reviewing the AI news digest

Read the base revision's `AGENTS.md` and `README.md` first. For digest changes,
compare the manifest and changed cards with their surrounding sections, roundups,
themes and gaps. A reader may use this digest as their only account of an event.

## Editorial checks

- Distinguish event dates from reporting dates. An old incident goes in its original
  month. Check the new roundup for a pointer and any separate disclosure card for
  independent news value and reciprocal references. Papers and reports can be events.
- Check whether each changed claim is supported at the stated level of confidence.
  Look for secondhand claims presented as CONFIRMED, quotations without attribution,
  circular corroboration, and confusion between announcement, availability and uptake.
  Distinguish a lab's result from an independent replication. Flag a source mismatch
  only with evidence. An inaccessible link alone says nothing about the claim.
- Look for omissions or contradictions introduced by edits, such as resolved gaps
  left open, stale summaries, lost caveats, or corrections recorded as revision history.
  Review ambiguous chronology and the intent of whole-window roundup markers.
- Check revision and coverage against the base. Backfills and corrections advance the
  revision while keeping the end date. A forward extension must cover the advertised
  window. Both digest files belong in the same PR.

## Publishing and verification

- Forgejo accepts writes. GitHub mirrors all branches and tags, hosts Pages, and
  serves the two public raw URLs. Check for private deployment details in tracked
  files and bundles, including files intended only for automation.
- For skill changes, check the shared reference, install instructions and generated
  archives together. Preserve the archive root, the Claude and Grok extensions and
  the exclusion of the live digest. Docs and digest edits alone need no rebuild.
- `scripts/lint.sh` checks markup, Markdown, shell scripts, metadata agreement,
  required card fields and definite ordering. Focus on what those checks miss. For
  changes to lint logic, check the edge cases in `tests/test_digest_lint.py`.
