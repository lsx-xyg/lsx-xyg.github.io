---
title: "Param"
---

# Param

返回指定键的站点参数。

语法
:   SITE.Param KEY

返回值
:   any

`Site` 对象上的 `Param` 方法是一个便捷方法，用于返回项目配置中用户定义参数的值。

hugo.

yaml

toml

json

```
params:
  display_toc: true
```

```
[params]
  display_toc = true
```

```
{
   "params": {
      "display_toc": true
   }
}
```

```
{{ site.Param "display_toc" }} → true
```

上面的写法等价于以下任一种：

```
{{ site.Params.display_toc }}
{{ index site.Params "display_toc" }}
```
