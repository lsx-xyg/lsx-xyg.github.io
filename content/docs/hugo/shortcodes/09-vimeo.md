---
title: "Vimeo 短代码"
weight: 9
---

# Vimeo 短代码

使用 `vimeo` 短代码把 Vimeo 视频嵌入到内容中。

## 用法

`vimeo` 短代码嵌入具有给定 ID 的 Vimeo 视频。该 ID 是视频 URL 的最后一段。例如，`https://vimeo.com/19899678` 处视频的 ID 是 `19899678`。

在项目配置中调整该短代码的隐私设置。以下是默认设置：

```yaml
privacy:
  vimeo:
    disable: false
    enableDNT: false
    simple: false
```

```toml
[privacy]
  [privacy.vimeo]
    disable = false
    enableDNT = false
    simple = false
```

```json
{
   "privacy": {
      "vimeo": {
         "disable": false,
         "enableDNT": false,
         "simple": false
      }
   }
}
```

`disable`
:   （`bool`）是否禁用该短代码。默认为 `false`。

`enableDNT`
:   （`bool`）是否阻止 Vimeo 播放器跟踪会话数据和分析数据。默认为 `false`。

`simple`
:   （`bool`）是否启用简单模式。为 `true` 时，Hugo 从 Vimeo 获取视频缩略图，并在上面叠加一个播放按钮。点击缩略图会在新的浏览器标签页中打开 Vimeo 上的视频。默认为 `false`。

要覆盖 Hugo 内嵌的 `vimeo` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/vimeo.html)复制到 `layouts/_shortcodes` 目录下的同名文件。要覆盖简单模式，还需复制[简单模式源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/vimeo_simple.html)。

## 参数

`vimeo` 短代码接受单个位置参数（即视频 ID），或者命名参数。**不要混用**位置参数和命名参数。

`allowFullScreen`
:   **v0.146.0 新增**
:   （`bool`）`iframe` 元素是否可以激活全屏模式。默认为 `true`。

`class`
:   （`string`）包裹用 `div` 元素的 `class` 属性。指定后，会从 `iframe` 元素及其包裹 `div` 元素上移除 `style` 属性。

`id`
:   （`string`）Vimeo 视频的 ID。使用命名参数时必填。

`loading`
:   **v0.146.0 新增**
:   （`string`）`iframe` 元素的 `loading` 属性，取 `eager` 或 `lazy`。

`title`
:   （`string`）`iframe` 元素的 `title` 属性。

## 示例

使用位置参数：

`content/example.md`：

```text
{{</* vimeo 19899678 */>}}
```

你的浏览器会显示为：

（嵌入的 Vimeo 播放器）

使用命名参数：

`content/example.md`：

```text
{{</* vimeo id=19899678 loading=lazy title="A Vimeo video" */>}}
```

你的浏览器会显示为：

（嵌入的 Vimeo 播放器）
