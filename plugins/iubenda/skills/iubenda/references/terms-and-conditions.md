# Terms and conditions

One T&C document per site. Every site language gets its own page, with its own public id and its own link.

```
# 1. check the plan: T&C need Advanced or Ultimate (references/plans.md)
get_pricing_package {site_id}
# 2. create
create_terms_conditions {site_id}
# 3. save the owner, or save it again if it was already set (references/sites.md)
update_site {id, owner: {...}}
# 4. check that the public link opens (see Links below)
#    if it doesn't, save the owner again and check once more
```

- On a plan without T&C the document can be created, but it stays inactive. Say an upgrade is needed instead of reporting it as done.
- The tools create the T&C without clauses. The user picks them in the dashboard: the site's Terms and Conditions section → Add clauses. Never describe the content, and never call the T&C complete.
- To change the badge style, use `update_terms_conditions {site_id, configuration: {badge_style}}` after creating.
- End with the to-do: choose the clauses, then link the T&C from the site.

## Links

One link per language: the language's `public_id` from `get_site` → `public_ids`, and the path for that language.

| Language | Link |
|---|---|
| en | `https://www.iubenda.com/terms-and-conditions/<public_id>` |
| it | `https://www.iubenda.com/termini-e-condizioni/<public_id>` |
| de | `https://www.iubenda.com/nutzungsbedingungen/<public_id>` |
| fr | `https://www.iubenda.com/conditions-generales/<public_id>` |
| es | `https://www.iubenda.com/condiciones-de-uso/<public_id>` |
| pt | `https://www.iubenda.com/termos-e-condicoes/<public_id>` |
| nl | `https://www.iubenda.com/gebruiksvoorwaarden/<public_id>` |

For any other language, don't guess the path: send the user to the dashboard's T&C section for the link.
The privacy and cookie policy uses `/privacy-policy/<public_id>` in every language.
