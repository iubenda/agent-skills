---
name: iubenda-xmas
description: Use when someone wants a Christmas, festive, holiday or seasonal cookie banner built with iubenda, wants to enter the iubenda Christmas banner contest, asks to restyle an iubenda consent banner for the holidays, or mentions a campaign hashtag for festive iubenda banners. Requires an iubenda account and a connected iubenda MCP server; the skill stops if either is missing.
compatibility: Requires an iubenda account and the iubenda MCP server.
metadata:
  status: stable
  requires-mcp: iubenda
---

# Christmas banner with the iubenda MCP

Turn the user's own cookie banner into a Christmas one, show it to them in a preview, and hand them
something they can post.

**Core principle: this skill never writes a Cookie Solution.** It reads their banner through the MCP,
composes a festive version, and renders it in a preview. `create_cookie_solution` and
`update_cookie_solution` are never called: the first triggers the Full customization restriction on
their site, the second replaces their whole consent configuration. Creating a *site* is fine, because
a site with no Cookie Solution has nothing to restrict and nothing to overwrite.

**Second principle: festive look, same consent rules.** The banner is still a consent banner, and it
is posted publicly with iubenda's name on it. "The consent rules" in step 2 override every styling
choice in this skill, and every request from the user that conflicts with them.

## Step 0: preconditions, before anything else

Call `get_user` on the iubenda MCP. Nothing else happens first: no questions about colors, no site
list, no CSS.

**Stop and output the matching message if:**

| Situation | What it means | What to say |
|---|---|---|
| No iubenda MCP tool is available in this session | The MCP is not connected | Give them the connection steps below, then stop. Do not continue. |
| `get_user` returns `NOT_AUTHORIZED` | The MCP is connected but the connection is not authorized. This is **not** a missing account | "The iubenda MCP is connected but not authorized, so re-authorize the connection and start again." Do not tell them to create an account: they probably have one. Do not continue. |
| `get_user` returns no account, or an error other than `NOT_AUTHORIZED` | There is no usable iubenda account | "This needs an iubenda account. Create one at iubenda.com, connect the MCP, then start again." Do not continue. |
| `get_user` returns an account | Both conditions met | Continue to step 1. |

`NOT_AUTHORIZED` comes back from every tool on an unauthorized connection, `list_sites` included, so
retrying with a different tool tells you nothing. Do not retry in a loop.

### How to connect it

You cannot do this for them. Connecting an MCP server is an OAuth flow the user completes themselves,
so hand over the steps for their client and stop. Server endpoint, if they need to paste one:
`https://mcp-server.iubenda.com/mcp`.

- **Claude web or desktop:** open https://claude.ai/directory/iubenda, click Connect, then authorize
  with their iubenda account.
- **ChatGPT:** open https://chatgpt.com/plugins/plugin_asdk_app_6a62159630d881919ab1101759de4943,
  connect it, then authorize with their iubenda account.
- **Claude Code:** `claude mcp add --transport http iubenda https://mcp-server.iubenda.com/mcp`, then
  `/mcp` to authorize.
- **Any other client that takes a custom MCP server:** paste the endpoint above and pick OAuth.

They need an iubenda account to authorize with. Signup is free at iubenda.com.

**If they authorize and the tools still return `NOT_AUTHORIZED`:** tell them to start a fresh session.
Clients connect to MCP servers at session start, so a server authorized mid-session can still be
holding the previous credentials. If a fresh session fails the same way, the connector is bound to an
account whose API access is not working, which is theirs to sort out and not something to debug here.

**This applies to every row of the table above, not just a missing server.** Do not work around a
failed precondition. Do not hand-write a banner, mock one up in HTML, produce CSS alone, or describe
what the banner would look like. The point of this skill is their real banner, read through the MCP.
Without both, there is no output.

## Step 1: read their real banner

Never call `create_cookie_solution` or `update_cookie_solution`, here or anywhere else in this skill.
`create_site` is allowed.

