# Style workflow

Makes the banner match the site, using the design tokens in the repo. Two layers: native parameters, saved by the iubenda skill after a hand-over, and CSS for the site's own stylesheet, added by this skill. Both are shown in a local preview before anything is saved or edited.

## 1. Find the site and its Cookie Solution

1. Link the repo to its site: find the embed (`embeds.iubenda.com/widgets/<uuid>.js` or a legacy `_iub.csConfiguration` with `siteId`) and match it with `list_sites` / `get_site`. If there's no embed or no matching site, stop and suggest `/iubenda-code setup`.
2. `get_cookie_solution`. If there's none, stop and suggest `/iubenda-code setup`.
3. Check whether custom colours are available. Fetch the public embed (`https://embeds.iubenda.com/widgets/<uuid>.js`) and read `_iub.csFeatures.full_customization`. Don't assume it from the plan name. For a legacy embed, fall back to `get_pricing_package` (no package = not available).
   - Keep the result: the hand-over in step 5 passes it, so the iubenda skill decides from the same value. For a legacy embed, pass that it wasn't read from the embed.
   - `full_customization` true: continue with both layers.
   - false or missing: say custom colours aren't included in the site's plan, and that the iubenda skill can say which plan adds them. Offer only the CSS layer.

## 2. Read the design tokens from the repo

Don't ask for colours and don't scrape the live site. Read the files as they are on the current branch, not `.iubenda/baseline.json`. Look in, in this order:
- CSS custom properties (`:root { --color-primary: … }`)
- Tailwind config (`theme.extend.colors`, `fontFamily`, `borderRadius`)
- SCSS/LESS variables, design-token JSON files
- the styles of the site's own buttons, links, body text and cards
- font imports (`@font-face`, `fonts.googleapis.com`, `@fontsource/*` imports in the JS entry points). Say where each font is actually loaded from now (self-hosted or a third party): the preview and the report depend on it

Summarise what you found in a short table: token, value, where it's defined.

## 3. Map tokens to native parameters

| Site token | Native parameter |
|---|---|
| Card or page background | `banner.backgroundColor` |
| Body text, links | `banner.textColor`, `banner.linksColor`, `banner.fontSizeBody` |
| Primary button | `banner.acceptButtonColor`, `banner.acceptButtonCaptionColor` |
| Secondary button | `banner.customizeButtonColor`, `banner.customizeButtonCaptionColor` (fill only) |
| Neutral button | `banner.rejectButtonColor`, `banner.rejectButtonCaptionColor` |
| Brand strip | `banner.brandBackgroundColor`, `banner.brandTextColor` |
| The site's logo | `banner.logo`: shown in the banner header, on the brand strip colours |
| Banner layout | `banner.position` (`top`, `bottom`, `float-top-left`, `float-top-right`, `float-bottom-left`, `float-bottom-right`, `float-top-center`, `float-bottom-center`, `float-center`), `banner.backgroundOverlay` (`true` / `false`) |
| Privacy widget (the button to change choices later) | `floatingPreferencesButtonDisplay` (`bottom-right`, `bottom-left`, `top-right`, `top-left`), `floatingPreferencesButtonRound` (`true` / `false`), `floatingPreferencesButtonColor`, `floatingPreferencesButtonCaptionColor` |

Colours as 6-digit hex, sizes in px, rem or em. Check contrast between text and background, and warn if it's low.

Map only the keys above:
- **Logo:** only an image file in the repository that the live site serves over `https` (for example `https://<site>/assets/logo.svg`), never a third-party URL or `data:` content. Say which file you used. If the site's domain isn't known, ask for the URL. The iubenda skill saves it only after the user approves the exact URL.
  - **The URL must already be live.** A saved logo reaches the live banner right away, so a file that exists only on this branch would show as a broken image. Check the exact URL first: `curl -s -o /dev/null -w "%{http_code}" <url>` must give `200`. If it doesn't, leave the logo out of the hand-over and say to add it once the file is deployed.
- **Layout:** only the fixed values listed. Suggest a change only if the user asks for one or the current layout clashes with the design, and say why.
- Button wording and anything else go through the iubenda skill when the user asks for them there.

Keep Reject as visible as Accept: readable contrast, never greyed out or hidden. Don't map a muted or disabled-looking site style onto it. This holds for every layout, including a centred banner with an overlay.

## 4. Propose, preview and apply

1. `get_cookie_solution` → parse `configuration`, to know the current values of the visual keys.
2. Show a before/after table of the keys that change, and the CSS block from section 5 as a diff.
3. **Open the preview** ([preview.md](preview.md)): build it, serve it on localhost, open it in the browser, and give the URL. Do this every time, before anything is saved. If the agent can't open a browser, give the URL and say so.
4. Ask about the code: "Add the CSS to `<stylesheet>`? (yes/no)". If yes, add the block exactly as shown, run the project's build if it has one, and show `git diff --stat`. Don't commit or push unless asked.
5. Hand the banner settings to the iubenda skill ("Banner style" in [mcp-rules.md](mcp-rules.md)): only the keys that change, with their new values. It shows the old and new values, asks once, saves and reads back. A request to "push" or "apply" is ambiguous between iubenda and git: ask which is meant.
6. Stop the preview server when done, or tell the user how to stop it.

## 5. The CSS layer (used in step 4)

For what native parameters can't express (font family, button radius, borders, shadow), prepare a CSS block for the **site's own stylesheet**, shown as a diff and in the preview:

```css
/* iubenda banner, matched to the site's design */
#iubenda-cs-banner#iubenda-cs-banner [class*=" iub"],
#iubenda-cs-banner#iubenda-cs-banner [class^="iub"] {
  font-family: var(--font-body), system-ui, sans-serif !important;
}
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group button {
  border-radius: var(--radius-button, 8px) !important;
}
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-customize-btn {
  background: transparent !important;
  box-shadow: inset 0 0 0 2px var(--color-primary) !important;
}
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-content {
  box-shadow: var(--shadow-card) !important;
}
```

Rules:
- Use the doubled id `#iubenda-cs-banner#iubenda-cs-banner` and `!important`. The banner's stylesheet loads after the site's and uses `!important`, so a single id loses.
- Useful selectors: `.iubenda-cs-content` (card), `#iubenda-cs-title`, `#iubenda-cs-paragraph`, `.iubenda-cs-opt-group button` (all buttons), `.iubenda-cs-accept-btn`, `.iubenda-cs-customize-btn`, `.iubenda-cs-reject-btn`.
- For an outlined button use `box-shadow: inset 0 0 0 2px <colour>`, not `border`, so the button size doesn't change.
- Use the site's own variables where they exist. The font must already be loaded by the site.
- **Never** put CSS in `banner.css` in the configuration: it sets `applyStyles: false` and drops the banner's base styles.

## 6. Report

- the tokens used and where they came from
- the preview URL, and how it differs from the live site
- native changes: what the iubenda skill reported back (saved and verified, or not saved)
- the CSS: added to the stylesheet (with the build result), or still a diff
- that the saved colours reach the live banner after about a minute
- the `dashboard_url`

Out of scope: button wording, custom banner HTML, layout changes beyond the fixed values above.
