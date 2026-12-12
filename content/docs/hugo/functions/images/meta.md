---
title: "images.Meta"
weight: 15
---

# images.Meta

返回一个把给定元数据写入图像的图像滤镜。

语法
:   images.Meta OPTIONS

返回值
:   images.filter

## 用法

`images.Meta` 函数返回一个把给定元数据写入图像的图像滤镜。Hugo 不会把原图元数据复制到处理后的图像，因此可用本滤镜添加版权和创作者等信息。

Hugo 把元数据作为 [Exif](https://en.wikipedia.org/wiki/Exif) 和 [XMP](https://en.wikipedia.org/wiki/Extensible_Metadata_Platform) 字段写入 AVIF、JPEG、PNG、TIFF 和 WebP 图像。对于其他格式，Hugo 会记录警告，并在不含元数据的情况下发布图像。

如果在同一滤镜链中多次应用本滤镜，Hugo 会合并选项，每个选项的最后一次取值优先生效。

本滤镜不改变 [`Meta`](https://gohugo.io/methods/resource/meta/) 方法的返回值。对处理后的图像调用 `Meta` 方法时，Hugo 返回原图的元数据。

要把原图的日期和 GPS 位置复制过来，请把 `Meta` 方法返回的值传给 `date`、`lat` 和 `long` 选项。只有把项目配置中的 [`fields`](https://gohugo.io/configuration/imaging/#fields) 设置改为包含 GPS 字段，`Meta` 方法才会返回 GPS 位置。否则，`Lat` 和 `Long` 方法返回 `0`，Hugo 也不会写入 GPS 位置。

## 参数

`OPTIONS`
:   （`map`）参见[选项](https://gohugo.io/functions/images/meta/#options)。

## 选项

`images.Meta` 函数接受选项映射。选项名称不区分大小写。所有选项都不是必填项，但如果设置 `lat`，就必须同时设置 `long`，反之亦然。Hugo 不写入空值选项；如果 `lat` 和 `long` 都为 `0`，也不写入 GPS 位置。

`copyright`
:   （`string`）版权声明。

`creator`
:   （`string`）图像创作者姓名。

`date`
:   （`string` 或 `time.Time`）图像创建的日期和时间。字符串必须是可[解析](https://gohugo.io/functions/time/astime/#usage)的日期/时间表示。如果值不包含[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset)，Hugo 会使用项目配置中的 [`timeZone`](https://gohugo.io/configuration/all/#timezone)。

`description`
:   （`string`）图像描述。

`lat`
:   （`float64`）GPS 纬度，以十进制度数表示，介于 -90 和 90 之间。

`long`
:   （`float64`）GPS 经度，以十进制度数表示，介于 -180 和 180 之间。

`title`
:   （`string`）图像标题。Hugo 只把标题写入 XMP 元数据，因为 Exif 元数据没有通用的标题字段。

## 示例

```
{{ $opts := dict
  "copyright" "© 2026 Jane Doe"
  "creator" "Jane Doe"
  "title" "Zion National Park"
}}
{{ $filter := images.Meta $opts }}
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

本示例调整图像大小，复制原图的日期和 GPS 位置，并添加创作者信息：

```
{{ with resources.Get "images/original.jpg" }}
  {{ $opts := dict
    "creator" "Jane Doe"
    "date" .Meta.Date
    "lat" .Meta.Lat
    "long" .Meta.Long
  }}
  {{ $filters := slice
    images.AutoOrient
    (images.Process "resize 600x")
    (images.Meta $opts)
  }}
  {{ with .Filter $filters }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```
