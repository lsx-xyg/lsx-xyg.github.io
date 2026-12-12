---
title: "fmt.Erroridf"
weight: 2
---

# fmt.Erroridf

从模板中记录一条可屏蔽的 ERROR 级别日志。

语法
:   fmt.Erroridf ID FORMAT [INPUT]

返回值
:   string

别名
:   erroridf

## 用法

`fmt.Erroridf` 函数从模板中记录一条可屏蔽的 ERROR 级别日志。函数按 `FORMAT` 格式化 `INPUT`，把结果写入 ERROR 日志，并让构建失败。函数返回空字符串。

Go [`fmt`](https://pkg.go.dev/fmt) 包的文档说明了格式串的结构与内容。

与 [`fmt.Errorf`](https://gohugo.io/functions/fmt/errorf/) 函数不同，`fmt.Erroridf` 记录的错误可以被屏蔽：把它的 `ID` 加入项目配置中的 [`ignoreLogs`](https://gohugo.io/configuration/all/#ignorelogs) 数组即可。被屏蔽的错误不会记录日志，构建也不会失败。

## 示例

```
{{ fmt.Erroridf "error-42" "You should consider fixing this." }}
```

控制台输出如下：

```
ERROR You should consider fixing this.
You can suppress this error by adding the following to your project configuration:
ignoreLogs = ['error-42']
```

在项目配置中屏蔽该错误：

hugo.

yaml

toml

json

```
ignoreLogs:
- error-42
```

```
ignoreLogs = ['error-42']
```

```
{
   "ignoreLogs": [
      "error-42"
   ]
}
```
