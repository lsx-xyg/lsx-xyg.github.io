---
title: "images.Gamma"
weight: 9
---

# images.Gamma

返回一个对图像执行 Gamma 校正的图像滤镜。

语法
:   images.Gamma GAMMA

返回值
:   images.filter

## 用法

`images.Gamma` 函数返回一个对图像执行 Gamma 校正的图像滤镜。Gamma 校正会提亮或压暗图像的中间调，而不改变纯黑或纯白。若要让所有色调的亮度变化量相同，请改用 [`images.Brightness`](https://gohugo.io/functions/images/brightness/) 函数。

## 参数

`GAMMA`
:   （`float`）Gamma 值，通常取值范围为 `[0.5, 2]`。大于 `1` 时提亮中间调，小于 `1` 时压暗中间调，`1` 表示无效果。小于或等于 `0` 时生成黑色图像。

## 示例

```
{{ $filter := images.Gamma 1.667 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_726de1d9c5ea97a0.jpg)
