# A high-res GIF of an animated banner

When the preview has animations, a screenshot throws away the part people notice first: the snow and
the twinkling lights. Offer a GIF instead. Verified on 2026-12-09 against
`cdn.iubenda.com/cs/iubenda_cs.js`, Playwright Chromium and ffmpeg: 2112×688, 120 frames, 2.7 MB.

Animations belong on the card and the page, never on a button: see "The consent rules" in SKILL.md.
If the consent check in [preview-page.md](preview-page.md) reports an animated button, fix the preview
before capturing it.

**Classic renderer only.** Animations come from CSS in the preview page or the site stylesheet
([festive-css.md](festive-css.md)). On `useUIModule: true` the shadow root blocks that CSS, there is
nothing to animate, and the screenshot stays.

## What the session needs

A headless browser it can script (Playwright, Python or Node) and `ffmpeg`. Check for both before
offering. If either is missing, do not install anything unasked: tell them to screen-record the
preview in their own browser and convert the recording, and give them the ffmpeg command below.

Headless Chromium loads the preview straight from `file://`, so the embedded-pane sandbox described
in [preview-page.md](preview-page.md) does not apply here.

## Step the clock, do not film it

Real-time capture does not work: a 2× screenshot takes longer than a frame, so the timing comes out
uneven and the animations stutter. Pause every animation instead and move it forward a fixed step per
frame through the Web Animations API, which drives CSS animations too:

```js
// once, after the banner has settled
window.__anims = document.getAnimations().filter(a => a.playState !== 'finished');
window.__anims.forEach(a => { a.pause(); a.__t0 = a.currentTime; });

// before each frame, t in milliseconds
window.__anims.forEach(a => a.currentTime = a.__t0 + t);
```

**Wait about 2.5 s before pausing**, so the entrance animation and the Cookie Solution's own
transitions have finished. Captured mid-entrance, the GIF loops back to an empty or half-faded card.
The filter above leaves finished animations alone, so the entrance stays finished.

## The capture

- Viewport 1440×900 at `device_scale_factor: 2`. That is what makes it high-res.
- 20 fps for 6 s, 120 frames.
- Clip to the union of `.iubenda-cs-content`, `.iubenda-cs-brand-badge` and `#xmas-concept-strip`,
  with about 48 px of margin, clamped to the viewport. The badge and the concept strip sit outside the
  card, so clipping to the card alone crops them out.

```python
import os, sys
from playwright.sync_api import sync_playwright

PAGE = "file:///ABSOLUTE/PATH/christmas-banner-preview.html"
OUT = sys.argv[1]
FPS, SECONDS, PAD = 20, 6, 48
os.makedirs(OUT, exist_ok=True)

with sync_playwright() as p:
    b = p.chromium.launch()
    pg = b.new_page(viewport={"width": 1440, "height": 900}, device_scale_factor=2)
    pg.goto(PAGE)
    pg.wait_for_selector("#iubenda-cs-banner .iubenda-cs-accept-btn", timeout=20000)
    pg.wait_for_timeout(2500)
    pg.evaluate("""() => {
      window.__anims = document.getAnimations().filter(a => a.playState !== 'finished');
      window.__anims.forEach(a => { a.pause(); a.__t0 = a.currentTime; });
    }""")
    box = pg.evaluate("""() => {
      const r = [document.querySelector('#iubenda-cs-banner .iubenda-cs-content'),
                 document.querySelector('.iubenda-cs-brand-badge'),
                 document.querySelector('#xmas-concept-strip')].map(e => e.getBoundingClientRect());
      return {l: Math.min(...r.map(x => x.left)), t: Math.min(...r.map(x => x.top)),
              r: Math.max(...r.map(x => x.right)), b: Math.max(...r.map(x => x.bottom))};
    }""")
    clip = {"x": max(0, box["l"] - PAD), "y": max(0, box["t"] - PAD)}
    clip["width"] = min(1440, box["r"] + PAD) - clip["x"]
    clip["height"] = min(900, box["b"] + 16) - clip["y"]
    for i in range(FPS * SECONDS):
        pg.evaluate("t => window.__anims.forEach(a => a.currentTime = a.__t0 + t)", i * 1000 / FPS)
        pg.screenshot(path=f"{OUT}/f{i:04d}.png", clip=clip, animations="allow")
    b.close()
```

If `.iubenda-cs-brand-badge` or `#xmas-concept-strip` is not found, the preview is incomplete: fix it
first (see the badge and strip checks in [preview-page.md](preview-page.md)), not the clip.

Write the frames and the script to a scratch directory, and the GIF next to the preview page, named
something obvious like `christmas-banner.gif`.

## Encode

One palette for the whole GIF, built from what changes between frames, with ordered dithering so the
glows do not band:

```sh
ffmpeg -framerate 20 -i frames/f%04d.png \
  -vf "split[a][b];[a]palettegen=max_colors=256:stats_mode=diff[p];[b][p]paletteuse=dither=bayer:bayer_scale=4:diff_mode=rectangle" \
  -loop 0 christmas-banner.gif
```

Most of the card is static, so the file stays small at full 2× resolution. Do not scale it down to
save space unless it comes out above about 10 MB.

## Check before handing it over

- Frames differ: hash two or three frames, they must not all match. Identical frames mean the
  animations were not found or not stepped.
- Pull one frame back out (`ffmpeg -i christmas-banner.gif -vf "select=eq(n\,60)" -frames:v 1 check.png`)
  and look at it: the badge and the concept strip are in frame, the captions are whole, and the reds
  and golds survived the 256-colour palette.

## Tell them the limits

- Hover-only effects do not appear, since nothing hovers during capture.
- Animations with different periods do not all line up at the loop point. Six seconds closes the
  1.2 s, 2 s and 3 s cycles cleanly; the rest jump slightly when the GIF restarts.
- It is the desktop layout. Offer a 375px capture as well if they want the phone version.

The contest rule is unchanged: the whole banner, the "Created with iubenda" badge and the concept
strip must be in the post, which for a GIF means in every frame.
