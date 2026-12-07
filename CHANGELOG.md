# Changelog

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
