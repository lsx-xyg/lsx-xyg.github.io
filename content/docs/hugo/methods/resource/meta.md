---
title: "Meta"
---

# Meta

如果格式支持，返回图像的 Exif、IPTC 和 XMP 元数据。

语法
:   RESOURCE.Meta

返回值
:   meta.MetaInfo

[v0.155.3 新增](https://github.com/gohugoio/hugo/releases/tag/v0.155.3)

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

图像 `Resource` 对象上的 `Meta` 方法返回一个对象，其中包含 [Exif](https://en.wikipedia.org/wiki/Exif)、[IPTC](https://en.wikipedia.org/wiki/IPTC_Information_Interchange_Model) 和 [XMP](https://en.wikipedia.org/wiki/Extensible_Metadata_Platform) 元数据。

虽然 Hugo 把许多文件类型归为图像，但只有某些格式支持元数据提取。支持的格式包括 AVIF、BMP、GIF、HEIC、HEIF、JPEG、PNG、TIFF 和 WebP。

Hugo 不会把原始图像的元数据复制到变换后的图像。当你对变换后的图像调用此方法时，Hugo 返回原始图像的元数据。要把元数据写入变换后的图像，请使用 [`images.Meta`](https://gohugo.io/functions/images/meta/) 图像滤镜。

## 用法

在调用 `Meta` 方法之前，使用 [`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/) 函数验证资源是否支持元数据提取。

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    {{ with .Meta }}
      {{ .Date.Format "2006-01-02" }}
    {{ end }}
  {{ end }}
{{ end }}
```

默认情况下，Hugo 排除 GPS 字段和 XMP 元数据以提高性能并减小缓存大小。使用默认设置时，`Lat` 和 `Long` 方法返回 `0`，`XMP` 方法返回空集合。要包含所有来源的所有字段，请更改项目配置中的 [`fields`](https://gohugo.io/configuration/imaging/#fields) 和 [`sources`](https://gohugo.io/configuration/imaging/#sources) 设置：

hugo.

yaml

toml

json

```
imaging:
  meta:
    fields:
    - '**'
    sources:
    - exif
    - iptc
    - xmp
```

```
[imaging]
  [imaging.meta]
    fields = ['**']
    sources = ['exif', 'iptc', 'xmp']
```

```
{
   "imaging": {
      "meta": {
         "fields": [
            "**"
         ],
         "sources": [
            "exif",
            "iptc",
            "xmp"
         ]
      }
   }
}
```

## 方法

在 `Meta` 对象上使用这些方法。

`Date`
:   (`time.Time`) 返回图像的创建日期/时间。用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数格式化。

`Lat`
:   (`float64`) 从 Exif 元数据返回 GPS 纬度（度），若没有则回退到 XMP 元数据。默认的 `fields` 设置不包含 GPS 字段，因此除非你[更改配置](https://gohugo.io/methods/resource/meta/#usage)，否则此方法返回 `0`。回退到 XMP 元数据还要求 `sources` 设置中包含 `xmp`。

`Long`
:   (`float64`) 从 Exif 元数据返回 GPS 经度（度），若没有则回退到 XMP 元数据。默认的 `fields` 设置不包含 GPS 字段，因此除非你[更改配置](https://gohugo.io/methods/resource/meta/#usage)，否则此方法返回 `0`。回退到 XMP 元数据还要求 `sources` 设置中包含 `xmp`。

`Orientation`
:   (`int`) 返回 Exif `Orientation` 标签的值，为八种可能值之一。

    | 值 | 说明 |
    | --- | --- |
    | `1` | 水平（正常） |
    | `2` | 水平镜像 |
    | `3` | 旋转 180 度 |
    | `4` | 垂直镜像 |
    | `5` | 水平镜像并顺时针旋转 270 度 |
    | `6` | 顺时针旋转 90 度 |
    | `7` | 水平镜像并顺时针旋转 90 度 |
    | `8` | 顺时针旋转 270 度 |

    使用 [`images.AutoOrient`](https://gohugo.io/functions/images/autoorient/) 图像滤镜，根据 Exif 方向标签按需旋转和翻转图像。

`Exif`
:   (`meta.Tags`) 返回此图像可用 Exif 字段的集合。可用性由 [`sources`](https://gohugo.io/configuration/imaging/#sources) 设置决定，具体字段通过 [`fields`](https://gohugo.io/configuration/imaging/#fields) 设置管理，两者都在项目配置中管理。

`IPTC`
:   (`meta.Tags`) 返回此图像可用 IPTC 字段的集合。可用性由 [`sources`](https://gohugo.io/configuration/imaging/#sources) 设置决定，具体字段通过 [`fields`](https://gohugo.io/configuration/imaging/#fields) 设置管理，两者都在项目配置中管理。

`XMP`
:   (`meta.Tags`) 返回此图像可用 XMP 字段的集合。可用性由 [`sources`](https://gohugo.io/configuration/imaging/#sources) 设置决定，具体字段通过 [`fields`](https://gohugo.io/configuration/imaging/#fields) 设置管理，两者都在项目配置中管理。默认的 `sources` 设置不包含 XMP 元数据。

## 示例

此示例列出创建日期、纬度、经度和方向：

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    {{ with .Meta }}
      <pre>
        {{ printf "%-25s %v\n" "Date" .Date }}
        {{ printf "%-25s %v\n" "Latitude" .Lat }}
        {{ printf "%-25s %v\n" "Longitude" .Long }}
        {{ printf "%-25s %v\n" "Orientation" .Orientation }}
      </pre>
    {{ end }}
  {{ end }}
{{ end }}
```

列出可用的 Exif 字段：

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    {{ with .Meta }}
      <pre>
        {{ range $k, $v := .Exif -}}
          {{ printf "%-25s %v\n" $k $v }}
        {{ end }}
      </pre>
    {{ end }}
  {{ end }}
{{ end }}
```

列出可用的 IPTC 字段：

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    {{ with .Meta }}
      <pre>
        {{ range $k, $v := .IPTC -}}
          {{ printf "%-25s %v\n" $k $v }}
        {{ end }}
      </pre>
    {{ end }}
  {{ end }}
{{ end }}
```

列出可用的 XMP 字段：

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    {{ with .Meta }}
      <pre>
        {{ range $k, $v := .XMP -}}
          {{ printf "%-25s %v\n" $k $v }}
        {{ end }}
      </pre>
    {{ end }}
  {{ end }}
{{ end }}
```

一起列出可用的 Exif、IPTC 和 XMP 字段：

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    {{ with .Meta }}
      <pre>
        {{ range $k, $v := merge .Exif .IPTC .XMP -}}
          {{ printf "%-25s %v\n" $k $v }}
        {{ end }}
      </pre>
    {{ end }}
  {{ end }}
{{ end }}
```

列出指定值：

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    {{ with .Meta }}
      <pre>
        {{ with .Exif.ApertureValue }}{{ printf "%-25s %v\n" "ApertureValue" . }}{{ end }}
        {{ with .Exif.BrightnessValue }}{{ printf "%-25s %v\n" "BrightnessValue" . }}{{ end }}

        {{ with .IPTC.Headline }}{{ printf "%-25s %v\n" "Headline" . }}{{ end }}
        {{ with index .IPTC "Province-State" }}{{ printf "%-25s %v\n" "Province-State" . }}{{ end }}

        {{ with .XMP.Creator }}{{ printf "%-25s %v\n" "Creator" . }}{{ end }}
        {{ with .XMP.Subject }}{{ printf "%-25s %v\n" "Subject" . }}{{ end }}
      </pre>
    {{ end }}
  {{ end }}
{{ end }}
```

## 图像操作

使用这些函数确定 Hugo 对给定资源支持哪些操作。虽然 Hugo 把多种文件类型归类为图像资源，但它处理它们或提取元数据的能力因格式而异。

- [`reflect.IsImageResource`](https://gohugo.io/functions/reflect/isimageresource/)：报告给定值是否为代表图像的 Resource 对象（按其媒体类型定义）。
- [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/)：报告给定值是否为代表图像的 Resource 对象，且 Hugo 能从中提取尺寸并执行转换、缩放、裁剪或滤镜等处理。
- [`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/)：报告给定值是否为代表图像的 Resource 对象，且 Hugo 能从中提取尺寸以及（如存在）Exif、IPTC 和 XMP 数据。

下表显示这些函数对各种文件格式返回的值。可用它判断在模板中调用特定方法前需要进行哪些检查。

| 格式 | IsImageResource | IsImageResourceProcessable | IsImageResourceWithMeta |
| --- | --- | --- | --- |
| AVIF | true | true | true |
| BMP | true | true | true |
| GIF | true | true | true |
| HEIC | true | false | true |
| HEIF | true | false | true |
| ICO | true | false | false |
| JPEG | true | true | true |
| PNG | true | true | true |
| SVG | true | false | false |
| TIFF | true | true | true |
| WebP | true | true | true |

这个刻意构造的示例演示如何遍历资源，并使用这些函数为每种图像格式应用适当的处理。

```
{{ range resources.Match "**" }}
  {{ if reflect.IsImageResource . }}
    {{ if reflect.IsImageResourceProcessable . }}
      {{ with .Process "resize 300x webp" }}
        <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
      {{ end }}
    {{ else if reflect.IsImageResourceWithMeta . }}
      <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
    {{ else }}
      <img src="{{ .RelPermalink }}" alt="">
    {{ end }}
  {{ end }}
{{ end }}
```
