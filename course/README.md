# SVG 学习与练习课程

> 基于 MDN SVG 教程（[SVG from scratch](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch)），
> 以 `pingap-flow.svg` 为实战目标，逐模块补齐所需知识。

---

## 目标文件特性清单

`pingap-flow.svg` 是一张 Pingap 反向代理架构图，用 SMIL + CSS 动画展示请求流转。
它用到的 SVG 特性按主题归类如下：

| # | 特性 | SVG 文件中的用法 | 对应 MDN 章节 |
|---|------|-----------------|--------------|
| 1 | `<svg>` 根元素 + `viewBox` + `width`/`height` | `viewBox="0 0 960 380"` | 引言 / 入门 / 坐标定位 |
| 2 | XML 命名空间 `xmlns` / `xmlns:xlink` | 根元素声明 | 引言 |
| 3 | `<title>` + `role` + `aria-label` | 可访问性标题与角色 | 引言 / 其他 SVG 内容 |
| 4 | `<rect>` + `rx` 圆角 | 节点框、背景板、圆角药丸 | 基本形状 |
| 5 | `<circle>` | 节点圆点、健康指示灯 | 基本形状 |
| 6 | `<path>` 的 `M`/`L`/`C` 命令 | 连接线、贝塞尔曲线 | 路径 |
| 7 | `<mpath>` + `xlink:href` | 引用 `<path id="c1">` 做运动轨迹 | 路径 |
| 8 | `fill` / `stroke` / `stroke-width` | CSS 类中统一定义 | 填充和边框 |
| 9 | `stroke-dasharray` + `stroke-dashoffset` 动画 | 流动虚线效果 | 填充和边框 + SVG 和 CSS |
| 10 | `<text>` + `text-anchor` + `font-*` | 标签文字 | 文本 |
| 11 | `<tspan>` | 行内样式片段 | 文本 |
| 12 | `<style>` 内嵌 CSS 样式表 | 整个 SVG 的样式定义 | SVG 和 CSS |
| 13 | CSS 自定义属性（变量） | `--bg`, `--a`, `--hub-line` 等 | SVG 和 CSS |
| 14 | `@media (prefers-color-scheme: dark)` | 暗色主题切换 | SVG 和 CSS |
| 15 | `@media (prefers-reduced-motion: reduce)` | 关闭动画（无障碍） | SVG 和 CSS |
| 16 | `@keyframes` + CSS `animation` | `dash`/`beat`/`scan`/`glow-*` 动画 | SVG 和 CSS |
| 17 | `animation-delay`（内联 `style`） | 错开各行扫描动画 | SVG 和 CSS |
| 18 | `<animateMotion>` SMIL 路径动画 | 圆点沿 path 运动 | SMIL 动画指南 |
| 19 | `<animate>` SMIL 属性动画 | `opacity` 淡入淡出 | SMIL 动画指南 |
| 20 | SMIL `begin` / `dur` / `repeatCount` / `keyPoints` / `keyTimes` | 错开+分段运动控制 | SMIL 动画指南 |

---

## 课程路线图

```
模块 0 ─ SVG 基础概念 ────────→ 模块 1 ─ viewBox 坐标系
                                    │
模块 2 ─ 基本形状 rect/circle ←────┘
         │
模块 3 ─ path 路径与 mpath ──────→ 模块 4 ─ 填充与描边
                                        │
模块 5 ─ 文本 text/tspan ←───────────┘
         │
模块 6 ─ SVG 内嵌 CSS 与变量 ────→ 模块 7 ─ CSS 动画
                                        │
模块 8 ─ SMIL 动画 ──────────────→ 模块 9 ─ 响应式与无障碍
                                        │
                              模块 10 ─ 综合实战：逐行解析
```

---

## 模块 0：SVG 基础概念

> 对应 MDN：[引言](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Introduction)

### 学习目标

- 理解 SVG 是什么：XML 标记语言，绘制矢量图形
- 掌握 SVG 与 HTML 的关键差异：区分大小写、属性值必须加引号
- 知道 SVG 的 DOM 接口优势（比 Canvas 方便交互）

### 知识点

**1. SVG = XML**

SVG 是一种 XML 语言，和 HTML 类似但更严格：

