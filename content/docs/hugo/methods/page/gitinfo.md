---
title: "GitInfo"
---

# GitInfo

返回给定页面的提交元数据。

语法
:   PAGE.GitInfo

返回值
:   \*gitmap.GitInfo

`Page` 对象上的 `GitInfo` 方法提供对 Git 历史中提交元数据的访问，例如作者姓名、提交哈希和提交信息。

Hugo 的 Git 集成性能良好，但对于大型项目可能会增加构建时间。

##  prerequisites

安装 Git，创建一个仓库，并提交你的项目文件。

你还必须允许 Hugo 访问你的仓库，方法是在项目配置中添加：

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

当你把 [`enableGitInfo`](https://gohugo.io/configuration/all/#enablegitinfo) 设为 `true` 时，每个内容页面的最后修改日期会自动成为该文件最后一次提交的 Author Date。

这是可配置的。参见[详情](https://gohugo.io/configuration/front-matter/#dates)。

## 作用域

提交元数据适用于存储在本地仓库中的内容，以及由[模块](https://gohugo.io/quick-reference/glossary/#module)提供的内容。

### 本地内容

Hugo 检索项目本地仓库中跟踪文件的提交元数据。这包括主项目目录中由 Git 管理的所有内容文件。

### 模块内容

[v0.157.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.157.0)

Hugo 还会检索模块所提供内容的提交元数据。这使你能显示作为内容目录挂载的远程仓库的提交数据，例如从多个来源聚合文档时。

在这些情况下，`GitInfo` 方法对模块内容返回 `nil`：

- 该模块通过 `hugo mod vendor` 进行了 vendor 化
- 通过 `go.mod` 中的 `replace` 指令或 [`replacements`](https://gohugo.io/configuration/module/#replacements) 配置参数配置了[模块替换](https://gohugo.io/hugo-modules/use-modules/#replace)

## 方法

在 `GitInfo` 对象上使用这些方法。

`AbbreviatedHash`
:   (`string`) 返回提交哈希的七位缩写形式。

    ```
    {{ with .GitInfo }}
      {{ .AbbreviatedHash }} → aab9ec0
    {{ end }}
    ```

`AuthorDate`
:   (`time.Time`) 返回作者最初创建该提交的日期。

    ```
    {{ with .GitInfo }}
      {{ .AuthorDate.Format "2006-01-02" }} → 2023-10-09
    {{ end }}
    ```

`AuthorEmail`
:   (`string`) 返回作者的电子邮件地址，遵循 [gitmailmap](https://git-scm.com/docs/gitmailmap)。

    ```
    {{ with .GitInfo }}
      {{ .AuthorEmail }} → jsmith@example.org
    {{ end }}
    ```

`AuthorName`
:   (`string`) 返回作者姓名，遵循 [gitmailmap](https://git-scm.com/docs/gitmailmap)。

    ```
    {{ with .GitInfo }}
      {{ .AuthorName }} → John Smith
    {{ end }}
    ```

`CommitDate`
:   (`time.Time`) 返回该提交应用到分支的日期。

    ```
    {{ with .GitInfo }}
      {{ .CommitDate.Format "2006-01-02" }} → 2023-10-09
    {{ end }}
    ```

`Hash`
:   (`string`) 返回完整的 SHA-1 提交哈希。

    ```
    {{ with .GitInfo }}
      {{ .Hash }} → aab9ec0b31ebac916a1468c4c9c305f2bebf78d4
    {{ end }}
    ```

`Subject`
:   (`string`) 返回提交信息的第一行（摘要）。

    ```
    {{ with .GitInfo }}
      {{ .Subject }} → Add tutorials
    {{ end }}
    ```

`Body`
:   (`string`) 返回提交信息的完整内容，不含主题行。

    ```
    {{ with .GitInfo }}
      {{ .Body }} → Two new pages added.
    {{ end }}
    ```

`Ancestors`
:   (`gitmap.GitInfos`) 返回此特定文件的历史提交列表，从最近到最早排序。

    例如，列出最近 5 次提交：

    ```
    {{ with .GitInfo }}
      {{ range .Ancestors | first 5 }}
        {{ .CommitDate.Format "2006-01-02" }}: {{ .Subject }}
      {{ end }}
    {{ end }}
    ```

    要反转顺序：

    ```
    {{ with .GitInfo }}
      {{ range .Ancestors.Reverse | first 5 }}
        {{ .CommitDate.Format "2006-01-02" }}: {{ .Subject }}
      {{ end }}
    {{ end }}
    ```

`Parent`
:   (`*gitmap.GitInfo`) 返回该文件最近的祖先提交（如果有）。

## 最后修改日期

默认情况下，当 `enableGitInfo` 为 `true` 时，`Page` 对象上的 `Lastmod` 方法返回包含该文件的最后一次提交的 Git AuthorDate。

你可以在[项目配置](https://gohugo.io/configuration/front-matter/)中更改此行为。

## 托管注意事项

在 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台上，克隆项目仓库的步骤必须执行深度克隆。如果克隆是浅克隆，给定文件的 Git 信息可能不准确，可能错误地反映仓库最近的提交，而不是实际修改该文件的提交。

虽然某些提供程序默认执行深度克隆，但其他提供程序要求你自行配置深度。

| 托管服务 | 默认克隆深度 | 可配置 |
| --- | --- | --- |
| AWS Amplify | 深度 | 不适用 |
| Cloudflare | 浅层 | 是 [1](#fn:1) |
| DigitalOcean App Platform | 深度 | 不适用 |
| GitHub Pages | 浅层 | 是 [2](#fn:2) |
| GitLab Pages | 浅层 | 是 [3](#fn:3) |
| Netlify | 深度 | 不适用 |
| Render | 浅层 | 是 [1](#fn:1) |
| Vercel | 浅层 | 是 [1](#fn:1) |

---

1. 要在 Cloudflare、Render 或 Vercel 上托管时执行深度克隆，请在仓库克隆之后把这段代码加入构建脚本：

   ```
   if [ "$(git rev-parse --is-shallow-repository)" = "true" ]; then
     git fetch --unshallow
   fi
   ```

   [↩︎](#fnref:1) [↩︎](#fnref1:1) [↩︎](#fnref2:1)
2. 在 GitHub Pages 上托管时执行深度克隆，请在 GitHub Action 的 `checkout` 步骤中设置 `fetch-depth: 0`。 [↩︎](#fnref:2)
3. 在 GitLab Pages 上托管时执行深度克隆，请在工作流文件中把 `GIT_DEPTH` 环境变量设为 `0`。 [↩︎](#fnref:3)
