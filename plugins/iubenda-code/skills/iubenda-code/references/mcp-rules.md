# iubenda MCP: reads, hand-overs and Radar

## Tool names

Refer to tools by their bare name (`list_sites`, `get_site`). The prefix the agent shows depends on how the server was connected and is not part of the name.

This skill only reads:

| Purpose | Tools |
|---|---|
| Account and plan | `get_user`, `get_pricing_package` (`RESOURCE_NOT_FOUND` = no package attached, the free plan) |
| Sites | `list_sites`, `get_site` |
| Service catalogue | `list_pcp_services` (search by name only), `get_pcp_service` |
| Services in the policy | `list_site_pcp_services` (each entry's catalogue ID is `reference_id`, not `id`), `list_site_pcp_custom_services` |
| Policy | `get_privacy_cookie_policy` (exists or not). It's final once the site has an owner: `owner` in `get_site`, `null` = draft |
| Cookie banner | `get_cookie_solution` |
| Radar | `get_scan` |

Never call a `create_*`, `update_*`, `delete_*` or `start_scan` tool from this skill. Those changes go to the iubenda skill (below). A Radar scan is started only when the user asks for one, through the iubenda skill.

## The MCP is required

**Check it first, before scanning anything.**

| Situation | How to tell | What to do |
|---|---|---|
| **Connected** | iubenda tools are available and `get_user` succeeds | Continue |
| **Not connected** | No iubenda tools, or `get_user` fails with 401 / an authentication error | Stop. Say the skill needs the iubenda MCP to read the site's configuration, print the connection steps below, and ask the user to run the command again once connected. Don't produce a partial report |
| **Site not accessible** | Connected, but the site the repo's embed points to isn't in `list_sites` | Stop. Say the user's iubenda account can't access that site, and that the site owner can add them to the site's team. Never create a site in this case. Check this right after the MCP, before scanning the repo, and don't mention any detected services in the stop message |

Connection steps to print:

```
Claude Code with the iubenda plugin:  type /mcp, pick iubenda and sign in
Claude Code without the plugin:       claude mcp add --transport http -s user iubenda https://mcp-server.iubenda.com/mcp
                                      then /mcp → iubenda → Authenticate
Codex CLI:                            codex mcp add iubenda --url https://mcp-server.iubenda.com/mcp
```

OAuth is personal: the developer sees only the sites their own iubenda account can access.

## Handing over to the iubenda skill

The iubenda skill makes every change to the account. It has a reference for each hand-over (`references/handoffs.md` in that skill): read it there, don't copy its steps here.

1. Report your findings first, and apply the code items the user picked.
2. Then show one block, **Account changes (handled by the iubenda skill)**, listing what the account needs. These items are not numbered in your list, and you don't ask about them: the iubenda skill shows the exact changes and asks once.
3. Pass the iubenda skill only what it needs for each hand-over:

| Hand-over | What to pass |
|---|---|
| The site for this repository | The embed `<uuid>`, the legacy `siteId`, or the site URL. With a URL and no site yet: also what the code shows (language, business type, pages), each marked `detected` |
| Services to add | For each: name, catalogue ID if known, where it was found (file:line, or "live-site scan"). Leave out services already declared |
| Services to remove | Only the ones the user clearly said they no longer use. For each: name, catalogue ID, and whether the default branch or production still loads it |
| The first banner | Site ID, languages, where the users are (from the user), whether the code uses Google services or programmatic advertising |
| Banner style | Only the native keys mapped in [style.md](style.md), after the user saw them in the preview: colours (6-digit hex), sizes (px, rem or em), the layout keys with their fixed values, and a logo as an `https` URL the site serves itself. Also pass `full_customization` (true or false) as read from the site's public embed in step 1 of style.md, or that it couldn't be read (legacy embed). Never captions, HTML or CSS |

4. When the iubenda skill reports back (for example with the embed snippet or the declared services), continue from there.

### Removing a service

Removing a service from the policy happens only when **the user clearly says they no longer use it**: in their own words ("remove Google Fonts, we dropped it"), or by picking an item whose label says so ("Remove Google Fonts: no longer used by the site"). The code alone is never enough: a service missing from the code may still be loaded another way (a tag manager, a CMS, another repo).

- Report a service the rules no longer find as LOW, "possibly no longer used", and ask whether the site still uses it. Hand it over only after a clear answer.
- If the default branch or production still loads it (for example, it's removed only on the branch under review), don't offer the removal: say to ask for it once the change is live in production, because removing it now leaves the live site loading an undeclared service.

## Radar scans

- **While a scan is processing, `get_scan` returns the previous scan's results** under the same scan `id` (`ready: false`, `checked: false`). Only `status` and `updated_at` tell them apart. Read `perfect_matches` and the rest only when `status` is `completed`. If it isn't, say the scan is still running and don't present any results.
- Use `perfect_matches` (catalogue IDs) and per-service `before_consent`. Don't use `services_missing`: it's a snapshot taken when the scan finished.
- Radar visits a few pages, not only the home page (it follows nav links). Read `scanned_urls` and compare it with the pages where code signals live: services on pages Radar didn't visit are exactly what code adds.
- **Radar false positive:** a `G-` `gtag.js` URL is reported as Google Tag Manager (#197), also in `services_missing`. If the code shows only a GA4 measurement ID and no `GTM-` container, don't report GTM as missing.
- A YouTube iframe can produce trackers but no service match. Use `trackers[].initiatorUrl` (`youtube.com/embed/…`) as supporting evidence, not only `perfect_matches`.
- Radar doesn't accept the banner, so a service blocked until consent doesn't show in its results. A service missing from the scan isn't proof the site doesn't load it.
- Radar's `cs_configuration` is the rendered copy served to browsers (`version` removed, `languageDependent` flattened, IDs and `lang` taken from the site). Use it for linking, not as proof of what's stored.
- Never dump raw scan data.

## Wording

- Show `dashboard_url` as a link whenever a response contains it.
- Quote the catalogue `help_description` hints instead of inventing legal guidance.
- When the plan doesn't cover something, say so in plain words. The iubenda skill names the plan and gives the upgrade link when it receives the hand-over.
