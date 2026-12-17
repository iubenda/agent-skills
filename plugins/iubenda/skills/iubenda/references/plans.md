# Plans

Each site has its own plan. Read it before a change the plan may not allow, and before asking the user for details the plan would make useless.

## Read the plan

```
get_pricing_package {site_id}
```

| Result | Plan |
|---|---|
| Not found (`RESOURCE_NOT_FOUND`) | Free |
| `plan_id` `PKG-TIER-1` | Essentials |
| `plan_id` `PKG-TIER-2` | Advanced |
| `plan_id` `PKG-TIER-3` | Ultimate |
| Anything else | An older or partner plan |

**Older or partner plan.** Report the plan as the tool returns it. Don't map it to a current plan, don't use the table below, and don't suggest an upgrade from it. Send the user to the plan shown on the site's page in the dashboard. If the user says the dashboard shows a different plan, believe the dashboard.

## What needs which plan (current plans)

From iubenda's public pricing page:

| Feature | Plan needed |
|---|---|
| Banner style customisation (colours) | Essentials or above |
| More than one language | Advanced or above |
| Different banner by visitor location (US, Brazil, Switzerland next to the EU) | Advanced or above |
| Terms and conditions | Advanced or above |
| Services the catalogue marks `pro_only?: true` | Essentials or above |
| Up to 20 services in the policy | Essentials |
| Up to 30 services | Advanced |
| Unlimited services | Ultimate |
| Full removal of iubenda branding | Ultimate |

The Free plan has a smaller service limit, and it isn't the same for every free site. Say "the Free plan's service limit" rather than quoting a number. No tool returns it: adding a service over the limit fails with `UPGRADE_REQUIRED`.

## When the plan doesn't allow it

- Say nothing was changed.
- Name the lowest current plan that covers everything the user asked for, or the alternative (for example, remove a service).
- Give one checkout link, next to the site's name: `https://www.iubenda.com/app/en/purchase?sku=PKG-TIER-<1|2|3>&period=yearly` (1 Essentials, 2 Advanced, 3 Ultimate).
- Never call a current plan "Pro".
- Upgrading is done by the user; no tool can do it.
