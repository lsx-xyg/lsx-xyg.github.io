---
title: "images.Sigmoid"
weight: 24
---

# images.Sigmoid

返回一个使用 S 形函数改变图像对比度的图像滤镜。

语法
:   images.Sigmoid MIDPOINT FACTOR

返回值
:   images.filter

## 用法

`images.Sigmoid` 函数返回一个使用 S 形函数改变图像对比度的图像滤镜。这是一种非线性对比度变化，适合照片调整，因为与 [`images.Contrast`](https://gohugo.io/functions/images/contrast/) 函数不同，它会保留高光和阴影细节。

## 参数

`MIDPOINT`
:   （`float`）滤镜改变对比度所围绕的亮度级别，取值范围从 `0`（黑色）到 `1`（白色）。增加对比度时，比该级别暗的色调会变暗，比该级别亮的色调会变亮。`0.5` 把变化集中在中灰，较低值把变化集中在阴影，较高值把变化集中在高光。超出 `[0, 1]` 范围的值按 `0` 或 `1` 处理。

`FACTOR`
:   （`float`）对比度变化量，通常取值范围为 `[-10, 10]`。正值增加对比度，负值降低对比度，`0` 表示无效果。接近 `0` 的值（如 `2` 或 `-2`）产生细微变化，接近 `10` 或 `-10` 的值产生强烈变化。

## 示例

```
{{ $filter := images.Sigmoid 0.6 -4 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_22362fc86ec0be14.jpg)
