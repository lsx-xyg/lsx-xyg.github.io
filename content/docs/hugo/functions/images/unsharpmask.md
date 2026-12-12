---
title: "images.UnsharpMask"
weight: 26
---

# images.UnsharpMask

返回一个锐化图像的图像滤镜。

语法
:   images.UnsharpMask SIGMA AMOUNT THRESHOLD

返回值
:   images.filter

## 用法

`images.UnsharpMask` 函数返回一个锐化图像的图像滤镜。滤镜把每个像素与图像的模糊副本比较，然后增大两者之间的差异。这会使每条边缘的亮侧更亮、暗侧更暗。

## 参数

`SIGMA`
:   （`float`）要锐化的细节大小，单位为像素。滤镜通过把每个像素与最远三倍该距离的邻近像素混合来创建模糊副本。使用 `1` 这类小值锐化精细细节，使用较大值锐化较宽的边缘。小于或等于 `0` 时无效果。

`AMOUNT`
:   （`float`）锐化强度，表示为每个像素与模糊副本之间差异的倍数。`1` 使差异翻倍，`0` 表示无效果。典型值取值范围为 `[0.5, 1.5]`。

`THRESHOLD`
:   （`float`）滤镜执行锐化所需的最小亮度差，比较对象是像素与模糊副本，取值范围从 `0` 到 `1`。使用大于 `0` 的值可避免在天空等平滑区域锐化噪声。`0` 会锐化每个像素。典型值取值范围为 `[0, 0.05]`。

## 示例

```
{{ $filter := images.UnsharpMask 1 1 0.03 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_f4301a71c870b695.jpg)
