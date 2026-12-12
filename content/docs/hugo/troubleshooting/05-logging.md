---
title: "日志"
weight: 5
---

# 日志

启用日志以检查构建项目期间发生的事件。

## 命令行

用 `--logLevel` 命令行标志启用控制台日志。

Hugo 有四个日志级别：

`error`
:   只显示错误消息。

```text
hugo build --logLevel error
```

`warn`
:   显示警告和错误消息。

```text
hugo build --logLevel warn
```

`info`
:   显示信息、警告和错误消息。

```text
hugo build --logLevel info
```

`debug`
:   显示调试、信息、警告和错误消息。

```text
hugo build --logLevel debug
```

如果没有用 `--logLevel` 标志指定日志级别，Hugo 会显示警告和错误消息。

## 模板函数

用这些模板函数把消息记录到控制台，例如数据校验错误或文件缺失。

[`fmt.Errorf`](https://gohugo.io/functions/fmt/errorf/)
:   从模板记录一条 ERROR。

[`fmt.Erroridf`](https://gohugo.io/functions/fmt/erroridf/)
:   从模板记录一条可抑制的 ERROR。

[`fmt.Warnf`](https://gohugo.io/functions/fmt/warnf/)
:   从模板记录一条 WARNING。

[`fmt.Warnidf`](https://gohugo.io/functions/fmt/warnidf/)
:   从模板记录一条可抑制的 WARNING。

## LiveReload

要在浏览器中记录 Hugo 的 LiveReload 请求，请在运行 Hugo 开发服务器时向 URL 添加这个查询字符串：

```text
debug=LR-verbose
```

例如，访问这个 URL：

```text
http://localhost:1313/?debug=LR-verbose
```

然后在浏览器开发者工具的控制台中监视重载请求。请启用开发者工具中的"preserve log"（保留日志）选项。
