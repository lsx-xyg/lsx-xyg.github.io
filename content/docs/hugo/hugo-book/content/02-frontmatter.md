---
title: "页面前置元数据"
weight: 2
---

# 页面前置元数据

每个页面都可以使用以下 [front matter](https://gohugo.io/content-management/front-matter/) 参数来控制它在主题中的行为。

**YAML**

`_index.md`

```yaml
---
title: My Page
weight: 10
params:
  bookToC: true
  bookCollapseSection: true
---
```

**TOML**

`_index.md`

```toml
+++
title = 'My Page'
weight = 10
bookToC = true
bookCollapseSection = true
+++
```

**JSON**

`_index.md`

```json
{
  "title": "My Page",
  "weight": 10,
  "bookToC": true,
  "bookCollapseSection": true
}
```

### 导航

这些参数控制页面在侧边栏菜单中的显示方式，在页面 front matter 中设置。

| 参数                    | 默认值     | 说明                         |
| --------------------- | ------- | -------------------------- |
| `weight`              |         | 菜单排序，值越小越靠前。未设置时按字母顺序排序。   |
| `bookHidden`          | `false` | 在侧边栏菜单中隐藏该页面（仍可通过 URL 访问）。 |
| `bookCollapseSection` | `false` | 让章节在侧边栏中可折叠，子章节点击后才显示。     |
| `bookFlatSection`     | `false` | 把子页面显示在同一层级，而非嵌套。          |
| `bookHref`            |         | 用外部 URL 覆盖菜单链接。            |
| `bookIcon`            |         | 在菜单条目旁显示图标。                |

### 内容显示

这些参数控制页面内容的渲染，在页面 front matter 中设置。

| 参数                  | 默认值     | 说明                                      |
| ------------------- | ------- | --------------------------------------- |
| `bookToC`           |         | 显示或隐藏目录，覆盖站点级 `BookToC` 设置。             |
| `bookBreadcrumbs`   |         | 显示或隐藏面包屑，覆盖站点级 `BookBreadcrumbs` 设置。    |
| `bookPageLinks`     |         | 显示或隐藏目录下的关联页面，覆盖站点级 `BookPageLinks` 设置。 |
| `bookComments`      |         | 显示或隐藏评论，覆盖站点级 `BookComments` 设置。        |
| `bookSearchExclude` | `false` | 将该页面排除在搜索索引之外。                          |

文章专属 front matter 见[博客](#博客)。

---
