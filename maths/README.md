# Math Plot API

A **single-file, dependency-free** web page that renders math figures from URL parameters: a Cartesian coordinate plane, function curves, arbitrary points, dashed lines (e.g. an axis of symmetry), **shaded regions with several hatch styles**, **geometric shapes** (polygons, circles, arcs, angle marks), an explicit plot range defined by two corner points, and an optional grid (off by default).

Everything is computed in the browser — no server, no build step, no external libraries. Open the file and it works, offline included.

```
maths.html    ← the whole application (studio + URL API)
README.md     ← this document
```

Base URL of this deployment: `https://03456789.xyz/maths`

---

## 1. Two modes

| Mode | How to enter | What you get |
| --- | --- | --- |
| **Studio** | Open the page with no plotting parameters | Form on the left, live preview on the right, generated API URL, inline-SVG snippet, PNG/SVG export, and a **copy-ready prompt** for AI agents |
| **API mode** | Open the page with at least one plotting parameter (`p1`, `p2`, `range`, `fns`, `shade`, `shapes`, …) | The figure only — a clean image surface, no panel |

The studio is the fastest way to discover parameters: build a figure visually, then copy the **interface URL** box. Every control maps 1:1 to a query parameter.

At the bottom of the studio there is a **prompt block**: copy it, paste it to an AI together with a math problem, and the agent will build a URL following this README and render the image for you.

**Language:** the page picks its UI language from the browser (`navigator.language`). Anything starting with `zh` shows Chinese; every other locale shows English. Nothing to configure, and the rendered figure itself is language-neutral.

---

## 2. Parameters

All parameters are optional. Values containing `,` `|` `;` `#` `=` must be percent-encoded when you build the URL by hand; the studio does this for you.

### Canvas and pixel limits

| Parameter | Alias | Default | Description |
| --- | --- | --- | --- |
| `w` | `width` | `900` | Image width in CSS pixels (logical units). Clamped to `60–4000`. |
| `h` | `height` | `600` | Image height in CSS pixels. Clamped to `60–4000`. |
| `scale` | `dpi` | `2` | PNG pixel multiplier. `2` ⇒ the exported PNG is `w*2 × h*2` pixels. Range `0.5–6`. |
| `pad` | – | `24` | Whitespace margin (px) between the canvas border and the plot rectangle. The data range still maps exactly to the plot rectangle. Use `0` to make the image edge coincide with the range. |
| `bg` | – | `#ffffff` | Background color. |
| `format` | – | `png` | `png` renders a canvas; `svg` renders a real vector `<svg>` element in the DOM. |
| `ui` | – | `0` in API mode | `1` shows the small “← Studio” pill so you can jump back to the editor; `0` hides it for clean screenshots. |
| `download` | – | off | `1`/`png` auto-downloads a PNG; `svg` auto-downloads an SVG; `0`/empty does nothing. |
| `filename` | – | `math-plot` | Base name used by `download`. |

**Hard pixel limits** (applied to every request, studio and API alike):

* each side `60 … 4000` px;
* total output pixels `w × h × scale² ≤ 40 000 000` (40 MP). If a request exceeds the budget, `scale` is reduced automatically and the studio shows a warning.

The studio exposes a size preset select (`1:1`, `4:3`, `3:4`, `16:9`, `2:1`, custom) plus a live readout such as `1640 × 1640 (2×, 2.7 MP)`.

### Plot range — the two corner points

| Parameter | Example | Description |
| --- | --- | --- |
| `p1` | `p1=-6,-4` | First corner of the rectangle, `x,y`. |
| `p2` | `p2=6,4` | Opposite corner, `x,y`. |
| `range` | `range=-6,6,-4,4` | Alternative to `p1/p2`: `xmin,xmax,ymin,ymax`. |
| `xmin` `xmax` `ymin` `ymax` | `xmin=-6&ymax=4` | Set the four bounds individually. |

Precedence: `p1`+`p2` → `range` → individual bounds → defaults (`-10…10`, `-6…6`). Points may be given in **any** order: `p1` and `p2` are treated as opposite corners of the bounding box.

