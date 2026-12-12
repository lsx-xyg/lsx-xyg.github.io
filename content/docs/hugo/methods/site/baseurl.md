---
title: "BaseURL"
---

# BaseURL

返回项目配置中定义的 base URL。

语法
:   SITE.BaseURL

返回值
:   string

项目配置：

hugo.

yaml

toml

json

```
baseURL: https://example.org/docs/
```

```
baseURL = 'https://example.org/docs/'
```

```
{
   "baseURL": "https://example.org/docs/"
}
```

Template:

```
{{ site.BaseURL }} → https://example.org/docs/
```

几乎没有正当理由在模板中使用此方法。由于配置不当，它的用法往往很脆弱。

请改用 [`absURL`](/docs/hugo/functions/urls/absurl/)、[`absLangURL`](/docs/hugo/functions/urls/abslangurl/)、[`relURL`](/docs/hugo/functions/urls/relurl/) 或 [`relLangURL`](/docs/hugo/functions/urls/rellangurl/) 函数。
