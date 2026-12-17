# Math Plot API

A **single-file, dependency-free** web page that renders math figures from URL parameters: a Cartesian coordinate plane, function curves, arbitrary points, dashed lines (e.g. an axis of symmetry), an explicit plot range defined by two corner points, and an optional grid (off by default).

Everything is computed in the browser — no server, no build step, no external libraries. Open the file and it works, offline included.

```
math-plot-api.html     ← the whole application (studio + URL API)
README.md              ← this document
```

---

## 1. Two modes

| Mode         | How to enter                                                                                           | What you get                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| **Studio**   | Open the page with no plotting parameters                                                              | Form on the left, live preview on the right, generated API URL, PNG/SVG export |
| **API mode** | Open the page with at least one plotting parameter (`p1`, `p2`, `range`, `fns`, `points`, `dashes`, …) | The figure only — a clean image surface, no panel                              |

The studio is the fastest way to discover parameters: build a figure visually, then copy the **interface URL** box. Every control maps 1:1 to a query parameter.

---

## 2. Parameters

Base URL: `https://03456789.xyz/maths`
All parameters are optional. Values containing `,` `|` `;` `#` `=` must be percent-encoded when you build the URL by hand; the studio does this for you.

### Canvas

| Parameter  | Alias    | Default         | Description                                                                                                                                                                               |
| ---------- | -------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `w`        | `width`  | `900`           | Image width in CSS pixels (logical units).                                                                                                                                                |
| `h`        | `height` | `600`           | Image height in CSS pixels.                                                                                                                                                               |
| `scale`    | `dpi`    | `2`             | PNG pixel multiplier. `2` ⇒ the exported PNG is `w*2 × h*2` pixels. Range `0.5–6`.                                                                                                        |
| `pad`      | –        | `24`            | Whitespace margin (px) between the canvas border and the plot rectangle. The data range still maps exactly to the plot rectangle. Use `0` to make the image edge coincide with the range. |
| `bg`       | –        | `#ffffff`       | Background color.                                                                                                                                                                         |
| `format`   | –        | `png`           | `png` renders a canvas; `svg` renders a real vector `<svg>` element in the DOM.                                                                                                           |
| `ui`       | –        | `0` in API mode | `1` shows the small “← Studio” pill so you can jump back to the editor; `0` hides it for clean screenshots.                                                                               |
| `download` | –        | off             | `1`/`png` auto-downloads a PNG; `svg` auto-downloads an SVG; `0`/empty does nothing.                                                                                                      |
| `filename` | –        | `math-plot`     | Base name used by `download`.                                                                                                                                                             |

### Plot range — the two corner points

| Parameter                   | Example           | Description                                    |
| --------------------------- | ----------------- | ---------------------------------------------- |
| `p1`                        | `p1=-6,-4`        | First corner of the rectangle, `x,y`.          |
| `p2`                        | `p2=6,4`          | Opposite corner, `x,y`.                        |
| `range`                     | `range=-6,6,-4,4` | Alternative to `p1/p2`: `xmin,xmax,ymin,ymax`. |
| `xmin` `xmax` `ymin` `ymax` | `xmin=-6&ymax=4`  | Set the four bounds individually.              |

Precedence: `p1`+`p2` → `range` → individual bounds → defaults (`-10…10`, `-6…6`). Points may be given in **any** order: `p1` and `p2` are treated as opposite corners of the bounding box.

> The range maps exactly onto the plot rectangle, and the x/y scales are independent. To keep a figure undistorted, choose `w/h` proportional to `(xmax-xmin)/(ymax-ymin)`.

### Grid, axes, ticks

| Parameter   | Default   | Description                                                            |
| ----------- | --------- | ---------------------------------------------------------------------- |
| `grid`      | `0`       | Draw the grid. **Off by default.**                                     |
| `gridStep`  | auto      | `x,y` step size, e.g. `gridStep=1,0.5`. Auto = “nice” 1/2/2.5/5 steps. |
| `axis`      | `1`       | Draw the x/y axes with arrow heads.                                    |
| `ticks`     | `1`       | Draw tick marks and numeric labels.                                    |
| `axisColor` | `#1e293b` | Axis and tick color.                                                   |
| `gridColor` | `#e2e8f0` | Grid color.                                                            |
| `textColor` | `#1e293b` | Label color.                                                           |

### Content lists

All three lists share one item syntax and use `;` between items (newlines work too):

```
main | label | color
```

`label` and `color` are optional; `color` falls back to a built-in palette. A bare hex value in the `label` slot is accepted as a color.

