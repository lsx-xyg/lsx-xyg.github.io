---
title: "os.Getenv"
weight: 2
---

# os.Getenv

返回给定环境变量的值。

语法
:   os.Getenv VARIABLE

返回值
:   string

别名
:   getenv

## 用法

`os.Getenv` 函数返回给定环境变量的值；如果该环境变量未设置，则返回空字符串。

默认情况下，Hugo 只允许访问 `CI` 环境变量以及任何以 `HUGO_` 开头的环境变量。访问其他环境变量会导致构建失败。

要允许访问其他环境变量，请在[安全配置](https://gohugo.io/configuration/security/)中设置 `getenv`。该设置会替换默认列表，所以要保留默认模式才能继续访问那些环境变量。例如，在允许默认变量的同时再允许访问 `HOME` 和 `USER`：

```
security:
  funcs:
    getenv:
    - ^HUGO_
    - ^CI$
    - ^USER$
    - ^HOME$
```

```
[security]
  [security.funcs]
    getenv = ['^HUGO_', '^CI$', '^USER$', '^HOME$']
```

```
{
   "security": {
      "funcs": {
         "getenv": [
            "^HUGO_",
            "^CI$",
            "^USER$",
            "^HOME$"
         ]
      }
   }
}
```

## 示例

下列示例假设你已按上面的方式允许访问 `HOME` 和 `USER` 环境变量：

```
{{ os.Getenv "HOME" }} → /home/victor
{{ os.Getenv "USER" }} → victor
```

构建项目时设置环境变量：

```
HUGO_MY_VAR1=foo HUGO_MY_VAR2=bar hugo build
```

读取变量值：

```
{{ os.Getenv "HUGO_MY_VAR1" }} → foo
{{ os.Getenv "HUGO_MY_VAR2" }} → bar
```
