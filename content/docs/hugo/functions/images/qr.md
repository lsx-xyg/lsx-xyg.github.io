---
title: "images.QR"
weight: 21
---

# images.QR

返回一个图像资源，其中包含使用指定选项从给定文本编码的二维码。

语法
:   images.QR TEXT [OPTIONS]

返回值
:   images.ImageResource

## 用法

`images.QR` 函数返回一个图像资源，其中包含使用指定选项从给定文本编码的[二维码](https://en.wikipedia.org/wiki/QR_code)。以下因素决定生成图像的大小：

- 数据长度：文本越长，所需图像越大。
- 纠错级别：纠错级别越高，二维码越耐损坏，但通常图像也越大。
- 每个模块的像素数：模块是二维码的最小单元。值越高，图像越大、分辨率越高。

对大多数应用而言，默认选项值已经足够。

缩小二维码会降低设备能够可靠扫描它的最大距离。例如，把 `scale` 设为 `2` 时，每个模块宽 2 像素。这在屏幕显示时可能足够，但按每英寸 600 点打印时很可能会失败：

`2 px/module × 1 inch/600 px × 25.4 mm/1 inch = 0.085 mm/module`

该模块尺寸只有常用推荐最小值 0.170 毫米的一半。如果要打印二维码，请使用默认的 `scale` 值 `4`。

不要使用 Hugo 的图像处理方法来调整二维码大小。当模块占据非整数个像素时，调整大小可能使图像模糊。

> 提示：请在屏幕和打印成品上测试渲染后的二维码。

如果修改颜色，请在高对比度的浅色背景上使用深色前景。某些设备无法扫描低对比度或浅色前景、深色背景的二维码。如果背景透明，请确保图像后面的内容提供足够对比度。

要在内容中插入二维码，请使用 [`qr`](https://gohugo.io/shortcodes/qr/) 短代码。

## 参数

`TEXT`
:   （`string`）要编码的文本。文本为空时构建失败。

`OPTIONS`
:   （`map`）参见[选项](https://gohugo.io/functions/images/qr/#options)。

## 选项

`images.QR` 函数接受选项映射。

`bgColor`
:   [v0.170.1 新增](https://github.com/gohugoio/hugo/releases/tag/v0.170.1)
:   （`string` 或 `images.Color`）背景色，表示为 RGB 或 RGBA [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)，可带或不带前导井号。要透明背景，请把 Alpha 通道设为 `00`，例如 `#ffffff00`。默认值为 `#ffffff`（不透明白色）。

`fgColor`
:   [v0.170.1 新增](https://github.com/gohugoio/hugo/releases/tag/v0.170.1)
:   （`string` 或 `images.Color`）前景色，表示为 RGB 或 RGBA 十六进制颜色，可带或不带前导井号。默认值为 `#000000`（不透明黑色）。

`level`
:   （`string`）编码文本时使用的纠错级别，可选值为 `low`、`medium`、`quartile` 或 `high`。默认值为 `medium`。

    | 纠错级别 | 冗余度 |
    | --- | --- |
    | `low` | 20% |
    | `medium` | 38% |
    | `quartile` | 55% |
    | `high` | 65% |

`scale`
:   （`int`）每个二维码模块对应的图像像素数。必须大于或等于 `2`。默认值为 `4`。

`targetDir`
:   （`string`）Hugo 放置生成图像的 `public` 目录下的子目录。使用斜杠（`/`）分隔路径段。如果子目录不存在，Hugo 会创建。如果为空或省略，Hugo 会把图像放在 `public` 目录根下。

## 示例

不使用选项：

```
{{ $text := "https://gohugo.io" }}
{{ with images.QR $text }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

![](https://gohugo.io/images/qr/qr_92aef32de8a572fc.png)

使用选项：

```
{{ $text := "https://gohugo.io" }}
{{ $opts := dict
  "level" "high"
  "scale" 3
  "targetDir" "images/qr"
}}
{{ with images.QR $text $opts }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

![](https://gohugo.io/images/qr/qr_4768ec410b1139a5.png)

使用藏青色前景和浅蓝色背景：

```
{{ $text := "https://gohugo.io" }}
{{ $opts := dict
  "fgColor" "#000080"
  "bgColor" "#e0f0ff"
  "targetDir" "images/qr"
}}
{{ with images.QR $text $opts }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

![](https://gohugo.io/images/qr/qr_eb731df577842235.png)

编码当前页面的永久链接，并用 CSS 隐藏二维码，除非打印页面：

layouts/page.html

```
{{ with images.QR .Permalink }}
  <img
    src="{{ .RelPermalink }}"
    width="{{ .Width }}"
    height="{{ .Height }}"
    alt="QR code linking to {{ $.Permalink }}"
    class="qr-code"
    loading="lazy"
  >
{{ end }}
```

```
/* Hide QR code by default */
.qr-code {
  display: none;
}

/* Show QR code when printing */
@media print {
  .qr-code {
    display: block;
  }
}
```