| Parameter | Item `main`                | Example         |
| --------- | -------------------------- | --------------- |
| `fns`     | an expression in `x`       | `fns=x^2/2-2x+1 |
| `points`  | `x,y`                      | `points=2,-1    |
| `dashes`  | a linear equation in `x,y` | `dashes=x=2     |

`dashes` accepts any straight line written as an equation — a vertical line `x=2` (the usual axis of symmetry), a horizontal line `y=1`, a slope form `y=2x-1`, or a general form `2x+3y=6`. Dashed lines are drawn with a `7,5` dash pattern and clipped to the plot range.

### Text and stroke

| Parameter | Default | Description                                        |
| --------- | ------- | -------------------------------------------------- |
| `title`   | –       | Chart title, centered at the top of the plot area. |
| `xlabel`  | –       | x-axis label (bottom-right).                       |
| `ylabel`  | –       | y-axis label (top-left).                           |
| `lw`      | `2.2`   | Curve stroke width. `stroke` is an alias.          |
| `r`       | `4.5`   | Point radius.                                      |

---

## 3. Expression syntax

| Feature                 | Examples                                                                        |
| ----------------------- | ------------------------------------------------------------------------------- |
| Numbers, decimals       | `3`, `0.5`, `.25`                                                               |
| Variable                | `x`                                                                             |
| Constants               | `pi`, `π`, `e`, `tau`                                                           |
| Operators               | `+ - * / ^`, parentheses; `^` is right-associative                              |
| Implicit multiplication | `2x`, `3(x+1)`, `2sin(x)`, `x(x-1)`                                             |
| Trigonometry            | `sin cos tan cot sec csc asin acos atan`                                        |
| Hyperbolic              | `sinh cosh tanh`                                                                |
| Powers / roots          | `sqrt cbrt exp pow`                                                             |
| Logs                    | `ln` (natural), `lg` (base 10), `log2`, `log(x)` = base 10, `log(b,x)` = base b |
| Misc                    | `abs sign floor ceil round min max mod atan2`                                   |

Notes:

* `-x^2` parses as `-(x^2)`, as in standard notation.
* A leading `y=` is ignored, so `fns=y=x^2` and `fns=x^2` are equivalent.
* Curves are sampled `~1.6 × w` times across the x range and clipped to the plot rectangle; discontinuity jumps (e.g. `tan(x)`, `1/x`) are detected and broken instead of being connected by a vertical artifact.

---

## 4. Examples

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

**Points, a general-form dashed line, and auto-download of a 2× PNG**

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

## 5. JavaScript API

The page exposes `window.MathPlot`:

```js
const qs = new URLSearchParams(location.search);
const p  = MathPlot.paramsFromQuery(qs);  // → full parameter object

MathPlot.svg(p);      // → SVG markup string
MathPlot.png(p);      // → "data:image/png;base64,…" (size = w*scale × h*scale)
MathPlot.render(p);   // → { canvas, svg, png, errors }
MathPlot.build(p);    // → { scene, width, height, bg, errors }  (scene = primitive list)
```

`errors` is an array of human-readable messages for expressions that failed to parse — useful when you generate figures programmatically.

Minimal example (own script, same page):

```html
<script>
  const p = MathPlot.paramsFromQuery(new URLSearchParams(
    'p1=-5,-5&p2=5,5&fns=sin(x)&grid=1'));
  document.querySelector('#out').src = MathPlot.png(p);
</script>
```

---

## 6. Embedding the result

**a. iframe — live, always re-rendered from the URL**

```html
<iframe src="math-plot-api.html?p1=-5,-4&p2=5,6&fns=x^2-2&grid=0"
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

url = "file:///path/to/math-plot-api.html?p1=-5,-4&p2=5,6&fns=sin(x)&grid=1"
with sync_playwright() as pw:
    page = pw.chromium.launch().new_page(viewport={"width": 1000, "height": 700})
    page.goto(url)
    page.locator("canvas").screenshot(path="plot.png")     # or:
    # data = page.evaluate("MathPlot.png(MathPlot.paramsFromQuery(new URLSearchParams(location.search)))")
```

The same works with Puppeteer (`page.goto` + `canvas.screenshot`) or with `--screenshot` in headless Chrome/Edge:

```bash
msedge --headless=new --hide-scrollbars --window-size=1000,700 \
       --screenshot=plot.png "file:///…/math-plot-api.html?p1=-5,-4&p2=5,6&fns=sin(x)"
```

Serve the page from any static host (or the published link) if you need to fetch it over HTTP.

---

## 7. Limits

* One figure per request; no server-side state, no storage.
* Functions must be explicit in `x` (`y = f(x)`). Implicit curves, inequalities, shading/regions, parametric curves and polar plots are not supported.
* No LaTeX typesetting — labels are plain text in a serif font (Unicode symbols such as `²`, `√`, `π`, `½` render fine).
* No legend box: attach a label to a curve and it is printed at the end of the curve.
* Dashed lines must be linear equations; the coefficients are read numerically, so anything non-linear (e.g. `x^2+y^2=4`) is rejected and reported in `errors`.
