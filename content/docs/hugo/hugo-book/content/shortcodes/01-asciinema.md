---
title: "Asciinema"
weight: 1
---

# Asciinema

用 [Asciinema](https://asciinema.org/) 播放器嵌入终端录制。

**语法**

```
&#123;&#123;< asciinema
  cast="recording.cast"
  loop=true
  autoplay=true
  speed=2 >&#125;&#125;
```

`cast` 参数接受页面资源、站点资源或远程 URL。

**参数**

- `cast`：`.cast` 文件的路径，可以是本地资源或远程 URL。

其余所有参数直接传给 Asciinema 播放器。完整选项见 [Asciinema 播放器选项](https://docs.asciinema.org/manual/player/options/)。常用选项：`autoplay`、`loop`、`speed`、`theme`、`cols`、`rows`、`idleTimeLimit`、`preload`。
