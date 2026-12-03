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
5. Remove any `whitelabel` key, so the "Created with iubenda" badge renders.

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

## The "Created with iubenda" badge is mandatory

Every preview shows the **"Created with iubenda"** badge, the small white pill with the iubenda logo
that links to iubenda.com. A preview without it is not finished, whatever else is right. White
labeling is a separate paid feature and is not what this campaign is showing off, and a campaign run
for visibility does not hand people a screenshot with the branding removed.

How the Cookie Solution decides (core 1.111.1, read 2026-12-03):

- With `cookie_solution_white_labeling: 0` and `opt_out_branding: true`, the badge is on. It renders as
  `.iubenda-cs-brand-badge` in `.iubenda-cs-brand-badge-outer`, **outside** the card
  (`.iubenda-cs-content`) but inside `#iubenda-cs-banner`.
- With white labeling at 1 or more it is dropped, or shrunk to an inline text line.

Rules:

- **Keep the template's `csFeatures` values exactly.** Never raise `cookie_solution_white_labeling` or
  change `opt_out_branding`, even if the user asks for a cleaner look. Say the badge stays.
- **Strip any `whitelabel` key** from the configuration when flattening it.
- **Never hide it with CSS.** No `display`, `visibility`, `opacity`, `clip`, `transform` or `height`
  rule may target `.iubenda-cs-brand-badge*`, and no other element may cover it. Do not move it
  off-screen with `overflow` or a width change either. A width change for fit still has to leave the
  badge visible.
- **Do not tell them to crop it out** of the screenshot, and keep it in frame when you take one.

**Check it.** At both widths in the fit check, run this as well. It also looks inside open shadow roots
for the new UI:

```js
(() => {
  const roots = [document];
  for (let i = 0; i < roots.length; i++)
    roots[i].querySelectorAll('*').forEach(el => el.shadowRoot && roots.push(el.shadowRoot));
  // The badge element itself, not its wrapper (.iubenda-cs-brand-badge-outer has height 0 by design).
  const all = roots.flatMap(r => [...r.querySelectorAll('a, div, span')]);
  const hit = all.find(el => el.matches('.iubenda-cs-brand-badge, .iubenda-cs-brand-badge-text'))
    || all.filter(el => /created with\s*iubenda/i.test(el.textContent)).pop();
  if (!hit) return 'BADGE MISSING';
  const r = hit.getBoundingClientRect(), cs = getComputedStyle(hit);
  const visible = r.width > 0 && r.height > 0 && cs.visibility !== 'hidden' && +cs.opacity > 0.5
    && r.bottom > 0 && r.top < innerHeight && r.right > 0 && r.left < innerWidth;
  return visible ? 'badge visible: ' + hit.textContent.trim().replace(/\s+/g, ' ') : 'BADGE HIDDEN';
})();
```

`BADGE MISSING` or `BADGE HIDDEN` is a failure: fix it before handing anything over. If you cannot run
scripts, confirm the badge on the screenshot. If you cannot confirm it, tell the user to check it, and
say it must be in their screenshot.

## One self-contained file

The page is opened by double-clicking it, from `file://`, with no web server. Anything it pulls from
disk at runtime can fail there, and the failure is silent: a broken-image icon with alt text where the
picture should be. Seen in testing: a page that loaded a homepage screenshot and a sleigh SVG through
JavaScript rendered neither.

- **Prefer no images.** The template needs none. Colours, captions and the heading are the entry.
- **If you add one, inline it.** Use inline `<svg>` markup, or a `data:` URI in a plain `<img src>`
  in the page's static HTML. The page then works wherever the file is moved, emailed or opened.
- **Never load an image from JavaScript**: no `fetch`, no `new Image()`, no `src` set from a script,
  no CSS `url()` pointing at a local file. An `<img>` inside `banner.content` counts as script-loaded,
  because the Cookie Solution injects that HTML. Inline it there too, or leave it out.
- **No sibling files.** Do not write assets next to the page and point at them with relative paths.
  The page has to be the only file the user needs.

If a page really has to load local assets, tell the user to serve the folder instead of opening the
file: `python3 -m http.server 8000` in that folder, then open `http://localhost:8000/<file>`. Treat that
as the fallback. The single file comes first.