> The range maps exactly onto the plot rectangle, and the x/y scales are independent. To keep a figure undistorted, choose `w/h` proportional to `(xmax-xmin)/(ymax-ymin)`.

### Grid, axes, ticks

| Parameter | Default | Description |
| --- | --- | --- |
| `grid` | `0` | Draw the grid. **Off by default.** |
| `gridStep` | auto | `x,y` step size, e.g. `gridStep=1,0.5`. Auto = “nice” 1/2/2.5/5 steps. |
| `axis` | `1` | Draw the x/y axes with arrow heads. |
| `ticks` | `1` | Draw tick marks and numeric labels. |
| `axisColor` | `#1e293b` | Axis and tick color. |
| `gridColor` | `#e2e8f0` | Grid color. |
| `textColor` | `#1e293b` | Label color. |

### Content lists

All lists share one item syntax and use `;` between items (newlines work too):

```
main | label | color | style
```

`label`, `color` and `style` are optional and positional (a bare hex value in the `label` slot is accepted as a color). Curves fall back to a built-in palette, so `;`-separated items are color-coded automatically.

| Parameter | Item `main` | Example item |
| --- | --- | --- |
| `fns` | an expression in `x` | `x^2/2-2x+1 \| y = ½x²−2x+1 \| #2563eb` |
| `points` | `x,y` | `2,-1 \| Vertex` |
| `dashes` | a linear equation in `x,y` | `x=2 \| Axis of symmetry` |
| `shade` | a region spec (see §4) | `under(x^2,-1,2) \| Area \| #2563eb \| hatch` |
| `shapes` | a shape spec (see §5) | `poly(0,0,5,0,1.5,3.5) \| ABC \| #1e293b` |
| `traces` | a construction trace (see §6) | `arc2(0,0, 4,0, -8, 68)` |

`dashes` accepts any straight line written as an equation — a vertical line `x=2` (the usual axis of symmetry), a horizontal line `y=1`, a slope form `y=2x-1`, or a general form `2x+3y=6`. Dashed lines use a `7,5` pattern and are clipped to the plot range.

Aliases: `shade` / `shades` / `fill`, `shapes` / `shape` / `figures`, `traces` / `trace` / `marks` / `compass`.

### Text and stroke

| Parameter | Default | Description |
| --- | --- | --- |
| `title` | – | Chart title, centered at the top of the plot area. |
| `xlabel` | – | x-axis label (bottom-right). |
| `ylabel` | – | y-axis label (top-left). |
| `lw` | `2.2` | Curve stroke width (`stroke` is an alias). Shape outlines use `0.85 × lw`. |
| `r` | `4.5` | Point radius. |
| `hatchSpacing` | `8` | Spacing (px) of hatch lines / dot lattice. Alias `hs`. |

---

## 3. Expression syntax

| Feature | Examples |
| --- | --- |
| Numbers, decimals | `3`, `0.5`, `.25` |
| Variable | `x` |
| Constants | `pi`, `π`, `e`, `tau` |
| Operators | `+ - * / ^`, parentheses; `^` is right-associative |
| Implicit multiplication | `2x`, `3(x+1)`, `2sin(x)`, `x(x-1)` |
| Trigonometry | `sin cos tan cot sec csc asin acos atan` |
| Hyperbolic | `sinh cosh tanh` |
| Powers / roots | `sqrt cbrt exp pow` |
| Logs | `ln` (natural), `lg` (base 10), `log2`, `log(x)` = base 10, `log(b,x)` = base b |
| Misc | `abs sign floor ceil round min max mod atan2` |

Notes:

* `-x^2` parses as `-(x^2)`, as in standard notation.
* A leading `y=` is ignored, so `fns=y=x^2` and `fns=x^2` are equivalent.
* Curves are sampled `~1.6 × w` times across the x range and clipped to the plot rectangle; discontinuity jumps (e.g. `tan(x)`, `1/x`) are detected and broken instead of being connected by a vertical artifact.

---

## 4. Shaded regions — `shade`

