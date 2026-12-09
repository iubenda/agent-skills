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
| `banner.backgroundColor`, `banner.textColor`, `banner.acceptButtonColor` | colour, e.g. `"#222222"` |
| `banner.acceptButtonCaption`, `banner.rejectButtonCaption`, `banner.customizeButtonCaption`, `banner.content` | text, all languages |
| `i18n` | per-language text: `{"<language code>": {"<component>": {"<string name>": "<text>"}}}`, names from the public strings file |

For anything else, check the public guide linked at the top before answering.

## A good banner, in short

When reviewing or creating, check that visitors can refuse as easily as accept (a Reject button, or a close button that rejects), choose per purpose, and change their choice later. Report a missing Reject as something to fix.
