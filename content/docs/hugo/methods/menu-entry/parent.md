---
title: "Parent"
---

# Parent

返回给定菜单项的 `parent` 属性。

语法
:   MENUENTRY.Parent

返回值
:   string

使用这个菜单定义：

hugo.

yaml

toml

json

```
menus:
  main:
  - name: Products
    pageRef: /product
    weight: 10
  - name: Product 1
    pageRef: /products/product-1
    parent: Products
    weight: 1
  - name: Product 2
    pageRef: /products/product-2
    parent: Products
    weight: 2
```

```
[menus]
  [[menus.main]]
    name = 'Products'
    pageRef = '/product'
    weight = 10
  [[menus.main]]
    name = 'Product 1'
    pageRef = '/products/product-1'
    parent = 'Products'
    weight = 1
  [[menus.main]]
    name = 'Product 2'
    pageRef = '/products/product-2'
    parent = 'Products'
    weight = 2
```

```
{
   "menus": {
      "main": [
         {
            "name": "Products",
            "pageRef": "/product",
            "weight": 10
         },
         {
            "name": "Product 1",
            "pageRef": "/products/product-1",
            "parent": "Products",
            "weight": 1
         },
         {
            "name": "Product 2",
            "pageRef": "/products/product-2",
            "parent": "Products",
            "weight": 2
         }
      ]
   }
}
```

此模板渲染嵌套菜单，在每个子条目旁列出 `parent` 属性：

```
<ul>
  {{ range site.Menus.main }}
    <li>
      <a href="{{ .URL }}">{{ .Name }}</a>
      {{ if .HasChildren }}
        <ul>
          {{ range .Children }}
            <li><a href="{{ .URL }}">{{ .Name }}</a> ({{ .Parent }})</li>
          {{ end }}
        </ul>
      {{ end }}
    </li>
  {{ end }}
</ul>
```
