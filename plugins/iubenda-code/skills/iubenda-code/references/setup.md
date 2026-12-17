# Setup workflow

Goal: link the repo to its iubenda site, report every gap between the code and the policy, fix the code the user picks, and hand the account changes to the iubenda skill.

Load as you go: [mcp-rules.md](mcp-rules.md) (now), [linking.md](linking.md), [detection.md](detection.md), [autoblocking.md](autoblocking.md), [blocking-fixes.md](blocking-fixes.md), [report.md](report.md), [baseline.md](baseline.md).

## 1. Check the MCP and the iubenda skill

Follow "The MCP is required" in [mcp-rules.md](mcp-rules.md). If it isn't connected, stop there and ask the user to connect it first. If the iubenda skill isn't installed, stop as SKILL.md rule 2 says.

## 2. Link before scanning

Find the iubenda embed ([linking.md](linking.md)). This reads only page heads, layouts and hosting config, not the whole repo.

- **Embed found:** match it to a site with `list_sites`. If it isn't in the account: **site not accessible**. Stop with the message from [mcp-rules.md](mcp-rules.md). Don't scan the repo and don't mention any services.
- **No embed:** work out the site URL and run the **duplicate check** ([linking.md](linking.md)). If the account already has a site with this URL, offer to link to it and continue with that site. Otherwise the site is created in step 5.

## 3. Scan the repository

1. Identify the stack from manifests and config: framework, bundler, hosting, pages or routes.
2. Detect services across the whole repo with `rules/services.yaml` ([detection.md](detection.md)). Record each with its locations, pages, loader type and whether it's already gated.

Read the code as it is now. `.iubenda/baseline.json` can be out of date: never take services, fonts or gating from it.

## 4. Site linked: read it

1. Read, in parallel where the agent allows:
   - `get_site`: languages, `public_ids`, legislations, `owner`, `dashboard_url`
   - `list_site_pcp_services` and `list_site_pcp_custom_services`: what's declared (catalogue ID in `reference_id`, not `id`)
   - `get_privacy_cookie_policy`: does a policy exist
   - `get_pricing_package`: the plan, for the report header (`RESOURCE_NOT_FOUND` means the free plan, not a failed lookup)
   - `get_scan`: latest Radar scan, if any
2. Check autoblocking ([autoblocking.md](autoblocking.md)).
3. Go to step 6.

## 5. No site yet: hand over its creation

1. Explain in a short **creation report** what iubenda needs and why:
   - the services you found
   - that iubenda needs a **site** (the website in iubenda), a **privacy and cookie policy** (lists those services) and a **cookie banner** (blocks them until consent)
   - that the laws covered depend on where the users are
2. Hand over "The site for this repository" ([mcp-rules.md](mcp-rules.md)) with the URL and what the code shows (language, business type, pages), each marked `detected`. The iubenda skill asks the user for what the code can't tell (business country, where the users are, the owner), creates the site and its policy, and confirms each step. Don't ask for those details yourself, and never fill them in.
3. Then hand over "The first banner": the site ID, its languages, where the users are, and whether the code uses Google services or programmatic advertising. The iubenda skill returns the banner's embed snippet.
4. The snippet becomes the first code item in the list (step 7): first thing in `<head>` on every page.
5. **Legal footer:** the MCP has no tool for it, so point the user to the dashboard in one short block, without waiting for an answer:

   ```
   Optional: iubenda can also add a legal footer that links your policies on every page.
   Turn it on here: <dashboard_url> → "Unified embedding code" → legal footer toggle.
   It loads through the same embed snippet, so no extra code is needed.
   ```

   If the user doesn't see the toggle, the footer isn't available for that account yet. Don't set it up another way (no hand-written footer script).
6. **Read the new site's first scan.** iubenda starts it by itself when the site is created, and it takes one to two minutes. Call `get_scan` about every 30 seconds until `status` is `completed`, for up to about 5 minutes. If it's still running, say so in the report: services only the live site loads aren't in it yet, so run `/iubenda-code setup` again in a few minutes. If `success` is false, report its `error_message` (often the site can't be reached yet).
7. Continue with step 6. The new policy declares nothing yet, so every confirmed service, and every service the scan matched, is under-declared.

## 6. Compare and report

Classify every service ([report.md](report.md) has the severities). Match the declared services to the rules as described in [detection.md](detection.md) ("Comparing with the declared services"): catalogue IDs come from `reference_id`, declared variants count, and only services a rule covers can be reported as possibly unused.

