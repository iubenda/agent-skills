# Review workflow

Goal: find services added, removed or changed by a set of code changes, compare them with the live policy, and propose fixes. Quiet when nothing relevant changed.

Load as you go: [mcp-rules.md](mcp-rules.md) (now), [detection.md](detection.md), [linking.md](linking.md), [autoblocking.md](autoblocking.md), [blocking-fixes.md](blocking-fixes.md), [report.md](report.md), [baseline.md](baseline.md).

## 0. Check the MCP

Follow "The MCP is required" in [mcp-rules.md](mcp-rules.md). If it isn't connected, stop there and ask the user to connect it first. If the iubenda skill isn't installed, stop as SKILL.md rule 2 says.

## 1. Get the diff

The input decides how to get the diff. Everything after this step is the same.

| Input | Base | Diff |
|---|---|---|
| none | the remote default branch: `git symbolic-ref --short refs/remotes/origin/HEAD`, falling back to `origin/main`, then `origin/master` | `git diff $(git merge-base <base> HEAD)` (committed changes **and** uncommitted ones), plus untracked files from `git status --porcelain` |
| a branch, tag or commit | that ref (e.g. `review scenario-a-start`) | same as above with that base |
| an MR/PR number or URL | the MR's target branch | GitLab: `glab mr diff <n>`, target from `glab mr view <n>`. GitHub: `gh pr diff <n>`, target from `gh pr view <n> --json baseRefName` |

- Run `git fetch` for the base first if it's a remote branch. If the fetch fails, use the local copy and say so.
- If `glab` / `gh` is missing or not logged in, say so and offer the local path: "check out the branch and run `/iubenda-code review`".
- **Read-only on the host:** never comment on, approve, merge or push to an MR/PR. The report stays in the terminal.
- If the diff is empty, say so and stop.

## 2. Link the repo

1. Find the embed in the repo ([linking.md](linking.md)). In review, don't create anything: if there's no embed, say the repo isn't linked to iubenda yet and suggest `/iubenda-code setup`. Stop.
2. If the embed's site isn't in the account: **site not accessible**. Stop with the message from [mcp-rules.md](mcp-rules.md), before looking at the diff's services and without listing any.

## 3. Detect changes and read the policy

1. Apply [detection.md](detection.md) to the diff only, reading surrounding code where needed. Record for each service: **added**, **removed** (all its signals gone from the changed files, and not found elsewhere in the repo), or **changed** (e.g. moved to a new page, loader type changed, gating removed).
2. If nothing relevant changed, print the header and one line, "No compliance-relevant changes in this diff", plus the footer. Stop.
3. Read `get_site` (for `owner` and `dashboard_url`), `list_site_pcp_services`, `list_site_pcp_custom_services` and `get_pricing_package` (for the report header; `RESOURCE_NOT_FOUND` means the free plan, not a failed lookup).
4. Check autoblocking for the added or changed services ([autoblocking.md](autoblocking.md)).

## 4. Classify

Match the declared services to the rules as described in [detection.md](detection.md) ("Comparing with the declared services"): catalogue IDs come from `reference_id`, declared variants count, and only services a rule covers can be reported as possibly unused.

| Change | Policy | Result |
|---|---|---|
| Added | Not declared | HIGH |
| Added or changed | Declared, not gated | MEDIUM |
| Added or changed | Declared, gated | OK, one line |
| Added or changed | Declared, gating unverified on a page, or broken integration ([autoblocking.md](autoblocking.md) §3) | CHECK |
| Added, `iubenda_service_id: null` | — | MANUAL |
| Added, possible only | — | CHECK |
| Removed | Still declared (its catalogue ID or a variant ID) | LOW, "removed in this change". No removal offered: see below |

Only report services touched by the diff. Don't repeat setup findings for untouched code.

**A service the change removes** is still loaded by the live site until the change is deployed. Point it out, and say when to act, without offering the removal:

```
[LOW] Google Fonts removed in this change, still listed in your privacy policy
  where: src/styles/main.css (fonts.googleapis.com removed)
  next:  once this change is live in production, ask to remove Google Fonts from the policy
```

## 5. Report and fix

1. Write the report ([report.md](report.md)) with the suggested code diffs ([blocking-fixes.md](blocking-fixes.md)).
2. Offer the numbered list of code fixes. With one item, ask a plain yes/no question. Code edits only when the reviewed branch is checked out locally: for an MR/PR read from the host, show the diffs only and say to check out the branch to apply them.
3. Apply the selected items as in setup step 7 ([setup.md](setup.md)): a build plus `git diff --stat` after code edits.
4. Hand the services to add to the iubenda skill ([mcp-rules.md](mcp-rules.md), "Handing over to the iubenda skill"). Declaring a service before the change that adds it goes live is the right time. Afterwards, check again as in setup step 7.3 ([setup.md](setup.md)): fetch the embed and the autoblocking script again (the script can be up to an hour old) and redo the gating check for those services.
5. Don't update `.iubenda/baseline.json`. If the policy changed, mention that `/iubenda-code setup --refresh` will update it.
6. End with the footer.
