# Code fixes for services loaded before consent

Suggest a diff for each service that needs consent, isn't gated, and that autoblocking can't cover ("When to tag the code, and when not to" below; [autoblocking.md](autoblocking.md)). A service that is only "not gated yet" because it isn't declared gets no diff: declaring it is the fix. Each diff is a numbered code item in the list of changes ([report.md](report.md)). Apply it only when the user selects it, exactly as shown, then build and show `git diff --stat`. Never commit or push unless asked.

## When to tag the code, and when not to

Manual tagging is the last resort, not the default. A tag at a purpose the banner never asks for blocks the service for good; one at a different purpose than iubenda uses asks for the wrong consent. Nothing on the site shows either.

1. **Autoblocking on, service in the catalogue:** don't tag. Leave the developer's code as it is, hand the service over to be declared, then check again once the account change is live ([setup.md](setup.md) step 7). Autoblocking usually covers script and iframe loaders once the service is declared, unless iubenda maps the service only to purpose 1 ([autoblocking.md](autoblocking.md) §3).
2. **Tag only where autoblocking can't help:** autoblocking off, a stylesheet `<link>` with `cmp_block_link` false, an image with `cmp_block_img` false, an npm SDK in your own bundle (callback fix below), or a loader still not listed after the service was declared and the script fetched again.
3. **Ask before tagging, and let the user confirm the purpose.** Say in one or two lines what a purpose is: the consent category the banner asks the visitor about, and the tagged code runs only after the visitor accepts it. List the choices (table below), say which one iubenda uses for this service on this site when `cmp_iub_vendors_purposes` has it, and check that the banner asks for it (`_iub.csPurposes`, once the policy is updated). Never pick a purpose silently.
4. **A manual tag on a service autoblocking already covers:** say it's redundant and can disagree with iubenda's mapping. Offer removing it as a code item; keep it if the user prefers.

Verified against the Cookie Solution runtime and iubenda's guide [Prior Blocking of Cookies: Manual Tagging](https://www.iubenda.com/en/help/1229-manual-tagging-blocking-cookies/).

## Purpose IDs

Every tagged element needs `data-iub-purposes` when per-purpose consent is on (the default). Without it, the element stays blocked even after consent.

| ID | Purpose | Typical rules (`purpose` in `services.yaml`) |
|---|---|---|
| 1 | Necessary | Handling payments on checkout, hosting, infrastructure monitoring when strictly needed. **Never gate these** |
| 2 | Functionality | Spam and bots protection (e.g. reCAPTCHA) when it isn't strictly necessary |
| 3 | Experience | Displaying content from external platforms (YouTube, Google Maps, Google Fonts) |
| 4 | Measurement | Analytics, heat mapping and session recording |
| 5 | Marketing | Advertising, conversion tracking |

**Prefer the site's own mapping:** when autoblocking is on, `cmp_iub_vendors_purposes[<service id>]` in the autoblocking script gives the purpose IDs iubenda uses for that service on this site (the leading numbers, e.g. `"3,s"` → `3`). Use the table above only when the service isn't there, and then ask the user to confirm it (rule 3 above). Several purposes are comma-separated: `data-iub-purposes="3, 4"`. Never use the purpose shown in the catalogue (`list_pcp_services`, e.g. `7` "Advertising"): it's the policy's numbering, not the banner's.

## Fix by loader type

### `<script src>` in HTML

```html
<!-- before -->
<script async src="https://www.clarity.ms/tag/abcd1234"></script>

<!-- after -->
<script async type="text/plain" class="_iub_cs_activate" data-iub-purposes="4"
        data-suppressedsrc="https://www.clarity.ms/tag/abcd1234"></script>
```

Move the URL from `src` to `data-suppressedsrc`, because a browser may still fetch a blocked `src`. An inline script that configures the service (e.g. `gtag('config', …)`) gets the same `type="text/plain" class="_iub_cs_activate" data-iub-purposes="…"`. Scripts that use `document.write` take `class="_iub_cs_activate-inline"` instead.

### `<iframe>` and `<img>`

```html
<!-- before -->
<iframe src="https://maps.google.com/maps?q=…&output=embed" width="600" height="400"></iframe>

<!-- after -->
<iframe class="_iub_cs_activate" data-iub-purposes="3"
        suppressedsrc="https://maps.google.com/maps?q=…&output=embed" src="about:blank"
        width="600" height="400"></iframe>
```

### SDK imported from npm

There's no tag to rewrite, and autoblocking can't stop code bundled into the site's own JS. Run the initialisation from the iubenda consent callback:

```html
<script>
  var _iub = _iub || [];
  _iub.csConfiguration = _iub.csConfiguration || {};
  _iub.csConfiguration.callback = _iub.csConfiguration.callback || {};
  _iub.csConfiguration.callback.onPreferenceExpressedOrNotNeeded = function (preference) {
    var prefs = preference || (_iub.cs && _iub.cs.api && _iub.cs.api.getPreferences());
    var purposes = (prefs && prefs.purposes) || {};
    if (purposes[4]) {
      window.__iubConsent = window.__iubConsent || {};
      window.__iubConsent.measurement = true;   // state first, so late listeners can read it
      window.dispatchEvent(new CustomEvent('iubenda:measurement-allowed'));
    }
  };
</script>
<!-- the iubenda embed comes after this block -->
```

Then start the SDK in app code, from the stored state or the event, whichever comes first:

```js
// before
import { inject } from '@vercel/analytics';
inject();

// after
import { inject } from '@vercel/analytics';

let started = false;
function start() {
  if (started) return;
  started = true;
  inject();
}

if (window.__iubConsent && window.__iubConsent.measurement) {
  start();
} else {
  window.addEventListener('iubenda:measurement-allowed', start);
}
```

Rules for this fix:
- **No race:** the callback can fire before the app registers its listener (a returning visitor who already consented, while the app bundle is a deferred module). So the callback stores the state before dispatching, and the app checks it first. `start()` is idempotent because the callback can fire more than once on a page.
- The callback block must come **before** the iubenda embed script. If the site uses the legacy embed with an inline `_iub.csConfiguration`, add the `callback` key to that object instead.
- `preference` can be empty when neither GDPR nor LGPD applies to the visitor. The fallback to `_iub.cs.api.getPreferences()` covers that.
- Use the event name above or one that fits the codebase. Keep one event per purpose.
- **Say in the report** that with the unified embed, this callback placement is inferred from the iubenda loader code and not documented by iubenda. It needs testing on the site, including a returning visitor who already consented (the callback must fire on that page load too).

### Stylesheet `<link>` / web fonts

Autoblocking leaves `<link>` tags alone by default. The preferred fix removes the third-party request:

- **Self-host the font:** download the font files (e.g. with the `google-webfonts-helper` approach or `@fontsource/<family>` from npm), serve them from the site, replace the `fonts.googleapis.com` `<link>` with a local `@font-face`, and drop the `preconnect` hints.
- Fallback if self-hosting isn't wanted: tag the `<link>` like a script (`class="_iub_cs_activate" data-iub-purposes="3"`, URL in `data-suppressedsrc`). Warn that text renders in the fallback font until consent.

## In the report

For each fix give: the file and line, the purpose ID and why, the diff, and one line on what changes for visitors (e.g. "the map shows a placeholder until the visitor accepts Experience cookies").
