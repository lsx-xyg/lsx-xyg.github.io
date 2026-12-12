---
title: "Post"
---

# Post

返回给定菜单项的 `post` 属性。

语法
:   MENUENTRY.Post

返回值
:   template.HTML

在这份项目配置中，我们启用了 [emoji 短代码](https://gohugo.io/quick-reference/emojis/)的渲染，并在每个菜单条目前（pre）和后（post）添加 emoji 短代码：

hugo.

yaml

toml

json

```
enableEmoji: true
menus:
  main:
  - name: About
    pageRef: /about
    post: ':point_left:'
    pre: ':point_right:'
    weight: 10
  - name: Contact
    pageRef: /contact
    post: ':arrow_left:'
    pre: ':arrow_right:'
    weight: 20
```

```
enableEmoji = true
[menus]
  [[menus.main]]
    name = 'About'
    pageRef = '/about'
    post = ':point_left:'
    pre = ':point_right:'
    weight = 10
  [[menus.main]]
    name = 'Contact'
    pageRef = '/contact'
    post = ':arrow_left:'
    pre = ':arrow_right:'
    weight = 20
```

```
{
   "enableEmoji": true,
   "menus": {
      "main": [
         {
            "name": "About",
            "pageRef": "/about",
            "post": ":point_left:",
            "pre": ":point_right:",
            "weight": 10
         },
         {
            "name": "Contact",
            "pageRef": "/contact",
            "post": ":arrow_left:",
            "pre": ":arrow_right:",
            "weight": 20
         }
      ]
   }
}
```

渲染菜单：

```
<ul>
  {{ range site.Menus.main }}
    <li>
      {{ .Pre | markdownify }}
      <a href="{{ .URL }}">{{ .Name }}</a>
      {{ .Post | markdownify }}
    </li>
  {{ end }}
</ul>
```

在 front matter 中定义的菜单条目的 `pre` 和 `post` 值会进行 HTML 转义，除非 [`allowContent`](https://gohugo.io/configuration/security/) 安全策略允许 `text/html`。在项目配置中定义的菜单条目不会转义。
