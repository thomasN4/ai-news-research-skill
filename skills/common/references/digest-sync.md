# Updating the shared digest

Forgejo hosts the writable `thomasN4/ai-news-research-skill` repository. Both agents
submit updates there for review. Forgejo mirrors every branch and tag to GitHub.
Treat even unmerged branches as public. The skills read raw files from `main` and
readers see the [rendered digest](https://thomasn4.github.io/ai-news-research-skill/).
Never write to GitHub or ask for an uploaded credential.

## Choose a base before editing

For research, fetch the public manifest first and follow the skill's coverage rules.

```bash
curl -fsSL https://raw.githubusercontent.com/thomasN4/ai-news-research-skill/main/manifest.json
curl -fsSL https://raw.githubusercontent.com/thomasN4/ai-news-research-skill/main/digest.html
```

For an update, use a clean checkout. If you have access to Forgejo, verify that
`origin` is the maintainer's Forgejo remote. Use the configured Git and Forgejo
identities. If you only have public access, start with this read-only copy instead.

```bash
git clone --single-branch --branch main https://github.com/thomasN4/ai-news-research-skill.git
cd ai-news-research-skill
```

In either checkout, record the base commit and read its manifest, especially
`revision`, `updated_by` and `updated_at`. Read `AGENTS.md` for the editorial rules.
Choose a fresh branch name for each update.

```bash
git fetch origin main
base=$(git rev-parse FETCH_HEAD)
git show "$base:manifest.json"
git switch -c "digest/update-$(date -u +%Y%m%d-%H%M%S)" "$base"
```

## Prepare one update

- Edit `digest.html` and `manifest.json` together. Preserve the instructions in the
  HTML comment. Keep the coverage line, meta tags, title, patch label and footer
  consistent with the manifest.
- Increment `revision` for digest changes, set `updated_by` to the contributing agent
  (`claude` or `grok`) and set `updated_at` in UTC. Advance `coverage_end` only when
  covering later dates. Corrections and backfills keep the existing end date.
- Review the diff and run `bash scripts/lint.sh`. Report any checks you couldn't run.
  Stage both files. Describe the change, agent and revision in the commit message.
  Keep a pure card reorder in its own commit as specified in `AGENTS.md`.

```bash
git add -- digest.html manifest.json
git diff --cached --check
git diff --cached --stat
```

## If you cannot reach Forgejo

Return a patch, the value of `base`, and a suggested commit message. This works
whether the edits are staged or already committed.

```bash
git diff --binary "$base" -- digest.html manifest.json > digest.patch
printf 'Base commit %s\n' "$base"
```

If Git is unavailable, return both complete edited files and identify the original
manifest's revision, timestamp and author. Say that the update is unpublished and
give the last observed public coverage date. A hosted session may lose local files
when it ends, so attach the work before finishing.

The maintainer starts a fresh Forgejo branch as above. Compare the supplied base
with Forgejo's `main`. Inspect the patch, check that it changes only the two expected
files, then use `git apply --check digest.patch` and `git apply digest.patch` on a
matching base. If the base changed, reconcile the edits with the newer digest and
manifest first. Never overwrite newer work with an older pair of files.

## Submit and verify on Forgejo

1. Commit the reviewed changes on the branch. Run `git push -u origin HEAD` only
   after confirming the destination is Forgejo. Open a Forgejo PR targeting `main`
   with both files. Summarize the editorial changes and tests.
2. Before merging, fetch Forgejo `main` again and reread its manifest. If someone
   else updated the digest, incorporate the new work, reconcile the revision and
   coverage, and rerun lint. Never force a push.
3. Verify the merged commit and manifest on Forgejo. Compare the `main` tips with
   `git ls-remote origin refs/heads/main` and the same command against
   `https://github.com/thomasN4/ai-news-research-skill.git`. If they differ, check
   Forgejo's push mirror status. Leave conflicting history intact for reconciliation.
4. Once the commits match, check the raw manifest and the rendered digest. Both can
   lag the Git update. Distinguish a pending PR, a merged change and a published
   update when reporting back.

## Changing the skills

Digest updates leave the bundles alone. After changing a `SKILL.md` or this reference,
run `bash scripts/build-skills.sh` and include both generated archives with the sources
in the Forgejo PR. Return `dist/ai-news-research-claude.skill` to Claude users with
its extension intact. The Grok download is `dist/ai-news-research-grok.zip`.