```xml
<!-- HTML 不区分大小写，SVG 必须区分 -->
<svg>       <!-- 正确 -->
<SVG>       <!-- 错误！ -->

<!-- 属性值必须加引号，即使是数字 -->
<rect width="100" height="50"/>   <!-- 正确 -->
<rect width=100>                   <!-- 错误！ -->
```

**2. 根元素结构**

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink"
     viewBox="0 0 960 380"
     width="960" height="380"
     role="img"
     aria-label="描述文字">
  <!-- 内容 -->
</svg>
```

- `xmlns`：SVG 命名空间声明（必须）
- `xmlns:xlink`：XLink 命名空间（用于 `xlink:href` 引用）
- `viewBox`：定义内部坐标系（见模块 1）
- `width`/`height`：渲染尺寸
- `role="img"` + `aria-label`：无障碍属性，屏幕阅读器用

**3. `<title>` 元素**

```xml
<title>Requests from the internet pass through Pingap...</title>
```

为 SVG 提供可访问性标题，鼠标悬停时浏览器也会显示 tooltip。

### 练习 0

1. 创建一个最简 SVG 文件，只包含 `<svg>` 根元素 + `<title>`，浏览器打开确认空白图出现。
2. 把 `width`/`height` 去掉，只留 `viewBox`，观察 SVG 如何自适应容器宽度。

---

## 模块 1：viewBox 坐标系

> 对应 MDN：[坐标定位](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Positions)

### 学习目标

- 理解 `viewBox` 的四个数字含义
- 掌握 SVG 坐标系：左上角原点、Y 轴向下
- 理解 `viewBox` 与 `width`/`height` 的关系（缩放 vs 裁剪）

### 知识点

**viewBox 四数字格式**

```
viewBox="min-x  min-y  width  height"
```

`pingap-flow.svg` 中：

```xml
viewBox="0 0 960 380"
```

- `min-x=0`, `min-y=0`：坐标系原点偏移
- `width=960`, `height=380`：内部坐标系宽高

**关键点：viewBox 定义的是「内部坐标系」，width/height 定义的是「渲染尺寸」**

```
viewBox="0 0 960 380"  width="960"  height="380"
→ 1:1 映射，一个 SVG 单位 = 一个像素

viewBox="0 0 960 380"  width="1920"  height="760"
→ 放大 2 倍，一个 SVG 单位 = 2 像素（矢量缩放不失真）

viewBox="0 0 960 380"  width="480"  height="190"
→ 缩小，矢量缩放仍然清晰
```

**SVG 坐标系**

```
(0,0) ─────────── x ──────────→ (960,0)
  │                              │
  │     Y 轴向下增长             │
  │                              │
  ↓                              ↓
(0,380) ────────────────────→ (960,380)
```

与数学坐标系不同：原点在左上角，Y 轴向下。

### 练习 1

1. 画一个 `<rect x="0" y="0" width="960" height="380" fill="#eee"/>`，确认填满整个 viewBox。
2. 修改 `viewBox="100 50 760 280"`，观察矩形被裁剪——理解 min-x/min-y 的偏移效果。
3. 只设置 `viewBox` 不设置 `width`/`height`，把 SVG 放入不同宽度的 HTML 容器，观察缩放。

---

## 模块 2：基本形状 — rect 与 circle

> 对应 MDN：[基本形状](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Basic_shapes)

### 学习目标

- 掌握 `<rect>` 的属性与 `rx`/`ry` 圆角
- 掌握 `<circle>` 的 `cx`/`cy`/`r`
- 理解 SVG 形状元素的公共属性：`fill`、`stroke` 等

### 知识点

**`<rect>` — 矩形（含圆角）**

```xml
<!-- pingap-flow.svg 中的节点框 -->
<rect class="node" x="40" y="68" width="136" height="44" rx="22"/>
```

| 属性 | 含义 |
|------|------|
| `x`, `y` | 左上角坐标 |
| `width`, `height` | 宽高 |
| `rx` | 水平圆角半径 |
| `ry` | 垂直圆角半径（省略时 = rx） |

> `rx="22"` 且 `height="44"` → 胶囊形（圆角半径 = 高度的一半）

**`<circle>` — 圆**

```xml
<!-- pingap-flow.svg 中的健康指示灯 -->
<circle class="ok" cx="794" cy="80" r="3.5"/>
```

| 属性 | 含义 |
|------|------|
| `cx`, `cy` | 圆心坐标 |
| `r` | 半径 |

**形状元素的公共表现属性**（后续模块详述）

```css
fill: var(--panel);       /* 填充色 */
stroke: var(--line);      /* 描边色 */
stroke-width: 1.2;        /* 描边宽度 */
```

### 练习 2

1. 画三个 `<rect>`：一个直角矩形、一个 `rx=10` 圆角矩形、一个 `rx=22` 胶囊形。
2. 画一组 `<circle>`，圆心在 (100,100)、(200,100)、(150,150)，半径分别为 20、30、40。
3. 给每个形状加 `fill` 和 `stroke`，观察填充与描边的区别。

---

## 模块 3：path 路径 — M/L/C 与 mpath

> 对应 MDN：[路径](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Paths)

### 学习目标

- 掌握 `<path>` 的 `d` 属性语法
- 理解 `M`（moveto）、`L`（lineto）、`C`（三次贝塞尔曲线）命令
- 掌握 `<mpath>` 引用路径做动画轨迹

### 知识点

**`<path>` 的 `d` 属性 — 命令序列**

`pingap-flow.svg` 中有三条连接线：

```xml
<!-- 直线 -->
<path id="c2" class="wire" d="M176,190 L330,190"/>

