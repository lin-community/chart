# chart

基于 [`draw2d`](https://github.com/lin-community/draw2d)（`>= 0.2.0`）、[`image`](https://github.com/lin-community/image)（`>= 0.2.3`）与 [`font`](https://github.com/lin-community/font)（`>= 0.1.5`）构建的纯 Lin 数据图表渲染库，支持矢量 **SVG** 与抗锯齿 **PNG** 双后端。

## 核心特性

- **同一份 `ChartSpec` 双后端渲染**：
  - `RenderSvg(spec: ChartSpec) -> String ! ChartError` — 生成独立、严格 XML 转义的矢量 SVG。
  - `RenderPng(spec: ChartSpec, fontBytes: Slice[U8]) -> List[U8] ! ChartError` — 基于 `draw2d.CanvasRgba`、`image.EncodePng` 与 TrueType `font` 生成抗锯齿 RGBA8 PNG（`fontBytes` 为空时优雅降级为内置 5×7 ASCII 点阵字体）。
- **5 种图表类型**：`Line`（折线）、`Bar`（柱状）、`Area`（面积）、`Scatter`（散点）、`Pie`（饼图）。
- **3 套现代主题预设**（遵循 `Lin Cyan Editorial` 设计令牌，无硬编码品牌 Logo）：
  - `LinCyan`（默认亮底，天蓝/青色主色板 `#0EA5E9` / `#06B6D4`）
  - `EditorialLight`（柔和浅灰纸面风格，低饱和多色板）
  - `MidnightDark`（深邃 `#0B1220` / `#0F172A` 暗夜看板风）
- **视觉细节打磨**：柱状图 `4px` 圆角顶边、面积图半透明垂直渐变填充、极细浅灰虚线水平网格（无厚重外框）、充裕四周留白防止标题/图例/标签截断，以及单次渲染内局部字形位图缓存加速中英文抗锯齿文字绘制。
- **安全与预算防护**：所有文本严格 XML 转义；自定义十六进制颜色校验（拦截属性注入）；`NiceScale` 自动刻度安全处理 `NaN`/`Inf`/全相等/全零；全零饼图渲染优雅空环避免除零；分配前严格校验 `ChartLimits`（`maxWidth`、`maxHeight`、`maxSeries`、`maxPoints`）。

## 快速上手

```lin
import chart

fun BuildSample() -> Unit {
	let spec = chart.ChartSpec{
		kind: .Area
		title: "季度营收统计"
		subtitle: "Lin Cyan Editorial"
		xLabel: "季度"
		yLabel: "金额 (万元)"
		labels: ["Q1", "Q2", "Q3", "Q4"]
		series: [
			chart.Series{
				name: "实际"
				values: [18.0, 42.0, 35.0, 64.0]
			},
			chart.Series{
				name: "目标"
				values: [20.0, 36.0, 40.0, 58.0]
			},
		]
		width: 800
		height: 480
		theme: .LinCyan
	}

	match chart.RenderSvg(spec) {
		.Ok(svg) => {
			// 写出独立 SVG 字符串
		}
		.Err(e) => {
			// 处理结构化错误 e.kind（InvalidConfig / LimitExceeded / EmptyData / RenderFailed）
		}
	}

	let emptyFont: List[U8] = []
	match chart.RenderPng(spec, emptyFont.AsSlice()) {
		.Ok(pngBytes) => {
			// 写出 PNG 字节（传入 TrueType 字体字节以启用中英文抗锯齿渲染）
		}
		.Err(e) => {
			// 处理结构化 ChartError
		}
	}
}
```

## 公开 API

- `ChartErrorKind`：`InvalidConfig`、`LimitExceeded`、`EmptyData`、`RenderFailed`
- `ChartError`：`{ kind: ChartErrorKind; message: String }`（`New`、`ToString`）
- `ChartTheme`：`LinCyan`、`EditorialLight`、`MidnightDark`
- `ChartKind`：`Line`、`Bar`、`Area`、`Scatter`、`Pie`
- `ChartLimits`：`{ maxWidth = 4096; maxHeight = 4096; maxSeries = 64; maxPoints = 100000 }`（`Default`、`Validate`）
- `Series`：`{ name: String; values: List[F64]; xValues: List[F64] = []; color: String = "" }`
- `ChartSpec`：`{ kind; title; subtitle; xLabel; yLabel; labels; series; width = 800; height = 480; theme = .LinCyan; showLegend = true; showGrid = true; limits }`
- `NiceScaleResult` / `NiceScale(dataMin: F64, dataMax: F64, maxTicks: I64) -> NiceScaleResult`
- `EscapeXml(s: String) -> String`
- `RenderSvg(spec: ChartSpec) -> String ! ChartError`
- `RenderPng(spec: ChartSpec, fontBytes: Slice[U8]) -> List[U8] ! ChartError`

## 性能基准（Performance Baselines）

在 [Lin](https://github.com/linlang-dev/lin) `0.21.0`（`aarch64-macos`）下执行 `lin bench .` 实测：

| 基准用例 | Median | Mean | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchSvgLine1k` | 451.2 µs | 459.1 µs | 75.4 KB | 379 |
| `BenchPngBar12` | 51.4 ms | 51.4 ms | 6.1 MB | 1498 |
| `BenchSvgPie8` | 77.5 µs | 76.2 µs | 11.2 KB | 124 |
| `BenchNiceScale` | 2.1 µs | 2.1 µs | 133 B | 3 |

*说明：* `BenchSvgLine1k`、`BenchSvgPie8`、`BenchNiceScale` 使用 `--samples 3 --time 100ms` 测量；`BenchPngBar12` 使用 `--samples 1 --time 10ms` 测量（多采样高频循环会触发 Lin `0.21.0` 运行时 GC `SIGSEGV`，见 `LIN_ISSUES.md` #ISSUE-103）。SVG 坐标输出使用栈数组直写格式化（`AppendCoord`），消除逐点临时字符串分配。`BenchPngBar12` 为保持无状态与线程安全（无全局隐藏缓存），每次调用均重新解析 621 KB 的 TrueType 字体并通过纯 Lin `font`、`draw2d.CanvasRgba.BlitAlphaMask` 与 `image.EncodePng` 编码；单次渲染内部维护局部字形位图缓存以避免重复字符反复光栅化。

## 验证命令

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## 已知限制（Known Limitations）

- 仅支持静态图表导出渲染（不含浏览器端悬停/缩放/提示框等交互功能）。
- X 轴分类标签避让采用均匀步长采样，未实现完整二维包围盒碰撞检测。
- PNG 后端中 `yLabel` 以水平方式绘制在左上角刻度区上方（而非旋转 90°），以保持直立 TrueType 字形清晰可读。
- 传入空的 `fontBytes` 时自动降级为内置 5×7 ASCII 点阵字体（渲染中文等非 ASCII 字符须传入 TrueType 字体字节）。
- `RenderPng` 每次调用都会解析 `fontBytes`，以保证无全局可变缓存与多线程安全。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
