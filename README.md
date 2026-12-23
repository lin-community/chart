# chart

Pure-Lin vector **SVG** and anti-aliased **PNG** charting library built on [`grove`](https://github.com/lin-community/grove) (`>= 0.3.0`) and [`font`](https://github.com/lin-community/font) (`>= 0.1.2`).

## Features

- **Dual backends from one `ChartSpec`**:
  - `RenderSvg(spec: ChartSpec) -> String ! ChartError` — clean, standalone, XML-escaped SVG.
  - `RenderPng(spec: ChartSpec, fontBytes: Slice[U8]) -> List[U8] ! ChartError` — anti-aliased RGBA8 PNG via `grove.img.Canvas` + TrueType `font` (graceful ASCII bitmap fallback when `fontBytes` is empty).
- **5 chart kinds**: `Line`, `Bar`, `Area`, `Scatter`, and `Pie`.
- **3 editorial themes** (`Lin Cyan Editorial` design tokens, zero hardcoded brand logos):
  - `LinCyan` (default light surface with `#0EA5E9` / `#06B6D4` primary palette)
  - `EditorialLight` (soft slate canvas with low-saturation multi-hue palette)
  - `MidnightDark` (deep `#0B1220` / `#0F172A` dark dashboard palette)
- **Visual polish**: rounded bar tops (`4px`), translucent vertical gradient area fills, subtle dashed horizontal gridlines (no heavy outer plot box), generous margins so titles/legends/labels avoid clipping, and per-render local glyph coverage caching for anti-aliased CJK/ASCII text.
- **Safety & limits**: strict XML escaping for all text fields, hex color validation (blocks attribute injection), Heckbert `NiceScale` safe on `NaN`/`Inf`/all-equal/all-zero inputs, all-zero pie renders a clean empty ring without division by zero, and pre-allocation `ChartLimits` enforcement (`maxWidth`, `maxHeight`, `maxSeries`, `maxPoints`).

## Quick Start

```lin
import chart

fun BuildSample() -> Unit {
	let spec = chart.ChartSpec{
		kind: .Area
		title: "Quarterly Revenue"
		subtitle: "Lin Cyan Editorial"
		xLabel: "Quarter"
		yLabel: "USD (k)"
		labels: ["Q1", "Q2", "Q3", "Q4"]
		series: [
			chart.Series{
				name: "Actual"
				values: [18.0, 42.0, 35.0, 64.0]
			},
			chart.Series{
				name: "Target"
				values: [20.0, 36.0, 40.0, 58.0]
			},
		]
		width: 800
		height: 480
		theme: .LinCyan
	}

	match chart.RenderSvg(spec) {
		.Ok(svg) => {
			// Write standalone SVG string
		}
		.Err(e) => {
			// Inspect e.kind (InvalidConfig / LimitExceeded / EmptyData / RenderFailed)
		}
	}

	let emptyFont: List[U8] = []
	match chart.RenderPng(spec, emptyFont.AsSlice()) {
		.Ok(pngBytes) => {
			// Write encoded PNG bytes (pass real TTF bytes for anti-aliased CJK/ASCII text)
		}
		.Err(e) => {
			// Handle structured ChartError
		}
	}
}
```

## Public API

- `ChartErrorKind`: `InvalidConfig`, `LimitExceeded`, `EmptyData`, `RenderFailed`
- `ChartError`: `{ kind: ChartErrorKind; message: String }` (`New`, `ToString`)
- `ChartTheme`: `LinCyan`, `EditorialLight`, `MidnightDark`
- `ChartKind`: `Line`, `Bar`, `Area`, `Scatter`, `Pie`
- `ChartLimits`: `{ maxWidth = 4096; maxHeight = 4096; maxSeries = 64; maxPoints = 100000 }` (`Default`, `Validate`)
- `Series`: `{ name: String; values: List[F64]; xValues: List[F64] = []; color: String = "" }`
- `ChartSpec`: `{ kind; title; subtitle; xLabel; yLabel; labels; series; width = 800; height = 480; theme = .LinCyan; showLegend = true; showGrid = true; limits }`
- `NiceScaleResult` / `NiceScale(dataMin: F64, dataMax: F64, maxTicks: I64) -> NiceScaleResult`
- `EscapeXml(s: String) -> String`
- `RenderSvg(spec: ChartSpec) -> String ! ChartError`
- `RenderPng(spec: ChartSpec, fontBytes: Slice[U8]) -> List[U8] ! ChartError`

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on [Lin](https://github.com/linlang-dev/lin) `0.20.2` (`aarch64-macos`):

| Benchmark | Median | Mean | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchSvgLine1k` | 768.7 µs | 766.0 µs | 75.4 KB | 379 |
| `BenchPngBar12` | 506.7 ms | 522.5 ms | 35.0 MB | 22126 |
| `BenchSvgPie8` | 124.3 µs | 127.5 µs | 11.2 KB | 125 |
| `BenchNiceScale` | 2.8 µs | 2.8 µs | 134 B | 3 |

*Notes:* SVG coordinate emission uses stack-digit formatting (`AppendCoord`) with zero per-point temporary strings. `BenchPngBar12` parses the full 621 KB TrueType font per call (stateless API, no hidden global cache) and rasterizes glyphs via pure-Lin `font` + `png.Encode`; a per-render local glyph cache avoids re-rasterizing repeated characters within the same chart.

## Verification

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## Known Limitations

- Static export rendering only (no interactive browser hover/zoom/tooltips).
- Category X-axis label collision avoidance uses uniform stride sampling rather than full bounding-box placement.
- In the PNG backend, `yLabel` is rendered horizontally above the top-left tick column instead of rotated 90° so upright TrueType glyphs remain crisp and legible.
- Passing an empty `fontBytes` slice falls back to the built-in ASCII 5×7 bitmap font (non-ASCII characters require passing TrueType font bytes).
- `RenderPng` parses `fontBytes` on each call to stay stateless and thread-safe without global mutable caches.

## License

Apache-2.0 — see [LICENSE](LICENSE).
