---
title: "CodeOwners"
---

# CodeOwners

返回给定页面的代码所有者切片，来源是项目根目录的 CODEOWNERS 文件。

语法
:   PAGE.CodeOwners

返回值
:   []string

GitHub 和 GitLab 支持 CODEOWNERS 文件。该文件指定负责开发和维护软件及文档的用户。此定义可应用于整个仓库、特定目录或单个文件。要了解更多：

- [GitHub CODEOWNERS 文档](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitLab CODEOWNERS 文档](https://docs.gitlab.com/user/project/codeowners/)

在 `Page` 对象上使用 `CodeOwners` 方法确定给定页面的代码所有者。

要使用 `CodeOwners` 方法，你必须启用对本地 Git 仓库的访问：

hugo.

yaml

toml

json

```
enableGitInfo: true
```

```
enableGitInfo = true
```

```
{
   "enableGitInfo": true
}
```

考虑这个项目结构：

```
my-project/
├── content/
│   ├── books/
│   │   └── les-miserables.md
│   └── films/
│       └── the-hunchback-of-notre-dame.md
└── CODEOWNERS
```

以及这个 CODEOWNERS 文件：

```
* @jdoe
/content/books/ @tjones
/content/films/ @mrichards @rsmith
```

下表显示为每个文件返回的代码所有者切片：

| 路径 | 代码所有者 |
| --- | --- |
| `books/les-miserables.md` | `[@tjones]` |
| `films/the-hunchback-of-notre-dame.md` | `[@mrichards @rsmith]` |

为每个内容页面渲染代码所有者：

```
{{ range .CodeOwners }}
  {{ . }}
{{ end }}
```

把此方法与 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 结合使用，可通过查询 Git 提供方的 API 获取姓名和头像。