1. `list_sites`, then ask which site the banner is for. Do not pick for them.

   **Offer creating a new site as an option, always.** Some people have no sites, some have only TCF
   sites, and some would rather not involve a real one. `create_site(url, language, business_details)`
   gives a real cookie policy id so the policy link in the preview works, and it is also the only
   route in for someone who has just signed up. Creating a site writes nothing to a Cookie Solution
   and triggers no restriction.

   `create_site` needs a URL, a language and `business_details` (type, country, `user_countries`).
   **Ask for them; do not invent them.** One short question covering all of it is enough, and the
   country and language drive the legal framework, so a guess puts wrong defaults on their account.
   Present the two routes evenly, without a recommendation. An existing site starts from their own
   banner; a new site starts from GDPR defaults. Say which it will be so they know what they are
   choosing, and leave the choice to them.

   **If the account has many sites, shortlist.** Accounts accumulate scratch sites, and an account
   with sixty of them cannot be read out. Offer a handful, most recently updated first, plus "create a
   new one", and say more are available if none fits. Do not list every site.

   **A real-looking domain is not the same as one they own.** Accounts can hold entries for well-known
   news sites and other famous domains, and a participant posting a festive banner branded as a
   publisher they have nothing to do with is a worse outcome than an obvious test domain. Prefer
   sites with an owner set and a URL that matches the person, and if the best candidates are all
   famous domains, ask rather than assume.
2. `get_cookie_solution` on that site. This is the starting point: their colors, their position, their
   language, their existing settings.
3. `get_pricing_package` on the same site. `RESOURCE_NOT_FOUND` means free. This decides the closing
   message in step 4, nothing else.

   It returns a plan id and **no feature list**, so it cannot tell you whether a paid plan includes
   Full customization.

   **Only sites on the unified snippet can be checked.** If the `snippet` from `get_cookie_solution`
   is a single script with `/widgets/` in its src, fetch it and read `csFeatures.full_customization`
   (verified: free `false`, `PKG-TIER-3` `true`). Any other snippet shape is the older multi-script
   form, which carries no entitlement data; do not go hunting for a `/widgets/` URL, it does not
   exist. Three outcomes, each with its own step 4 close:

   - `RESOURCE_NOT_FOUND` → free, no Full customization.
   - Unified snippet says `true` → they have it.
   - Anything else, including every older-snippet site → **unknown**. Say it is unknown rather than
     guessing in either direction.

**If `enableTcf` is true on that site, it cannot be used for this campaign. Stop here for that
site.** A TCF banner renders the IAB text and discards `banner.content` entirely, so the festive copy
never appears and only the button captions change. That is not a good enough entry.

Say so plainly, and do not build a half-version to be helpful:

> This site runs IAB TCF, which fixes the banner text, so a Christmas banner here would only be able
> to change the buttons. It is not eligible for the contest.

Then offer them a way forward: another of their sites without TCF, named from the `list_sites` result,
or a new site created for the occasion. Nobody is stuck because of TCF, since a fresh site has no TCF
on it. Do not build the preview anyway, and do not suggest turning TCF off:
it is a compliance decision, not a styling one.

**If the site has no Cookie Solution** (including one just created), there is nothing to make festive. Say so, and offer to build
the banner in the preview from sensible GDPR defaults instead: `perPurposeConsent` on, accept, reject
and customize buttons shown, `closeButtonDisplay: false`.

Working from their real configuration is the point. A generic Christmas banner needs no account and no
MCP; theirs is the thing worth posting.

## Step 2: compose the festive version

Build the configuration **in memory**. Start from what `get_cookie_solution` returned and change:

- `banner.backgroundColor` to a **light** festive card (white, cream, snow). See the contrast rule.
  If theirs is already light, keep it: it is their brand and it will look better than a generic one.