<!-- 贝塞尔曲线 -->
<path id="c1" class="wire" d="M176,90 C262,90 250,190 330,190"/>

<!-- 另一条贝塞尔曲线 -->
<path id="c3" class="wire" d="M176,290 C262,290 250,190 330,190"/>
```

**命令详解**

| 命令 | 全称 | 参数 | 含义 |
|------|------|------|------|
| `M x,y` | Moveto | 一对坐标 | 移动画笔到 (x,y)，不画线 |
| `L x,y` | Lineto | 一对坐标 | 从当前位置画直线到 (x,y) |
| `C x1,y1 x2,y2 x,y` | Cubic Bezier | 三对坐标 | 三次贝塞尔曲线，两个控制点 |

**C 命令图解**

```
起点 M ──→ (x1,y1) 控制点1
              ╲
               ╲→ (x2,y2) 控制点2
                    ╲
                     ╲→ 终点 (x,y)
```

`c1` 的曲线：从 (176,90) 出发，控制点1=(262,90)，控制点2=(250,190)，终点=(330,190)。
曲线先水平向右弯曲，再向下弯到终点。

**`<mpath>` — 路径引用**

```xml
<!-- 定义路径 -->
<path id="c1" class="wire" d="M176,90 C262,90 250,190 330,190"/>

<!-- 引用路径（用于 animateMotion） -->
<mpath xlink:href="#c1"/>
```

`<mpath>` 不产生可见图形，它的作用是把一条已定义的 `<path>` 引用给 `<animateMotion>` 使用。

### 练习 3

1. 用 `M` + `L` 画一个三角形：`M100,50 L150,150 L50,150 Z`（`Z` 闭合路径）。
2. 用 `M` + `C` 画一条 S 形曲线，对比不同控制点对曲线形状的影响。
3. 定义一条 `<path id="myPath">`，再用 `<mpath xlink:href="#myPath"/>` 引用它（此时还看不到效果，模块 8 会用起来）。

---

## 模块 4：填充与描边

> 对应 MDN：[填充和边框](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Fills_and_strokes)

### 学习目标

- 掌握 `fill`、`stroke`、`stroke-width` 的组合使用
- 理解 `stroke-dasharray` 虚线效果
- 理解 `stroke-dashoffset` 动画驱动的「流动」效果

### 知识点

**填充与描边基础**

```css
/* pingap-flow.svg 中的定义 */
.bg   { fill: var(--bg);     stroke: var(--line); }    /* 背景板 */
.node { fill: var(--panel);  stroke: var(--line); stroke-width: 1.2; }  /* 节点框 */
.wire { fill: none;         stroke: var(--line); stroke-width: 1.6; }  /* 连接线 */
```

- `fill: none` → 不填充（只描边，用于线条）
- `fill: var(--panel)` → 用 CSS 变量填充
- `stroke-width` → 描边粗细

**stroke-dasharray — 虚线**

```css
.flow {
  fill: none;
  stroke-width: 1.6;
  stroke-dasharray: 5 7;   /* 5px 实线 + 7px 空白，循环 */
}
```

```
|——5px——|——7px空——|——5px——|——7px空——|→ 重复
```

**stroke-dashoffset 动画 — 流动效果**

```css
@keyframes dash {
  to { stroke-dashoffset: -24; }   /* 24 = 5+7+5+7 = 一个完整周期 */
}