Every item is `region | label | color | style`. Arguments are separated by top-level commas, so `min(a,b)`-style expressions stay intact. Regions are clipped to the plot rectangle, drawn *under* axes and curves, and the optional label is placed at the centroid.

### Region types

| Spec | Meaning |
| --- | --- |
| `under(f, a, b)` | Area between `y = f(x)` and the x-axis, for `x ∈ [a, b]`. |
| `under(f, a, b, base)` | Same, but against the horizontal line `y = base`. |
| `between(f, g, a, b)` | Area between two curves over `x ∈ [a, b]`. |
| `poly(x1,y1, x2,y2, …)` | Polygon (auto-closed). `tri(…)` is an alias. |
| `rect(x1,y1, x2,y2)` | Axis-aligned rectangle. |
| `circle(cx, cy, r)` | Disk. |
| `ellipse(cx, cy, rx, ry)` | Ellipse. |
| `sector(cx, cy, r, a1, a2)` | Circular sector, angles in **degrees**, CCW. |

### Fill styles (4th field)

| Style | Look |
| --- | --- |
| `solid` *(default)* | Flat translucent fill (alpha `0.22`). |
| `hatch` | 45° diagonal lines (the classic textbook hatching). |
| `cross` | Two sets of diagonals (45° + 135°, cross-hatching). |
| `vertical` | Vertical lines. |
| `horizontal` | Horizontal lines. |
| `dots` | Dot lattice. |

Any style accepts an explicit alpha: `solid:0.35`, `hatch:1`, `dots:0.7`. Line-based styles default to alpha `0.9`.

```
?shade=under(x^2/2-2x+1,-0.5,1.2)%7CS1%7C%232563eb%7Csolid
       ;under(x^2/2-2x+1,1.4,2.6)%7CS2%7C%23dc2626%7Chatch
       ;under(x^2/2-2x+1,2.8,4)%7CS3%7C%23059669%7Ccross
```

---

## 5. Shapes — `shapes`

Item syntax is the same: `shape | label | color | style`. Shapes are **stroked** with color `0.85 × lw`; add `solid` (or `fill`) as the style to also get a translucent fill. Closed shapes put their label on the centroid; segments, rays and lines put it just off the middle of the visible part.

| Spec | Meaning |
| --- | --- |
| `poly(x1,y1, x2,y2, …)` | Polygon outline. `tri(…)` is an alias. |
| `rect(x1,y1, x2,y2)` | Rectangle. |
| `circle(cx, cy, r)` | Circle. |
| `ellipse(cx, cy, rx, ry)` | Ellipse. |
| `seg(x1,y1, x2,y2)` | Line segment. |
| `arc(cx, cy, r, a1, a2)` | Arc, angles in degrees, CCW. `0 → 360` gives a full circle. |
| `sector(cx, cy, r, a1, a2)` | Sector outline (two radii + arc). |
| `angle(vx,vy, ax,ay, bx,by [, r])` | Angle mark: an arc of radius `r` (default `0.7`) around vertex `(vx,vy)` between the rays to `(ax,ay)` and `(bx,by)`. Ideal for geometry figures. |

Geometry mode — turn the axes off and draw with `shapes`:

```
?p1=-1,-1&p2=7,5&axis=0&ticks=0&w=760&h=620&title=Triangle ABC
 &shade=poly(0,0,5,0,1.5,3.5)%7C%7C%232563eb%7Csolid:0.18
 &shapes=poly(0,0,5,0,1.5,3.5)%7C%7C%231e293b
        ;angle(0,0,5,0,1.5,3.5,0.9)%7C%7C%23dc2626
        ;seg(0,0,2.5,1.75)%7Cmedian%7C%23059669
 &points=0,0%7CA;5,0%7CB;1.5,3.5%7CC
```

---

## 6. Construction traces — `traces`

Compass-and-straightedge work leaves marks: arcs struck from a centre, helper circles, straightened lines. `traces` draws exactly that — thin, grey, **underneath everything else** (below regions, axes, curves and shapes), so a final figure still reads cleanly on top of its construction.

