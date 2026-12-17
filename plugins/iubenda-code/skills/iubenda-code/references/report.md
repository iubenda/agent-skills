# Report format

Keep it short: one block per finding, one line per OK service. Write in the user's language (code, tool names and catalogue names stay as they are).

## Header

```
iubenda Code <setup | review>: <what was analysed, e.g. "feature/add-clarity vs main" or "whole repository">
Site: <site name or URL> (<site id>) · Plan: <Essentials | Advanced | Ultimate | free (no package attached)>
Autoblocking: <on | off | from Radar | unverified> · Policy: <active | draft | missing | unknown>
```

## Severities

| Severity | When |
|---|---|
| **HIGH** | In the code, not declared in the policy |
| **MEDIUM** | Declared, but loaded without consent gating |
| **LOW** | Declared, has a rule in `services.yaml`, but not found in the code ("possibly no longer used"), or removed by the change under review. Declared services no rule covers are not reported. Also a legacy embed left after migrating |
| **MANUAL** | Detected, but no verified catalogue entry (`iubenda_service_id: null`) |
| **CHECK** | Possible use only (dependency without initialisation, dynamic loader). Also declared, but consent gating **unverified** on a page (blocker injected dynamically, order unclear), and **broken integrations**: tagged so it's blocked but never reactivated (e.g. no `data-iub-purposes`, or a purpose the banner never asks for, [detection.md](detection.md) rule 7), and tags at the **wrong purpose** (asked for, but not the one iubenda uses). Never report such an element as OK. A broken integration is a functional bug, not a consent gap: say so, with the fix |
| **OK** | Declared and gated. One line each, or grouped |

Order: HIGH, MEDIUM, MANUAL, LOW, CHECK, OK.

## Finding block

```
[HIGH] Microsoft Clarity added, not declared in the policy
  where: src/main.js:14 (clarity.ms/tag)
  why:   heat maps and session recording; needs consent (Measurement)
  fix:   policy  → add catalogue service #2054 "Microsoft Clarity" (account changes, below)
         code    → none while autoblocking is on: check again after it's declared
```

For HIGH, don't add a code item when autoblocking is on and the service is in the catalogue: declaring it is the fix ([blocking-fixes.md](blocking-fixes.md), "When to tag the code, and when not to"). A code item for a HIGH service is only for the cases autoblocking can't cover.

For MEDIUM, the `fix:` line is code only. For LOW, it's a question: "Does the site still use it? If not, it can be removed from the policy" ([mcp-rules.md](mcp-rules.md), "Removing a service"); for a service removed by the change under review, it's "ask to remove it once this change is live in production". For MANUAL, it's the custom-service option.

## OK lines

```
[OK] Google Analytics 4 (#2110), YouTube Video Widget (#179), Stripe (#84): declared and gated
```

## Suggested code changes

After the findings, one diff per fix ([blocking-fixes.md](blocking-fixes.md)), headed by file and purpose. Code items are consent fixes only (SKILL.md rule 7).

```
Suggested change: where/index.html:12 (Google Maps → Experience, purpose 3)
- <iframe src="https://maps.google.com/maps?…&output=embed" …></iframe>
+ <iframe class="_iub_cs_activate" data-iub-purposes="3" suppressedsrc="https://maps.google.com/maps?…&output=embed" src="about:blank" …></iframe>
```

Number each diff with the number it has in the list below, so the user can pick it.

## Code changes (numbered list)

Only code changes are numbered here: this skill edits the code, the iubenda skill changes the account.

```
Code changes:
  1. Add the iubenda embed to 4 pages                   index.html, contact/, where/, order/
  2. Block the Google Maps iframe until consent         where/index.html:50
  3. Self-host the fonts                                4 pages, src/main.js, package.json

Which should I apply? all, numbers like 1,2, or none.
```

- If nothing can be applied, say so instead of showing the list.
- After the answer, nothing in the list is left unapplied without saying so: the closing summary names what was applied, what was skipped and what is still a suggestion.

## Account changes (handed to the iubenda skill)

After the code changes, one block that isn't numbered and asks nothing. The iubenda skill shows the exact changes, says they apply to the live site right away, and asks once ([mcp-rules.md](mcp-rules.md), "Handing over to the iubenda skill").

```
Account changes for <site> (<site id>), handled by the iubenda skill:
  - Add "Google Maps Widget" (#178)                     found in where/index.html:50
  - Add "Vercel Web Analytics" as a custom service      no catalogue entry; text drafted from the code
  - Google Fonts (#335): possibly no longer used. Does the site still use it?
```

A removal goes to the iubenda skill only after the user clearly says the site no longer uses the service.

## Footer

Always end with:

```
Not a legal assessment: these are configuration mismatches that deserve review.
```