- `banner.acceptButtonColor`, `rejectButtonColor`, `customizeButtonColor` and, when their
  configuration has them, `continueWithoutAcceptingButtonColor` plus the matching `...CaptionColor`
  keys. Christmas red `#C62828`, pine `#0B3D2E`, gold `#F7C948`. **Accept and Reject get the same
  button colour and the same caption colour**; Customize may differ. See "The consent rules".

  **Check `useUIModule` first: it decides which colour keys exist.** `useUIModule: true` is the new
  banner UI, the one that renders through `tb-banner-wrapper` with shadow DOM. It has a second set of
  surfaces the standard keys do not touch, which is why a festive card can still sit inside a stock
  mint frame:

  | `useUIModule` | Also set | Never send (stripped on save) |
  |---|---|---|
  | `true`, new UI | `banner.primaryColor`, `footerBackgroundColor`, `footerTextColor`, `pillsBackgroundColor`, `pillsTextColor` | `banner.css`, `banner.html`, `banner.applyStyles`, `banner.fontSizeBody`, `banner.fontSizeCloseButton`, `banner.slideDown` |
  | `false` or absent, classic | nothing extra | the five new-UI colour keys above, which are stripped |

  `pillsBackgroundColor` and `pillsTextColor` are the Notice/Preferences tabs. On the new UI those
  tabs are where the customize button went, so colouring them is what keeps the banner from looking
  half-finished.

  **The new UI cannot be customised to the same degree**, by design: no custom CSS or HTML, and a
  fixed structure. Treat its colour keys as the whole palette available.

  **Do not turn the new UI off.** Flipping `useUIModule` to `false` is tempting, since the classic
  renderer accepts a stylesheet and a fully custom layout. Do not do it, for three reasons. On their
  account it needs `update_cookie_solution`, which this skill never calls and which would replace
  their whole configuration. In the preview alone it produces a broken render, verified. And it is
  unnecessary: with `primaryColor`, `pillsBackgroundColor` and `footerBackgroundColor` set, the new UI
  produces a properly festive banner — a red header bar, gold purpose pills and a pine footer — with
  the custom heading and body copy rendering normally.

  What you give up on the new UI is the customize caption, which the tabs swallow, and the stylesheet
  extras like snow and the candy-cane edge. The colours, the heading, the copy and two of the three
  taglines all work.

  **`customizeButtonDisplay: true` does not mean a customize button appears.** With
  `perPurposeConsent` and purpose toggles on, the shadow-DOM renderer replaces it with
  "Notice"/"Preferences" tabs, and the customize caption and colour are never drawn: a third of the
  joke silently vanishes. Decide what to recolour from the **rendered** banner in step 3, not from the
  config flags, and if the customize caption does not appear, say so instead of letting them post a
  banner with a tagline they cannot see.
- `languageDependent.<lang>.banner.acceptButtonCaption` / `rejectButtonCaption` /
  `customizeButtonCaption` — the tagline lives here. Emoji work. This is the part that always renders.
- `languageDependent.<lang>.banner.content` — a festive heading as an `<h2>` **inside the content**,
  because `banner.title` is ignored whenever `content` is set, followed by **their notice text, word
  for word**, and at most one short festive sentence after it. The notice text is their existing
  `banner.content` if they have one; otherwise render the preview once without `content` and copy the
  stock notice paragraph, link included. Never shorten, paraphrase or "festivise" the notice itself:
  it carries the information the law requires. Many configurations have no `languageDependent` key at
  all; for a single-language site just write these straight into `banner`, which is where flattening
  would put them anyway.

You should never reach this step with a TCF site, because step 1 excludes them. If you have, go back:
`banner.content` is discarded on a TCF banner and the festive copy will not appear.

**If their site has several languages**, the captions are per language. Festive captions written only
for `en` leave the other languages on their defaults, so a visitor in German sees a half-finished
banner. Either write captions for every language in `public_ids`, or ask which language the preview is
for and say plainly that the others keep their current text.