Same item syntax: `trace | label | color | style`. Defaults: colour `#94a3b8`, width `0.5 × lw`, solid. A label is placed at the midpoint of the visible part of the trace.

| Spec | Meaning |
| --- | --- |
| `arc(cx, cy, r, a1, a2)` | Arc struck from `(cx,cy)` with radius `r`, from `a1` to `a2` degrees (CCW). |
| `circle(cx, cy, r)` | Full compass circle. |
| `circle2(cx, cy, px, py)` | Compass circle: centre `(cx,cy)`, passing through `(px,py)` — the usual "open the compass to this radius". |
| `arc2(cx, cy, px, py, a1, a2)` | Same radius rule as `circle2`, but only the arc between two angles. |
| `arc3(x1,y1, x2,y2, x3,y3)` | Arc through three points (the one containing the middle point). Alias `circumarc`. |
| `seg(x1,y1, x2,y2)` | Segment laid along a ruler. |
| `ray(x1,y1, x2,y2)` | Ray from the first point through the second, extended to the border. |
| `line(x1,y1, x2,y2)` | Full line through both points, extended both ways. |
| `poly(x1,y1, …)` | Closed polyline. |
| `angle(vx,vy, ax,ay, bx,by [, r])` | Angle arc of radius `r` at vertex `(vx,vy)`. |

Style slot takes one or more comma-separated tokens:

| Token | Effect |
| --- | --- |
| `solid` (default) | Continuous. |
| `dashed` / `dash` | `7,5` dashes. |
| `dashdot` | `9,4,2,4` dash-dot. |
| `dotted` / `dot` | `2,4` dots. |
| `thin` / `thick` | Fix the width to `0.85` / `2.4` px. |
| `w:1.2` / `lw:1.2` | Explicit stroke width. |
| `a:0.5` / `alpha:0.5` | Stroke opacity. |
| `faint` | `0.55` opacity. |

**Example — bisect ∠AOB with compass and straightedge**

```
?p1=-1.2,-1&p2=6.4,6&w=820&h=720&axis=0&ticks=0
 &points=0,0%7CO;6,0%7CA;3,5.196%7CB;1.064,0.614%7CP
 &shapes=seg(0,0, 6,0)%7COA%7C%231e293b
        ;seg(0,0, 3,5.196)%7COB%7C%231e293b
        ;ray(0,0, 3,1.732)%7Cbisector%7C%23dc2626
 &traces=arc2(0,0, 4,0, -8, 68)
        ;arc(4,0, 3, 150, 192)
        ;arc(2,3.464, 3, 232, 274)
 &title=Bisect angle AOB
```

The three `traces` are the two compass arcs that meet at `P` plus the wide arc that gave their radius; the `ray` in `shapes` is the finished bisector. Because traces sit at the bottom of the stack, the red ray and the labels stay crisp.

---

## 7. Examples

**Parabola with its axis of symmetry and vertex**

```
?p1=-2,-3&p2=6,5&w=820&h=820
 &fns=x^2/2-2x+1
 &points=2,-1|Vertex
 &dashes=x=2|Axis of symmetry
 &title=y = ½x² − 2x + 1&xlabel=x&ylabel=y
```

**Two trigonometric curves with a grid** (note the encoded `|` = `%7C`)

```
?p1=-6,-2.4&p2=7,2.4&w=1000&h=380&grid=1
 &fns=sin(x)%7Cy = sin x;cos(x)%7Cy = cos x
 &title=Trigonometric functions&xlabel=x&ylabel=y
```

**Hatched area between a parabola and a line**

```
?p1=-1,-2&p2=5,4&w=860&h=740&grid=0
 &fns=x^2/2-2x+1;x/2-0.5
 &shade=between(x^2/2-2x+1, x/2-0.5, 0.382, 3.618)%7CArea%7C%23dc2626%7Chatch
 &points=2,-1%7CVertex&dashes=x=2%7CAxis
```

**Points, a general-form dashed line, and auto-download of a 3× PNG (size-capped)**

```
?p1=-6,-6&p2=6,6&w=700&h=700&grid=1&scale=3&download=1&filename=hyperbola
 &fns=1/x;abs(x)-3
 &points=-2,3%7CP(2,3);3,0
 &dashes=2x+3y=6%7Cchord;x=4
```

