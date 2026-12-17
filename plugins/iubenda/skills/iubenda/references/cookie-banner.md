# Cookie banner

One cookie banner (Cookie Solution) per site. Its settings are one configuration object, documented on iubenda's public guide: https://www.iubenda.com/en/help/1205-how-to-configure-your-cookie-solution-advanced-guide/

## Change the banner safely

`update_cookie_solution` replaces the whole configuration. Anything you leave out is reset.

```
# 1. read the current configuration (a JSON string, may be null)
get_cookie_solution {site_id}
# 2. change only what the user asked for, keep every other key as it is
# 3. send the complete object back
update_cookie_solution {site_id, configuration: {...complete object...}}
# 4. read it back and compare
get_cookie_solution {site_id}
```

- Keep `gdprAppliesGlobally` and the other law keys as they were, unless the change is about where the banner applies. `gdprAppliesGlobally` is the site's "GDPR only for EU users" setting, reversed: saving the banner changes the site too.
- Use only the keys below or on the public guide, in the place the guide gives. An unknown or misspelt key is saved and does nothing.
- Always send `"version": 2` in the configuration, on create and on every update.
- Don't set `siteId`, `cookiePolicyId` or `lang`: iubenda fills them in.
- Compare the whole configuration you read back with what you sent, `version` included. A successful save isn't proof: report what was stored.
- Never send `banner.html`: it replaces the banner's whole layout. `banner.content` accepts HTML tags, so set it only to text the user wrote or approved word for word, with no `<`, `>` or `&`.
- If the close button is shown (`banner.closeButtonDisplay` true or left out, and no Reject button), also set `banner.closeButtonRejects: true`, so closing counts as a refusal.
- Don't make refusing harder than accepting. Reject stays as visible as Accept: same size, readable contrast, not greyed out or hidden. Every button caption must say what the button does ("Accept all", "Reject all", "Customize"), and a caption mustn't make refusing look bad. If the user asks for something that breaks this, say why and offer a version that doesn't.
- Keep the information the notice needs. When changing `banner.content`, don't drop the purposes, the third parties, the link to the cookie policy or the right to withdraw consent.

## Recipes

**A new banner.** Accept, Reject and Customize on the first layer, choice per purpose, and a way to change it later:

```
create_cookie_solution {site_id, configuration: {
  "version": 2,
  "perPurposeConsent": true,
  "floatingPreferencesButtonDisplay": "bottom-right",
  "banner": {
    "acceptButtonDisplay": true,
    "rejectButtonDisplay": true,
    "customizeButtonDisplay": true,
    "closeButtonDisplay": false,
    "explicitWithdrawal": true,
    "listPurposes": true,
    "position": "float-bottom-center"
  }
}}
```

Buttons, position, `explicitWithdrawal` and `listPurposes` go inside `banner`. Then add the law keys for the audience (below).

**Let visitors choose per purpose.** Set `perPurposeConsent: true`. The Customize button alone doesn't do it.

**US visitors.** `enableUspr: true`, `countryDetection: true`, `gdprAppliesGlobally: false`, and the US flag on the site (`references/sites.md`). Showing a different banner by visitor location needs a plan that includes it.

**IAB TCF.** `enableTcf: true` and `googleAdditionalConsentMode: true`, with Accept and Customize shown and `banner.explicitWithdrawal: true`.

**Brand colours.** Check the plan first: style customisation needs a paid plan (`references/plans.md`). Then set `banner.backgroundColor`, `banner.textColor`, `banner.acceptButtonColor` and the other colour keys from the guide.

**Google Consent Mode.** Leave `googleConsentMode` unset: the banner detects Google tags on its own. Use `"template"` only when the site uses iubenda's Google Tag Manager template. Basic or Advanced mode is set in the dashboard, with automatic blocking.

**The unified snippet.** If `get_cookie_solution` → `snippet` is a single `<script>` loading `embeds.iubenda.com/widgets/<id>.js`, the site already has the unified snippet, and changes go live without pasting it again. Switching to it is done in the dashboard.

**Where the code goes.** The `snippet` from `get_cookie_solution`, as the first element in `<head>`, on every page.

**Button and banner text.** For every language: `banner.acceptButtonCaption`, `banner.rejectButtonCaption`, `banner.customizeButtonCaption`, `banner.closeButtonCaption`, `banner.content`. For one language only, use `i18n` with the language code and the string names from iubenda's public strings file (https://cdn.iubenda.com/cs/i18n.json), for example:

```
"i18n": {"<language code>": {"banner": {"accept_button_caption": "<text>"}}}
```

Keep the site's other languages as they are, and read back to check the text is saved for that language.

## Who sees which banner

| Visitors | Banner keys | Site laws |
|---|---|---|
| EU only | `gdprAppliesGlobally: true` | `gdpr: true`, `gdpr_only_eu: false` |
| EU and US | `enableUspr: true`, `countryDetection: true`, `gdprAppliesGlobally: false` | `gdpr: true`, `gdpr_only_eu: true`, `ccpa_only_california: true` |
| US only | `enableUspr: true`, `countryDetection: true`, `gdprAppliesGlobally: false` | `ccpa_only_california: true` |
| Also Brazil | add `enableLgpd: true`, `lgpdAppliesGlobally: false`, `countryDetection: true` | add `lgpd_only_brazil: true` |
| Also Switzerland | add `enableFadp: true` and `applyGdprForCH: false`, with `gdprAppliesGlobally: false` and `countryDetection: true` | add `fadp: true` |

