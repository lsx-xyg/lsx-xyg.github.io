---
title: "Copyright"
---

# Copyright

返回项目配置中定义的版权声明。

语法
:   SITE.Copyright

返回值
:   string

项目配置：

hugo.

yaml

toml

json

```
copyright: © 2023 ABC Widgets, Inc.
```

```
copyright = '© 2023 ABC Widgets, Inc.'
```

```
{
   "copyright": "© 2023 ABC Widgets, Inc."
}
```

Template:

```
{{ site.Copyright }} → © 2023 ABC Widgets, Inc.
```
