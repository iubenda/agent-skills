# Privacy and cookie policy

One policy per site. It lists the services the site uses, in every site language.

## Start here

For any request about the policy, read it and its services first, then answer or change it:

```
get_privacy_cookie_policy {site_id}
list_site_pcp_services {site_id}
list_site_pcp_custom_services {site_id}
```

Base everything you say about the policy on these results, not on what you expect it to contain.

## Draft or final

- The policy is public at its link as soon as it is created, also as a draft.
- It becomes final when the site has an owner (`get_site`). Setting the owner is in `references/sites.md`.
- Before saying which services the policy lists, or that it lists none, call `list_site_pcp_services` (and `list_site_pcp_custom_services`).

## Add a service from the catalogue

```
# find the exact entry: several entries can share a name
list_pcp_services {query: "<service name>"}
# read its data types and processing places
get_pcp_service {id}
# add it
create_site_pcp_service {site_id, service_id, selected_personal_data_types: [...], selected_processing_places: [...]}
list_site_pcp_services {site_id}   # read back
```

- No data types listed: the service has a fixed set, add it without choosing. Otherwise ask the user which data the site really collects.
- Processing place: use the catalogue's default, or the EU entity for a business in the EU. Tell the user which one you chose; it is a legal choice.
- Before asking which variant to add, check the plan's service limit (`references/plans.md`).
- `SERVICE_NOT_ADDED`: usually a missing data type or processing place. Read `get_pcp_service`, choose, and try once more.
- "Service already added" is not an error.
- `UPGRADE_REQUIRED`: the plan can't add this service, because its service limit is reached or the service needs a paid plan (`references/plans.md`). Don't retry: say what the plan allows instead.
- With the US laws on, check each service's US settings (sale, sharing, third party) with the user.

## Custom services

For a tool that isn't in the catalogue, use `create_site_pcp_custom_service`.

- Give a name and description in every site language. `MISSING_TRANSLATIONS` means one is missing.
- The US settings start unchecked: set them when the US laws are on.

## Remove a service

```
list_site_pcp_services {site_id}            # take the record's id
delete_site_pcp_service {site_id, id}       # the record id, not the catalogue id
```

## Languages

- `update_site {id, languages: [...]}` replaces the whole list. Read `get_site` first and send every language to keep; a language left out loses its policy.
- More than one language needs a plan that includes it (`references/plans.md`).

## Links

Build the links from `get_site` → `public_ids`, one per language:

```
https://www.iubenda.com/privacy-policy/<public_id>
https://www.iubenda.com/privacy-policy/<public_id>/cookie-policy
```

No tool returns the policy text or the embed code. Give the link, and point to the dashboard's embed options for a badge or widget.
