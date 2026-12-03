# Sites

A site is a website or app in iubenda. Its laws, languages and owner are site settings that every document on it uses.

## Set up a site

Ask once for what you can't find out: the site URL, the main language, the business type, the business country, where the users are, and the owner. Then:

```
# 1. look for the site first: the same URL may already exist
list_sites
# 2. create it
create_site {url, language, business_details: {type, country, user_countries}}
#    business_details_warning in the result: send the details again with update_site
# 3. set the laws explicitly (see "Laws" below), then read them back
update_site {id, legislations: {...}}
get_site {id}
# 4. documents
create_privacy_cookie_policy {site_id}        # references/privacy-policy.md
get_scan {site_id}                            # references/scans.md, then add what it found
create_cookie_solution {site_id, configuration} # references/cookie-banner.md
create_terms_conditions {site_id}             # only if the plan includes them: references/terms-and-conditions.md
# 5. owner last, after the user confirms it (it finalises the drafts)
update_site {id, owner: {name_with_full_address, email}}
```

Close with the user's to-do list: paste the banner snippet, link the policy (and T&C) from the site, anything that needs the dashboard or an upgrade.

## Laws

`legislations` is a full set: send every flag, not only the one that changes.

| Where the users are | Flags |
|---|---|
| The EU, or anywhere with a business in the EU | `gdpr: true`, `gdpr_only_eu: false` (GDPR for every visitor) |
| The EU plus a region that gets its own banner (US, Brazil, Switzerland), or a business outside the EU | `gdpr: true`, `gdpr_only_eu: true` (GDPR only for EU visitors) |
| The US | `ccpa_only_california: true`. Despite the name, this switches on every US state privacy law in force, not only California |
| Brazil | `lgpd_only_brazil: true` |
| Switzerland | `fadp: true` |

- Read the laws back after creating a site: don't rely on the defaults.
- Only name US state laws that are already in force. Some take effect in 2027 or later.
- If the banner should change by visitor location, set its flags too: `references/cookie-banner.md`.
- `gdpr_only_eu` and the banner's `gdprAppliesGlobally` are one setting, reversed: saving either one changes the other. Keep them matching (`gdpr_only_eu: false` with `gdprAppliesGlobally: true`, and the other way round), and read the site back after saving the banner.

## Owner

```
# same owner for every language
update_site {id, owner: {name_with_full_address: "ACME Ltd, 1 Main St, Dublin, Ireland", email}}
```

- Saving the owner finalises the site's draft policy and T&C. Confirm the name and address with the user first.
- Never invent the owner, and don't repeat it back from a tool result.

## Rename a site

Wait until the site's first scan is `completed` (`get_scan`) before changing its `name`.

## Delete a site

`delete_site` can't be undone. Before calling it, name the site and its URL, and say that its privacy and cookie policy, cookie banner, terms and conditions and the consent records collected through the banner go with it. Call it only after the user confirms.

## When a site is missing

`list_sites` shows only the sites this user created. If the user names a site that isn't listed, it may belong to a colleague in the same team: say so, and don't create a duplicate.