**Vector output**

```
?...&format=svg
```

---

## 8. JavaScript API

The page exposes `window.MathPlot`:

```js
const qs = new URLSearchParams(location.search);
const p  = MathPlot.paramsFromQuery(qs);  // → full parameter object (limits applied)

MathPlot.svg(p);      // → SVG markup string
MathPlot.png(p);      // → "data:image/png;base64,…" (size = w*scale × h*scale)
MathPlot.render(p);   // → { canvas, svg, png, errors }
MathPlot.build(p);    // → { scene, width, height, bg, errors }  (scene = primitive list)
```

`errors` is an array of human-readable messages for expressions, regions or shapes that failed to parse — useful when you generate figures programmatically.

Minimal example (own script, same page):

```html
<script>
  const p = MathPlot.paramsFromQuery(new URLSearchParams(
    'p1=-5,-5&p2=5,5&fns=sin(x)&grid=1'));
  document.querySelector('#out').src = MathPlot.png(p);
</script>
```

---

## 9. Embedding the result

**a. iframe — live, always re-rendered from the URL**

```html
<iframe src="/maths?p1=-5,-4&p2=5,6&fns=x^2-2&grid=0"
        width="900" height="620" style="border:0"></iframe>
```

**b. Inline SVG — works offline, scales losslessly, no extra request**

The studio generates this snippet for you (`HTML 嵌入` box):

```html
<img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0i…" width="900" height="620" alt="plot">
```

**c. Real image bytes (PNG) from a script**

Because the renderer is client-side, ask a headless browser for the PNG:

```python
# pip install playwright && playwright install chromium
from playwright.sync_api import sync_playwright

url = "https://03456789.xyz/maths?p1=-5,-4&p2=5,6&fns=sin(x)&grid=1"
with sync_playwright() as pw:
    page = pw.chromium.launch().new_page(viewport={"width": 1000, "height": 700})
    page.goto(url)
    page.locator("canvas").screenshot(path="plot.png")     # or:
    # data = page.evaluate("MathPlot.png(MathPlot.paramsFromQuery(new URLSearchParams(location.search)))")
```

The same works with Puppeteer (`page.goto` + `canvas.screenshot`) or with `--screenshot` in headless Chrome/Edge:

```bash
msedge --headless=new --hide-scrollbars --window-size=1000,700 \
       --screenshot=plot.png "https://03456789.xyz/maths?p1=-5,-4&p2=5,6&fns=sin(x)"
```

---

## 10. Working with an AI agent

Open the page without parameters and copy the **prompt block** at the bottom of the studio. The prompt does not repeat the API reference — it just points the agent at this README:

```
Read the full API documentation (README):

https://raw.githubusercontent.com/JimmyXiao2026/study/main/maths/README.md

Then, strictly following the parameter rules in the document, call the plotting API,
render my problem as an image, and send it to me.

【Problem】
(paste your math problem here)
```

The block is filled in automatically: Chinese when the browser is Chinese, English otherwise. Use the **中文 / EN** toggle in the prompt card to switch the prompt language by hand, whatever the UI language is; the choice is remembered in `localStorage`. Paste your math problem after `【Problem】` and you should get a rendered figure back.

---

## 11. Limits

* One figure per request; no server-side state, no storage.
* Functions must be explicit in `x` (`y = f(x)`). Shaded regions and shapes are supported, but implicit curves (`x^2+y^2=4` as a curve), inequalities and parametric/polar plots are not.
* No LaTeX typesetting — labels are plain text in a serif font (Unicode symbols such as `²`, `√`, `π`, `½` render fine).
* No legend box: attach a label to a curve and it is printed at the end of the curve.
* Dashed lines must be linear equations; the coefficients are read numerically, so anything non-linear is rejected and reported in `errors`.
* `traces` are decorative: they accept coordinates and angles only, never expressions, and they cannot fill an area — use `shade` for that.
* Output is capped at 4000 px per side and 40 MP in total.
