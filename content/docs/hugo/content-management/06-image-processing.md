---
title: "图片处理"
weight: 6
---

# 图片处理

转换图片以改变其尺寸、形状和外观。

Hugo 提供在构建过程中转换图片的方法。虽然 Hugo 可以把任何图片格式作为资源管理，但只有[可处理的图片](https://gohugo.io/quick-reference/glossary/#processable-image)才能用下面的方法进行转换。结果会被缓存，以确保后续构建保持快速。

使用 [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/) 函数验证图片是否可被处理。

## 资源

要处理图片，必须把文件捕获为页面资源、全局资源或远程资源。

### 页面资源

*页面资源*是[*页面包*](https://gohugo.io/quick-reference/glossary/#page-bundle)内除索引文件之外的文件，Hugo 不会把它渲染为页面。通过拥有该包的 `Page` 对象上的 `Resources` 方法访问页面资源。

```
content/
└── posts/
    └── post-1/           <-- 页面包
        ├── index.md
        └── sunset.jpg    <-- 页面资源
```

要把图片捕获为页面资源：

```
{{ $image := .Resources.Get "sunset.jpg" }}
```

### 全局资源

*全局资源*是[*统一文件系统*](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `assets` 目录中的文件。

```
assets/
└── images/
    └── sunset.jpg    <-- 全局资源
```

要把图片捕获为全局资源：

```
{{ $image := resources.Get "images/sunset.jpg" }}
```

### 远程资源

*远程资源*是远程服务器上的文件，可通过 HTTP 或 HTTPS 访问。

要把图片捕获为远程资源：

```
{{ $image := resources.GetRemote "https://gohugo.io/img/hugo-logo.png" }}
```

## 渲染

一旦把图片捕获为资源，就可以在模板中用 [`Permalink`](https://gohugo.io/methods/resource/permalink/)、[`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/)、[`Width`](https://gohugo.io/methods/resource/width/) 和 [`Height`](https://gohugo.io/methods/resource/height/) 方法渲染它。

示例 1：如果资源未找到则抛出错误。

```
{{ $image := .Resources.GetMatch "sunset.jpg" }}
<img src="{{ $image.RelPermalink }}" width="{{ $image.Width }}" height="{{ $image.Height }}">
```

示例 2：如果资源未找到则跳过图片渲染。

```
{{ $image := .Resources.GetMatch "sunset.jpg" }}
{{ with $image }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}">
{{ end }}
```

示例 3：如果资源未找到则跳过图片渲染的更简洁方式。

```
{{ with .Resources.GetMatch "sunset.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}">
{{ end }}
```

示例 4：如果访问远程资源出问题则跳过渲染。

```
{{ $url := "https://gohugo.io/img/hugo-logo.png" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ errorf "%s" . }}
  {{ else with .Value }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}">
  {{ else }}
    {{ errorf "Unable to get remote resource %q" $url }}
  {{ end }}
{{ end }}
```

## 图片操作

使用这些函数判断 Hugo 对给定资源支持哪些操作。虽然 Hugo 把多种文件类型归类为图片资源，但它处理它们或提取元数据的能力因格式而异。

- [`reflect.IsImageResource`](https://gohugo.io/functions/reflect/isimageresource/)：报告给定值是否为代表媒体类型所定义图片的 Resource 对象。
- [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/)：报告给定值是否为代表 Hugo 可提取尺寸并执行转换、缩放、裁剪或过滤等处理的图片的 Resource 对象。
- [`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/)：报告给定值是否为代表 Hugo 可提取尺寸以及（如果存在）Exif、IPTC 和 XMP 数据的图片的 Resource 对象。

下表显示这些函数对各种文件格式返回的值。用它来判断在模板中调用特定方法前需要做哪些检查。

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

这个人为构造的例子演示如何遍历资源，并用这些函数对每种图片格式应用适当的处理。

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

## 处理

要转换图片，对图片资源应用处理方法。Hugo 按需生成处理后的图片，缓存结果，并返回一个新的资源对象。

```
{{ with .Resources.Get "sunset.jpg" }}
  {{ with .Resize "400x" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}">
  {{ end }}
{{ end }}
```

根据你的具体转换需求，从下表中选择一个方法查看语法和用法示例：

| 方法 | 描述 |
| --- | --- |
| [`Crop`](https://gohugo.io/methods/resource/crop/) | 返回一个按给定处理规范裁剪的新图片资源。 |
| [`Fill`](https://gohugo.io/methods/resource/fill/) | 返回一个按给定处理规范裁剪并缩放的新图片资源。 |
| [`Filter`](https://gohugo.io/methods/resource/filter/) | 返回一个应用了一个或多个图片过滤器的新图片资源。 |
| [`Fit`](https://gohugo.io/methods/resource/fit/) | 返回一个按给定处理规范缩小以适应的新图片资源。 |
| [`Process`](https://gohugo.io/methods/resource/process/) | 返回一个按给定处理规范处理的新图片资源。 |
| [`Resize`](https://gohugo.io/methods/resource/resize/) | 返回一个按给定处理规范缩放的新图片资源。 |

## 性能

处理大量图片时考虑以下因素。

### 缓存

Hugo 按需处理图片并返回新的资源对象。为确保后续构建保持快速，Hugo 把结果缓存在项目配置[文件缓存](https://gohugo.io/configuration/caches/)部分指定的目录中。

如果你把站点部署到 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台，请遵循[托管指南](https://gohugo.io/host-and-deploy/deployment-methods/#push-to-a-git-repository)中特定于平台的说明，在构建之间持久化图片缓存。这些说明包括在项目配置中设置图片缓存的位置：

```
[caches]
  [caches.images]
    dir = ':cacheDir/images'
```

### 垃圾回收

如果你更改了图片处理方法，或重命名/删除了图片，缓存最终会包含未使用的文件。要删除它们并回收磁盘空间，运行 Hugo 的垃圾回收：

```
hugo build --gc
```

### 资源使用

处理图片所需的时间和内存随图片尺寸增加而增加。例如，`4032x2268` 的图片比 `1920x1080` 的图片需要明显更多的内存和处理时间。

如果你的源图片远大于你打算发布的最大尺寸，可考虑在构建前缩小它们以优化性能。

## 配置

参见[配置图片处理](https://gohugo.io/configuration/imaging/)。
