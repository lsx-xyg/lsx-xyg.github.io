---
title: "页面 page"
bookCollapseSection: true
---

Hugo 文档



[### Aliases

PAGE.Aliases

返回 front matter 中定义的别名，按当前内容维度解析，形式为站点相对 URL。](https://gohugo.io/methods/page/aliases/)[### AllTranslations

PAGE.AllTranslations

返回给定页面的全部翻译（含当前语言），按语言权重、再按语言名称排序。](https://gohugo.io/methods/page/alltranslations/)[### AlternativeOutputFormats

PAGE.AlternativeOutputFormats

返回 `OutputFormat` 对象切片，不含当前输出格式，每个元素代表该页面启用的一种输出格式。](https://gohugo.io/methods/page/alternativeoutputformats/)[### Ancestors

PAGE.Ancestors

返回 `Page` 对象集合，给定页面的每个上级 section 对应一个对象。](https://gohugo.io/methods/page/ancestors/)[### BundleType

PAGE.BundleType

返回给定页面的包类型；若该页面不是页面包，则返回空字符串。](https://gohugo.io/methods/page/bundletype/)[### CodeOwners

PAGE.CodeOwners

返回给定页面的代码所有者切片，来源是项目根目录的 CODEOWNERS 文件。](https://gohugo.io/methods/page/codeowners/)[### Content

PAGE.Content

返回给定页面渲染后的内容。](https://gohugo.io/methods/page/content/)[### ContentWithoutSummary

PAGE.ContentWithoutSummary

返回给定页面渲染后的内容，但不含内容摘要部分。](https://gohugo.io/methods/page/contentwithoutsummary/)[### CurrentSection

PAGE.CurrentSection

返回给定页面所属 section 的 `Page` 对象。](https://gohugo.io/methods/page/currentsection/)[### Data

PAGE.Data

为每种页面类型返回各自独有的数据对象。](https://gohugo.io/methods/page/data/)[### Date

PAGE.Date

返回给定页面的日期。](https://gohugo.io/methods/page/date/)[### Description

PAGE.Description

返回给定页面在 front matter 中定义的描述。](https://gohugo.io/methods/page/description/)[### Draft

PAGE.Draft

报告给定页面在 front matter 中是否被标记为草稿。](https://gohugo.io/methods/page/draft/)[### Eq

PAGE1.Eq PAGE2

报告两个 Page 对象是否相等。](https://gohugo.io/methods/page/eq/)[### ExpiryDate

PAGE.ExpiryDate

返回给定页面的过期日期。](https://gohugo.io/methods/expirydate/)[### File

PAGE.File

返回给定页面的文件信息；若该页面并非由文件支撑，则返回 nil。](https://gohugo.io/methods/page/file/)[### FirstSection

PAGE.FirstSection

返回给定页面所属最顶层 section 的 `Page` 对象。](https://gohugo.io/methods/page/firstsection/)[### Fragments

PAGE.Fragments

返回给定页面内各个片段（标题锚点）构成的数据结构。](https://gohugo.io/methods/page/fragments/)[### FuzzyWordCount

PAGE.FuzzyWordCount

返回给定页面内容的单词数，向上取整到最接近的 100 的倍数。](https://gohugo.io/methods/page/fuzzywordcount/)[### GetPage

PAGE.GetPage PATH

按给定路径返回 Page 对象。](https://gohugo.io/methods/page/getpage/)[### GetTerms

PAGE.GetTerms TAXONOMY

返回给定页面在指定分类法中定义的术语页面集合，顺序与它们在 front matter 中出现的顺序一致。](https://gohugo.io/methods/page/getterms/)[### GitInfo

PAGE.GitInfo

返回给定页面的提交元数据。](https://gohugo.io/methods/page/gitinfo/)[### HasMenuCurrent

PAGE.HasMenuCurrent MENU MENUENTRY

报告给定 `Page` 对象是否与指定菜单中某个菜单项下的子菜单项所关联的 `Page` 对象匹配。](https://gohugo.io/methods/page/hasmenucurrent/)[### HasShortcode

PAGE.HasShortcode NAME

报告给定页面是否调用了指定短代码。](https://gohugo.io/methods/page/hasshortcode/)[### HeadingsFiltered

PAGE.HeadingsFiltered

返回给定页面每个相关页面的标题切片。](https://gohugo.io/methods/page/headingsfiltered/)[### InSection

PAGE.InSection SECTION

报告给定页面是否位于指定 section 中。](https://gohugo.io/methods/page/insection/)[### IsAncestor

PAGE1.IsAncestor PAGE2

报告 PAGE1 是否为 PAGE2 的上级。](https://gohugo.io/methods/page/isancestor/)[### IsBranch

PAGE.IsBranch

报告给定页面是否为分支页面。](https://gohugo.io/methods/page/isbranch/)[### IsDescendant

PAGE1.IsDescendant PAGE2

报告 PAGE1 是否为 PAGE2 的后代。](https://gohugo.io/methods/page/isdescendant/)[### IsHome

PAGE.IsHome

报告给定页面是否为首页。](https://gohugo.io/methods/page/ishome/)[### IsMenuCurrent

PAGE.IsMenuCurrent MENU MENUENTRY

报告给定 `Page` 对象是否与指定菜单中某个菜单项所关联的 `Page` 对象匹配。](https://gohugo.io/methods/page/ismenucurrent/)[### IsNode

PAGE.IsNode

报告给定页面是否为分支页面。](https://gohugo.io/methods/page/isnode/)[### IsPage

PAGE.IsPage

报告给定页面是否为常规页面。](https://gohugo.io/methods/page/ispage/)[### IsSection

PAGE.IsSection

报告给定页面是否为 section 页面。](https://gohugo.io/methods/page/issection/)[### IsTranslated

PAGE.IsTranslated

报告给定页面是否有一个或多个翻译版本。](https://gohugo.io/methods/page/istranslated/)[### Keywords

PAGE.Keywords

返回 front matter 中定义的关键词切片。](https://gohugo.io/methods/page/keywords/)[### Kind

PAGE.Kind

返回给定页面的类型。](https://gohugo.io/methods/page/kind/)[### Language

PAGE.Language

返回给定页面的 `Language` 对象。](https://gohugo.io/methods/page/language/)[### Lastmod

PAGE.Lastmod

返回给定页面的最后修改日期。](https://gohugo.io/methods/page/lastmod/)[### Layout

PAGE.Layout

返回给定页面在 front matter 中定义的布局。](https://gohugo.io/methods/page/layout/)[### Len

PAGE.Len

返回给定页面渲染后内容的长度，单位为字节。](https://gohugo.io/methods/page/len/)[### LinkTitle

PAGE.LinkTitle

返回给定页面的链接标题。](https://gohugo.io/methods/page/linktitle/)[### Markup

PAGE.Markup [SCOPE]

返回用于渲染给定页面内容的 `Markup` 对象，可指定命名作用域。](https://gohugo.io/methods/page/markup/)[### Next

PAGE.Next

返回站点全部常规页面集合中位于当前页面之后的一页。](https://gohugo.io/methods/page/next/)[### NextInSection

PAGE.NextInSection

返回同一 section 中位于给定页面之后的常规页面。](https://gohugo.io/methods/page/nextinsection/)[### OutputFormats

PAGE.OutputFormats

返回 `OutputFormat` 对象切片，每个元素代表该页面启用的一种输出格式。](https://gohugo.io/methods/page/outputformats/)[### Page

PAGE.Page

返回给定页面的 Page 对象。](https://gohugo.io/methods/page/page/)[### Pages

PAGE.Pages

返回当前 section 内的常规页面集合，以及紧邻下级 section 的 section 页面。](https://gohugo.io/methods/page/pages/)[### Paginate

PAGE.Paginate COLLECTION [N]

返回对给定页面集合分页后得到的分页器。](https://gohugo.io/methods/page/paginate/)[### Paginator

PAGE.Paginator

返回对上下文中收到的常规页面集合分页后得到的分页器。](https://gohugo.io/methods/page/paginator/)[### Param

PAGE.Param KEY

返回指定键的页面参数；若页面未设置，则退回同名站点参数。](https://gohugo.io/methods/page/param/)[### Params

PAGE.Params

返回给定页面 front matter 中定义的自定义参数映射。](https://gohugo.io/methods/page/params/)[### Parent

PAGE.Parent

返回给定页面所属上级 section 的 `Page` 对象。](https://gohugo.io/methods/page/parent/)[### Path

PAGE.Path

返回给定页面的逻辑路径。](https://gohugo.io/methods/page/path/)[### Permalink

PAGE.Permalink

返回给定页面的永久链接。](https://gohugo.io/methods/page/permalink/)[### Plain

PAGE.Plain

返回给定页面渲染后的内容，并去除所有 HTML 标签。](https://gohugo.io/methods/page/plain/)[### PlainWords

PAGE.PlainWords

返回调用 `Plain` 方法后按空白切分得到的单词切片。](https://gohugo.io/methods/page/plainwords/)[### Prev

PAGE.Prev

返回站点全部常规页面集合中位于当前页面之前的一页。](https://gohugo.io/methods/page/prev/)[### PrevInSection

PAGE.PrevInSection

返回同一 section 中位于给定页面之前的常规页面。](https://gohugo.io/methods/page/previnsection/)[### PublishDate

PAGE.PublishDate

返回给定页面的发布日期。](https://gohugo.io/methods/page/publishdate/)[### RawContent

PAGE.RawContent

返回给定页面的原始内容。](https://gohugo.io/methods/page/rawcontent/)[### RawSummary

PAGE.RawSummary

返回给定页面在 front matter 中定义的摘要，不渲染 Markdown。](https://gohugo.io/methods/page/rawsummary/)[### ReadingTime

PAGE.ReadingTime

返回给定页面的预估阅读时间，单位为分钟。](https://gohugo.io/methods/page/readingtime/)[### Ref

PAGE.Ref OPTIONS

返回逻辑路径为给定值的页面的绝对 URL。](https://gohugo.io/methods/page/ref/)[### RegularPages

PAGE.RegularPages

返回当前 section 内的常规页面集合。](https://gohugo.io/methods/page/regularpages/)[### RegularPagesRecursive

PAGE.RegularPagesRecursive

返回当前 section 内的常规页面集合，以及所有下级 section 内的常规页面。](https://gohugo.io/methods/page/regularpagesrecursive/)[### RelPermalink

PAGE.RelPermalink

返回给定页面的相对永久链接。](https://gohugo.io/methods/page/relpermalink/)[### RelRef

PAGE.RelRef OPTIONS

返回逻辑路径为给定值的页面的相对 URL。](https://gohugo.io/methods/page/relref/)[### Render

PAGE.Render VIEW [CONTEXT]

以给定页面为上下文（或传入可选的上下文参数）渲染视图模板并返回结果。](https://gohugo.io/methods/page/render/)[### RenderShortcodes

PAGE.RenderShortcodes

返回给定页面的内容，其中所有短代码都已渲染，同时保留外围标记。](https://gohugo.io/methods/page/rendershortcodes/)[### RenderString

PAGE.RenderString [OPTIONS] MARKUP

把给定的标记文本渲染为 HTML 后返回。](https://gohugo.io/methods/page/renderstring/)[### Resources

PAGE.Resources

返回页面资源的集合。](https://gohugo.io/methods/page/resources/)[### Rotate

PAGE.Rotate DIMENSION

返回一组页面：它们在其他维度上与当前页面取值相同、仅在指定维度上变化（含当前页面），并按该维度的默认排序排列。](https://gohugo.io/methods/page/rotate/)[### Section

PAGE.Section

返回给定页面所在最顶层 section 的名称。](https://gohugo.io/methods/page/section/)[### Sections

PAGE.Sections

返回 section 页面集合，给定页面的每个紧邻下级 section 对应一个页面。](https://gohugo.io/methods/page/sections/)[### Site

PAGE.Site

返回 Site 对象。](https://gohugo.io/methods/page/site/)[### Sitemap

PAGE.Sitemap

返回给定页面在 front matter 中定义的 sitemap 设置；未定义时退回项目配置中的 sitemap 设置。](https://gohugo.io/methods/page/sitemap/)[### Sites

PAGE.Sites

返回所有维度下所有站点的集合。](https://gohugo.io/methods/page/sites/)[### Slug

PAGE.Slug

返回给定页面在 front matter 中定义的 URL slug。](https://gohugo.io/methods/page/slug/)[### Store

PAGE.Store

返回一个持久化数据结构，用于存取和操作键值，作用域为当前页面。](https://gohugo.io/methods/page/store/)[### Summary

PAGE.Summary

返回给定页面的摘要。](https://gohugo.io/methods/page/summary/)[### TableOfContents

PAGE.TableOfContents

返回给定页面的目录。](https://gohugo.io/methods/page/tableofcontents/)[### Title

PAGE.Title

返回给定页面的标题。](https://gohugo.io/methods/page/title/)[### TranslationKey

PAGE.TranslationKey

返回给定页面的翻译键。](https://gohugo.io/methods/page/translationkey/)[### Translations

PAGE.Translations

返回给定页面的全部翻译（不含当前语言），按语言权重、再按语言名称排序。](https://gohugo.io/methods/page/translations/)[### Truncated

PAGE.Truncated

报告内容长度是否超过摘要长度。](https://gohugo.io/methods/page/truncated/)[### Type

PAGE.Type

返回给定页面的内容类型。](https://gohugo.io/methods/page/type/)[### Weight

PAGE.Weight

返回给定页面在 front matter 中定义的权重。](https://gohugo.io/methods/page/weight/)[### WordCount

PAGE.WordCount

返回给定页面内容中的词数。](https://gohugo.io/methods/page/wordcount/)