.flow {
  animation: dash 1.2s linear infinite;
}
```

原理：不断改变 `stroke-dashoffset`，虚线沿路径方向移动，产生「流动」视觉。

```
offset=0:  |——5——|——7空——|——5——|——7空——|
offset=-12:   |——5——|——7空——|——5——|  (向左移了12px)
offset=-24:     |——5——|——7空——|——5——|  (移了一个周期，回到起点)
```

> `-24` 是 `5+7+5+7 = 24`（一个虚线周期），取负数让虚线向路径方向流动。

### 练习 4

1. 画一条 `<path>`，分别测试 `stroke-dasharray: 5 7`、`10 5`、`2 4`，观察虚线密度。
2. 写一个 `@keyframes` 动画，让 `stroke-dashoffset` 从 `0` 到 `-24` 循环，给 `.flow` 类加上 `animation`。
3. 改变动画时长（0.6s / 1.2s / 2.4s），观察流速变化。

---

## 模块 5：文本 — text 与 tspan

> 对应 MDN：[文本](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Texts)

### 学习目标

- 掌握 `<text>` 的定位与对齐
- 掌握 `<tspan>` 行内样式
- 理解 `text-anchor` 对齐方式

### 知识点

**`<text>` 元素**

```xml
<!-- pingap-flow.svg 中的标签 -->
<text class="cap" x="108" y="50" text-anchor="middle">INTERNET</text>
<text class="t" x="108" y="95" text-anchor="middle">Browser</text>
<text class="t mono" x="703" y="130" text-anchor="middle">pingap.io/api/*</text>
```

| 属性 | 含义 |
|------|------|
| `x`, `y` | 文字基线起点坐标 |
| `text-anchor` | 水平对齐：`start`（默认，左对齐）、`middle`（居中）、`end`（右对齐） |

**`<tspan>` — 行内文本片段**

```xml
<text class="t" x="366" y="135">
  <tspan font-weight="600">TLS</tspan>
  <tspan class="m"> · HTTP/1.1 · HTTP/2 · gRPC-web</tspan>
</text>
```

`<tspan>` 在 `<text>` 内部，可以有自己的样式（`font-weight` 或 `class`），实现一行文字中不同片段有不同样式。

**CSS 文本样式**

```css
.t    { fill: var(--text); font-size: 13px; }
.cap  { fill: var(--muted); font-size: 11px; letter-spacing: 1.2px; }
.mono { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 11.5px; }
```

- `letter-spacing`：字间距
- `font-family`：字体栈（等宽字体用于 IP 地址、路径等代码内容）

### 练习 5

1. 画一行 `<text>`，用 `text-anchor="middle"` 居中文字到 (480, 190)。
2. 在一个 `<text>` 内用两个 `<tspan>`：第一个 `font-weight="700"` 加粗，第二个 `fill="var(--muted)"` 灰色。
3. 创建 `.cap` 类（大写小字+字间距）和 `.mono` 类（等宽字体），分别用于标签和代码文本。

---

## 模块 6：SVG 内嵌 CSS 与变量

> 对应 MDN：[SVG 和 CSS](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/SVG_and_CSS)

### 学习目标

- 掌握 `<style>` 在 SVG 中的用法
- 掌握 CSS 自定义属性（变量）在 SVG 中的应用
- 理解 `@media` 媒体查询在 SVG 中的响应式能力

### 知识点

**`<style>` 内嵌 CSS**

```xml
<svg ...>
  <style>
    svg {
      --bg: #ffffff; --panel: #f6f8fa; --line: #d1d9e0; --text: #1f2328;
      --muted: #59636e; --hub: #fff4e8; --hub-line: #f97316;
      --a: #2563eb; --b: #0d9488; --c: #7c3aed; --ok: #22c55e;
      font-family: -apple-system, ...;
    }
    .node { fill: var(--panel); stroke: var(--line); stroke-width: 1.2; }
    .hub  { fill: var(--hub); stroke: var(--hub-line); stroke-width: 1.6; }
  </style>
  <!-- 内容 -->
</svg>
```

SVG 内的 `<style>` 和 HTML 中的 `<style>` 用法一致，可以用类选择器、ID 选择器等。

**CSS 自定义属性（变量）**

```css
svg {
  --bg: #ffffff;       /* 定义变量 */
  --line: #d1d9e0;
  --a: #2563eb;
}
.node {
  fill: var(--panel);  /* 使用变量 */
  stroke: var(--line);
}
.sa  { stroke: var(--a); }  /* 颜色类 */
.f-a { fill: var(--a); }
```

优势：改一个变量值，所有引用它的元素自动更新。适合主题色管理。

**@media 暗色主题**

```css
@media (prefers-color-scheme: dark) {
  svg {
    --bg: #0d1117; --panel: #161b22; --line: #30363d; --text: #e6edf3;
    --a: #60a5fa; --b: #2dd4bf; --c: #a78bfa; --ok: #4ade80;
  }
}
```

系统切换暗色模式时，SVG 内部 CSS 变量自动切换，所有引用变量的元素颜色跟着变。

### 练习 6

1. 在 SVG 内写 `<style>`，定义 `--primary` 和 `--bg` 变量，用 `var()` 应用到 `<rect>` 和 `<circle>`。
2. 添加 `@media (prefers-color-scheme: dark)` 块，在暗色模式下把 `--primary` 从蓝色换成浅蓝。
3. 创建 `.blue`、`.green`、`.purple` 三个描边色类，分别用 `stroke: var(--a/b/c)`，给不同 `<path>` 用上。

---

## 模块 7：CSS 动画 — @keyframes

> 对应 MDN：[SVG 和 CSS](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/SVG_and_CSS)

### 学习目标

- 掌握 `@keyframes` 定义关键帧动画
- 掌握 CSS `animation` 属性
- 理解 `animation-delay` 错开动画

### 知识点

**pingap-flow.svg 中的 5 个 @keyframes**

```css
/* 1. 虚线流动 */
@keyframes dash {
  to { stroke-dashoffset: -24; }
}

