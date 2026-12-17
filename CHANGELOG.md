# Changelog

## 1.1.0 - 2026-12-17

- New `iubenda-code` plugin (1.0.0) for code repositories: `setup`, `review` and `style`. It reads the
  account through the iubenda MCP and hands every account change to the `iubenda` skill. Install it with
  `/plugin install iubenda-code@iubenda`; it installs `iubenda` too.
- `iubenda`: can remove services a code repository no longer uses, handed over by another skill, only
  when the user clearly says the site no longer uses them, and never while the live site still loads
  them.
- `iubenda`: a banner style handed over from a code repository is limited to colours, sizes,
  the banner and privacy-widget layout (fixed values only) and a logo on the site's own domain, saved only
  after the user approves its exact URL. Captions, HTML and CSS are changed only on request.
- `iubenda`: hand-over confirmations say that changes apply to the live site right away.
- `iubenda`: a banner style hand-over can pass `full_customization` read from the site's public embed;
  that value decides whether custom styling is available, instead of a separate plan check.
- `iubenda`: the banner reference lists every colour, size, layout and logo key a style hand-over can
  send, so it no longer needs iubenda's online guide to accept them.
- `iubenda`: explains a banner that doesn't appear by checking the public embed first: with only strictly
  necessary purposes the site shows just the floating preferences button, which is expected unless a tag
  manager is declared.
- `iubenda`: when the plan can't add a service (`UPGRADE_REQUIRED`), stops adding and lists the rest as
  needing a higher plan; services that need a paid plan are flagged before adding.

## 1.0.0 - 2026-12-07

- The `iubenda` skill now comes as a Claude Code plugin with the iubenda MCP server. Install it with
  `/plugin marketplace add iubenda/agent-skills`.
- `iubenda`: banners created with the recipe now keep `explicitWithdrawal` and `listPurposes` inside
  `banner`, where the banner reads them.
- `iubenda`: more checks before saving a banner: the whole configuration is compared after saving,
  `banner.html` is never sent, banner text stays approved text, and a shown close button counts as a
  refusal.
- `iubenda`: banners for Brazil and Switzerland now set `lgpdAppliesGlobally` and `applyGdprForCH`, so
  those laws apply where they should.
- `iubenda`: can finish account changes handed over by skills that work on a code repository.
