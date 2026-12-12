---
title: "images.Text"
weight: 25
---

# images.Text

返回一个向图像添加文本的图像滤镜。

语法
:   images.Text TEXT [OPTIONS]

返回值
:   images.filter

## 用法

`images.Text` 函数返回一个向图像添加文本的图像滤镜。Hugo 会自动换行使文本适应图像，并在每个换行符处开始新的一行。

## 参数

`TEXT`
:   （`string`）要添加到图像的文本。

`OPTIONS`
:   （`map`）参见[选项](https://gohugo.io/functions/images/text/#options)。

## 选项

`images.Text` 函数接受选项映射。所有选项都不是必填项，但应把 `size` 设置为图像高度的合理百分比。

`alignx`
:   （`string`）文本相对于[水平偏移](https://gohugo.io/functions/images/text/#x)的水平对齐方式，可选值为 `left`、`center` 或 `right`。默认值为 `left`。

`aligny`
:   [v0.147.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.147.0)
:   （`string`）文本相对于[垂直偏移](https://gohugo.io/functions/images/text/#y)的垂直对齐方式，可选值为 `top`、`center` 或 `bottom`。默认值为 `top`。

`color`
:   （`string`）字体颜色，表示为 RGB 或 RGBA [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)，可带或不带前导井号。默认值为 `#ffffff`（白色）。

`font`
:   （`resource.Resource`）字体，可以是[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)或[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。默认值为 [Go Regular](https://go.dev/blog/go-fonts#sans-serif)，一种比例无衬线 TrueType 字体。

`linespacing`
:   （`int`）行间额外空间，单位为像素，会加到每行高度上。要设置与字号成比例的行高，请把 `size` 乘以行高减一。例如，行高为 1.4、`size` 为 `40` 时，把 `linespacing` 设为 `16`。默认值为 `2`。

`size`
:   （`int`）字号，单位为像素。默认值为 `20`。

`x`
:   （`int`）相对于图像左边缘的水平偏移，单位为像素。默认值为 `10`。

`y`
:   （`int`）相对于图像上边缘的垂直偏移，单位为像素。默认值为 `10`。

## 示例

```
{{ $opts := dict
  "color" "#fbfaf5"
  "linespacing" 8
  "size" 40
  "x" 25
  "y" 190
}}
{{ $filter := images.Text "Zion National Park" $opts }}
```

通过 [`images.Filter`](https://gohugo.io/functions/images/filter/) 函数应用滤镜：

```
{{ with resources.Get "images/original.jpg" }}
  {{ with . | images.Filter $filter }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

通过 `Resource` 对象的 [`Filter`](https://gohugo.io/methods/resource/filter/) 方法应用滤镜：

```
{{ with resources.Get "images/original.jpg" }}
  {{ with .Filter $filter }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

这是原图：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_4668ccb5c983a9ac.jpg)

这是处理后的图像：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_e34b87c7f20d2aad.jpg)

使用远程字体，并让文本水平和垂直居中：

```
{{ $text := "Zion National Park" }}
{{ $fontPath := "https://github.com/google/fonts/raw/main/ofl/lato/Lato-Regular.ttf" }}
{{ $imagePath := "images/original.jpg" }}

{{ $font := "" }}
{{ with try (resources.GetRemote $fontPath) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    {{ $font = . }}
  {{ else }}
    {{ errorf "Unable to get resource %s" $fontPath }}
  {{ end }}
{{ end }}

{{ with resources.Get $imagePath }}
  {{ $opts := dict
    "alignx" "center"
    "aligny" "center"
    "color" "#fbfaf5"
    "font" $font
    "linespacing" 8
    "size" 60
    "x" (mul .Width 0.5 | int)
    "y" (mul .Height 0.5 | int)
  }}
  {{ with . | images.Filter (images.Text $text $opts) }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ else }}
  {{ errorf "Unable to get resource %s" $imagePath }}
{{ end }}
```