/* 2. 心跳脉冲 */
@keyframes beat {
  0%, 100% { opacity: 1; }
  50%      { opacity: .45; }
}

/* 3. 扫描高亮 */
@keyframes scan {
  0%, 60%, 100% { fill: var(--bg); }
  20%           { fill: var(--hi); }
}

/* 4. 请求线发光 */
@keyframes glow-req {
  0%, 14%, 100% { stroke: var(--line); stroke-width: 1.2; }
  4%            { stroke: var(--req); stroke-width: 2.4; }
}

/* 5. 响应线发光 */
@keyframes glow-res {
  0%, 14%, 100% { stroke: var(--line); stroke-width: 1.2; }
  4%            { stroke: var(--res); stroke-width: 2.4; }
}
```

**animation 属性应用**

```css
.flow { animation: dash 1.2s linear infinite; }     /* 流动线 */
.ok   { animation: beat 2.4s ease-in-out infinite; } /* 心跳 */
.scan { animation: scan .75s linear infinite; }     /* 扫描行 */
.greq { animation: glow-req 6s linear infinite; }   /* 请求发光 */
.gres { animation: glow-res 6s linear infinite; }   /* 响应发光 */
```

**animation-delay 错开动画**

```xml
<!-- 内联 style 设置延迟 -->
<rect class="row scan" style="animation-delay: 0.6s" .../>
<rect class="row scan" style="animation-delay: 0.7s" .../>
<rect class="row scan" style="animation-delay: 0.8s" .../>
<rect class="row scan" style="animation-delay: 0.9s" .../>
```

四行扫描行依次延迟 0.6s→0.7s→0.8s→0.9s，产生从上到下扫描的视觉效果。

### 练习 7

1. 写 `@keyframes dash` 让一条 `<path>` 的虚线流动，用 `.flow` 类应用。
2. 写 `@keyframes beat` 让一个 `<circle>` 的 opacity 在 1→0.45→1 之间循环。
3. 给四个 `<rect>` 分别加 `animation-delay: 0s / 0.2s / 0.4s / 0.6s`，观察从上到下依次出现的扫描效果。

---

## 模块 8：SMIL 动画 — animateMotion 与 animate

> 对应 MDN：[使用 SMIL 的 SVG 动画](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Guides/SVG_animation_with_SMIL)

### 学习目标

- 掌握 `<animateMotion>` 让元素沿路径运动
- 掌握 `<animate>` 改变任意属性值
- 理解 `begin`/`dur`/`repeatCount`/`keyPoints`/`keyTimes` 时间控制

### 知识点

**`<animateMotion>` — 沿路径运动**

```xml
<!-- pingap-flow.svg 中的圆点运动 -->
<circle class="dot fa" r="4.5" opacity="0">
  <animateMotion
    dur="4.5s"
    begin="0.0s"
    repeatCount="indefinite"
    calcMode="linear"
    keyPoints="0;1;1"
    keyTimes="0;0.3;1">
    <mpath xlink:href="#c1"/>
  </animateMotion>
  <animate attributeName="opacity" dur="4.5s" begin="0.0s" repeatCount="indefinite"
           values="0;1;1;0;0" keyTimes="0;0.03;0.27;0.3;1"/>