## Buttons must fit their captions

Festive captions are longer than "Accept" and "Reject", and a clipped tagline such as "Silent night, p"
ruins the screenshot. Seen in testing: three pill buttons in one row, with each caption cut off by the
button edge.

- **Keep captions short:** about 22 characters at most, emoji included. If the user wants a longer one,
  say it may wrap.
- **Size text in relative units.** Use `rem`, `em` or `clamp()`, never a fixed `px` size, so the text
  scales with the viewer's settings and the screen. The template's body uses `font-size: 100%`, so the
  browser default (normally 16px) is the base.
- **Let buttons wrap and stack.** Button text must be allowed to wrap, and the row of buttons must be
  allowed to wrap onto a second line. Never give a button a fixed width or `white-space: nowrap`.

On the classic renderer, put this in the page's `<style>` (and in the site stylesheet if they adopt
the banner; [festive-css.md](festive-css.md) already includes it):

```css
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group,
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group > div {
  display: flex !important;
  flex-wrap: wrap !important;
  gap: 0.5rem !important;
}
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group button {
  font-size: clamp(0.8rem, 0.75rem + 0.25vw, 0.95rem) !important;
  white-space: normal !important;
  max-width: 100% !important;
  min-width: 0 !important;
  line-height: 1.25 !important;
  padding: 0.6em 1.2em !important;
}
```

On the new UI (`useUIModule: true`) the shadow root blocks this CSS. Caption length is the only lever
there, so shorten the captions.

## The fit check

**Do not hand over a preview you have not checked for overflow.** "It rendered" is not enough: the
banner in the bug report rendered fine and still clipped every caption. Check at about 375px (phone)
and about 1440px (desktop).

**Measure it when you can drive the browser** (Playwright, Claude in Chrome, or the DevTools console).
Paste this in at each width. It walks into open shadow roots, so it covers both renderers:

```js
(() => {
  const roots = [document];
  const out = [];
  for (let i = 0; i < roots.length; i++) {
    roots[i].querySelectorAll('*').forEach(el => {
      if (el.shadowRoot) roots.push(el.shadowRoot);
      const inBanner = el.closest('#iubenda-cs-banner') || roots[i] !== document;
      if (!inBanner || !el.offsetParent) return;
      const cs = getComputedStyle(el);
      const clipsX = el.scrollWidth > el.clientWidth + 1 && cs.overflowX !== 'visible';
      const clipsY = el.scrollHeight > el.clientHeight + 1 && cs.overflowY !== 'visible';
      const r = el.getBoundingClientRect();
      const offScreen = r.right > innerWidth + 1 || r.left < -1;
      if (clipsX || clipsY || offScreen || (el.matches('button') && el.scrollWidth > el.clientWidth + 1))
        out.push({ tag: el.tagName, text: el.textContent.trim().slice(0, 40), clipsX, clipsY, offScreen });
    });
  }
  return out.length ? out : 'no overflow';
})();
```

Anything other than `no overflow` is a failure. Also read each button's `textContent` and confirm the
whole caption is there. If the new UI uses a closed shadow root, the script cannot see inside: fall back
to the screenshot check below and say so.

**Otherwise check a screenshot**, at both widths: every caption is fully visible, no word is cut by a
button edge, the heading does not run off the card, and the card does not spill off the screen.

**Fix it in this order**, then check again:

1. Shorten the caption or the heading.
2. Change the layout: see "Layout: position and width are tools for fitting" in SKILL.md. A 992px
   position gives a row more room; a 480px position stacks the buttons full width.
3. On the classic renderer, adjust widths and wrapping with the CSS above.

Do not fix overflow by shrinking text below about 0.75rem; that only swaps a clipping problem for an
unreadable one.

## The page

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Christmas banner preview</title>
<style>
  /* Relative sizes only: see "Buttons must fit their captions". No external images: see "One self-contained file". */
  body { font: 100%/1.6 -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif; margin: 0; }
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
- **Broken-image icon or alt text showing:** an image was loaded from disk or through JavaScript.
  Inline it or remove it; see "One self-contained file".
- **A caption cut off by its button:** run the fit check and follow its fix order.
