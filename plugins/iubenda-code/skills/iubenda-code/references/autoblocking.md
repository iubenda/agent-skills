# Checking whether services are blocked until consent

No MCP tool exposes autoblocking. Read it from the public autoblocking script, which needs no credentials.

## 1. Fetch the script

You need the numeric `siteId` ([linking.md](linking.md)).

```
curl -s https://cs.iubenda.com/autoblocking/<siteId>.js
```

(Or the agent's web fetch tool.)

## 2. Read it

**Autoblocking off.** The whole body is:

```js
if(window.console && typeof console.warn==='function'){console.warn('Autoblocking not enabled');}
```

Then nothing is blocked automatically. Every service with `requires_consent: true`, or `null` that you judge needs consent, gets a code fix ([blocking-fixes.md](blocking-fixes.md)) unless it's already gated in code.

**Autoblocking on.** The script starts with these globals, one per statement (`window.<name>=<JSON>;`). Read them as JSON:

| Global | Meaning |
|---|---|
| `window.cmp_importblockerdomains` | What's blocked until consent: a list of `{"d": <domain>, "p": <path prefix or "">, "v": <iubenda service ID as a string>}`. `d` can be a wildcard (`*.gstatic.com`) |
| `window.cmp_iub_vendors_purposes` | Service ID → purposes, e.g. `{"335": "3,s", "176": "5,s"}`. The leading numbers are purpose IDs |
| `window.cmp_block_link` | Whether `<link>` tags (stylesheets) are blocked. **Off by default** |
| `window.cmp_block_img` | Whether images and media are blocked. **Off by default** |
| `window.cmp_block_inline` | Whether inline scripts are blocked |
| `window.cmp_block_ignoredomains` | Domains never blocked (iubenda's own, and usually the site's domain) |

Example, shaped like a live site's (2026-11-06), with the site's domain replaced by `example.com`:

```js
window.cmp_block_link=false;
window.cmp_block_ignoredomains=["cdn.iubenda.com","www.iubenda.com","embeds.iubenda.com","example.com", …];
window.cmp_importblockerdomains=[{"d":"fonts.googleapis.com","p":"","v":"335"},{"d":"www.google.com","p":"/recaptcha","v":"289"},{"d":"youtube.com","p":"","v":"179"}, …];
window.cmp_iub_vendors_purposes={"335":"3,s","289":"1","179":"1,s", …};
```

Some `d` values are internal encodings of host plus path (e.g. `fonts.googleapisxcomcss2`). Ignore entries you can't read as a host.

## 3. Decide per service

### First: does the page load the blocker?

The script's settings only apply on pages that load it. Check **each page** that loads the service (from [detection.md](detection.md), "What to record"). A multi-page site has one HTML file per page (e.g. `where/index.html`, `order/index.html`), so an embed on `/` doesn't cover them.

The page must include the unified embed (`embeds.iubenda.com/widgets/<uuid>.js`) or `cs.iubenda.com/autoblocking/<siteId>.js`:

- **synchronously**: no `async`, `defer` or `type="module"`;
- **before the tracker's loader**: earlier in the document than the tracker's tag, and before the app script that injects the tracker.

| Page check | Result for that page |
|---|---|
| Blocker loaded synchronously, before the loader | Continue with the table below |
| No blocker on the page, or loaded after the loader or asynchronously | **Not gated**. Say which page and why |
| Blocker injected dynamically (from a layout component, a framework head API, a tag manager), and the order can't be worked out from the code | **unverified** for that page, not OK |

A service on several pages gets the worst result of its pages, with each page named.

### Then: is the loader covered?

For each detected service that needs consent, on a page that passed the check above:

| Situation | Result |
|---|---|
| Already gated in code ([detection.md](detection.md) rule 7: the full combination for its loader, **and** its purposes are asked for by the banner and match `cmp_iub_vendors_purposes`) | Gated. If the loader also matches an entry in `cmp_importblockerdomains` at a purpose other than 1, add that the manual tag is redundant and can disagree with iubenda's mapping |
| Tagged at a purpose the banner asks for, but not the one in `cmp_iub_vendors_purposes` ([detection.md](detection.md) rule 7) | CHECK, wrong purpose: it runs after consent to a different purpose than iubenda uses |
| Tagged but never reactivated ([detection.md](detection.md) rule 7, broken integration: missing class or `data-iub-purposes`, or a purpose the banner never asks for) | Blocked, but broken: report it as a broken integration, not as a consent gap |
| The loader's URL matches an entry in `cmp_importblockerdomains` (host and path prefix), the loader is a script or iframe, the host isn't in `cmp_block_ignoredomains`, and `cmp_iub_vendors_purposes[v]` has a purpose other than `1` | Gated by autoblocking |
| The loader's URL matches an entry, but `cmp_iub_vendors_purposes[v]` is only `1` | **Not blocked**: iubenda treats the service as necessary, so autoblocking marks the tag and lets it run before consent (verified 2026-12-17 with Google Tag Manager, #197). Say so. For a tag manager, report what the container loads ([detection.md](detection.md), "Tag manager containers"): those tags run with it, and declaring them doesn't change that (it only makes the banner ask and feeds Google Consent Mode) |
| Loader is a stylesheet `<link>` and `cmp_block_link` is false | **Not gated**, even if the domain is listed (typical: Google Fonts). A `<link>` can still be blocked by hand: self-hosting is the first fix, tagging the `<link>` the fallback ([blocking-fixes.md](blocking-fixes.md)) |
| Loader is an image and `cmp_block_img` is false | **Not gated**, even if the domain is listed |
| No entry matches the loader's URL, the service isn't declared yet, autoblocking is on and the service has a catalogue ID | **Not gated yet**. The fix is to declare it (hand-over), not to tag the code: once declared, autoblocking usually lists its domains, at the purpose iubenda uses for the service. Check again after the account change, purpose included ([setup.md](setup.md) step 7, [review.md](review.md) step 5) |
| No entry matches the loader's URL in any other case (autoblocking off, the service already declared, or no catalogue ID) | **Not gated** |
| npm SDK bundled into your own JS | **Not gated by autoblocking**: it runs from your own domain. Needs a callback fix |

The "Already gated in code" rows don't depend on autoblocking, but they still need the Cookie Solution on the page to reactivate. A page with manual tagging and no embed is blocked forever: report it as a broken integration.

Matching:
- Host on domain boundaries: `youtube.com` covers `www.youtube.com`, not `youtube.com.example`. `*.gstatic.com` covers any subdomain.
- If `p` isn't empty, the URL path must start with it (`www.google.com` + `/recaptcha`).
- `v` is the iubenda catalogue ID. When it equals the rule's `iubenda_service_id`, that's a strong sign the entry belongs to that service. Matching is still done on the URL, because one domain can serve several services.
- `cmp_iub_vendors_purposes[v]` gives the purpose IDs iubenda uses for that service. Prefer them for `data-iub-purposes` in code fixes ([blocking-fixes.md](blocking-fixes.md)).

## 4. Fallbacks

If the fetch fails or the site ID isn't known:

1. Radar: if a completed `get_scan` exists, use each service's `before_consent` flag. `true` means not gated.
2. Otherwise mark consent timing as **unverified** in the report. Don't claim a service is or isn't blocked.

Always say in the report which source you used: `Autoblocking: on (public script)`, `off (public script)`, `from Radar`, or `unverified`.

## Caveats

- The script is served through a CDN and cached for up to an hour (`max-age=3600`), so it can lag behind a settings change. The embed is cached for about a minute.
- Static code can't prove actual consent timing. A real-browser check (Radar) is stronger evidence.
- The globals are an implementation detail, not a documented API. If the format doesn't match the above, report "unverified" instead of guessing.
