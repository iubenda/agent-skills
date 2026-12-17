# Linking the repo to an iubenda site

The repo identifies its iubenda site through the embed code. No configuration file is needed.

## Find the embed

Search HTML, templates and layout components for either format. This runs before the repo scan: look only where an embed or the site URL can live (page heads, layouts, hosting config, `package.json`).

| Format | Looks like | Key to extract |
|---|---|---|
| **Unified embed** (current) | `<script src="https://embeds.iubenda.com/widgets/<uuid>.js"></script>` | `<uuid>` |
| **Legacy Cookie Solution** | `_iub.csConfiguration = { siteId: 1234567, cookiePolicyId: 12345678, … }`, often with `cs.iubenda.com/autoblocking/<siteId>.js` and `cdn.iubenda.com/cs/iubenda_cs.js` | `siteId`, `cookiePolicyId` |

## Match it to a site (MCP connected)

- **Unified:** the UUID is the site's flow ID: the last path segment of `dashboard_url` / `landing_url` (`…/app/flow/<uuid>`). It is not the `cookiePolicyId`. Call `list_sites` (paginate if needed; pass `team_id` if the user works in a team) and find the matching site. Confirm with `get_site`.
- **Legacy:** the site whose `id` equals `siteId`. `cookiePolicyId` is one of the site's `public_ids` (one per language).

If no site matches: **site not accessible**. Stop with the message from [mcp-rules.md](mcp-rules.md), without scanning the repo or listing services. Never create a site in this case.

The `siteId` is needed for the autoblocking check ([autoblocking.md](autoblocking.md)). For a unified embed it's the matched site's `id`.

## No embed found

1. Work out the site URL from the repo: `vercel.json` / hosting config, a canonical `<link>`, `og:url`, `package.json` `homepage`.
2. **Duplicate check (required before creating anything):** call `list_sites` and look for a site whose URL matches (compare host, ignoring `www.` and a trailing slash).
   - Match found: tell the user the account already has this site, offer to link the repo to it, and add its embed (from `get_cookie_solution`) to the list of code changes. Then continue as if the embed had been found.
   - No match: setup moves to site creation ([setup.md](setup.md), step 5).
3. If you can't work out the URL, ask for it. Don't create a site without one.

## Out of scope for the MVP

Handle only one embed per repo. If you find more than one embed, embed IDs built at runtime (`import.meta.env…`), legacy multi-language `_iub.csLangConfiguration`, or both formats at once: say what you found, with locations, and ask the user which site to use. Don't try to resolve these automatically.