A `banner.theme` in their configuration is fine to leave alone. Themes and explicit colours coexist:
the theme supplies the shape, the colours override its palette. Verified on a site using
`autumn-neutral`.

Keep their language and their consent settings. The joke is in the colours, the heading and one
festive sentence, not in changing how their banner behaves or what its buttons say.

### Layout: position and width are tools for fitting

Start from their own `banner.position`. You may change the position or the width **in the preview** if
the festive version does not fit, for example when captions are clipped, the heading wraps badly or the
card is cramped. Say in one line what you changed and that their live banner is unaffected.

What each position gives on the classic renderer (from the Cookie Solution's own stylesheet, core
1.111.1, read 2026-12-03; not verified on the new UI):

| `banner.position` | Desktop (≥992px) | Below 992px | Buttons |
|---|---|---|---|
| `float-bottom-center`, `float-top-center` | Floating card 992px wide | Full width | One row |
| `bottom`, `top` | Edge-to-edge bar, content 992px wide | Full width | One row |
| `float-center` | 480px card, centred | 480px from 640px up, full width below | Stacked, full width |
| `float-bottom-left/right`, `float-top-left/right` | 480px corner card | As `float-center` | Stacked, full width |

- **Need more room for the copy and the row of buttons:** move to a 992px position
  (`float-bottom-center` or `float-top-center`) or a bar.
- **Captions too long for a row:** a 480px position stacks the buttons full width, which often fits
  long taglines better than a wide row.
- **`float-center` is not the large one.** It is 480px, only centred.
- **Width on the classic renderer** can be adjusted in the preview's `<style>` (and the site stylesheet)
  through `#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-container { width: … }`. Use relative or
  capped values such as `min(640px, 100%)`, never a fixed width wider than a phone.
- **On the new UI (`useUIModule: true`)** CSS cannot reach the banner, so position is the only layout
  lever. Shorter captions are the other one.
- `banner.backgroundOverlay: true` dims the page behind the banner and blocks scrolling. It is an
  option to offer, not a default.
- `position` is not gated by Full customization.

Whichever layout you end with, it has to pass the fit check in step 3.

**The tagline lives in the heading and the one festive sentence, not in the buttons.** That is what
they will be judged on, so ask what they want it to say, and give two or three options if they have no
idea. A heading the user invents is better than one you supply.

Button captions stay festive but plain: **the action first, in words a visitor understands at a
glance**, with any festive touch added to both Accept and Reject alike. Offer them as pairs:

| Accept | Reject | Customize |
|---|---|---|
| 🔔 Accept all | 🔕 Reject all | ❄️ Customize |
| 🎄 Accept all | 🎄 Reject all | 🎄 Customize |
| Accept all ✨ | Reject all ✨ | Customize ✨ |

If the user writes their own captions, check them against "The consent rules" before using them.

Keep each caption to about 22 characters, emoji included. Longer ones get clipped or wrap awkwardly on
the button. See "Buttons must fit their captions" in
[references/preview-page.md](references/preview-page.md).

**Put the site's own name in the heading**, as in "🎄 Season's greetings from `<site>`". It costs
nothing, it makes the banner visibly theirs rather than a generic template, and it is what makes the
screenshot worth posting.

### The consent rules

Agreed with iubenda legal on 2026-12-09. A festive banner that makes accepting more attractive than
refusing, or hides what a button does, is a deceptive design pattern (EDPB Guidelines 03/2022), and the
contest does not accept it. These rules apply to the preview, to anything you help them take live, and
to the user's own ideas:

- **Accept and Reject are equal.** Same fill colour, caption colour, shape, size, border, font
  weight and shadow. Neither is outlined, greyed, smaller or "the quiet option".
- **Same decoration or none.** An emoji, icon, ribbon or effect goes on both Accept and Reject or on
  neither. **No animation on any button**: no glow, shimmer, rattle, bounce or pulse. Snow, lights and
  other effects belong on the card and the page.
