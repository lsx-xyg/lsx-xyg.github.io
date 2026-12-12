---
title: "images.Overlay"
weight: 17
---

# images.Overlay

返回一个在给定坐标叠加图像的图像滤镜，坐标相对于左上角。

语法
:   images.Overlay RESOURCE X Y

返回值
:   images.filter

## 用法

`images.Overlay` 函数返回一个在给定坐标叠加图像的图像滤镜。基础图像是应用滤镜的图像，坐标相对于基础图像左上角。滤镜不改变基础图像尺寸，因此会裁掉超出边缘的叠加部分。

## 参数

`RESOURCE`
:   （`resource.Resource`）要叠加的图像，可以是[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)或[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

`X`
:   （`int`）叠加图像左边缘相对于基础图像左边缘的水平偏移，单位为像素。使用负值可让叠加图像的一部分超出左边缘。

`Y`
:   （`int`）叠加图像上边缘相对于基础图像上边缘的垂直偏移，单位为像素。使用负值可让叠加图像的一部分超出上边缘。

## 示例

```
{{ $overlay := "" }}
{{ $path := "images/logo.png" }}
{{ with resources.Get $path }}
  {{ $overlay = . }}
{{ else }}
  {{ errorf "Unable to get resource %q" $path }}
{{ end }}

{{ $filter := images.Overlay $overlay 20 20 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_eeb106278b6a4484.jpg)
