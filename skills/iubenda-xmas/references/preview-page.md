# The preview page

A page that renders the real iubenda Cookie Solution from a configuration **that was never saved**.
Verified working on 2026-11-27 against `cdn.iubenda.com/cs/iubenda_cs.js`.

## Why it is built this way

A Cookie Solution loaded normally fetches the entitlements for its site, and a free site is served
`csFeatures.full_customization: false`. The renderer then discards every customization: colors,
`content`, and all button captions fall back to the stock black card, blue buttons, "Notice" and
"Learn more and customize". Verified, not assumed.

The page therefore declares the entitlement itself. With `_iub.flags.hasFullConfiguration = true`, the
Cookie Solution uses the values already on the page and skips its own lookup, so `_iub.csFeatures` set
inline is what the renderer honours.

**This is the point of the campaign, not a trick.** The preview shows what the banner would look like
with Full customization. The participant's plan does not include it. Say so on the page.

## Flattening the configuration

`csSiteConf` is not the stored configuration verbatim. Render it the way the backend does:

1. Drop `version`.
2. Take `languageDependent[<lang>]` and merge it **into the top level** (deep merge, so
   `languageDependent.en.banner` merges into `banner`), then remove `languageDependent`.
3. Drop `cookiePolicyId` from inside the merged language block.
4. Add `lang`, `cookiePolicyId` and `siteId` at the top level.

Skipping step 2 is the usual mistake: the captions and `content` live under `languageDependent` and
simply will not appear.

## Always set `banner.textColor`

Two renderers exist and they default oppositely: the classic markup uses slate grey
`rgb(93,102,112)` and ignores `textColor` when `content` is set, while the shadow-DOM renderer
(`tb-banner-wrapper`, plans prefixed `PKG-TB-`) defaults to **white** and honours `textColor`. A light
card plus the default therefore reads fine on one and is invisible on the other, at about 1.03:1.
Set `textColor` to a dark value every time: harmless where it is ignored, essential where it is not.
After rendering, read the body colour off the page and compare it against the card before handing the
preview over.

## Keep the iubenda badge

Set `opt_out_branding: true` and `cookie_solution_white_labeling: 0`, as a free site is really served.
White labeling is a separate paid feature and is not what this campaign is showing off, and a campaign
run for visibility should not hand people a screenshot with the branding removed.

## The page

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Christmas banner preview</title>
<style>
  body { font: 16px/1.6 -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif; margin: 0; }
  header { padding: 28px 40px; border-bottom: 1px solid #e6e6e6; }
  h1 { margin: 0; font-size: 22px; }
  main { padding: 40px; max-width: 760px; }
  .block { height: 150px; background: #f1f1f1; border-radius: 8px; margin: 18px 0; }
  .note { background: #FFF8E6; border: 1px solid #F0D98C; border-radius: 8px; padding: 14px 18px; }
</style>
<script>
var _iub = _iub || [];
_iub.csEnabled = true;

// Entitlement declared by this page, so the renderer applies the customizations.
// Branding stays on, as a free plan really serves it.
_iub.csFeatures = {
  "full_customization": true,
  "geolocation_setting": false,
  "rejection_recovery": false,
  "cookie_solution_white_labeling": 0,
  "opt_out_branding": true,
  "multiple_languages": "LANG",
  "mobile_app_integration": false
};

// Flattened per the rules above.
_iub.csSiteConf = CONFIG_JSON;

_iub.csConfiguration = { siteId: SITE_ID, cookiePolicyId: POLICY_ID, lang: "LANG" };
_iub.flags = Object.assign(_iub.flags || {}, { hasFullConfiguration: true });
</script>
<script src="https://cdn.iubenda.com/cs/iubenda_cs.js" charset="UTF-8" async></script>
</head>
<body>
  <header><h1>SITE_URL</h1></header>
  <main>
    <p class="note">PLAN_SENTENCE Nothing has been saved and the site is unchanged.</p>
    <div class="block"></div>
    <div class="block"></div>
  </main>
</body>
</html>
```

Replace `CONFIG_JSON` with the flattened configuration, and `SITE_ID`, `POLICY_ID`, `SITE_URL` with
the site's values. `LANG` is the language code, except in `multiple_languages`, which takes the code
on a free entitlement and `true` on a paid one; copy whichever the site's own widget shows, or use
`true` when you cannot tell.

`PLAN_SENTENCE` depends on what step 1 established about the plan. **Do not assert the plan lacks Full
customization unless that was actually determined** — the preview is shown to people on paid plans too.

- Free: `Preview. This banner uses <strong>Full customization</strong>, which this site's plan does not include.`
- Confirmed to include it: `Preview. This banner uses <strong>Full customization</strong>, which this site's plan includes.`
- Unknown: `Preview. This banner uses <strong>Full customization</strong>. Check your plan in the dashboard to see whether it is included.`

## Open it in a real browser

**Use the user's own browser, not an embedded preview pane.** Verified: the app's in-app preview pane
sandboxes `file://` pages and the external Cookie Solution script does not load, so the page renders
with no banner at all. The same file served over `http://localhost` renders correctly in that pane, so
this is the local-file sandbox rather than a lack of network access. On macOS, `open <path>` is enough.

The script URL above is absolute `https://` for the same reason. A protocol-relative `//cdn...` src
resolves to `file://cdn.iubenda.com/...` when the page is opened from disk and silently fails.

## Checking it worked

The banner should show the custom colors and the festive captions.

- **A black card with blue buttons, "Notice", "Learn more and customize":** the entitlement did not
  take. Check `hasFullConfiguration` is set before the Cookie Solution script loads, and that
  `csFeatures` is on the page rather than fetched.
- **No banner at all:** the script did not load. Almost always the page was opened in an embedded
  preview pane instead of a real browser, or the script src is protocol-relative.
