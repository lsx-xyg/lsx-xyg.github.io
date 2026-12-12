---
title: "全部设置"
weight: 2
---

# 全部设置

Hugo 配置设置的完整列表。

## 设置

项目配置中的每个顶层键，要么是一个通用设置，要么是一个配置分类。

通用设置是单个值，例如 `baseURL` 或 `title`。配置分类则把相关的嵌套设置归为一组，例如 `markup`、`menus` 或 `params`。

`_merge`
:   （`string`）控制 Hugo 如何把模块配置合并进项目配置。可以在配置分类内的任意嵌套层级设置，以控制该段的合并；可以在分类根级设置，以控制整个分类；也可以在项目配置根级设置，以改变每个未指定自身值的分类的默认行为。取值为 `none`、`shallow` 或 `deep` 之一。参见[合并配置设置](https://gohugo.io/configuration/introduction/#merge-configuration-settings)，以及更改默认 `none` 策略的[安全影响](https://gohugo.io/configuration/introduction/#security-implications)。

`archetypeDir`
:   （`string`）[原型（archetype）](https://gohugo.io/quick-reference/glossary/#archetype)的指定目录。默认为 `archetypes`。如果想更灵活地配置该目录，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`assetDir`
:   （`string`）[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)的指定目录。默认为 `assets`。如果想更灵活地配置该目录，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`baseURL`
:   （`string`）已发布站点的绝对 URL，包括协议、主机、路径和末尾斜杠。默认为 `https://example.org/`。

`build`
:   参见[配置构建](https://gohugo.io/configuration/build/)。

`buildDrafts`
:   （`bool`）构建站点时是否包含草稿内容。默认为 `false`。

`buildExpired`
:   （`bool`）构建站点时是否包含已过期内容。默认为 `false`。

`buildFuture`
:   （`bool`）构建站点时是否包含"未来"日期内容。默认为 `false`。

`cacheDir`
:   （`string`）指定的缓存目录。参见[详细说明](#缓存目录)。

`caches`
:   参见[配置文件缓存](https://gohugo.io/configuration/caches/)。

`canonifyURLs`
:   （`bool`）启用前请先看[详细说明](https://gohugo.io/content-management/urls/#canonical-urls)。默认为 `false`。

`capitalizeListTitles`
:   （`bool`）是否对自动生成的列表标题做首字母大写处理。适用于 section、taxonomy 和 term 页面。使用 `titleCaseStyle` 设置来配置大小写规则。默认为 `true`。

`cascade`
:   参见[配置级联](https://gohugo.io/configuration/cascade/)。

`cleanDestinationDir`
:   **v0.167.0 已废弃**
:   参见[配置构建](https://gohugo.io/configuration/build/#clean-destination-directory)。

`contentDir`
:   （`string`）内容文件的指定目录。默认为 `content`。如果想更灵活地配置该目录，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`copyright`
:   （`string`）站点的版权声明，通常显示在页脚。

`dataDir`
:   （`string`）数据文件的指定目录。默认为 `data`。如果想更灵活地配置该目录，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`defaultContentLanguage`
:   （`string`）项目的[默认语言](https://gohugo.io/quick-reference/glossary/#default-language)，遵循 [RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646#section-2.1) 描述的语法。当定义了一种或多种语言时，该值必须与已定义的[语言键](https://gohugo.io/configuration/languages/#language-keys)之一匹配。

`defaultContentLanguageInSubdir`
:   （`bool`）是否把默认内容语言发布到与 `defaultContentLanguage` 匹配的子目录中。默认为 `false`。

`defaultContentRole`
:   **v0.153.0 新增**
:   （`string`）项目的[默认角色](https://gohugo.io/quick-reference/glossary/#default-role)。当定义了一个或多个角色时，该值必须与已定义的角色名之一匹配。

`defaultContentRoleInSubdir`
:   **v0.153.0 新增**
:   （`bool`）是否把默认内容角色发布到与 `defaultContentRole` 匹配的子目录中。默认为 `false`。

`defaultContentVersion`
:   **v0.153.0 新增**
:   （`string`）项目的[默认版本](https://gohugo.io/quick-reference/glossary/#default-version)。当定义了一个或多个版本时，该值必须与已定义的版本名之一匹配。

`defaultContentVersionInSubdir`
:   **v0.153.0 新增**
:   （`bool`）是否把默认内容版本发布到与 `defaultContentVersion` 匹配的子目录中。默认为 `false`。

`defaultOutputFormat`
:   （`string`）站点的默认输出格式。如果未指定，则使用定义顺序中的第一个可用格式（先按权重，再按字母顺序）。

`deployment`
:   参见[配置部署](https://gohugo.io/configuration/deployment/)。

`disableAliases`
:   （`bool`）是否禁用为 `aliases` front matter 字段中定义的每个路径生成 HTML 重定向文件。为 `true` 时，Hugo 不会为[客户端重定向](https://gohugo.io/content-management/urls/#client-side-redirection)创建物理文件，但别名数据仍可通过 `Page` 对象上的 `Aliases` 方法获取。默认为 `false`。

`disableDefaultLanguageRedirect`
:   **v0.172.0 已废弃**
:   请改用 `disableDefaultSiteRedirect`。

`disableDefaultSiteRedirect`
:   **v0.154.5 新增**
:   （`bool`）是否禁用指向[默认站点](https://gohugo.io/quick-reference/glossary/#default-site)的别名重定向。当 `defaultContentLanguageInSubdir`、`defaultContentRoleInSubdir` 或 `defaultContentVersionInSubdir` 为 `true` 时，这可以防止根目录重定向到默认站点的子目录。反之，当这些值为 `false` 时，它可以防止子目录重定向回根目录。默认为 `false`。

`disableHugoGeneratorInject`
:   （`bool`）是否禁止向首页注入 `<meta name="generator">` 标签。默认为 `false`。

`disableKinds`
:   （`[]string`）构建过程中要禁用的页面 [kind](https://gohugo.io/quick-reference/glossary/#kind) 切片，可取 `404`、`home`、`page`、`robotstxt`、`rss`、`section`、`sitemap`、`taxonomy` 或 `term`。

`disableLanguages`
:   （`[]string`）表示构建过程中要禁用的语言的语言键切片。虽然可用，但建议改用每种语言下的 `disabled` 键。

`disableLiveReload`
:   （`bool`）是否禁用浏览器窗口的自动实时重载。默认为 `false`。

`disablePathToLower`
:   （`bool`）是否禁用把 [URL 路径](https://gohugo.io/content-management/organization/#url-paths) 转换为小写。默认为 `false`。

`enableEmoji`
:   （`bool`）是否允许在 Markdown 中使用 emoji。默认为 `false`。

`enableGitInfo`
:   （`bool`）是否从本地项目及任意[模块](https://gohugo.io/quick-reference/glossary/#module)的 Git 历史中获取提交元数据。这会启用 `Page` 对象上的 `GitInfo` 方法。在默认的 front matter 配置下，`Page` 对象上的 `Lastmod` 方法会返回该文件最后一次提交的 Git 作者日期。默认为 `false`。

`enableMissingTranslationPlaceholders`
:   （`bool`）当翻译缺失时，是否显示占位符而不是默认值或空字符串。默认为 `false`。

`enableRobotsTXT`
:   （`bool`）是否启用生成 `robots.txt` 文件。默认为 `false`。

`frontmatter`
:   参见[配置 front matter](https://gohugo.io/configuration/front-matter/)。

`hasCJKLanguage`
:   （`bool`）是否自动检测内容中的 [CJK](https://gohugo.io/quick-reference/glossary/#cjk) 语言。会影响 `FuzzyWordCount`、`ReadingTime`、`Summary` 和 `WordCount` 方法返回的值。要在特定页面上覆盖此行为，请在其 front matter 中设置 `isCJKLanguage` 字段。默认为 `false`。

`HTTPCache`
:   参见[配置 HTTP 缓存](https://gohugo.io/configuration/http-cache/)。

`i18nDir`
:   （`string`）翻译表的指定目录。默认为 `i18n`。如果想更灵活地配置该目录，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`ignoreCache`
:   （`bool`）是否忽略已配置的文件缓存。默认为 `false`。

`ignoreFiles`
:   （`[]string`）用于从构建中排除特定文件的[正则表达式](https://gohugo.io/quick-reference/glossary/#regular-expression)切片。这些表达式会与绝对文件路径匹配，并作用于 `content`、`data` 和 `i18n` 目录中的文件。更高级的文件排除选项，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`ignoreLogs`
:   （`[]string`）对应你希望抑制的警告和错误的消息标识符切片。参见 `erroridf` 和 `warnidf`。

`ignoreVendorPaths`
:   （`string`）匹配要从 `_vendor` 目录中排除的模块路径的 [glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。

`imaging`
:   参见[配置图像处理](https://gohugo.io/configuration/imaging/)。

`languageCode`
:   **v0.158.0 已废弃**
:   请改用 `locale`。

`languages`
:   参见[配置语言](https://gohugo.io/configuration/languages/)。

`layoutDir`
:   （`string`）模板的指定目录。默认为 `layouts`。如果想更灵活地配置该目录，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`locale`
:   （`string`）[RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646#section-2.1) 中描述的语言标记。`lang.Translate` 函数使用该值来选择[翻译表](https://gohugo.io/functions/lang/translate/#translation-tables)，找不到时回退到[语言键](https://gohugo.io/configuration/languages/#language-keys)。

    Hugo 还用该值来本地化日期、货币、数字和百分比。如果 locale 未设置或无法识别，Hugo 会依次使用语言键、`defaultContentLanguage`、`en` 来本地化。Hugo 在回退到其他值时不会给出警告。

    Hugo **不识别**某些常见的语言标记，例如 `zh-CN` 和 `zh-TW`。请使用带 script 子标记的等价标记，例如 `zh-Hans-CN` 或 `zh-Hant-TW`。如果你更改了该值，请确保对应翻译表的基本名与新值或语言键匹配。

    Hugo 会使用同一个值（找不到时回退到语言键）来填充：

    - [内嵌别名模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/alias.html)中 `html` 元素的 `lang` 属性
    - [内嵌 RSS 模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/rss.xml)中的 `language` 元素
    - [内嵌 Open Graph 模板](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_partials/opengraph.html)中的 `locale` 属性

    在模板中可通过 `Site` 或 `Page` 对象上的 `Language.Locale` 方法访问该值。

    对于多语言项目，请为每个语言键分别指定该值。参见[配置语言](https://gohugo.io/configuration/languages/)。

`mainSections`
:   （`string` 或 `[]string`）站点的主要 section。若设置，`Site` 对象上的 `MainSections` 方法会返回给定的 section；否则返回页面数量最多的 section。

`markup`
:   参见[配置标记（markup）](https://gohugo.io/configuration/markup/)。

`mediaTypes`
:   参见[配置媒体类型](https://gohugo.io/configuration/media-types/)。

`menus`
:   参见[配置菜单](https://gohugo.io/configuration/menus/)。

`minify`
:   参见[配置压缩](https://gohugo.io/configuration/minify/)。

`module`
:   参见[配置模块](https://gohugo.io/configuration/module/)。

`newContentEditor`
:   （`string`）创建新内容时使用的编辑器。

`noBuildLock`
:   （`bool`）是否禁用创建 `.hugo_build.lock` 文件。默认为 `false`。

`noChmod`
:   （`bool`）是否禁用文件权限模式的同步。默认为 `false`。

`noTimes`
:   （`bool`）是否禁用文件修改时间的同步。默认为 `false`。

`outputFormats`
:   参见[配置输出格式](https://gohugo.io/configuration/output-formats/)。

`outputs`
:   参见[配置输出](https://gohugo.io/configuration/outputs/)。

`page`
:   参见[配置页面](https://gohugo.io/configuration/page/)。

`pagination`
:   参见[配置分页](https://gohugo.io/configuration/pagination/)。

`panicOnWarning`
:   （`bool`）是否在遇到第一个 WARNING 时 panic。默认为 `false`。

`params`
:   参见[配置参数](https://gohugo.io/configuration/params/)。

`permalinks`
:   参见[配置固定链接](https://gohugo.io/configuration/permalinks/)。

`pluralizeListTitles`
:   （`bool`）是否对自动生成的列表标题做复数化处理。适用于 section 页面。默认为 `true`。

`printI18nWarnings`
:   （`bool`）是否为每个缺失的翻译记录 WARNING。默认为 `false`。

`printPathWarnings`
:   （`bool`）当 Hugo 把两个或更多文件发布到同一路径时，是否记录 WARNING。默认为 `false`。

`printUnusedTemplates`
:   （`bool`）是否为每个未使用的模板记录 WARNING。默认为 `false`。

`privacy`
:   参见[配置隐私](https://gohugo.io/configuration/privacy/)。

`publishDir`
:   （`string`）发布站点的指定目录。默认为 `public`。

`refLinksErrorLevel`
:   （`string`）当 `ref`、`relref` 函数、方法和短代码无法解析到某个页面的引用时使用的日志错误级别。取 `ERROR` 或 `WARNING`。任何 `ERROR` 都会导致构建失败。默认为 `ERROR`。

`refLinksNotFoundURL`
:   （`string`）当 `ref`、`relref` 函数、方法和短代码无法解析到某个页面的引用时返回的 URL。

`related`
:   参见[配置相关内容](https://gohugo.io/configuration/related-content/)。

`relativeURLs`
:   （`bool`）启用前请先看[详细说明](https://gohugo.io/content-management/urls/#relative-urls)。默认为 `false`。

`removePathAccents`
:   （`bool`）是否从 URL 路径中的[复合字符](https://en.wikipedia.org/wiki/Precomposed_character)里移除[非间距标记](https://www.compart.com/en/unicode/category/Mn)。默认为 `false`。

`renderSegments`
:   （`[]string`）要渲染的[段（segment）](https://gohugo.io/quick-reference/glossary/#segment)切片。如果省略，则渲染所有段。该选项通常通过命令行标志设置，例如 `hugo build --renderSegments segment1,segment2`。提供的段名必须与 `segments` 配置中定义的段名对应。

`resourceDir`
:   （`string`）用于缓存[资源管线](https://gohugo.io/quick-reference/glossary/#asset-pipeline)输出的指定目录。默认为 `resources`。

`roles`
:   参见[配置角色](https://gohugo.io/configuration/roles/)。

`search`
:   **v0.172.0 新增**
:   参见[配置搜索](https://gohugo.io/configuration/search/)。

`security`
:   参见[配置安全](https://gohugo.io/configuration/security/)。

`sectionPagesMenu`
:   （`string`）设置后，每个顶层 section 都会被添加到由该值标识的菜单中。参见[详细说明](https://gohugo.io/content-management/menus/#define-automatically)。

`segments`
:   参见[配置段](https://gohugo.io/configuration/segments/)。

`server`
:   参见[配置服务器](https://gohugo.io/configuration/server/)。

`services`
:   参见[配置服务](https://gohugo.io/configuration/services/)。

`sitemap`
:   参见[配置站点地图](https://gohugo.io/configuration/sitemap/)。

`staticDir`
:   （`string`）静态文件的指定目录。默认为 `static`。如果想更灵活地配置该目录，请参阅[模块挂载](https://gohugo.io/configuration/module/#mounts)一节。

`summaryLength`
:   （`int`）适用于[自动摘要](https://gohugo.io/content-management/summaries/#automatic-summary)，即 `Page` 对象上 `Summary` 方法返回的最小字数。`Summary` 方法会在最接近指定 `summaryLength` 的段落边界处截断内容，但至少保证这个最小字数。默认为 `70`。

`taxonomies`
:   参见[配置分类法](https://gohugo.io/configuration/taxonomies/)。

`templateMetrics`
:   （`bool`）是否向控制台输出模板执行指标。默认为 `false`。参见[详细说明](https://gohugo.io/troubleshooting/performance/#template-metrics)。

`templateMetricsHints`
:   （`bool`）是否向控制台输出模板执行优化建议。在 `templateMetrics` 为 `true` 时适用。默认为 `false`。参见[详细说明](https://gohugo.io/troubleshooting/performance/#template-metrics)。

`theme`
:   （`string` 或 `[]string`）要使用的[主题](https://gohugo.io/quick-reference/glossary/#theme)。可以列出多个主题，优先级从左到右。参见[详细说明](https://gohugo.io/hugo-modules/theme-components/)。

`themesDir`
:   （`string`）主题的指定目录。默认为 `themes`。

`timeout`
:   （`string`）生成页面内容的超时时间，可以是 [duration](https://pkg.go.dev/time#Duration) 或秒数。该超时用于防止内容生成过程中的无限递归。如果你的页面生成耗时很长（例如因为大量的图像处理或依赖远程内容），你可能需要增大该值。默认为 `60s`。

`timeZone`
:   （`string`）用于解析不带[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset)的日期（包括 front matter 日期字段，以及传给 `time.AsTime` 和 `time.Format` 函数的值）的[时区](https://gohugo.io/quick-reference/glossary/#time-zone)。有效值列表可能与系统相关，但应包含 `UTC`、`Local`，以及 [IANA 时区数据库](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)中的任意位置。例如 `America/Los_Angeles` 和 `Europe/Oslo` 都是有效的时区。

`title`
:   （`string`）站点标题。

`titleCaseStyle`
:   （`string`）当 Hugo 自动生成 section 标题时，或使用 `strings.Title` 函数时，所遵循的大小写规则。取 `ap`、`chicago`、`go`、`firstupper` 或 `none` 之一。默认为 `ap`。参见[详细说明](#标题大小写风格)。

`uglyurls`
:   参见[配置丑陋 URL](https://gohugo.io/configuration/ugly-urls/)。

`versions`
:   参见[配置版本](https://gohugo.io/configuration/versions/)。

## 缓存目录

Hugo 的文件缓存目录可通过 `cacheDir` 设置、`HUGO_CACHEDIR` 环境变量或 `--cacheDir` 命令行标志来配置，遵循[优先级顺序](https://gohugo.io/configuration/introduction/#order-of-precedence)。如果都没有设置，Hugo 会按以下优先顺序使用：

1. 如果运行在 Netlify 上：`/opt/build/cache/hugo_cache/`。这意味着，如果你在 Netlify 上运行构建，所有用 `:cacheDir` 配置的缓存都会被保存并在下次构建时恢复。对于其他 [CI/CD](https://gohugo.io/quick-reference/glossary/#cicd) 平台，请阅读它们的文档。CircleCI 的例子请参见[这个配置](https://github.com/bep/hugo-sass-test/blob/6c3960a8f4b90e8938228688bc49bdcdd6b2d99e/.circleci/config.yml)。
2. Go 的 `os.UserCacheDir` 函数所定义的 OS 用户缓存目录下的 `hugo_cache` 目录。在 Unix 系统上，按 [XDG base directory 规范](https://specifications.freedesktop.org/basedir-spec/latest/)，如果 `$XDG_CACHE_HOME` 非空则为它，否则为 `$HOME/.cache`。在 macOS 上为 `$HOME/Library/Caches`。在 Windows 上为 `%LocalAppData%`。在 Plan 9 上为 `$home/lib/cache`。
3. OS 临时目录下的 `hugo_cache_$USER` 目录。

要确定当前的 `cacheDir`：

```text
hugo config | grep cachedir
```

## 标题大小写风格

Hugo 的 `titleCaseStyle` 设置管辖自动生成的 section 标题以及 `strings.Title` 函数的大小写处理。默认情况下，它遵循《Associated Press Stylebook》发布的大小写规则。修改此设置可使用其他大小写规则。

`ap`
:   使用 [Associated Press Stylebook](https://www.apstylebook.com/) 发布的大小写规则。这是默认值。

`chicago`
:   使用 [Chicago Manual of Style](https://www.chicagomanualofstyle.org/home.html) 发布的大小写规则。

`go`
:   每个单词的首字母大写。

`firstupper`
:   第一个单词的首字母大写。

`none`
:   禁用自动 section 标题的转换，同时禁用 `strings.Title` 函数执行的转换。如果你希望按需手动为 section 标题设置大小写，并绕过主题对 `strings.Title` 函数的主观用法，这会很有用。

## 本地化设置

某些配置设置（例如菜单和自定义参数）可以为每种语言分别定义。参见[配置语言](https://gohugo.io/configuration/languages/)。
