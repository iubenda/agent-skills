# Local banner preview

Shows the user what the banner will look like before anything is saved: the site's own page with the real iubenda banner, switchable between the current and the proposed configuration. Used by `style` (step 4).

Nothing here touches iubenda or the repo. The preview files go in a temporary directory outside the repo (the agent's scratchpad if it has one, otherwise `mktemp -d`).

## Build it

1. **Pick the page:** the home page (`index.html`, or the built or rendered HTML for a framework app). Copy the site's stylesheet(s) next to it so the page looks like the site.
2. **Strip what would distort it:** remove the site's own `<script>` tags, the iubenda embed and the autoblocking script. Replace third-party iframes (maps, video) with a plain placeholder box. Keep the layout and the content.
3. **Load fonts as the site does now:** if the site self-hosts its fonts (`@fontsource/*`, local `@font-face`), copy the font files or load the same families from Google Fonts **only for the preview**, and say so. Don't present Google Fonts as what the live site uses unless the code shows it.
4. **Add the banner** in `<head>`, with the legacy loader, which accepts an inline configuration. Put the `Content-Security-Policy` tag first, before any script (see "The preview sends no statistics"):

   ```html
   <!-- Keep: blocks the Cookie Solution's usage statistics, so the preview does not count as views and consents on the real site. -->
   <meta http-equiv="Content-Security-Policy" content="connect-src 'none'">
   <script>
     // Every load starts fresh: clear the stored consent so the banner shows again
     document.cookie.split(';').forEach(function (c) {
       var n = c.split('=')[0].trim();
       if (n) document.cookie = n + '=;expires=Thu, 01 Jan 1970 00:00:00 GMT;path=/';
     });
     try { localStorage.clear(); } catch (e) {}

     var v = new URLSearchParams(location.search).get('v') || 'after';
     var configs = { before: BEFORE_JSON, after: AFTER_JSON };
     window._iub = window._iub || [];
     _iub.csConfiguration = configs[v === 'before' ? 'before' : 'after'];
     if (v === 'after') {
       document.addEventListener('DOMContentLoaded', function () {
         document.getElementById('banner-css-layer').textContent = CSS_LAYER;
       });
     }
   </script>
   <style id="banner-css-layer"></style>
   <script src="https://cdn.iubenda.com/cs/iubenda_cs.js" charset="UTF-8" async></script>
   ```

   - `BEFORE_JSON`: the current `configuration` from `get_cookie_solution`. `AFTER_JSON`: the proposed one.
   - Add to both: `siteId` (the site ID), `cookiePolicyId` (the policy `public_id` for the language) and `lang`. The unified embed fills these in on the live site.
   - Set `gdprAppliesGlobally: true` in both, so the banner shows wherever the user is. Say so: the saved value isn't changed.
   - `CSS_LAYER`: the CSS block from `style.md`, as a JSON string.
5. **Add a switch** fixed at the top of the page with two links, `?v=before` ("Current") and `?v=after` ("Proposed"), with the active one highlighted.

## The preview sends no statistics

Loaded normally, the Cookie Solution reports usage statistics to `idb.iubenda.com/csdata` under the site's cookie policy id: one call when the page loads and one for every choice made in the banner. From a preview those would be counted as real views and consents in the site's dashboard. The `Content-Security-Policy` meta tag (`connect-src 'none'`) blocks them; the script and the banner load normally.

Keep that tag in every preview, and do not add a `fetch`, beacon or other call that sends anything from the page. If the copied page has its own `Content-Security-Policy` tag, remove it, so it can't loosen or break this one. The page only loads the Cookie Solution script; nothing leaves it.

## Serve and open it

```sh
cd <preview dir> && python3 -m http.server <port> --bind 127.0.0.1    # in the background
open "http://127.0.0.1:<port>/?v=after"                               # macOS; xdg-open on Linux, start on Windows
```

- Pick a free port (try 5174, then the next ones).
- Check with `curl -s -o /dev/null -w "%{http_code}"` that it answers 200 before opening it.
- If the agent can take a screenshot of the page, look at it once and say whether the banner rendered. Otherwise say you haven't seen it rendered.

## Tell the user

- the URL, and that the switch compares current and proposed
- how it differs from the live site: banner shown everywhere (`gdprAppliesGlobally: true` in the preview only), embeds replaced by placeholders, site scripts left out, how fonts are loaded
- that nothing is saved yet
- how to stop the server (`pkill -f "http.server <port>"`), and stop it yourself at the end of the workflow