</circle>
```

**属性详解**

| 属性 | 含义 |
|------|------|
| `dur` | 动画持续时间 |
| `begin` | 开始时间（可为负数，表示提前开始） |
| `repeatCount="indefinite"` | 无限循环 |
| `calcMode="linear"` | 线性插值（匀速运动） |
| `keyPoints` | 路径上的关键点位置（0=起点, 1=终点） |
| `keyTimes` | 与 keyPoints 对应的时间点 |
| `<mpath xlink:href="#id"/>` | 引用 `<path id="id">` 作为运动轨迹 |

**keyPoints + keyTimes 分段控制**

```
keyPoints="0;1;1"   keyTimes="0;0.3;1"
→ 0~0.3: 从起点运动到终点（0→1）
→ 0.3~1.0: 停在终点不动（1→1）
```

效果：圆点在 30% 的时间内跑完全程，然后停在终点等待。

**`<animate>` — 属性动画**

```xml
<animate
  attributeName="opacity"
  dur="4.5s"
  begin="0.0s"
  repeatCount="indefinite"
  values="0;1;1;0;0"
  keyTimes="0;0.03;0.27;0.3;1"/>
```

| 属性 | 含义 |
|------|------|
| `attributeName` | 要动画化的属性名 |
| `values` | 属性值序列（分号分隔） |
| `keyTimes` | 与 values 对应的归一化时间点 |

```
values="0;1;1;0;0"  keyTimes="0;0.03;0.27;0.3;1"
→ 0~0.03: opacity 0→1（淡入）
→ 0.03~0.27: opacity 保持 1（可见）
→ 0.27~0.3: opacity 1→0（淡出）
→ 0.3~1.0: opacity 保持 0（不可见，等待下一轮）
```

**begin 错开多组动画**

```
圆点1 begin="0.0s"   → 第1个出发
圆点2 begin="0.75s"  → 0.75秒后出发
圆点3 begin="1.5s"   → 1.5秒后出发
圆点4 begin="2.25s"  → 2.25秒后出发
圆点5 begin="3.0s"   → 3.0秒后出发
圆点6 begin="3.75s"  → 3.75秒后出发
```

6 个圆点依次出发，在 4.5s 的周期内形成连续流动的效果。

### 练习 8

1. 定义一条 `<path id="line1" d="M50,100 L200,100"/>`，用 `<animateMotion>` 让一个 `<circle>` 沿它运动，`dur="2s" repeatCount="indefinite"`。
2. 加上 `<animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.1;0.8;0.9;1" dur="2s" repeatCount="indefinite"/>`，让圆点淡入淡出。
3. 复制 3 个圆点，`begin` 分别设为 `0s`、`0.5s`、`1.0s`，观察连续流动效果。
4. 挑战：把运动路径改成贝塞尔曲线 `C`，调整 `keyPoints` 和 `keyTimes` 让圆点在中途暂停一下。

---

## 模块 9：响应式与无障碍

> 对应 MDN：[SVG 和 CSS](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/SVG_and_CSS) + [其他 SVG 内容](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Other_content_in_SVG)

### 学习目标

- 掌握 `prefers-color-scheme` 暗色主题
- 掌握 `prefers-reduced-motion` 动画控制
- 理解 `role` / `aria-label` / `<title>` 无障碍实践

### 知识点

**prefers-color-scheme — 暗色主题**

