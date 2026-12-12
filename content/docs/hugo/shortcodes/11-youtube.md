---
title: "YouTube 短代码"
weight: 11
---

# YouTube 短代码

使用 `youtube` 短代码把 YouTube 视频嵌入到内容中。

## 用法

`youtube` 短代码嵌入具有给定 ID 的 YouTube 视频。该 ID 是视频 URL 中 `v` 查询参数的值。例如，`https://www.youtube.com/watch?v=0RKpf3rK57I` 处视频的 ID 是 `0RKpf3rK57I`。

在项目配置中调整该短代码的隐私设置。以下是默认设置：

```yaml
privacy:
  youTube:
    disable: false
    privacyEnhanced: false
```

```toml
[privacy]
  [privacy.youTube]
    disable = false
    privacyEnhanced = false
```

```json
{
   "privacy": {
      "youTube": {
         "disable": false,
         "privacyEnhanced": false
      }
   }
}
```

`disable`
:   （`bool`）是否禁用该短代码。默认为 `false`。

`privacyEnhanced`
:   （`bool`）是否阻止 YouTube 在访客播放嵌入视频之前存储关于访客的信息。默认为 `false`。

要覆盖 Hugo 内嵌的 `youtube` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/youtube.html)复制到 `layouts/_shortcodes` 目录下的同名文件。

## 参数

`youtube` 短代码接受单个位置参数（即视频 ID），或者命名参数。**不要混用**位置参数和命名参数。

`allowFullScreen`
:   （`bool`）`iframe` 元素是否可以激活全屏模式。默认为 `true`。

`autoplay`
:   （`bool`）是否自动播放视频。会强制把 `mute` 设为 `true`。默认为 `false`。

`class`
:   （`string`）包裹用 `div` 元素的 `class` 属性。指定后，会从 `iframe` 元素及其包裹 `div` 元素上移除 `style` 属性。

`controls`
:   （`bool`）是否显示视频控件。默认为 `true`。

`end`
:   （`int`）从视频开始计时的秒数，播放器应在此处停止播放。

`id`
:   （`string`）YouTube 视频的 ID。使用命名参数时必填。

`loading`
:   （`string`）`iframe` 元素的 `loading` 属性，取 `eager` 或 `lazy`。默认为 `eager`。

`loop`
:   （`bool`）是否无限循环播放视频。首次播放后会忽略 `start` 和 `end` 参数。默认为 `false`。

`mute`
:   （`bool`）是否静音视频。`autoplay` 为 `true` 时始终为 `true`。默认为 `false`。

`start`
:   （`int`）从视频开始计时的秒数，播放器应在此处开始播放。

`title`
:   （`string`）`iframe` 元素的 `title` 属性。默认为 `YouTube video`。

## 示例

使用位置参数：

`content/example.md`：

```text
{{</* youtube 0RKpf3rK57I */>}}
```

你的浏览器会显示为：

（嵌入的 YouTube 播放器）

使用命名参数：

`content/example.md`：

```text
{{</* youtube id=0RKpf3rK57I start=30 end=60 loading=lazy */>}}
```

你的浏览器会显示为：

（嵌入的 YouTube 播放器）
