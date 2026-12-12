---
title: "images.Saturation"
weight: 22
---

# images.Saturation

返回一个改变图像饱和度的图像滤镜。

语法
:   images.Saturation AMOUNT

返回值
:   images.filter

## 用法

`images.Saturation` 函数返回一个改变图像饱和度的图像滤镜。

## 参数

`AMOUNT`
:   （`float`）饱和度变化百分比，取值范围为 `[-100, 500]`。`0` 表示无效果。

## 示例

```
{{ $filter := images.Saturation 65 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_c05563a6cc52d6c7.jpg)