```css
@media (prefers-color-scheme: dark) {
  svg {
    --bg: #0d1117; --panel: #161b22; --line: #30363d; --text: #e6edf3;
    --a: #60a5fa; --b: #2dd4bf; --c: #a78bfa; --ok: #4ade80;
  }
}
```

系统切到暗色模式 → CSS 变量全部切换 → 所有引用变量的元素自动变色。

**prefers-reduced-motion — 关闭动画**

```css
@media (prefers-reduced-motion: reduce) {
  .dot { display: none; }              /* 隐藏运动圆点 */
  .flow, .ok, .scan, .greq, .gres {
    animation: none;                   /* 关闭所有 CSS 动画 */
  }
}
```

尊重用户的「减少动态效果」系统设置——对前庭功能障碍用户友好。

**无障碍属性**

```xml
<svg role="img" aria-label="Requests from the internet pass through Pingap...">
  <title>Requests from the internet pass through Pingap, which routes them by host and path to groups of upstream servers</title>
  ...
</svg>
```

- `role="img"`：告诉屏幕阅读器这是一个图像
- `aria-label`：图像的文字描述
- `<title>`：SVG 内部标题，悬停 tooltip + 屏幕阅读器

### 练习 9

1. 给 SVG 加 `role="img"` 和 `aria-label`，加 `<title>` 子元素。
2. 写 `@media (prefers-color-scheme: dark)` 块，把 `--bg` 和 `--text` 反转。
3. 写 `@media (prefers-reduced-motion: reduce)` 块，把所有 `animation` 设为 `none`，把 `.dot` 设为 `display: none`。
4. 用浏览器开发者工具模拟暗色模式和无障碍设置，验证效果。

---

## 模块 10：综合实战 — 逐行解析 pingap-flow.svg

### 学习目标

- 把前 9 个模块的知识串联起来
- 逐行读懂 `pingap-flow.svg` 的完整结构
- 能够独立修改或扩展这张图

### 文件结构总览

```
pingap-flow.svg
├── <svg> 根元素（viewBox + 命名空间 + 无障碍属性）
├── <title> 可访问性标题
├── <style> CSS 样式表
│   ├── CSS 变量定义（浅色主题默认值）
│   ├── @media (prefers-color-scheme: dark) 暗色变量
│   ├── 类选择器（.bg / .node / .hub / .flow / .dot ...）
│   ├── @keyframes（dash / beat / scan / glow-req / glow-res）
│   └── @media (prefers-reduced-motion: reduce) 关闭动画
├── <rect class="bg"> 背景板
├── <path id="c1/c2/c3"> 三条入站连接线（wire 类）
├── <path id="ua/ub/uc"> 三条出站流动线（flow 类）
├── <circle class="dot"> × 12 个运动圆点
│   ├── <animateMotion> 沿 mpath 运动
│   └── <animate> opacity 淡入淡出
├── <text> 标签文字
├── <rect class="node"> × 3 客户端节点框
├── <rect class="hub"> Pingap 核心框
├── <rect class="row scan"> × 4 功能行（扫描动画）
├── <rect class="pill"> × 3 路由标签药丸
├── <rect class="node"> × 3 上游服务节点框
└── <circle class="ok"> × 6 健康指示灯（心跳动画）
```

### 逐行解析要点

**第 1 行 — 根元素**

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink"
     viewBox="0 0 960 380"
     width="960" height="380"
     role="img"
     aria-label="Requests from the internet...">