- **Every button says what it does.** The caption starts with the plain action ("Accept all",
  "Reject all", "Customize", or the site language's equivalent). "Sleigh, yes please!" or "Edit my
  wish list" alone is not enough.
- **Reject is neutral.** No caption, sentence or theme that makes refusing look mean, silly or naughty:
  no coal, "Bah, humbug", "naughty or nice" or Grinch framing for Reject.
- **The notice text stays whole.** See `banner.content` above: heading, their notice word for word, at
  most one festive sentence.
- **Nothing on the page pushes a choice.** No sign, sleigh banner or animation outside the banner that
  says "Accept", points at a button or comments on the visitor's choice.

When a request breaks one of these, say which rule and why in one sentence, and offer the closest
version that follows it. If they insist, build the version that follows the rules, not theirs.

### The contrast rule

**There are at least two banner renderers, and they behave oppositely. Always set
`banner.textColor` explicitly to a dark value, and never rely on the default.**

| Renderer | Default body colour | Does `textColor` override it? |
|---|---|---|
| Classic markup | slate grey `rgb(93,102,112)` | No, when `banner.content` is set |
| `tb-banner-wrapper` + shadow DOM (plans prefixed `PKG-TB-`) | **white** | Yes |

Both verified. The danger is that each renderer fails on the opposite background: grey needs a light
card, white needs a dark one. Setting `textColor` to a dark value is safe on both, since the classic
renderer ignores it and lands on grey-on-light, while the shadow-DOM renderer honours it and escapes
white-on-light. Keeping the background light **on its own is not enough**: on the shadow-DOM renderer
it produces white text on a cream card at about 1.03:1, which is worse than the dark-card failure this
rule was originally written to prevent.

A dark festive card needs CSS in the site's own stylesheet to fix the body text. If they want one,
read [references/festive-css.md](references/festive-css.md) and tell them the stylesheet is required,
not optional.

**That route is for the classic renderer only.** The new UI renders inside a shadow root, which
encapsulates styles, so a rule in the site's own stylesheet will not reach the banner. On
`useUIModule: true` the colour keys in the table above are the whole palette; there is no stylesheet
escape hatch behind them.

## Step 3: render the preview

Build the page from [references/preview-page.md](references/preview-page.md), which carries the
verified template, the configuration flattening rules and the reason it is built that way. Read it
before composing the page.

The short version: a normally loaded banner fetches its site's entitlements, and a site without Full
customization has every customization discarded by the renderer, falling back to a black card with
blue buttons. The preview page declares the entitlement itself, so the festive banner actually
renders.

**The page is one self-contained file that works when double-clicked.** Do not load images or other
assets from disk or through JavaScript, because they fail from `file://`. Inline any image as `<svg>`
or a `data:` URI, or leave it out. Size all text in relative units. Details are in the reference.

Write the page next to the user's work, not in a temp directory: the current working directory is
fine, named something obvious like `christmas-banner-preview.html`. They need to find it again to
screenshot it.

- **Session can write files and open a browser:** write the page and open it **in a real browser**
  (`open <path>` on macOS), not in an embedded preview pane, which sandboxes local files so the
  banner never draws. Then tell them to screenshot it.
- **Session can write files only:** write the page and give them the full path, telling them to open
  it in their own browser.
- **Neither:** say plainly that this client cannot render the preview, and that it needs one that can
  write a file. Do not paste the HTML into chat as a
  substitute, and do not describe the banner instead of showing it.

**Check it rendered by looking for your own values, not for a failure phrase.** Confirm the festive
captions appear and the accept and reject buttons are your colour, matching each other. The word "Notice" is not a failure signal: the
shadow-DOM renderer draws a legitimate "Notice" tab on a correct render.

- Your captions and colours absent, stock blue buttons: the entitlement did not take.
- No banner at all: the script did not load, usually an embedded preview pane rather than a real
  browser.
- Banner correct but a caption missing: see the customize-button note in step 2.
- Any text clipped or overflowing: see the fit check below.
- A broken-image icon or alt text: an asset was loaded from disk. Inline it or remove it.

**Run the consent check.** Look at the rendered banner, not the configuration: Accept and Reject are
the same size, colour and weight, carry the same decoration and no animation, every caption names its
action, and the notice text is all there. Measure the two buttons with the consent check in
[references/preview-page.md](references/preview-page.md) if you can drive the browser. Any failure is a
failed preview: fix it before handing over.

**The concept strip must be visible.** "🎄 Concept for the #iubendaxmas contest · Not a live banner"
sits next to the badge on every preview; see "The concept strip" in
[references/preview-page.md](references/preview-page.md). Never hide, cover or crop it, even when
asked.

**The "Created with iubenda" badge must be visible.** It is mandatory on every preview: never white-label,
hide, cover or crop it, even when asked. Confirm it at both widths with the badge check in
[references/preview-page.md](references/preview-page.md). A missing badge is a failed preview, the
same as a clipped caption.

**Run the fit check before handing anything over.** Check the banner at about 375px and about 1440px wide:
measure it with the script in [references/preview-page.md](references/preview-page.md) ("The fit
check") if you can drive the browser, otherwise from a screenshot. No caption, heading or paragraph
may be clipped, cut off by a button edge or pushed off screen. If something overflows, shorten the
text first, then change the position or width (see "Layout" in step 2), then check again. If you
cannot check at all, tell the user to check those two widths themselves rather than calling it done.

Read the body text colour off the rendered page and check it against the card. If it is near-white on
a light card, `textColor` did not take; fix it before handing anything over.

## Step 4: tell them what they are looking at

Two lines, no more:

1. Nothing was saved. Their site is untouched and the banner is not live anywhere. It is a concept for
   the contest, not a live banner.
2. The banner uses **Full customization**.

Then close on what `get_pricing_package` returned:

- **Free plan:** their plan does not include Full customization, so this banner cannot go on their
  site as it is. Upgrading unlocks it, and so does winning the contest.
- **Paid plan confirmed to include it:** they can have a festive look for real. Applying it is a
  separate step through the `iubenda` skill or the dashboard, and it replaces their current Cookie
  Solution configuration, which this skill will not do for them. Offer it only for a banner that
  follows "The consent rules", and only the banner itself: never the concept strip, the preview page,
  or page effects outside the banner. If they ask to take live something that breaks the rules, say
  which rule and do not help apply it.
- **Unknown:** they are on an active plan, and whether it includes Full customization could not be
  determined from the API. Tell them to check in the dashboard. Do not promise either way, and do not
  leave the preview page asserting that their plan lacks it.

State the upgrade once and move on. Do not oversell it.

## Step 5: hand it over

Close with how to enter the contest, in one line:

> Screenshot the preview and post it on LinkedIn, tagging iubenda and adding #iubendachristmas or #iubendaxmas.

Remind them the screenshot must include the whole banner, the "Created with iubenda" badge and the
concept strip. Then give the note from the preview page, word for word:

> This is a holiday concept for the #iubendaxmas contest, not a live cookie banner. Nothing has been
> changed on your site or account. If you want to use a festive look on your site, keep Accept and
> Reject equally visible, label every button clearly and keep all the information your notice
> requires.

And the contest rule, in one line: only previews generated by this skill and posted without changes
are eligible; banners with unequal Accept and Reject or unclear buttons are not eligible and do not
win. Do not suggest editing the preview by hand, in the browser's developer tools, or in an image
editor.

**If the banner has animations, offer a high-res GIF instead of a screenshot.** A still frame loses
the snow and the twinkling lights, which are what people notice first. The buttons are never animated.
Animations only come from CSS in the preview page or the site stylesheet
([references/festive-css.md](references/festive-css.md)), so this is for the classic renderer; on
`useUIModule: true` there is nothing to animate and the screenshot stays.

If the session can script a headless browser and has ffmpeg, make the GIF yourself following
[references/animated-gif.md](references/animated-gif.md). Otherwise tell them to screen-record the
preview in their own browser and convert it. Either way the "Created with iubenda" badge must be in
every frame, the same as in a screenshot, and so must the concept strip. The post line becomes
"Post the GIF on LinkedIn…".

## Plan limits

If any call returns an upgrade or plan error, say the item is not included in the site's current plan
and needs a higher plan. Never say "Pro": it is a legacy plan name. This skill only reads, so a plan
error should be rare, and it is not a reason to stop: the preview does not depend on the plan.

## Quick reference

| Thing | Rule |
|---|---|
| First action | `get_user`, always |
| Missing MCP or account | Stop. No fallback, no mockup |
| Writes | Never a Cookie Solution. `create_site` is allowed and is offered as an option |
| Starting point | Their real banner from `get_cookie_solution` |
| Background | Light |
| Layout | Their position by default. Change position or width in the preview if the text does not fit |
| Fit check | Measured at ~375px and ~1440px, no overflow, before handing over |
| Heading | `<h2>` inside `banner.content`, not `banner.title` |
| Body text color | Always set `banner.textColor` dark, on a light background |
| Where the tagline lives | The button captions |
| TCF site | Not eligible. Stop at step 1 and offer another site |
| Buttons to recolour | Every one their banner shows, the 4th included |
| Accept vs Reject | Same colour, size, weight and decoration. No button animation |
| Captions | Plain action first ("Accept all"), festive touch on both or neither. Neutral Reject |
| Notice text | Kept word for word. Festive heading plus at most one sentence |
| Concept strip | On every preview next to the badge, in every screenshot and GIF |
| Taking it live | Only a banner that follows the consent rules, never the strip or page effects |
| Entitlement | Declared by the preview page, or nothing renders |
| `useUIModule: true` | New UI: extra colour keys, no custom CSS, site stylesheet cannot reach it |
| "Created with iubenda" badge | Mandatory. Never white-labelled, hidden or cropped. Checked at both widths |
| Animated banner | Offer a high-res GIF at hand-over, badge in every frame |

## Common mistakes

- Saving the configuration. The preview is the deliverable, not a saved Cookie Solution.
- Reading out sixty sites instead of shortlisting, or not offering to create a new one.
- Composing a generic banner instead of starting from theirs, which removes the only reason the MCP is
  in the flow.
- Forgetting to flatten `languageDependent` into the top level of `csSiteConf`, so the captions and
  the festive copy silently do not appear.
- Handing over a preview showing a black card with blue buttons, which means the entitlement did not
  take.
- Using `banner.title`. It is silently dropped when `content` is set.
- Building a captions-only banner for a TCF site instead of excluding it.
- Recolouring three buttons when their banner shows four.
- A gift, glow, ribbon, animation or brighter colour on Accept only, or a "quiet" outlined Reject.
- Captions that hide the action ("Sleigh, yes please!") or shame refusing ("Just coal, thanks").
- Rewriting or shortening the notice text to make it festive.
- Page decorations that push a choice, such as a sleigh carrying "Accept cookies?".
- Handing over without the concept strip, or helping take a rule-breaking banner live.
- Festive captions in one language on a multi-language site.
- A dark background with no stylesheet, which ships failing contrast from a compliance company.
- Stripping, hiding or cropping the "Created with iubenda" badge, or handing over without checking it
  rendered.
- Handing over a still screenshot of an animated banner, or a GIF clipped to the card that crops the
  badge out.
- Loading images from local files or through JavaScript, which break when the page is opened from
  disk.
- Fixed `px` font sizes or long captions on the buttons, which clip the tagline.
- Handing over a preview without measuring it for overflow, or "fixing" overflow by shrinking text
  instead of changing position, width or caption length.
