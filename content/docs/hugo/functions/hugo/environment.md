---
title: "hugo.Environment"
weight: 6
---

# hugo.Environment

返回当前运行环境。

语法
:   hugo.Environment

返回值
:   string

## 用法

`hugo.Environment` 函数返回当前运行的[环境](https://gohugo.io/quick-reference/glossary/#environment)。可用 `--environment` 命令行参数或 `HUGO_ENVIRONMENT` 环境变量设置环境；两者都设置时，以命令行参数为准。两者都不设置时，运行 `hugo server` 命令的环境为 `development`，其他情况为 `production`。

下表列出各命令下函数返回的环境：

| 命令 | 环境 |
| --- | --- |
| `hugo build` | `production` |
| `hugo build --environment staging` | `staging` |
| `HUGO_ENVIRONMENT=staging hugo build` | `staging` |
| `HUGO_ENVIRONMENT=staging hugo build --environment production` | `production` |
| `hugo server` | `development` |
| `hugo server --environment staging` | `staging` |

## 示例

```
{{ hugo.Environment }} → production
```