```

- `viewBox` 定义 960×380 坐标系
- `xmlns:xlink` 为 `<mpath xlink:href>` 准备
- `role` + `aria-label` 无障碍

**第 6-56 行 — `<style>` CSS 样式表**

这是整个 SVG 的「大脑」：
- 第 8-13 行：CSS 变量定义（浅色主题默认值）
- 第 15-22 行：`@media (prefers-color-scheme: dark)` 暗色变量
- 第 23-43 行：类选择器（形状、文字、线条、动画类）
- 第 44-48 行：`@keyframes` 定义 5 个动画
- 第 49-51 行：动画应用类
- 第 52-55 行：`@media (prefers-reduced-motion: reduce)` 关闭动画

**第 57 行 — 背景板**

```xml
<rect class="bg" x="0.5" y="0.5" width="959" height="379" rx="14"/>
```

`x="0.5"` 偏移 0.5px 是为了 1px 描边不被裁剪（`rx="14"` 圆角）。

**第 58-63 行 — 连接线**

```xml
<path id="c1" class="wire" d="M176,90 C262,90 250,190 330,190"/>
<path id="c2" class="wire" d="M176,190 L330,190"/>
<path id="c3" class="wire" d="M176,290 C262,290 250,190 330,190"/>
```

- `c1`/`c3`：贝塞尔曲线连接（上/下客户端到 Pingap）
- `c2`：直线连接（中间客户端到 Pingap）
- `ua`/`ub`/`uc`：Pingap 到上游的流动线（`flow` 类，有虚线动画）

**第 64-75 行 — 运动圆点（12 个）**

每个圆点结构相同：

```xml
<circle class="dot fa" r="4.5" opacity="0">
  <!-- 沿路径运动 -->
  <animateMotion dur="4.5s" begin="0.0s" repeatCount="indefinite"
                calcMode="linear" keyPoints="0;1;1" keyTimes="0;0.3;1">
    <mpath xlink:href="#c1"/>         <!-- 引用入站路径 -->
  </animateMotion>
  <!-- 淡入淡出 -->
  <animate attributeName="opacity" dur="4.5s" begin="0.0s" repeatCount="indefinite"
           values="0;1;1;0;0" keyTimes="0;0.03;0.27;0.3;1"/>
</circle>
```

12 个圆点的 `begin` 时间依次为 0.0 / 0.75 / 1.5 / 2.25 / 3.0 / 3.75 秒，
分两组（入站 c1/c2/c3 → 出站 ua/ub/uc），形成连续流动。

**第 76-117 行 — 文字与节点**

- `<text class="cap">`：`INTERNET` 大写标签
- `<rect class="node">`：三个客户端节点（Browser / Mobile app / API client）
- `<rect class="hub">`：Pingap 核心框（橙色描边）
- `<rect class="row scan">`：四个功能行（TLS / Routing / Plugins / Load balancing），各带 `animation-delay` 错开扫描
- `<tspan>`：功能行内粗体标题 + 灰色描述
- `<rect class="pill">`：路由匹配标签（药丸形）
- `<rect class="node">`：三个上游服务节点（api / cdn / web）
- `<circle class="ok">`：健康指示灯（绿色，`beat` 动画）

### 综合练习

1. **改颜色**：把 `--a`/`--b`/`--c` 从蓝/青/紫改成红/橙/黄，观察所有引用这些变量的元素变色。
2. **加一条线**：在 Pingap 和上游之间加一条新的 `<path id="c4">` 和对应的 `<path id="ud" class="flow">`，再添加一对运动圆点。
3. **改动画**：把 `dash` 动画的 `stroke-dasharray` 从 `5 7` 改成 `3 10`，观察虚线密度变化。
4. **加暗色专属元素**：在 `@media (prefers-color-scheme: dark)` 中增加一个只在暗色下显示的装饰元素。
5. **无障碍改进**：给每个 `<rect class="node">` 加 `<title>` 子元素，hover 时显示节点名称。

---

## 附录：MDN 教程章节对照

| 课程模块 | MDN 教程章节 | 链接 |
|---------|-------------|------|
| 模块 0 | 引言 | [Introduction](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Introduction) |
| 模块 1 | 坐标定位 | [Positions](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Positions) |
| 模块 2 | 基本形状 | [Basic_shapes](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Basic_shapes) |
| 模块 3 | 路径 | [Paths](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Paths) |
| 模块 4 | 填充和边框 | [Fills_and_strokes](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Fills_and_strokes) |
| 模块 5 | 文本 | [Texts](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Texts) |
| 模块 6 | SVG 和 CSS | [SVG_and_CSS](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/SVG_and_CSS) |
| 模块 7 | SVG 和 CSS（续） | 同上 |
| 模块 8 | SMIL 动画指南 | [SVG_animation_with_SMIL](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Guides/SVG_animation_with_SMIL) |
| 模块 9 | SVG 和 CSS + 其他内容 | [Other_content_in_SVG](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Tutorials/SVG_from_scratch/Other_content_in_SVG) |

> 本课程未覆盖但 `pingap-flow.svg` 未用到的 MDN 章节：渐变、图案、基础变形、剪切和遮罩、滤镜效果、字体、image 元素、SVG 工具。后续可按需补充。
