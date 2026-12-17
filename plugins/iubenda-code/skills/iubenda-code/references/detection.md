# Detecting services in code

Detection combines the rules in `rules/services.yaml` with your own reading of the code. The rules list candidates. You confirm each one by reading the code around it.

## Where to look

- Scan application and configuration sources: HTML, templates, JS/TS, CSS, framework config, hosting config (`vercel.json`, `netlify.toml`), `.env*` names (not values you'd print), server code.
- **Exclude** from findings: `node_modules`, build output and vendored bundles, lockfile-only dependencies (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`), documentation, tests and fixtures, and the iubenda Code skill files themselves.
- In review, look only at the diff, but read enough surrounding code to confirm each candidate.

## The rule format

Each entry in `rules/services.yaml`:

| Field | Meaning |
|---|---|
| `key`, `name` | Rule ID and the exact iubenda catalogue name |
| `iubenda_service_id` | Catalogue ID. `null` = no verified catalogue entry: never write it as a catalogue service |
| `pro_only` | The catalogue marks it as a paid-plan service. Not proof of the account's plan |
| `purpose` | Catalogue purpose, used to pick the consent purpose ID (see [blocking-fixes.md](blocking-fixes.md)) |
| `requires_consent` | `true` = treat as needing consent by default. `null` = assess in context, never "no consent needed" |
| `signals` | Literal fragments (not regexes) by kind: `script_src`, `iframe_src`, `link_href`, `css_url`, `request_url`, `image_src`, `packages`, `sdk_init`, `code` |
| `match_guidance` | What confirms real use. Read it for every candidate |
| `exclude_if` | Prose conditions that discard a candidate (`ignore_candidate`) or downgrade it (`insufficient_evidence`). They apply to that candidate only, never to the whole file |
| `catalog_variants` | Other catalogue entries for variants (YouTube privacy-enhanced, server-side GTM, Hotjar features) |

## Matching rules

1. **URLs:** parse host and path before matching. Respect domain boundaries: `google.com.evil.test` is not Google. A fragment with a path must match host and path.
2. **Packages:** exact dependency name in `package.json` (`dependencies`, not only `devDependencies` for browser code). Imports match the package name plus an optional subpath, never a substring.
3. **A dependency without initialisation is a candidate, not confirmed use.** Report it as "possible, please check".
4. **Generic names need a resolved import:** `configure`, `inject`, `init`, `Map`, component names. `@next/third-parties` alone doesn't identify GA4, GTM, Maps or YouTube.
5. **IDs from configuration:** a measurement ID or key read from `import.meta.env` / `process.env` still counts. Don't require a literal ID, and don't print secret values.
6. **Not evidence of a loaded service:** `preconnect` / `dns-prefetch` hints, CSP allowlists, outbound links (`youtube.com/results`, `google.com/maps/dir`), self-hosted fonts, a Sentry source-map upload, Vercel hosting itself for the Vercel Web Analytics rule.
7. **Already blocked markup.** An element blocked until consent is still a present integration: record it as present, never absent. It counts as **gated** only with the full combination for its loader:

   | Loader | Gated when |
   |---|---|
   | `script` | `type="text/plain"` **and** class `_iub_cs_activate` (or `_iub_cs_activate-inline`), with the URL in `data-suppressedsrc` / `suppressedsrc` (a leftover real `src` may still be fetched: say so) |
   | `iframe`, `img` | class `_iub_cs_activate` **and** the URL in `suppressedsrc` / `data-suppressedsrc`, with no real third-party `src` (`about:blank` or none) |
   | `stylesheet` | class `_iub_cs_activate` **and** the URL in `data-suppressedsrc`, no real `href` |

   **Not gated:**
   - `data-src` on its own is lazy loading (lazysizes and the like), not iubenda. Treat the element as a normal loader.
   - Class `_iub_cs_activate` next to a real third-party `src` / `href`: the browser loads it anyway.

   **Broken integration** (blocked, but never reactivated): `type="text/plain"` without the class, or the full combination without `data-iub-purposes` when per-purpose consent is on (the default). Report it as a broken integration, with the fix, not as a compliance gap.

   **Check the purposes before calling it gated.** The full combination only works if the banner asks for the purposes in `data-iub-purposes` (verified 2026-12-17: after Accept, tags at purposes 3 and 4 ran, and a tag at purpose 5, which the banner didn't ask for, never ran). Read `_iub.csPurposes` from the site's public embed (`https://embeds.iubenda.com/widgets/<uuid>.js`) and, when autoblocking is on, `cmp_iub_vendors_purposes[<service id>]` from the autoblocking script ([autoblocking.md](autoblocking.md)):
   - a purpose that isn't in `_iub.csPurposes`: the banner never asks for it, so the element stays blocked for good. Broken integration.
   - a purpose the banner asks for, but different from `cmp_iub_vendors_purposes[<service id>]`: the element runs, but after consent to the wrong purpose. Report it as CHECK, "wrong purpose", and say which purpose iubenda uses for the service.
   - the embed can't be read (a legacy embed, a failed fetch): gating **unverified**, not gated.

   For the fix, say what each option does for visitors. Never suggest changing the purpose to `1` just to make the element load: purpose 1 loads it with no consent at all. When iubenda maps a tag manager to purpose 1, the fix is to declare what the container loads ("Tag manager containers" below), not to change the tag.

## Tag manager containers

A Google Tag Manager container loads other tags that the repository doesn't show. Its configuration is public: for each `GTM-…` ID found, fetch `https://www.googletagmanager.com/gtm.js?id=<GTM-ID>` and look for the tag IDs you can recognise in it:

- `G-…`: Google Analytics 4 (#2110)
- any other ID (`AW-…`, `DC-…` and the like): find candidates by name with `list_pcp_services` (`query`). One ID can match several entries (an `AW-…` tag can be Google Ads conversion tracking #177, Remarketing #116, enhanced conversions #2551 and others): list them and ask which the site uses. Mention `pro_only?` entries. With no entry, report it as MANUAL. Never guess a catalogue ID

Declaring what a container loads makes the banner ask for those purposes and passes the visitor's choice to Google Consent Mode, but it doesn't stop the container's tags from running before consent. Verified 2026-12-17 with Google's standard GTM snippet and GA4 declared: before consent, GA4 sent a page_view with Consent Mode denied (`gcs=G100`) and set no `_ga` cookies; after Accept it set them. Whether those cookieless pings need consent is a legal question: say what happens, don't decide it.

Record each one as a service loaded by the container: location "`GTM-…` container (gtm.js)", the page(s) the container loads on. Compare it with the policy like any other service. Custom HTML tags in the container can load anything and can't be read reliably: say they exist, without guessing what they load. Never say you can't see inside a container without having fetched it. If the fetch fails, say so.

## iubenda's own code is not a finding

- `embeds.iubenda.com/widgets/`, `cs.iubenda.com/`, `cdn.iubenda.com/` identify the iubenda embed. Use them for linking ([linking.md](linking.md)), not as services.
- `gtag('consent', 'default' | 'update', …)`, a `gtag` / `dataLayer` queue stub and `iubenda_gtm_consent_event` come from consent management. They don't prove GA4 or GTM. Report GA4 only with its own `gtag('config', 'G-…')`, an initialised GA4 wrapper or a collection request. Report GTM only with a container (`GTM-…`).
- References to `fbq`, `hj` or `clarity` inside a consent callback don't prove those services are configured. Look for their loaders, project IDs or initialised imports.
- Links to the site's own iubenda documents (`iubenda.com/privacy-policy/<id>`, `/cookie-policy`, often with classes `iubenda-embed`, `iubenda-nostyle`) are not a third-party service.
- The iubenda embed being on a page never exempts that page from analysis.

## What to record for each confirmed service

- rule `key`, `name`, `iubenda_service_id`
- every location as `file:line`, and the page(s) it loads on (e.g. `where/index.html` → `/where`). The autoblocking check is per page ([autoblocking.md](autoblocking.md)), so trace bundled scripts to the HTML entries that load them. If you can't tell, say so
- loader type: `script`, `iframe`, `img`, `stylesheet`, `npm-sdk`, `request`
- whether it's already gated in code (rule 7 above)
- confidence: `confirmed` or `possible`

## Comparing with the declared services

- **Catalogue ID:** in `list_site_pcp_services`, each declared service's catalogue ID is its **`reference_id`**. Never compare with the record's `id` (that's the site-service record). Custom services (`list_site_pcp_custom_services`) have no catalogue ID: compare them by name.
- **A rule is declared** when a `reference_id` equals its `iubenda_service_id` **or** any `catalog_variants[].id`. If the declared variant doesn't match what the code shows (e.g. #493 privacy-enhanced declared, but the code embeds `youtube.com`), report the service as declared and add a one-line note suggesting the matching variant. Never report the declared variant as possibly unused.
- **Possibly unused (LOW)** only for declared IDs a rule covers (its `iubenda_service_id` or a variant ID) when no signal of that rule is found. Declared services no rule covers (e.g. Contact form #38) are not reported.
- **Hosting:** Vercel (#2482) is the hosting clause, not the Vercel Web Analytics rule. Evidence that the site is hosted on Vercel: `vercel.json`, a `.vercel/` folder, `@vercel/*` packages that only run on Vercel (e.g. `@vercel/analytics`), or deploy docs or scripts naming Vercel. If #2482 is declared and there's evidence, report it as OK. Never report a hosting clause as possibly unused: hosting isn't reliably visible in code.

## Services not in the rules

If the code clearly loads a third-party service that has no rule (e.g. a chat widget), report it under "Not covered by the rules", with its location. You may look it up with `list_pcp_services(query=<name>)` and offer it like any other service if you find an exact match. Say that the mapping wasn't pre-verified.
