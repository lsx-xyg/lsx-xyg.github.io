---
title: "PageRef"
---

# PageRef

返回给定菜单项的 `pageRef` 属性。

语法
:   MENUENTRY.PageRef

返回值
:   string

此方法的用例很少。几乎所有情况下，都应改用 [`URL`](https://gohugo.io/methods/menu-entry/url/) 方法。

## 说明

如果你在项目配置中[定义菜单条目](https://gohugo.io/content-management/menus/#define-in-project-configuration)时指定了 `pageRef` 属性，Hugo 在渲染该条目时会查找匹配的页面。

若找到匹配的页面：

- [`URL`](https://gohugo.io/methods/menu-entry/url/) 方法返回页面的相对永久链接
- [`Page`](https://gohugo.io/methods/menu-entry/page/) 方法返回相应的 `Page` 对象
- `Page` 对象上的 [`HasMenuCurrent`](https://gohugo.io/methods/page/hasmenucurrent/) 和 [`IsMenuCurrent`](https://gohugo.io/methods/page/ismenucurrent/) 方法返回预期的值

若未找到匹配的页面：

- [`URL`](https://gohugo.io/methods/menu-entry/url/) 方法：如果设置了条目的 `url` 属性则返回该属性，否则返回空字符串
- [`Page`](https://gohugo.io/methods/menu-entry/page/) 方法返回 `nil`
- `Page` 对象上的 [`HasMenuCurrent`](https://gohugo.io/methods/page/hasmenucurrent/) 和 [`IsMenuCurrent`](https://gohugo.io/methods/page/ismenucurrent/) 方法返回 `false`

## 示例

这个示例是刻意构造的。

考虑这个内容结构：

```
content/
├── products.md
└── _index.md
```

以及这个菜单定义：

hugo.

yaml

toml

json

```
menus:
  main:
  - name: Products
    pageRef: /products
    weight: 10
  - name: Services
    pageRef: /services
    weight: 20
```

```
[menus]
  [[menus.main]]
    name = 'Products'
    pageRef = '/products'
    weight = 10
  [[menus.main]]
    name = 'Services'
    pageRef = '/services'
    weight = 20
```

```
{
   "menus": {
      "main": [
         {
            "name": "Products",
            "pageRef": "/products",
            "weight": 10
         },
         {
            "name": "Services",
            "pageRef": "/services",
            "weight": 20
         }
      ]
   }
}
```

使用这段模板代码：

layouts/\_partials/menu.html

```
<ul>
  {{ range site.Menus.main }}
    <li><a href="{{ .URL }}">{{ .Name }}</a></li>
  {{ end }}
</ul>
```

Hugo 渲染出的 HTML：

```
<ul>
  <li><a href="/products/">Products</a></li>
  <li><a href="">Services</a></li>
</ul>
```

在上面的输出中注意，第二个 `anchor` 元素的 `href` 属性为空，因为 Hugo 找不到 `services` 页面。

使用这段模板代码：

layouts/\_partials/menu.html

```
<ul>
  {{ range site.Menus.main }}
    <li><a href="{{ or .URL .PageRef }}">{{ .Name }}</a></li>
  {{ end }}
</ul>
```

Hugo 渲染出的 HTML：

```
<ul>
  <li><a href="/products/">Products</a></li>
  <li><a href="/services">Services</a></li>
</ul>
```

在上面的输出中注意，Hugo 用项目配置中定义的 `pageRef` 属性填充第二个 `anchor` 元素的 `href` 属性，因为模板代码回退到了 `PageRef` 方法。
