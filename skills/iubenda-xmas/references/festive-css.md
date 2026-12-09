# Festive stylesheet for the iubenda banner

> **Classic renderer only.** Check `useUIModule` in the configuration first. On `useUIModule: true`,
> the new banner UI, the banner renders inside a shadow root and nothing here will reach it: shadow
> DOM encapsulates styles, so a site stylesheet cannot cross the boundary. That UI is customised
> through its own colour keys (`primaryColor`, `footerBackgroundColor`, `footerTextColor`,
> `pillsBackgroundColor`, `pillsTextColor`) and cannot be restyled beyond them.

This is the half of the styling that does **not** live in the iubenda configuration. It goes in the
site's own stylesheet. Native parameters cover background, button colors, position and captions;
everything here (candy-cane stripe, rounded card, snow, pill buttons) is CSS on the customer's own
site, which iubenda does not gate.

**The consent rules in SKILL.md apply here too, and matter more**, because this stylesheet is the
part that goes on a live site. Accept and Reject stay identical, no button is animated, nothing outside
the banner pushes a choice. Do not add per-button rules that break that, even if asked.

Consequences worth stating to the user before they get attached to it:

- The **dashboard preview does not show any of this.** It renders native parameters only.
- A dark festive card **requires** this stylesheet, because `banner.textColor` does not reach the body
  copy when `banner.content` is set and the Cookie Solution default grey fails contrast on dark. The
  `color` declaration on the paragraph below is what fixes it, measured at 10.82:1 on `#0B3D2E`.
- The doubled id (`#iubenda-cs-banner#iubenda-cs-banner`) is deliberate: it outranks the Cookie
  Solution's own single-id rules without `!important` wars over specificity.

Verified in the iubenda MCP demo preview on 2026-11-24 against the live Cookie Solution script.

```css
/* Christmas edition of the iubenda banner.
   This goes in the SITE stylesheet, not in the iubenda configuration: colors, position and captions
   stay in the native parameters. The doubled id beats the Cookie Solution rules (single id).
   Accept and Reject must stay identical: set the same colour for both in the native parameters and
   do not add per-button rules or button animations. */

/* Card: rounded, with a candy-cane stripe along the top edge */
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-content {
  border-radius: 18px !important;
  overflow: hidden !important;
  box-shadow: 0 18px 50px rgba(0, 0, 0, 0.45) !important;
  border-top: 7px solid transparent !important;
  border-image: repeating-linear-gradient(
      135deg,
      #C62828 0 14px,
      #FFFFFF 14px 28px
    ) 7 !important;
  position: relative !important;
  max-width: 860px !important;
  margin: 0 auto !important;
}

/* Snow on the shoulders of the card */
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-content::before {
  content: "" !important;
  position: absolute !important;
  inset: 0 !important;
  pointer-events: none !important;
  background-image:
    radial-gradient(circle, rgba(255, 255, 255, 0.85) 1.6px, transparent 1.9px),
    radial-gradient(circle, rgba(255, 255, 255, 0.55) 1.2px, transparent 1.5px);
  background-size: 120px 90px, 70px 60px;
  background-position: 0 0, 35px 25px;
  opacity: 0.55 !important;
  animation: iub-snow 14s linear infinite !important;
}

@keyframes iub-snow {
  from { background-position: 0 0, 35px 25px; }
  to   { background-position: 120px 90px, 105px 85px; }
}

@media (prefers-reduced-motion: reduce) {
  #iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-content::before {
    animation: none !important;
  }
}

/* Title. NOTE: banner.title in the configuration is ignored when banner.content is set (the CS
   renders the custom content without the #iubenda-cs-title element), so the heading lives inside
   the content HTML and is styled here. */
#iubenda-cs-banner#iubenda-cs-banner .iubenda-custom-content h2 {
  font-size: 20px !important;
  font-weight: 700 !important;
  letter-spacing: 0.2px !important;
  line-height: 1.25 !important;
  color: #FFFFFF !important;
  margin: 0 0 8px !important;
}

/* Body copy. NOTE: banner.textColor is ALSO ignored for custom content: the CS leaves its default
   slate grey (rgb(93,102,112)) on the paragraph, which is about 2:1 on this dark green. Set it here,
   otherwise any custom-content banner ships failing contrast. */
#iubenda-cs-banner#iubenda-cs-banner .iubenda-custom-content p {
  line-height: 1.55 !important;
  margin: 0 !important;
  color: #F4F1EA !important; /* ~10.6:1 on #0B3D2E */
}

#iubenda-cs-banner#iubenda-cs-banner .iubenda-custom-content a {
  color: #F7C948 !important;
  text-decoration: underline !important;
}

/* Buttons: pill, uppercase, with a little lift on hover.
   Relative sizes, wrapping allowed: festive captions are long and must never be clipped. */
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group,
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group > div {
  display: flex !important;
  flex-wrap: wrap !important;
  gap: 0.5rem !important;
}

#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group button {
  border-radius: 100px !important;
  text-transform: uppercase !important;
  font-weight: 600 !important;
  font-size: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem) !important;
  letter-spacing: 0.03em !important;
  line-height: 1.25 !important;
  padding: 0.75em 1.5em !important;
  white-space: normal !important;
  max-width: 100% !important;
  min-width: 0 !important;
  border: 0 !important;
  transition: transform 0.15s ease, box-shadow 0.15s ease !important;
}

#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-opt-group button:hover {
  transform: translateY(-1px) !important;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.3) !important;
}

/* Accept and Reject: deliberately one rule. Same outline on both, no decoration on either:
   refusing must look exactly as available as accepting. */
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-accept-btn,
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-reject-btn {
  box-shadow: inset 0 0 0 1px rgba(244, 241, 234, 0.55) !important;
}

/* Customize: gold */
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-btn-customize,
#iubenda-cs-banner#iubenda-cs-banner .iubenda-cs-customize-btn {
  font-weight: 700 !important;
}

/* The floating preferences button gets a hat too */
#iubenda-cs-banner#iubenda-cs-banner ~ .iubenda-tp-btn::after,
.iubenda-tp-btn::after {
  content: "\01F385" !important;
  position: absolute !important;
  top: -10px !important;
  right: -6px !important;
  font-size: 15px !important;
  line-height: 1 !important;
  transform: rotate(18deg) !important;
}

.iubenda-tp-btn {
  position: relative !important;
}
```