Brazil: LGPD applies to every visitor unless `lgpdAppliesGlobally` is `false`. Switzerland: FADP only applies where GDPR doesn't, and GDPR covers Swiss visitors unless `applyGdprForCH` is `false`.

`gdprAppliesGlobally: true` (GDPR for every visitor) goes with the site's `gdpr_only_eu: false`; `false` (GDPR only for EU visitors, so others can get their own banner) goes with `gdpr_only_eu: true`. Use `false` only when another region gets its own banner or the business is outside the EU.

The privacy and cookie policy takes its laws from the site, not from the banner: change both.

## Keys used here

| Key | Values |
|---|---|
| `version` | always `2` |
| `perPurposeConsent` | `true` / `false` |
| `banner.explicitWithdrawal`, `banner.listPurposes` | `true` / `false` |
| `floatingPreferencesButtonDisplay` | `true`, or a position such as `"bottom-right"` |
| `gdprAppliesGlobally`, `lgpdAppliesGlobally`, `applyGdprForCH`, `countryDetection` | `true` / `false` |
| `enableUspr`, `enableLgpd`, `enableFadp`, `enableTcf`, `googleAdditionalConsentMode` | `true` / `false` |
| `googleConsentMode` | unset (auto), `true`, `false`, `"template"` |
| `invalidateConsentWithoutLog` | `true` / `false` |
| `banner.acceptButtonDisplay`, `banner.rejectButtonDisplay`, `banner.customizeButtonDisplay`, `banner.closeButtonDisplay`, `banner.closeButtonRejects` | `true` / `false` |
| `banner.position` | `top`, `bottom`, `float-top-left`, `float-top-right`, `float-top-center`, `float-bottom-left`, `float-bottom-right`, `float-bottom-center`, `float-center` |
| `banner.backgroundOverlay` | `true` / `false`: darkens the rest of the page while the banner shows |
| `floatingPreferencesButtonRound` | `true` / `false` (top level, not inside `banner`) |
| `banner.backgroundColor`, `banner.textColor`, `banner.linksColor` | colour, e.g. `"#222222"`. An empty `linksColor` uses the text colour |
| `banner.acceptButtonColor`, `banner.acceptButtonCaptionColor`, `banner.rejectButtonColor`, `banner.rejectButtonCaptionColor`, `banner.customizeButtonColor`, `banner.customizeButtonCaptionColor` | colour: the button's background and its text |
| `banner.brandBackgroundColor`, `banner.brandTextColor` | colour of the banner's header (behind the logo) |
| `floatingPreferencesButtonColor`, `floatingPreferencesButtonCaptionColor` | colour of the privacy widget button and its icon or text (top level, not inside `banner`) |
| `banner.fontSizeBody` | size, e.g. `"16px"`. Ignored when `banner.fontSize` is set: if the configuration has `fontSize`, say so before changing `fontSizeBody` |
| `banner.logo` | an `https` URL (or base64) of the image in the banner's header. A white SVG on a transparent background works best |
| `banner.acceptButtonCaption`, `banner.rejectButtonCaption`, `banner.customizeButtonCaption`, `banner.content` | text, all languages |
| `i18n` | per-language text: `{"<language code>": {"<component>": {"<string name>": "<text>"}}}`, names from the public strings file |

For anything else, check the public guide linked at the top before answering.

## A good banner, in short

When reviewing or creating, check that visitors can refuse as easily as accept (a Reject button, or a close button that rejects), choose per purpose, and change their choice later. Report a missing Reject as something to fix.

## When the banner doesn't appear

Check before you explain. Fetch the site's public embed (`https://embeds.iubenda.com/widgets/<uuid>.js`, the `<uuid>` at the end of the site's `dashboard_url`) and read `_iub.csPurposes`:

- **Only `[1]` (strictly necessary):** the banner never shows; visitors see only the floating preferences button. Verified on 2026-12-16 with a fresh browser: `[1]` showed only the button, `[4,3,1]` showed the banner.
  - Expected when the declared services really need no consent (hosting, a contact form). The banner appears once a service that needs consent is declared.
  - **Not expected with a tag manager.** If Google Tag Manager (#197) is declared, iubenda treats the container itself as necessary: autoblocking lets it run before any consent (verified 2026-12-17), and the tags inside it run with it. Say so plainly, don't call it expected, and suggest declaring what the container loads (for example Google Analytics 4, #2110): the banner then asks for those purposes. Declaring what a container loads makes the banner ask for those purposes and passes the visitor's choice to Google Consent Mode, but it doesn't stop the container's tags from running before consent. Verified 2026-12-17 with Google's standard GTM snippet and GA4 declared: before consent, GA4 sent a page_view with Consent Mode denied (`gcs=G100`) and set no `_ga` cookies; after Accept it set them. Whether those cookieless pings need consent is a legal question: say what happens, don't decide it. To find out what it loads, ask for the container ID (`GTM-…`, in the site's HTML) and fetch its public configuration, `https://www.googletagmanager.com/gtm.js?id=<GTM-ID>`: a `G-…` ID in it is Google Analytics 4. Don't say you can't see inside the container.
- **Other purposes too:** the banner should show on a first visit. Then check, in this order: whether the embed is on the page (first in `<head>`), whether a consent choice is already stored (a cookie starting with `_iub_cs-`: try a private window), and whether a content blocker stops `embeds.iubenda.com`.

Say which of these you checked. Don't name a stored choice or a blocker as the cause without having checked it.
