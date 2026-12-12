---
title: "Colors"
---

# Colors

用简单的直方图方法返回图像最主要颜色的切片，从最主要到最次要排序。

语法
:   RESOURCE.Colors

返回值
:   []images.Color

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

`Colors` 方法返回[可处理图像](https://gohugo.io/quick-reference/glossary/#processable-image)中最主要颜色的切片，从最主要到最次要排序。

使用 [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/) 函数验证图像是否可处理。

## 用法

此方法很快，但如果你先缩小图像，再从较小的资源中提取颜色，可以进一步提高性能。

### 方法

切片中的每种颜色都是一个对象，提供以下方法：

`ColorHex`
:   (`string`) 返回[十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)值，带井号前缀。

`Luminance`
:   (`float64`) 返回 sRGB 色彩空间中颜色的[相对亮度](https://www.w3.org/TR/WCAG21/#dfn-relative-luminance)，范围为 `[0, 1]`。值 `0` 表示最暗的黑色，`1` 表示最亮的白色。

图像滤镜如 [`images.Dither`](https://gohugo.io/functions/images/dither/)、[`images.Padding`](https://gohugo.io/functions/images/padding/) 和 [`images.Text`](https://gohugo.io/functions/images/text/) 接受十六进制颜色值或 `images.Color` 对象作为参数。Hugo 会把 `images.Color` 对象打印为十六进制颜色值。

### 排序

作为一个刻意构造的示例，创建一个图像主色表格，最主要颜色排在前面，并显示每种主色的相对亮度：

```
{{ with resources.Get "images/a.jpg" }}
  <table>
    <thead>
      <tr>
        <th>Color</th>
        <th>Relative luminance</th>
      </tr>
    </thead>
    <tbody>
      {{ range .Colors }}
        <tr>
          <td>{{ .ColorHex }}</td>
          <td>{{ .Luminance | lang.FormatNumber 4 }}</td>
        </tr>
      {{ end }}
    </tbody>
  </table>
{{ end }}
```

Hugo 渲染结果为：

| ColorHex | 相对亮度 |
| --- | --- |
| `#bebebd` | `0.5145` |
| `#514947` | `0.0697` |
| `#768a9a` | `0.2436` |
| `#647789` | `0.1771` |
| `#90725e` | `0.1877` |
| `#a48974` | `0.2704` |

按主色排序，主色最弱的颜色排在前面：

```
{{ range .Colors | collections.Reverse }}
```

按相对亮度排序，最暗的颜色排在前面：

```
{{ range sort .Colors "Luminance" }}
```

要按相对亮度排序且最亮的颜色在前，可使用以下任一写法：

```
{{ range sort .Colors "Luminance" | collections.Reverse }}
{{ range sort .Colors "Luminance" "desc" }}
```

## 示例

以下示例使用图像的主色来设置页面元素样式。

### 图像边框

用主色为图像添加 5 像素边框：

```
{{ with resources.Get "images/a.jpg" }}
  {{ $mostDominant := index .Colors 0 }}
  {{ $filter := images.Padding 5 $mostDominant }}
  {{ with .Filter $filter }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

用最深的主色为图像添加 5 像素边框：

```
{{ with resources.Get "images/a.jpg" }}
  {{ $darkest := index (sort .Colors "Luminance") 0 }}
  {{ $filter := images.Padding 5 $darkest }}
  {{ with .Filter $filter }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

### 深色背景上的浅色文字

创建一个文本框，其前景色和背景色取自图像最亮和最暗的主色：

```
{{ with resources.Get "images/a.jpg" }}
  {{ $darkest := index (sort .Colors "Luminance") 0 }}
  {{ $lightest := index (sort .Colors "Luminance" "desc") 0 }}
  <div style="background: {{ $darkest }};">
    <div style="color: {{ $lightest }};">
      <p>This is light text on a dark background.</p>
    </div>
  </div>
{{ end }}
```

### WCAG 对比度

在前面的示例中，我们把浅色文字放在深色背景上，但这种颜色组合是否符合 [WCAG](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines) 关于[最低](https://www.w3.org/WAI/WCAG22/quickref/?showtechniques=145#contrast-minimum)或[增强](https://www.w3.org/WAI/WCAG22/quickref/?showtechniques=145#contrast-enhanced)对比度的准则？

WCAG 将[对比度](https://www.w3.org/TR/WCAG21/#dfn-contrast-ratio)定义为：

对比度 = (L1 + 0.05) / (L2 + 0.05)

其中 L1 是最亮颜色的相对亮度，L2 是最暗颜色的相对亮度。

计算对比度以确定 WCAG 一致性：

```
{{ with resources.Get "images/a.jpg" }}
  {{ $lightest := index (sort .Colors "Luminance" "desc") 0 }}
  {{ $darkest := index (sort .Colors "Luminance") 0 }}
  {{ $cr := div
    (add $lightest.Luminance 0.05)
    (add $darkest.Luminance 0.05)
  }}
  {{ if ge $cr 7.5 }}
    {{ printf "The %.2f contrast ratio conforms to WCAG Level AAA." $cr }}
  {{ else if ge $cr 4.5 }}
    {{ printf "The %.2f contrast ratio conforms to WCAG Level AA." $cr }}
  {{ else }}
    {{ printf "The %.2f contrast ratio does not conform to WCAG guidelines." $cr }}
  {{ end }}
{{ end }}
```
