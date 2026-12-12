---
title: "方法索引"
weight: 6
---

# 方法

按对象分组查阅 Hugo 的方法。

*方法* 在[*模板动作*](/docs/hugo/quick-reference/05-glossary/#template-action)中使用，并关联到一个[*对象*](/docs/hugo/quick-reference/05-glossary/#object)：它接受零个或多个[*参数*](/docs/hugo/quick-reference/05-glossary/#argument)，要么返回一个值，要么执行一个动作。例如 `IsHome` 是 `Page` 对象上的方法，当前页面是首页时返回 `true`。

参见：[*函数*](/docs/hugo/quick-reference/05-glossary/#function)。

## 时长（Duration）

在 `time.Duration` 值上使用这些方法。

[`Abs`](/docs/hugo/methods/duration/abs/)
:   返回给定 `time.Duration` 值的绝对值。

[`Hours`](/docs/hugo/methods/duration/hours/)
:   把 `time.Duration` 值表示为浮点小时数返回。

[`Microseconds`](/docs/hugo/methods/duration/microseconds/)
:   把 `time.Duration` 值表示为整数微秒数返回。

[`Milliseconds`](/docs/hugo/methods/duration/milliseconds/)
:   把 `time.Duration` 值表示为整数毫秒数返回。

[`Minutes`](/docs/hugo/methods/duration/minutes/)
:   把 `time.Duration` 值表示为浮点分钟数返回。

[`Nanoseconds`](/docs/hugo/methods/duration/nanoseconds/)
:   把 `time.Duration` 值表示为整数纳秒数返回。

[`Round`](/docs/hugo/methods/duration/round/)
:   返回把 DURATION1 舍入到 DURATION2 最近整数倍的结果。

[`Seconds`](/docs/hugo/methods/duration/seconds/)
:   把 `time.Duration` 值表示为浮点秒数返回。

[`Truncate`](/docs/hugo/methods/duration/truncate/)
:   返回把 DURATION1 朝零方向截断到 DURATION2 整数倍的结果。

## 菜单（Menu）

遍历菜单项时使用这些方法。

[`ByName`](/docs/hugo/methods/menu/byname/)
:   返回给定菜单，其菜单项按名称排序。

[`ByWeight`](/docs/hugo/methods/menu/byweight/)
:   返回给定菜单，其菜单项依次按权重、名称、标识符排序。

[`Limit`](/docs/hugo/methods/menu/limit/)
:   返回给定菜单，只保留前 N 个菜单项。

[`Reverse`](/docs/hugo/methods/menu/reverse/)
:   返回给定菜单，并反转其菜单项的排序。

## 菜单项（Menu entry）

在你的菜单模板中使用这些方法。

[`Children`](/docs/hugo/methods/menu-entry/children/)
:   返回给定菜单项下所有子菜单项的集合（如果有）。

[`HasChildren`](/docs/hugo/methods/menu-entry/haschildren/)
:   报告给定菜单项是否有子菜单项。

[`Identifier`](/docs/hugo/methods/menu-entry/identifier/)
:   返回给定菜单项的 `identifier` 属性。

[`KeyName`](/docs/hugo/methods/menu-entry/keyname/)
:   返回给定菜单项的 `identifier` 属性；若未设置则退回其 `name` 属性。

[`Menu`](/docs/hugo/methods/menu-entry/menu/)
:   返回包含给定菜单项的菜单的标识符。

[`Name`](/docs/hugo/methods/menu-entry/name/)
:   返回给定菜单项的 `name` 属性。

[`Page`](/docs/hugo/methods/menu-entry/page/)
:   返回与给定菜单项关联的 `Page` 对象。

[`PageRef`](/docs/hugo/methods/menu-entry/pageref/)
:   返回给定菜单项的 `pageRef` 属性。

[`Params`](/docs/hugo/methods/menu-entry/params/)
:   返回给定菜单项的 `params` 属性。

[`Parent`](/docs/hugo/methods/menu-entry/parent/)
:   返回给定菜单项的 `parent` 属性。

[`Post`](/docs/hugo/methods/menu-entry/post/)
:   返回给定菜单项的 `post` 属性。

[`Pre`](/docs/hugo/methods/menu-entry/pre/)
:   返回给定菜单项的 `pre` 属性。

[`Title`](/docs/hugo/methods/menu-entry/title/)
:   返回给定菜单项的 `title` 属性。

[`URL`](/docs/hugo/methods/menu-entry/url/)
:   返回与给定菜单项关联页面的相对永久链接，没有则返回其 `url` 属性。

[`Weight`](/docs/hugo/methods/menu-entry/weight/)
:   返回给定菜单项的 `weight` 属性。

## 输出格式（Output format）

在 `OutputFormat` 对象上使用这些方法。

[`MediaType`](/docs/hugo/methods/output-format/mediatype/)
:   返回给定输出格式的媒体类型。

[`Name`](/docs/hugo/methods/output-format/name/)
:   返回给定输出格式的标识符。

[`Permalink`](/docs/hugo/methods/output-format/permalink/)
:   返回由当前输出格式所生成页面的永久链接。

[`Rel`](/docs/hugo/methods/output-format/rel/)
:   返回给定输出格式的 `rel` 值，可能是默认值，也可能取自你的项目配置。

[`RelPermalink`](/docs/hugo/methods/output-format/relpermalink/)
:   返回由当前输出格式所生成页面的相对永久链接。

## 页面（Page）

在 `Page` 对象上使用这些方法。

[`Aliases`](/docs/hugo/methods/page/aliases/)
:   返回 front matter 中定义的别名，按当前内容维度解析，形式为站点相对 URL。

[`AllTranslations`](/docs/hugo/methods/page/alltranslations/)
:   返回给定页面的全部翻译（含当前语言），按语言权重、再按语言名称排序。

[`AlternativeOutputFormats`](/docs/hugo/methods/page/alternativeoutputformats/)
:   返回 `OutputFormat` 对象切片，不含当前输出格式，每个元素代表该页面启用的一种输出格式。

[`Ancestors`](/docs/hugo/methods/page/ancestors/)
:   返回 `Page` 对象集合，给定页面的每个上级 section 对应一个对象。

[`BundleType`](/docs/hugo/methods/page/bundletype/)
:   返回给定页面的包类型；若该页面不是页面包，则返回空字符串。

[`CodeOwners`](/docs/hugo/methods/page/codeowners/)
:   返回给定页面的代码所有者切片，来源是项目根目录的 CODEOWNERS 文件。

[`Content`](/docs/hugo/methods/page/content/)
:   返回给定页面渲染后的内容。

[`ContentWithoutSummary`](/docs/hugo/methods/page/contentwithoutsummary/)
:   返回给定页面渲染后的内容，但不含内容摘要部分。

[`CurrentSection`](/docs/hugo/methods/page/currentsection/)
:   返回给定页面所属 section 的 `Page` 对象。

[`Data`](/docs/hugo/methods/page/data/)
:   按页面类型返回各自独有的数据对象。

[`Date`](/docs/hugo/methods/page/date/)
:   返回给定页面的日期。

[`Description`](/docs/hugo/methods/page/description/)
:   返回给定页面在 front matter 中定义的描述。

[`Draft`](/docs/hugo/methods/page/draft/)
:   报告给定页面在 front matter 中是否被标记为草稿。

[`Eq`](/docs/hugo/methods/page/eq/)
:   报告两个 `Page` 对象是否相等。

[`ExpiryDate`](/docs/hugo/methods/page/expirydate/)
:   返回给定页面的过期日期。

[`File`](/docs/hugo/methods/page/file/)
:   返回给定页面的文件信息；若该页面并非由文件支撑，则返回 nil。

[`FirstSection`](/docs/hugo/methods/page/firstsection/)
:   返回给定页面所属最顶层 section 的 `Page` 对象。

[`Fragments`](/docs/hugo/methods/page/fragments/)
:   返回给定页面内各个片段（标题锚点）构成的数据结构。

[`FuzzyWordCount`](/docs/hugo/methods/page/fuzzywordcount/)
:   返回给定页面内容的单词数，向上取整到最接近的 100 的倍数。

[`GetPage`](/docs/hugo/methods/page/getpage/)
:   按给定路径返回 `Page` 对象。

[`GetTerms`](/docs/hugo/methods/page/getterms/)
:   返回给定页面在指定分类法中定义的术语页面集合，顺序与它们在 front matter 中出现的顺序一致。

[`GitInfo`](/docs/hugo/methods/page/gitinfo/)
:   返回给定页面的提交元数据。

[`HasMenuCurrent`](/docs/hugo/methods/page/hasmenucurrent/)
:   报告给定 `Page` 对象是否与指定菜单中某个菜单项下的子菜单项所关联的 `Page` 对象匹配。

[`HasShortcode`](/docs/hugo/methods/page/hasshortcode/)
:   报告给定页面是否调用了指定短代码。

[`HeadingsFiltered`](/docs/hugo/methods/page/headingsfiltered/)
:   返回给定页面每个相关页面的标题切片。

[`InSection`](/docs/hugo/methods/page/insection/)
:   报告给定页面是否位于指定 section 中。

[`IsAncestor`](/docs/hugo/methods/page/isancestor/)
:   报告 PAGE1 是否为 PAGE2 的上级。

[`IsBranch`](/docs/hugo/methods/page/isbranch/)
:   报告给定页面是否为分支（branch）页面。

[`IsDescendant`](/docs/hugo/methods/page/isdescendant/)
:   报告 PAGE1 是否为 PAGE2 的后代。

[`IsHome`](/docs/hugo/methods/page/ishome/)
:   报告给定页面是否为首页。

[`IsMenuCurrent`](/docs/hugo/methods/page/ismenucurrent/)
:   报告给定 `Page` 对象是否与指定菜单中某个菜单项所关联的 `Page` 对象匹配。

[`IsNode`](/docs/hugo/methods/page/isnode/)
:   报告给定页面是否为分支（branch）页面。

[`IsPage`](/docs/hugo/methods/page/ispage/)
:   报告给定页面是否为常规页面。

[`IsSection`](/docs/hugo/methods/page/issection/)
:   报告给定页面是否为 section 页面。

[`IsTranslated`](/docs/hugo/methods/page/istranslated/)
:   报告给定页面是否有一个或多个翻译版本。

[`Keywords`](/docs/hugo/methods/page/keywords/)
:   返回 front matter 中定义的关键词切片。

[`Kind`](/docs/hugo/methods/page/kind/)
:   返回给定页面的类型（kind）。

[`Language`](/docs/hugo/methods/page/language/)
:   返回给定页面的 `Language` 对象。

[`Lastmod`](/docs/hugo/methods/page/lastmod/)
:   返回给定页面的最后修改日期。

[`Layout`](/docs/hugo/methods/page/layout/)
:   返回给定页面在 front matter 中定义的布局。

[`Len`](/docs/hugo/methods/page/len/)
:   返回给定页面渲染后内容的长度，单位为字节。

[`LinkTitle`](/docs/hugo/methods/page/linktitle/)
:   返回给定页面的链接标题。

[`Markup`](/docs/hugo/methods/page/markup/)
:   返回用于渲染给定页面内容的 `Markup` 对象，可指定命名作用域。

[`Next`](/docs/hugo/methods/page/next/)
:   返回站点全部常规页面集合中位于当前页面之后的一页。

[`NextInSection`](/docs/hugo/methods/page/nextinsection/)
:   返回同一 section 中位于给定页面之后的常规页面。

[`OutputFormats`](/docs/hugo/methods/page/outputformats/)
:   返回 `OutputFormat` 对象切片，每个元素代表该页面启用的一种输出格式。

[`Page`](/docs/hugo/methods/page/page/)
:   返回给定页面的 `Page` 对象。

[`Pages`](/docs/hugo/methods/page/pages/)
:   返回当前 section 内的常规页面集合，以及紧邻下级 section 的 section 页面。

[`Paginate`](/docs/hugo/methods/page/paginate/)
:   返回对给定页面集合分页后得到的分页器。

[`Paginator`](/docs/hugo/methods/page/paginator/)
:   返回对上下文中收到的常规页面集合分页后得到的分页器。

[`Param`](/docs/hugo/methods/page/param/)
:   返回指定键的页面参数；若页面未设置，则退回同名站点参数。

[`Params`](/docs/hugo/methods/page/params/)
:   返回给定页面 front matter 中定义的自定义参数映射。

[`Parent`](/docs/hugo/methods/page/parent/)
:   返回给定页面所属上级 section 的 `Page` 对象。

[`Path`](/docs/hugo/methods/page/path/)
:   返回给定页面的逻辑路径。

[`Permalink`](/docs/hugo/methods/page/permalink/)
:   返回给定页面的永久链接。

[`Plain`](/docs/hugo/methods/page/plain/)
:   返回给定页面渲染后的内容，并去除所有 HTML 标签。

[`PlainWords`](/docs/hugo/methods/page/plainwords/)
:   返回调用 `Plain` 方法后按空白切分得到的单词切片。

[`Prev`](/docs/hugo/methods/page/prev/)
:   返回站点全部常规页面集合中位于当前页面之前的一页。

[`PrevInSection`](/docs/hugo/methods/page/previnsection/)
:   返回同一 section 中位于给定页面之前的常规页面。

[`PublishDate`](/docs/hugo/methods/page/publishdate/)
:   返回给定页面的发布日期。

[`RawContent`](/docs/hugo/methods/page/rawcontent/)
:   返回给定页面的原始内容。

[`RawSummary`](/docs/hugo/methods/page/rawsummary/)
:   返回给定页面在 front matter 中定义的摘要，不渲染 Markdown。

[`ReadingTime`](/docs/hugo/methods/page/readingtime/)
:   返回给定页面的预估阅读时间，单位为分钟。

[`Ref`](/docs/hugo/methods/page/ref/)
:   返回逻辑路径为给定值的页面的绝对 URL。

[`RegularPages`](/docs/hugo/methods/page/regularpages/)
:   返回当前 section 内的常规页面集合。

[`RegularPagesRecursive`](/docs/hugo/methods/page/regularpagesrecursive/)
:   返回当前 section 内的常规页面集合，以及所有下级 section 内的常规页面。

[`RelPermalink`](/docs/hugo/methods/page/relpermalink/)
:   返回给定页面的相对永久链接。

[`RelRef`](/docs/hugo/methods/page/relref/)
:   返回逻辑路径为给定值的页面的相对 URL。

[`Render`](/docs/hugo/methods/page/render/)
:   以给定页面为上下文（或传入可选的上下文参数）渲染视图模板并返回结果。

[`RenderShortcodes`](/docs/hugo/methods/page/rendershortcodes/)
:   返回给定页面的内容，其中所有短代码都已渲染，同时保留外围标记。

[`RenderString`](/docs/hugo/methods/page/renderstring/)
:   把给定的标记文本渲染为 HTML 后返回。

[`Resources`](/docs/hugo/methods/page/resources/)
:   返回页面资源集合。

[`Rotate`](/docs/hugo/methods/page/rotate/)
:   返回一组页面：它们在其他维度上与当前页面取值相同、仅在指定维度上变化（含当前页面），并按该维度的默认排序排列。

[`Section`](/docs/hugo/methods/page/section/)
:   返回给定页面所在最顶层 section 的名称。

[`Sections`](/docs/hugo/methods/page/sections/)
:   返回 section 页面集合，给定页面的每个紧邻下级 section 对应一个页面。

[`Site`](/docs/hugo/methods/page/site/)
:   返回 `Site` 对象。

[`Sitemap`](/docs/hugo/methods/page/sitemap/)
:   返回给定页面在 front matter 中定义的 sitemap 设置；未定义时退回项目配置中的 sitemap 设置。

[`Sites`](/docs/hugo/methods/page/sites/)
:   返回所有维度下所有站点的集合。

[`Slug`](/docs/hugo/methods/page/slug/)
:   返回给定页面在 front matter 中定义的 URL slug。

[`Store`](/docs/hugo/methods/page/store/)
:   返回一个持久化数据结构，用于存取和操作键值，作用域为当前页面。

[`Summary`](/docs/hugo/methods/page/summary/)
:   返回给定页面的摘要。

[`TableOfContents`](/docs/hugo/methods/page/tableofcontents/)
:   返回给定页面的目录。

[`Title`](/docs/hugo/methods/page/title/)
:   返回给定页面的标题。

[`TranslationKey`](/docs/hugo/methods/page/translationkey/)
:   返回给定页面的翻译键。

[`Translations`](/docs/hugo/methods/page/translations/)
:   返回给定页面的全部翻译（不含当前语言），按语言权重、再按语言名称排序。

[`Truncated`](/docs/hugo/methods/page/truncated/)
:   报告内容长度是否超过摘要长度。

[`Type`](/docs/hugo/methods/page/type/)
:   返回给定页面的内容类型。

[`Weight`](/docs/hugo/methods/page/weight/)
:   返回给定页面在 front matter 中定义的权重。

[`WordCount`](/docs/hugo/methods/page/wordcount/)
:   返回给定页面内容的单词数。

## 分页器（Pager）

为分页列表页构建导航时，在 `Pager` 对象上使用这些方法。

[`First`](/docs/hugo/methods/pager/first/)
:   返回分页器集合中的第一个分页器。

[`HasNext`](/docs/hugo/methods/pager/hasnext/)
:   报告当前分页器之后是否还有分页器。

[`HasPrev`](/docs/hugo/methods/pager/hasprev/)
:   报告当前分页器之前是否还有分页器。

[`Last`](/docs/hugo/methods/pager/last/)
:   返回分页器集合中的最后一个分页器。

[`Next`](/docs/hugo/methods/pager/next/)
:   返回分页器集合中的下一个分页器。

[`NumberOfElements`](/docs/hugo/methods/pager/numberofelements/)
:   返回当前分页器中的页面数。

[`PageGroups`](/docs/hugo/methods/pager/pagegroups/)
:   返回当前分页器中的页面分组。

[`PageNumber`](/docs/hugo/methods/pager/pagenumber/)
:   返回当前分页器在分页器集合中的序号。

[`Pagers`](/docs/hugo/methods/pager/pagers/)
:   返回分页器集合。

[`PagerSize`](/docs/hugo/methods/pager/pagersize/)
:   返回每个分页器容纳的页面数。

[`Pages`](/docs/hugo/methods/pager/pages/)
:   返回当前分页器中的页面。

[`Prev`](/docs/hugo/methods/pager/prev/)
:   返回分页器集合中的上一个分页器。

[`TotalNumberOfElements`](/docs/hugo/methods/pager/totalnumberofelements/)
:   返回分页器集合中的页面总数。

[`TotalPages`](/docs/hugo/methods/pager/totalpages/)
:   返回分页器集合中的分页器总数。

[`URL`](/docs/hugo/methods/pager/url/)
:   返回当前分页器相对于站点根目录的 URL。

## 页面集合（Pages）

在 `Page` 对象集合上使用这些方法。

[`ByDate`](/docs/hugo/methods/pages/bydate/)
:   返回按日期升序排序的给定页面集合。

[`ByExpiryDate`](/docs/hugo/methods/pages/byexpirydate/)
:   返回按过期日期升序排序的给定页面集合。

[`ByLanguage`](/docs/hugo/methods/pages/bylanguage/)
:   返回按语言排序的给定页面集合。

[`ByLastmod`](/docs/hugo/methods/pages/bylastmod/)
:   返回按最后修改日期升序排序的给定页面集合。

[`ByLength`](/docs/hugo/methods/pages/bylength/)
:   返回按内容长度升序排序的给定页面集合。

[`ByLinkTitle`](/docs/hugo/methods/pages/bylinktitle/)
:   返回按链接标题升序排序的给定页面集合；未定义链接标题时退回标题。

[`ByParam`](/docs/hugo/methods/pages/byparam/)
:   返回按指定参数升序排序的给定页面集合。

[`ByPublishDate`](/docs/hugo/methods/pages/bypublishdate/)
:   返回按发布日期升序排序的给定页面集合。

[`ByTitle`](/docs/hugo/methods/pages/bytitle/)
:   返回按标题升序排序的给定页面集合。

[`ByWeight`](/docs/hugo/methods/pages/byweight/)
:   返回按权重升序排序的给定页面集合。

[`GroupBy`](/docs/hugo/methods/pages/groupby/)
:   返回按指定字段分组、分组内升序排列的给定页面集合。

[`GroupByDate`](/docs/hugo/methods/pages/groupbydate/)
:   返回按日期分组、分组内降序排列的给定页面集合。

[`GroupByExpiryDate`](/docs/hugo/methods/pages/groupbyexpirydate/)
:   返回按过期日期分组、分组内降序排列的给定页面集合。

[`GroupByLastmod`](/docs/hugo/methods/pages/groupbylastmod/)
:   返回按最后修改日期分组、分组内降序排列的给定页面集合。

[`GroupByParam`](/docs/hugo/methods/pages/groupbyparam/)
:   返回按指定参数分组、分组内升序排列的给定页面集合。

[`GroupByParamDate`](/docs/hugo/methods/pages/groupbyparamdate/)
:   返回按指定的日期参数分组、分组内降序排列的给定页面集合。

[`GroupByPublishDate`](/docs/hugo/methods/pages/groupbypublishdate/)
:   返回按发布日期分组、分组内降序排列的给定页面集合。

[`IndexOf`](/docs/hugo/methods/pages/indexof/)
:   返回给定页面在给定页面集合中的下标，从 0 开始。

[`Len`](/docs/hugo/methods/pages/len/)
:   返回给定页面集合中的页面数。

[`Limit`](/docs/hugo/methods/pages/limit/)
:   返回给定页面集合中的前 N 个页面。

[`Next`](/docs/hugo/methods/pages/next/)
:   返回页面集合中位于给定页面之后的一页。

[`Prev`](/docs/hugo/methods/pages/prev/)
:   返回页面集合中位于给定页面之前的一页。

[`Related`](/docs/hugo/methods/pages/related/)
:   返回与给定页面相关的页面集合。

[`Reverse`](/docs/hugo/methods/pages/reverse/)
:   返回逆序排列的给定页面集合。

## 资源（Resource）

在全局、页面或远程 `Resource` 对象上使用这些方法。

[`Colors`](/docs/hugo/methods/resource/colors/)
:   返回图片最主要的若干颜色，按占比从高到低排列，采用简单的直方图法。

[`Content`](/docs/hugo/methods/resource/content/)
:   返回给定资源的内容。

[`Crop`](/docs/hugo/methods/resource/crop/)
:   按给定处理规格裁剪图片，返回新的图片资源。

[`Data`](/docs/hugo/methods/resource/data/)
:   返回 `resources.GetRemote`、`css.Build` 与 `js.Build` 所生成资源的补充信息。

[`Exif`](/docs/hugo/methods/resource/exif/)
:   返回包含所支持图片格式 Exif 元数据的对象。

[`Fill`](/docs/hugo/methods/resource/fill/)
:   按给定处理规格裁剪并缩放图片，返回新的图片资源。

[`Filter`](/docs/hugo/methods/resource/filter/)
:   返回应用了一个或多个图片滤镜的新图片资源。

[`Fit`](/docs/hugo/methods/resource/fit/)
:   按给定处理规格把图片缩小到恰好容纳，返回新的图片资源。

[`FrameCount`](/docs/hugo/methods/resource/framecount/)
:   返回给定图片资源的帧数。

[`Height`](/docs/hugo/methods/resource/height/)
:   返回给定图片资源的高度。

[`MediaType`](/docs/hugo/methods/resource/mediatype/)
:   返回给定资源的媒体类型对象。

[`Meta`](/docs/hugo/methods/resource/meta/)
:   返回图片的 Exif、IPTC 与 XMP 元数据，前提是该格式支持。

[`Name`](/docs/hugo/methods/resource/name/)
:   返回给定资源的名称（可能来自 front matter）；未定义时退回其文件路径。

[`Params`](/docs/hugo/methods/resource/params/)
:   返回 front matter 中定义的资源参数映射。

[`Permalink`](/docs/hugo/methods/resource/permalink/)
:   返回给定资源的永久链接，并在过程中发布该资源。

[`Process`](/docs/hugo/methods/resource/process/)
:   按给定处理规格处理图片，返回新的图片资源。

[`Publish`](/docs/hugo/methods/resource/publish/)
:   发布给定资源。

[`RelPermalink`](/docs/hugo/methods/resource/relpermalink/)
:   返回给定资源的相对永久链接，并在过程中发布该资源。

[`Resize`](/docs/hugo/methods/resource/resize/)
:   按给定处理规格缩放图片，返回新的图片资源。

[`ResourceType`](/docs/hugo/methods/resource/resourcetype/)
:   返回给定资源媒体类型的主要类型。

[`Title`](/docs/hugo/methods/resource/title/)
:   返回给定资源的标题（可能来自 front matter）；未定义时按资源类型退回相对路径或经过哈希的文件名。

[`Width`](/docs/hugo/methods/resource/width/)
:   返回给定图片资源的宽度。

## 短代码（Shortcode）

在你的短代码模板中使用这些方法。

[`Get`](/docs/hugo/methods/shortcode/get/)
:   返回指定参数的值。

[`Inner`](/docs/hugo/methods/shortcode/inner/)
:   返回短代码开始标签与结束标签之间的内容，仅当调用时使用了结束标签才有效。

[`InnerDeindent`](/docs/hugo/methods/shortcode/innerdeindent/)
:   返回短代码开始标签与结束标签之间的内容并去除缩进，仅当调用时使用了结束标签才有效。

[`IsNamedParams`](/docs/hugo/methods/shortcode/isnamedparams/)
:   报告短代码调用是否使用命名参数。

[`Name`](/docs/hugo/methods/shortcode/name/)
:   返回短代码文件名，不含扩展名。

[`Ordinal`](/docs/hugo/methods/shortcode/ordinal/)
:   返回短代码相对于其父级的序号，从 0 开始。

[`Page`](/docs/hugo/methods/shortcode/page/)
:   返回调用该短代码的 `Page` 对象。

[`Params`](/docs/hugo/methods/shortcode/params/)
:   返回短代码参数的集合。

[`Parent`](/docs/hugo/methods/shortcode/parent/)
:   在嵌套短代码中返回父短代码的上下文。

[`Position`](/docs/hugo/methods/shortcode/position/)
:   返回调用该短代码的文件名与位置。

[`Ref`](/docs/hugo/methods/shortcode/ref/)
:   返回逻辑路径为给定值的页面的绝对 URL。

[`RelRef`](/docs/hugo/methods/shortcode/relref/)
:   返回逻辑路径为给定值的页面的相对 URL。

[`Site`](/docs/hugo/methods/shortcode/site/)
:   返回 `Site` 对象。

[`Store`](/docs/hugo/methods/shortcode/store/)
:   返回一个持久化数据结构，用于存取和操作键值，作用域为当前短代码。

## 站点（Site）

在 `Site` 对象上使用这些方法。

[`AllPages`](/docs/hugo/methods/site/allpages/)
:   返回所有语言的全部页面集合。

[`BaseURL`](/docs/hugo/methods/site/baseurl/)
:   返回项目配置中定义的 base URL。

[`BuildDrafts`](/docs/hugo/methods/site/builddrafts/)
:   报告当前构建是否启用了草稿发布。

[`Config`](/docs/hugo/methods/site/config/)
:   返回项目配置的一个子集。

[`Copyright`](/docs/hugo/methods/site/copyright/)
:   返回项目配置中定义的版权声明。

[`Data`](/docs/hugo/methods/site/data/)
:   返回由 data 目录中各文件构成的数据结构。

[`Dimension`](/docs/hugo/methods/site/dimension/)
:   返回给定站点指定维度的 dimension 对象。

[`GetPage`](/docs/hugo/methods/site/getpage/)
:   按给定路径返回 `Page` 对象。

[`Home`](/docs/hugo/methods/site/home/)
:   返回给定站点的首页 `Page` 对象。

[`IsDefault`](/docs/hugo/methods/site/isdefault/)
:   报告给定站点是否为所有维度下的默认站点。

[`Language`](/docs/hugo/methods/site/language/)
:   返回给定站点的 `Language` 对象。

[`LanguagePrefix`](/docs/hugo/methods/site/languageprefix/)
:   返回给定站点在 URL 中的语言前缀，如果有。

[`Languages`](/docs/hugo/methods/site/languages/)
:   返回所有站点的语言对象集合，按语言权重排序。

[`Lastmod`](/docs/hugo/methods/site/lastmod/)
:   返回站点内容的最后修改日期。

[`MainSections`](/docs/hugo/methods/site/mainsections/)
:   返回项目配置中定义的主要 section 名称切片；未定义时退回页面数最多的顶层 section。

[`Menus`](/docs/hugo/methods/site/menus/)
:   返回给定站点的菜单对象集合。

[`Pages`](/docs/hugo/methods/site/pages/)
:   返回全部页面的集合。

[`Param`](/docs/hugo/methods/site/param/)
:   返回指定键的站点参数。

[`Params`](/docs/hugo/methods/site/params/)
:   返回项目配置中定义的自定义参数映射。

[`RegularPages`](/docs/hugo/methods/site/regularpages/)
:   返回全部常规页面的集合。

[`Role`](/docs/hugo/methods/site/role/)
:   返回给定站点的 `Role` 对象。

[`SearchClient`](/docs/hugo/methods/site/searchclient/)
:   返回当前站点内嵌的 JavaScript 搜索客户端资源；未启用搜索时返回 nil。

[`Sections`](/docs/hugo/methods/site/sections/)
:   返回顶层 section 页面的集合。

[`Sites`](/docs/hugo/methods/site/sites/)
:   返回所有维度下所有站点的集合。

[`Store`](/docs/hugo/methods/site/store/)
:   返回一个持久化数据结构，用于存取和操作键值，作用域为当前站点。

[`Taxonomies`](/docs/hugo/methods/site/taxonomies/)
:   返回一个数据结构，包含站点的 `Taxonomy` 对象、每个对象内的术语，以及被赋予这些术语的页面。

[`Title`](/docs/hugo/methods/site/title/)
:   返回项目配置中定义的标题。

[`Version`](/docs/hugo/methods/site/version/)
:   返回给定站点的 `Version` 对象。

## 分类法（Taxonomy）

在 `Taxonomy` 对象上使用这些方法。

[`Alphabetical`](/docs/hugo/methods/taxonomy/alphabetical/)
:   返回按术语字母序排列的有序分类法对象。

[`ByCount`](/docs/hugo/methods/taxonomy/bycount/)
:   返回按每个术语关联页面数排序的有序分类法对象。

[`Count`](/docs/hugo/methods/taxonomy/count/)
:   返回被赋予给定术语的加权页面数。

[`Get`](/docs/hugo/methods/taxonomy/get/)
:   返回被赋予给定术语的加权页面切片。

[`Page`](/docs/hugo/methods/taxonomy/page/)
:   返回该分类法的分类法页面；若没有任何术语则返回 nil。

## 时间（Time）

在 `time.Time` 值上使用这些方法。

[`Add`](/docs/hugo/methods/time/add/)
:   返回给定时间加上给定时长后的时间。

[`AddDate`](/docs/hugo/methods/time/adddate/)
:   返回在给定 `time.Time` 值上增加指定年、月、日后的时间。

[`After`](/docs/hugo/methods/time/after/)
:   报告 TIME1 是否晚于 TIME2。

[`Before`](/docs/hugo/methods/time/before/)
:   报告 TIME1 是否早于 TIME2。

[`Day`](/docs/hugo/methods/time/day/)
:   返回给定 `time.Time` 值所在月份的日。

[`Equal`](/docs/hugo/methods/time/equal/)
:   报告 TIME1 与 TIME2 是否相等。

[`Format`](/docs/hugo/methods/time/format/)
:   按布局字符串格式化，返回 `time.Time` 值的文本表示。

[`Hour`](/docs/hugo/methods/time/hour/)
:   返回给定 `time.Time` 值在一天中的小时，范围 [0, 23]。

[`IsDST`](/docs/hugo/methods/time/isdst/)
:   报告给定 `time.Time` 值是否处于夏令时。

[`IsZero`](/docs/hugo/methods/time/iszero/)
:   报告给定 `time.Time` 值是否为零值时刻，即 0001 年 1 月 1 日 00:00:00 UTC。

[`Local`](/docs/hugo/methods/time/local/)
:   返回时区设为本地时间的给定 `time.Time` 值。

[`Minute`](/docs/hugo/methods/time/minute/)
:   返回给定 `time.Time` 值在一小时中的分钟偏移，范围 [0, 59]。

[`Month`](/docs/hugo/methods/time/month/)
:   返回给定 `time.Time` 值所在的月份。

[`Nanosecond`](/docs/hugo/methods/time/nanosecond/)
:   返回给定 `time.Time` 值在一秒中的纳秒偏移，范围 [0, 999999999]。

[`Round`](/docs/hugo/methods/time/round/)
:   返回把 TIME 舍入到自 0001 年 1 月 1 日 00:00:00 UTC 起 DURATION 最近整数倍的结果。

[`Second`](/docs/hugo/methods/time/second/)
:   返回给定 `time.Time` 值在一分钟中的秒偏移，范围 [0, 59]。

[`Sub`](/docs/hugo/methods/time/sub/)
:   返回 TIME1 减去 TIME2 得到的时长。

[`Truncate`](/docs/hugo/methods/time/truncate/)
:   返回把 TIME 向下截断到自 0001 年 1 月 1 日 00:00:00 UTC 起 DURATION 整数倍的结果。

[`Unix`](/docs/hugo/methods/time/unix/)
:   返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的秒数。

[`UnixMicro`](/docs/hugo/methods/time/unixmicro/)
:   返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的微秒数。

[`UnixMilli`](/docs/hugo/methods/time/unixmilli/)
:   返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的毫秒数。

[`UnixNano`](/docs/hugo/methods/time/unixnano/)
:   返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的纳秒数。

[`UTC`](/docs/hugo/methods/time/utc/)
:   返回时区设为 UTC 的给定 `time.Time` 值。

[`Weekday`](/docs/hugo/methods/time/weekday/)
:   返回给定 `time.Time` 值对应的星期几。

[`Year`](/docs/hugo/methods/time/year/)
:   返回给定 `time.Time` 值所在的年份。

[`YearDay`](/docs/hugo/methods/time/yearday/)
:   返回给定 `time.Time` 值是当年的第几天：平年范围 [1, 365]，闰年范围 [1, 366]。
