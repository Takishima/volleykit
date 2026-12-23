# Create PR and Address Reviews

Open a PR for the current branch and address the findings of its [Pullfrog review](https://pullfrog.com/docs/pr-reviews) (one review covers code quality and architecture).

## Prerequisites

- Current branch must be pushed to origin
- Commits ready for PR (run `/build` first if needed)
- Self-check the "Recurring Findings" table in docs/REVIEW_CHECKLIST.md — those classes have each cost multiple review rounds when caught late

## Convergence Rules (read before any fix round)

Pullfrog re-reviews EVERY push to the PR — the `fix(review):` / `fix(ci):` prefixes do NOT suppress re-review; they only mark the commit's purpose. So each push costs a full review round. To keep rounds low:

1. **One push per round**: collect ALL fixes for a round (review + CI) into commits locally, then push once. Never push fixes one by one.
2. **No scope widening**: a review fix changes only what the finding requires. New gates, refactors, features, or cleanups a finding merely inspires go to a follow-up issue, not into this PR — widening creates fresh review surface and spawns new rounds.
3. **Record "Not taken" decisions**: for each finding you deliberately don't implement, state the rationale in the commit message or a PR comment. The reviewer is instructed not to re-raise documented decisions.
4. **Round cap**: from the third fix round onward, address only P0 and P1 findings (the inline comments); file everything else as a follow-up issue and say so in a PR comment. If reviews stop converging (each fix draws a new or reshaped finding), stop pushing, summarize the open judgment calls in one PR comment, and hand the decision to the user.

## Steps

### Step 1: Get Repository Info

```bash
bash -c 'echo "Branch: $(git rev-parse --abbrev-ref HEAD)"'
```

```bash
bash -c 'REMOTE=$(git remote get-url origin 2>/dev/null); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then echo "Repo: ${BASH_REMATCH[1]}/${BASH_REMATCH[2]}"; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then echo "Repo: ${BASH_REMATCH[1]}/${BASH_REMATCH[2]}"; fi'
```

### Step 2: Check for Existing PR

```bash
bash -c 'BRANCH=$(git rev-parse --abbrev-ref HEAD); REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; ENCODED=$(printf "%s" "$BRANCH" | jq -sRr @uri); curl -s -H "Authorization: Bearer $GITHUB_TOKEN" "https://api.github.com/repos/$OWNER/$REPO/pulls?head=$OWNER:$ENCODED&state=open" | jq ".[0] | {number, html_url, title} // \"No PR found\""'
```

### Step 3a: Create PR (if none exists)

Generate title and body from commits:

- Title: Conventional commit format (e.g., `feat(scope): description`)
- Body: `## Summary` (bullet points) + `## Test plan` (checklist)

**IMPORTANT**: Always use a heredoc to pass the PR body so that newlines are preserved correctly. Never put the body inline in `jq --arg` with `\n` escapes — they will be rendered as literal text.

Create PR via GitHub API:

```bash
bash -c 'BODY=$(cat <<'\''EOF'\''
PR_BODY_HERE
EOF
)
BRANCH=$(git rev-parse --abbrev-ref HEAD); REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; jq -n --arg title "PR_TITLE_HERE" --arg body "$BODY" --arg head "$BRANCH" --arg base "main" "{title: \$title, body: \$body, head: \$head, base: \$base}" | curl -s -X POST -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/repos/$OWNER/$REPO/pulls" -d @- | jq "{number, html_url}"'
```

Replace `PR_TITLE_HERE` with the title and `PR_BODY_HERE` with the multiline body content (real newlines, not `\n` escapes).

### Step 3b: Update PR (if exists)

**IMPORTANT**: Always use a heredoc to pass the PR body so that newlines are preserved correctly.

```bash
bash -c 'BODY=$(cat <<'\''EOF'\''
PR_BODY_HERE
EOF
)
REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; jq -n --arg title "PR_TITLE_HERE" --arg body "$BODY" "{title: \$title, body: \$body}" | curl -s -X PATCH -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/repos/$OWNER/$REPO/pulls/PR_NUMBER_HERE" -d @- | jq "{number, html_url}"'
```

### Step 4: Wait for the Pullfrog Review

Pullfrog reviews the PR when it opens and re-reviews each push. Its run is dispatched against `main`, so it is not among the PR's workflow runs; the `pullfrog` check on the head commit reports its state instead.

Inform the user that the Pullfrog review is running, then wait 2 minutes:

```bash
sleep 120
```

Then read the check:

```bash
bash -c 'SHA=$(git rev-parse HEAD); REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; curl -s -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/repos/$OWNER/$REPO/commits/$SHA/check-runs?check_name=pullfrog" | jq "[.check_runs[] | {name, status, conclusion, html_url}]"'
```

- `status` is not `completed`: wait 2 minutes and retry (max 5 retries).
- `conclusion` is `failure`, `cancelled` or `timed_out`: the run posted no review. Tell the user, link `html_url`, and continue with CI only (Step 6).
- No `pullfrog` check after the retries: no review started (Pullfrog app not installed, **Review PRs** automation off, or the PR is skipped as a draft or bot PR). Tell the user and continue with CI only (Step 6).

### Step 5: Fetch the Review

Fetch Pullfrog's reviews on the PR:

```bash
bash -c 'REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; curl -s -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/repos/$OWNER/$REPO/pulls/PR_NUMBER_HERE/reviews?per_page=100" | jq "[.[] | select(.user.login == \"pullfrog[bot]\") | {id, state, commit_id, submitted_at, body}] | sort_by(.submitted_at)"'
```

Fetch its inline comments:

```bash
bash -c 'REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; curl -s -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/repos/$OWNER/$REPO/pulls/PR_NUMBER_HERE/comments?per_page=100" | jq "[.[] | select(.user.login == \"pullfrog[bot]\") | {id, pull_request_review_id, path, line, in_reply_to_id, body}]"'
```

The review for this round is the newest one whose `commit_id` is the current head SHA; its inline comments are those whose `pull_request_review_id` is that review's `id`.

A completed `pullfrog` check with no review for the head SHA means the re-review found nothing new to review. Treat it as "no findings".

### Step 6: Check CI Status

Check if CI is failing on the current commit (before making any changes). Note any failures to address after fixing review issues.

```bash
bash -c 'SHA=$(git rev-parse HEAD); REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; curl -s -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/repos/$OWNER/$REPO/commits/$SHA/check-runs" | jq "{total_count, check_runs: [.check_runs[] | {name, status, conclusion, html_url}]}"'
```

If checks are still `in_progress`, wait 2 minutes and retry (max 5 retries).

Record any failed checks (`conclusion: "failure"`) to address in Step 9.

### Step 7: Parse and Address Review Findings

A Pullfrog review carries its findings in two places:

- **Inline comments**: P0 and P1 findings, each on a `path` and `line`. A small fix may come as a GitHub ` ```suggestion ` block — apply it by editing the file locally, not through the GitHub UI.
- **Review body**: a one-line verdict on the approach, a summary, and a **Non-blocking** list of P2 findings.

Architecture findings start with a category tag: `[boundary]` `[separation]` `[structure]` `[adapter]` `[organization]`.

A re-review covers only the commits pushed since the previous review. Findings from earlier reviews that were neither fixed nor recorded as "Not taken" are still open.

For each finding:

1. Read the file at the specified line
2. Understand and implement the fix
3. Move to next finding

If the review has no inline comments and no **Non-blocking** list, or there is no review for the head SHA, skip to Step 9 (or Step 10 if no CI failures).

### Step 8: Commit Review Fixes (don't push yet)

After addressing ALL review findings:

```bash
git add -A && git commit -m "fix(review): address PR review comments"
```

Do NOT push yet - wait until CI fixes are also committed (Convergence Rule 1: one push per round).

The `fix(review):` prefix marks the commit's purpose; it does NOT prevent re-review — the next push triggers a re-review.

### Step 9: Fix CI Failures (if any)

If CI was failing in Step 6, fix those issues now:

1. Review the failed check details via `html_url`
2. Reproduce the failure locally by running the relevant commands based on the failed check:

**For web-app failures:**

```bash
cd packages/web && pnpm run lint && pnpm test && pnpm run build
```

**For shared library failures:**

```bash
cd packages/shared && pnpm run lint && pnpm test && pnpm run build
```

**For mobile app failures:**

```bash
cd packages/mobile && pnpm run typecheck && pnpm run lint && pnpm test
```

**For worker failures:**

```bash
cd packages/worker && pnpm run lint && pnpm test
```

Note: Match the local commands to the specific CI check that failed. The `html_url` will indicate which package/workflow failed.

3. Fix the identified issues in the codebase
4. Re-run the failed local commands to verify the fix
5. Commit the CI fixes:

```bash
git add -A && git commit -m "fix(ci): address CI failure in <check_name>"
```

The `fix(ci):` prefix (like `fix(review):`) marks purpose only — it does not suppress re-review.

If no CI failures were found in Step 6, skip this step.

### Step 10: Push All Changes

After all review and CI fixes are committed:

```bash
git push
```

### Step 11: Verify Remote CI Passes

Wait for remote CI to run on pushed changes:

```bash
sleep 30
```

```bash
bash -c 'SHA=$(git rev-parse HEAD); REMOTE=$(git remote get-url origin); if [[ "$REMOTE" =~ github\.com[:/]([^/]+)/([^/.]+) ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; elif [[ "$REMOTE" =~ /git/([^/]+)/([^/]+)$ ]]; then OWNER=${BASH_REMATCH[1]}; REPO=${BASH_REMATCH[2]}; fi; curl -s -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/repos/$OWNER/$REPO/commits/$SHA/check-runs" | jq "{total_count, check_runs: [.check_runs[] | {name, status, conclusion, html_url}]}"'
```

If checks are still `in_progress`, wait 2 minutes and retry (max 5 retries, ~10.5 minutes total).

If all checks pass (`conclusion: "success"`), inform user and complete.

If any check fails, return to Step 9 to fix and push again.

### Step 12: Handle Re-Review Rounds

Each push in Step 10 triggered a fresh review round. Repeat Steps 4-11 for the new review, applying the Convergence Rules:

- Round 2: address all severities, one push.
- Round 3+: address P0 and P1 findings only; file the rest as follow-up issues and note it in a PR comment.
- Not converging (fixes keep drawing new or reshaped findings): stop pushing, summarize open judgment calls in one PR comment, hand the decision to the user.

## Output

- `Created PR #N: <url>` or `Updated PR #N: <url>`
- `Waiting 2m for Pullfrog review...`
- `Retrying in 2 minutes...` (if the review is still running)
- `Checking CI status...`
- `CI failing: <check_name>` or `CI passing`
- `Addressing N review findings...` or `No findings`
- `Committed review fixes`
- `Fixing CI failures...` or `No CI failures to fix`
- `Committed CI fixes`
- `Pushed all changes`
- `Verifying remote CI...`
- `Remote CI passed` or `Remote CI still failing - fixing...`