| Code | Policy | Result |
|---|---|---|
| Found, confirmed | Not declared | HIGH, to add (hand-over) |
| Found, confirmed | Declared, not gated | MEDIUM, code fix |
| Found, confirmed | Declared, gated | OK |
| Found, confirmed | Declared, gating unverified on a page, or broken integration ([autoblocking.md](autoblocking.md) §3) | CHECK, with the fix for a broken integration |
| Found, `iubenda_service_id: null` | — | MANUAL, custom service (hand-over) |
| Found, possible only | — | CHECK |
| Not found, and the service has a rule in `services.yaml` | Declared | LOW, "possibly no longer used": ask whether the site still uses it ([mcp-rules.md](mcp-rules.md), "Removing a service") |
| No rule covers it (e.g. Contact form, hosting) | Declared | Not reported: the rules can't tell whether it's used |
| Not found, but in a completed scan's `perfect_matches` | Not declared | HIGH, to add (hand-over), found by the live-site scan. Hosting, a CDN or a tag added outside the repo don't show in the code |
| Not found, only in a completed scan's `other_matches` | Not declared | CHECK: ask whether the site uses it before handing it over |

- A variant the code doesn't make clear (YouTube vs privacy-enhanced #493, Hotjar features, server-side GTM): ask which one before handing it over.
- Policy missing or a draft: say what's missing. The iubenda skill finishes it when it receives the hand-over.
- **The live-site scan counts as much as the code.** Read it as "Radar scans" in [mcp-rules.md](mcp-rules.md) says (only when `completed`, and mind the false positives). Until a completed scan has been read, say "none found in the code", never "none". If there's no completed scan, say so in the report.
- **Removals: is it still live?** The removal hand-over must say whether the default branch or production still loads the service, and setup reads only the current branch. If the service is in a completed scan's `perfect_matches`, production still loads it. If the current branch isn't the default one, also check the default branch on the remote: `git fetch origin`, then search `origin/<default branch>` (from `git symbolic-ref refs/remotes/origin/HEAD`) with the service's patterns. If there's no remote or the fetch fails, ask the user whether production still loads it.

Write the report: header, findings, the suggested code diffs ([blocking-fixes.md](blocking-fixes.md)), the numbered list of code changes, then the "Account changes" block ([report.md](report.md)).

## 7. Apply the code changes, then hand over

1. Code items, in list order: edit the files exactly as the diff showed. If the change needs a package, install it with the project's package manager. When the code items are done:
   - run the project's build if it has one (`npm run build` or the equivalent) and report the result
   - show `git diff --stat`
   - say what still needs a browser check (the consent callback, gated embeds)
   - if no declared service needs consent (the public embed's `_iub.csPurposes` is only `[1]`, about a minute after the last account change), say that the live site will show only the floating preferences button and no banner ("When the banner doesn't appear" in the iubenda skill's `references/cookie-banner.md`). Call it expected only when no tag manager is declared or in the code; with Google Tag Manager, say the banner is missing because iubenda treats the container as necessary, and that what it loads may need consent. Never say the banner will appear without checking this
   - don't commit or push unless the user asks
2. Account changes: hand them to the iubenda skill ([mcp-rules.md](mcp-rules.md), "Handing over to the iubenda skill"). Custom services go with a name and a description drafted from the code; the iubenda skill saves them only after the user approves the text word for word.
3. **Check again after the account change.** When the hand-over added or removed services, fetch the public embed and the autoblocking script again. The embed is cached for about a minute (`max-age=60`), the autoblocking script for up to an hour (`max-age=3600`). If the script doesn't list the change yet, say the check is still pending and to run `/iubenda-code review` again later. Don't conclude from the old copy. Redo the gating check for those services ([autoblocking.md](autoblocking.md) §3, with the purpose check in [detection.md](detection.md) rule 7) and report what changed, for example "now gated by autoblocking", or "tagged for purpose 4, but iubenda maps it to purpose 1: blocked for good". Only then write the baseline (step 8).

## 8. Baseline and review hint

1. Ask: "Save a baseline to `.iubenda/baseline.json` so a future CI job can compare against it? (yes/no)". If yes, write it ([baseline.md](baseline.md)), after the code changes and the hand-over, so it records the embed, the gating and the policy as they are now.
2. Suggest this line for `AGENTS.md` or `CLAUDE.md` as a diff, without editing the file:

   ```
   When adding or removing a tracker or third-party script, and before opening a merge request, run /iubenda-code review ($iubenda-code review in Codex).
   ```

3. End with the footer from [report.md](report.md).
