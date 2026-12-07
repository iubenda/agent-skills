# Scans and reviews

The scanner visits the live site and lists the services and trackers it finds. A scan takes one to two minutes.

## Run and read a scan

```
# a new site may already be scanning: read first
get_scan {site_id}
# start one only if there is no recent scan, or the user asks
start_scan {site_id}          # returns nothing; the scan runs in the background
# read later
get_scan {site_id}
```

- Use the results only when `status` is `completed` and `success` is true. If `success` is false, report `error_message` (often the site can't be reached), not "no services found".
- While a new scan runs, `get_scan` may still show the previous results.
- If it stays in progress for more than about 20 minutes, say the scan seems stuck and send the user to the dashboard.
- Don't invent limits of the scanner. Say only what the result shows.

## Use what it found

- `perfect_matches`: services that can be added to the policy. Add the ones the user confirms, within the plan's limit (`references/privacy-policy.md`, `references/plans.md`). Say which were added and which were refused.
- `other_matches`: suggestions. Ask the user before adding any.
- Count each list separately and report the numbers as they are.
- `pp_mention` is about the policy linked from the live site, not about what iubenda's policy lists.
- Ignoring a found service is done in the dashboard.

## Review a set-up ("check my site")

Read before you judge: `get_site`, `get_privacy_cookie_policy`, `list_site_pcp_services`, `get_cookie_solution`, `get_terms_conditions`, `get_scan`, `get_pricing_package`. Then go through:

1. Owner set, so the policy is final.
2. The policy link opens, in every site language.
3. The services in the policy match what the scan found.
4. The banner offers Accept, Reject and Customize, and choice per purpose.
5. The banner's laws match the site's laws (`references/cookie-banner.md`).
6. The scan found the banner snippet on the live site.
7. T&C, if wanted: on a plan that includes them, clauses chosen in the dashboard.
8. The compliance score is in the dashboard only.

Report each item as OK, fixed now, needs the dashboard, or needs a plan.
