---
title: "fmt.Warnidf"
weight: 7
---

# fmt.Warnidf

从模板中记录一条可屏蔽的 WARNING 级别日志。

语法
:   fmt.Warnidf ID FORMAT [INPUT]

返回值
:   string

别名
:   warnidf

## 用法

`fmt.Warnidf` 函数从模板中记录一条可屏蔽的 WARNING 级别日志。函数按 `FORMAT` 格式化 `INPUT`，把结果写入 WARNING 日志。函数返回空字符串。

Go [`fmt`](https://pkg.go.dev/fmt) 包的文档说明了格式串的结构与内容。

与 [`fmt.Warnf`](https://gohugo.io/functions/fmt/warnf/) 函数不同，`fmt.Warnidf` 记录的警告可以被屏蔽：把它的 `ID` 加入项目配置中的 [`ignoreLogs`](https://gohugo.io/configuration/all/#ignorelogs) 数组即可。

## 示例

```
{{ fmt.Warnidf "warning-42" "You should consider fixing this." }}
```

控制台输出如下：

```
WARN  You should consider fixing this.
You can suppress this warning by adding the following to your project configuration:
ignoreLogs = ['warning-42']
```

在项目配置中屏蔽该警告：

hugo.

yaml

toml

json

```
ignoreLogs:
- warning-42
```

```
ignoreLogs = ['warning-42']
```

```
{
   "ignoreLogs": [
      "warning-42"
   ]
}
```
