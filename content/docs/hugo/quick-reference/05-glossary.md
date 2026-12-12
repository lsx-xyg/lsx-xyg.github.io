---
title: "术语表"
weight: 5
---

# 术语表

查阅 Hugo 文档中出现的各类术语。词条按英文原名排序，括号内为中文对照；定义部分已全部译为中文。

action（动作）
:   参见[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)。

archetype（原型）
:   *原型* 是新内容所使用的模板。
:   参见：[详情](https://gohugo.io/content-management/archetypes/)。

argument（参数）
:   [*参数*](https://gohugo.io/quick-reference/glossary/#argument) 是传给[*函数*](https://gohugo.io/quick-reference/glossary/#function)、[*方法*](https://gohugo.io/quick-reference/glossary/#method)或[*短代码*](https://gohugo.io/quick-reference/glossary/#shortcode)的[*标量*](https://gohugo.io/quick-reference/glossary/#scalar)、[*数组*](https://gohugo.io/quick-reference/glossary/#array)、[*切片*](https://gohugo.io/quick-reference/glossary/#slice)、[*映射*](https://gohugo.io/quick-reference/glossary/#map)或[*对象*](https://gohugo.io/quick-reference/glossary/#object)。

array（数组）
:   *数组* 是带编号的[*元素*](https://gohugo.io/quick-reference/glossary/#element)序列。与 Go 的[*切片*](https://gohugo.io/quick-reference/glossary/#slice)数据类型不同，数组长度固定。数组中的元素可以是[*标量*](https://gohugo.io/quick-reference/glossary/#scalar)、切片、[*映射*](https://gohugo.io/quick-reference/glossary/#map)、页面或其他数组。
:   参见：[详情](https://go.dev/ref/spec#Array_types)。

asset（资产）
:   参见[*资源*](https://gohugo.io/quick-reference/glossary/#resource)。

asset pipeline（资产管道）
:   *资产管道* 是一套系统，用于自动处理并优化图片、样式表和 JavaScript 文件等静态资产。

bool（布尔）
:   参见[*布尔值*](https://gohugo.io/quick-reference/glossary/#boolean)。

boolean（布尔值）
:   *布尔值* 是只有两个取值的数据类型，即 `true` 或 `false`。

branch（分支）
:   *分支* 是[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)为 `home`、`section`、`taxonomy` 或 `term` 的[*节点*](https://gohugo.io/quick-reference/glossary/#node)。分支可以有后代。

branch bundle（分支包）
:   *分支包* 是 `content` 目录、不是[*叶子包*](https://gohugo.io/quick-reference/glossary/#leaf-bundle)的顶层内容目录，或任何包含 `_index.md` 文件的内容目录。`_index.md` 文件存放 `home`、`section`、`taxonomy` 或 `term` 页面的 front matter 与内容。类比于物理上的树枝，分支包可以有后代，既包括叶子包也包括其他分支包。分支包中还可以包含图片等[*页面资源*](https://gohugo.io/quick-reference/glossary/#page-resource)。
:   参见：[详情](https://gohugo.io/content-management/organization/#branch-bundles)。

build（构建）
:   *构建*（动词）指为[*项目*](https://gohugo.io/quick-reference/glossary/#project)生成静态文件，包括 HTML、图片、CSS 和 JavaScript。这个过程涉及渲染模板、转换资源，以及展开项目配置中定义的[*语言*](https://gohugo.io/quick-reference/glossary/#language)、[*角色*](https://gohugo.io/quick-reference/glossary/#role)与[*版本*](https://gohugo.io/quick-reference/glossary/#version)矩阵。
:   参见：[详情](https://gohugo.io/getting-started/usage/)。

build artifacts（构建产物）
:   *构建产物* 是[*构建*](https://gohugo.io/quick-reference/glossary/#build)过程中生成的静态文件。这些资产存放在 `public` 目录中，是项目最终可直接部署的输出。

bundle（包）
:   参见[*页面包*](https://gohugo.io/quick-reference/glossary/#page-bundle)。

cache（缓存）
:   *缓存* 是一种软件组件，它存储数据，使后续对同一数据的请求更快。Hugo 使用两种缓存。内存缓存在一次构建期间有效，或者在服务器运行时因某次变更而失效。文件缓存把数据存到磁盘上，可跨多次构建保留。
:   参见：[详情](https://gohugo.io/configuration/caches/)。

canonical output format（规范输出格式）
:   *规范输出格式* 是当前页面的[*输出格式*](https://gohugo.io/quick-reference/glossary/#output-format)：在你的项目配置中，该格式的 [`rel`](https://gohugo.io/configuration/output-formats/#rel) 属性被设为 `canonical`（前提是存在这样的格式）。如果当前页面只有一种输出格式且它是预定义格式，那么无论其 `rel` 属性是否设为 `canonical`，Hugo 都会自动把它视为规范输出格式。自定义输出格式不受此规则约束，必须显式把 `rel` 属性设为 `canonical`。

    默认情况下，`html` 是唯一带该设置的预定义输出格式，其余格式的 `rel` 属性都设为 `alternate`。如果当前页面有两种或更多输出格式的 `rel` 属性被设为 `canonical`，则以这两处配置中先出现的那一个为规范输出格式：

    - 当前页面 [front matter 中的 `outputs` 字段](https://gohugo.io/configuration/outputs/#outputs-per-page)
    - 项目配置中针对当前[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)的 [`outputs` 段](https://gohugo.io/configuration/outputs/#outputs-per-page-kind)

cascade（级联）
:   对某个值执行*级联*，就是把[*分支*](https://gohugo.io/quick-reference/glossary/#branch)页面或项目配置中的[*front matter*](https://gohugo.io/quick-reference/glossary/#front-matter) 值应用到后代页面。如果后代页面已定义该字段，或者更近的上级分支、级联数组中更早的元素已为同一字段设过值，Hugo 就不会再级联该值。用[*页面匹配器*](https://gohugo.io/quick-reference/glossary/#page-matcher)可以把级联限制在部分页面上。
:   参见：[详情](https://gohugo.io/configuration/cascade/)。

chain（链式调用）
:   *链式调用*（动词）指用一个点连接一个或多个[*标识符*](https://gohugo.io/quick-reference/glossary/#identifier)。标识符可以代表[*方法*](https://gohugo.io/quick-reference/glossary/#method)、[*对象*](https://gohugo.io/quick-reference/glossary/#object)或[*字段*](https://gohugo.io/quick-reference/glossary/#field)。例如 `.Site.Params.author.name` 或 `.Date.UTC.Hour`。

chained pipeline（链式管道）
:   *链式管道* 是用管道符（`|`）分隔一串命令的[*管道*](https://gohugo.io/quick-reference/glossary/#pipeline)。其中每条命令的结果都作为最后一个参数传给下一条命令，管道中最后一条命令的输出就是整个管道的值。

CI/CD（持续集成与持续交付/部署）
:   *CI/CD* 是持续集成（Continuous Integration）与持续交付或持续部署（Continuous Delivery / Continuous Deployment）的缩写，具体含义视上下文而定。
:   参见：[详情](https://en.wikipedia.org/wiki/CI/CD)。

CJK（中日韩）
:   *CJK* 是中文、日文、韩文三种语言的合称。

CLI（命令行界面）
:   *CLI* 是命令行界面（command-line interface）的缩写，指通过文本与计算机程序或操作系统交互的方式。

code fence（代码围栏）
:   *代码围栏* 是至少三个连续的倒引号或波浪号，用于开启或关闭围栏代码块。关闭围栏必须与开启围栏使用同一字符，且长度不短于开启围栏。开启围栏后面可以跟一个[*信息串*](https://gohugo.io/quick-reference/glossary/#info-string)。
:   参见：[详情](https://spec.commonmark.org/current/#code-fence)。

code point（码点）
:   *码点* 是 Unicode 标准为每个字符分配的唯一编号。例如拉丁大写字母 `A` 的码点是 `U+0041`，emoji 🎉 的码点是 `U+1F389`。
:   参见：[详情](https://en.wikipedia.org/wiki/Code_point)。

collection（集合）
:   *集合* 是[*数组*](https://gohugo.io/quick-reference/glossary/#array)、[*切片*](https://gohugo.io/quick-reference/glossary/#slice)或[*映射*](https://gohugo.io/quick-reference/glossary/#map)。
:   参见：[详情](https://gohugo.io/quick-reference/data-types/#collections)。

component（组件）
:   *组件* 是一组相关文件，位于[*统一文件系统*](https://gohugo.io/quick-reference/glossary/#unified-file-system)中，在构建 Hugo[*项目*](https://gohugo.io/quick-reference/glossary/#project)时承担特定职能。组件分为七类：[*原型*](https://gohugo.io/quick-reference/glossary/#archetype)、assets、content、data、templates、[*翻译表*](https://gohugo.io/quick-reference/glossary/#translation-table)和静态文件，既可在项目内定义，也可由[*模块*](https://gohugo.io/quick-reference/glossary/#module)提供。每类组件在统一文件系统中都有专属目录：

    | 组件 | 统一文件系统中的目录 |
    | --- | --- |
    | archetypes | `archetypes` |
    | assets | `assets` |
    | content | `content` |
    | data | `data` |
    | templates | `layouts` |
    | translation tables | `i18n` |
    | static files | `static` |

content adapter（内容适配器）
:   *内容适配器* 是在构建期间创建页面的模板。例如可以用内容适配器从 JSON、TOML、YAML 或 XML 等远程数据源创建页面。
:   参见：[详情](https://gohugo.io/content-management/content-adapters/)。

content dimension（内容维度）
:   参见[*维度*](https://gohugo.io/quick-reference/glossary/#dimension)。

content format（内容格式）
:   *内容格式* 是编写内容所用的标记语言。通常为 Markdown，也可以是 HTML、AsciiDoc、Org、Pandoc 或 reStructuredText。
:   参见：[详情](https://gohugo.io/content-management/formats/)。

content type（内容类型）
:   *内容类型* 是从顶层目录名或[*front matter*](https://gohugo.io/quick-reference/glossary/#front-matter) 中的 `type` 推断出的内容分类。位于 `content` 目录根部的页面（包括首页）内容类型为 `page`。内容类型是模板查找顺序的影响因素之一，也决定创建新内容时使用哪个[*原型*](https://gohugo.io/quick-reference/glossary/#archetype)模板。

content view（内容视图）
:   参见[*视图模板*](https://gohugo.io/quick-reference/glossary/#view-template)。

context（上下文）
:   在[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)中用点（`.`）表示的*上下文*，是数据结构中的当前位置。例如在遍历一个页面[*集合*](https://gohugo.io/quick-reference/glossary/#collection)时，每次迭代中的上下文就是该页面的数据结构。各模板收到的上下文取决于模板的类型以及模板的调用方式。
:   参见：[详情](https://gohugo.io/templates/introduction/#context)。

default language（默认语言）
:   *默认语言* 由 [`defaultContentLanguage`](https://gohugo.io/configuration/all/#defaultcontentlanguage) 设置定义；项目未定义任何语言时退回 `en`。项目定义了一种或多种语言但未设置该项时：若存在名为 `en` 的已启用语言，默认语言即为 `en`，否则取项目中第一种已启用语言。所谓第一种语言，按[*权重*](https://gohugo.io/quick-reference/glossary/#weight)最低者确定；权重相同或未定义时，最终按字典序确定。

:   另见：[*语言*](https://gohugo.io/quick-reference/glossary/#language)。

default role（默认角色）
:   *默认角色* 由 [`defaultContentRole`](https://gohugo.io/configuration/all/#defaultcontentrole) 设置定义；项目未定义任何角色时退回 `guest`。项目定义了一种或多种角色但未设置该项时，默认角色取项目中的第一个角色，按[*权重*](https://gohugo.io/quick-reference/glossary/#weight)最低者确定；权重相同或未定义时，最终按字典序确定。

:   另见：[*角色*](https://gohugo.io/quick-reference/glossary/#role)。

default site（默认站点）
:   *默认站点* 是采用[*默认语言*](https://gohugo.io/quick-reference/glossary/#default-language)、[*默认版本*](https://gohugo.io/quick-reference/glossary/#default-version)和[*默认角色*](https://gohugo.io/quick-reference/glossary/#default-role)的[*站点*](https://gohugo.io/quick-reference/glossary/#site)。

default sort order（默认排序）
:   未设置其他条件时，[*页面集合*](https://gohugo.io/quick-reference/glossary/#page-collection)的*默认排序*按以下优先级进行：

    1. [`weight`](https://gohugo.io/content-management/front-matter/#weight)（升序）
    2. [`date`](https://gohugo.io/content-management/front-matter/#date)（降序）
    3. [`linkTitle`](https://gohugo.io/content-management/front-matter/#linktitle)，未设置时退回 [`title`](https://gohugo.io/content-management/front-matter/#title)（升序）
    4. 相对于 `content` 目录的路径（含文件扩展名与语言标识），转为小写并把空格替换为连字符（升序）

default version（默认版本）
:   *默认版本* 由 [`defaultContentVersion`](https://gohugo.io/configuration/all/#defaultcontentversion) 设置定义；项目未定义任何版本时退回 `v1.0.0`。项目定义了一个或多个版本但未设置该项时，默认版本取项目中的第一个版本，按[*权重*](https://gohugo.io/quick-reference/glossary/#weight)最低者确定；权重相同或未定义时，最终按语义化版本降序确定。

:   另见：[*版本*](https://gohugo.io/quick-reference/glossary/#version)。

dependency graph（依赖图）
:   *依赖图* 以可视化方式表示 Hugo 项目中所用[*模块*](https://gohugo.io/quick-reference/glossary/#module)之间的关系，展示模块之间如何相互依赖，形成一张依赖网络。

dimension（维度）
:   *维度* 是内容变化的一个分类轴，允许同一逻辑页面同时存在多个变体。共有三个维度：[*语言*](https://gohugo.io/quick-reference/glossary/#language)、[*角色*](https://gohugo.io/quick-reference/glossary/#role)和[*版本*](https://gohugo.io/quick-reference/glossary/#version)。例如一个逻辑页面可以同时存在于 6 种语言、4 个版本和 2 个角色中。

duration（时长）
:   *时长* 是表示时间长度的一种数据类型，用秒（`s`）、分钟（`m`）、小时（`h`）等单位书写。例如 `42s` 表示 42 秒，`6m7s` 表示 6 分 7 秒，`6h7m42s` 表示 6 小时 7 分 42 秒。

element（元素）
:   *元素* 是[*切片*](https://gohugo.io/quick-reference/glossary/#slice)或[*数组*](https://gohugo.io/quick-reference/glossary/#array)中的一个成员。

embedded template（内嵌模板）
:   *内嵌模板* 是 Hugo 内置的[*模板*](https://gohugo.io/quick-reference/glossary/#template)，包括[*局部模板*](https://gohugo.io/quick-reference/glossary/#partial)、[*短代码*](https://gohugo.io/quick-reference/glossary/#shortcode)和[*渲染钩子*](https://gohugo.io/quick-reference/glossary/#render-hook)，为内容提供预定义的结构或功能。

environment（环境）
:   *环境* 是一种构建上下文，通常取 `development`、`staging` 或 `production`，可依据配置和模板逻辑改变 Hugo 的行为。例如你可能在生产环境压缩并给 CSS 加指纹，而在开发环境不做这些处理。

    运行 `hugo server` 命令启动内置开发服务器时，Hugo 使用 `development` 环境；运行其他任何命令（如 `hugo build`）时使用 `production` 环境。要使用其他环境，可设置 `--environment` 命令行标志或 `HUGO_ENVIRONMENT` 环境变量；两者都设置时，标志优先。

    在模板中判断当前环境，使用 [`hugo.Environment`](https://gohugo.io/functions/hugo/environment/) 函数。

error diffusion dithering（误差扩散抖动）
:   在图像处理中，*误差扩散抖动* 是一种抖动方法：逐像素处理图像，把每个像素替换为调色板中最接近的颜色，并把差值（误差）扩散到尚未处理的相邻像素。这种方法产生不规则的图案，能保留细节，很适合照片类图像。
:   参见：[详情](https://en.wikipedia.org/wiki/Error_diffusion)。

field（字段）
:   *字段* 是 front matter 中预定义的键值对，例如 `date` 或 `title`。

flag（标志）
:   *标志* 是传给命令行程序的选项，以一个或两个连字符开头。
:   参见：[详情](https://gohugo.io/commands/hugo/)。

float（浮点）
:   参见[*浮点数*](https://gohugo.io/quick-reference/glossary/#floating-point)。

floating point（浮点数）
:   *浮点数* 指带小数部分的数值数据类型。例如 `3.14159` 就是浮点数。
:   参见：[详情](https://gohugo.io/quick-reference/data-types/#scalars)。

fragment（片段）
:   *片段* 是 URL 的最后一段，以井号（`#`）开头，指向页面上某个 HTML 元素的 `id` 属性。

front matter（前置元数据）
:   *Front matter* 指每个内容页面开头的元数据，与正文之间用格式相关的定界符分隔。
:   参见：[详情](https://gohugo.io/content-management/front-matter/)。

function（函数）
:   在[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)中使用的*函数*接受一个或多个[*参数*](https://gohugo.io/quick-reference/glossary/#argument)并返回一个值。与[*方法*](https://gohugo.io/quick-reference/glossary/#method)不同，函数不关联到[*对象*](https://gohugo.io/quick-reference/glossary/#object)。
:   参见：[详情](https://gohugo.io/functions/)。

glob pattern（通配模式）
:   *通配模式* 是用于匹配一组值的模式，它是同时指定多个目标的简写，便于处理成组的数据或配置。
:   参见：[详情](https://gohugo.io/quick-reference/glob-patterns/)。

glob slice（通配切片）
:   *通配切片* 是[*通配模式*](https://gohugo.io/quick-reference/glossary/#glob-pattern)构成的[*切片*](https://gohugo.io/quick-reference/glossary/#slice)。在切片内，可以用感叹号（`!`）加一个空格作为前缀来否定某个通配模式。被否定的模式一旦匹配，就会短路求值，跳过切片中其余模式的判断，适合用来做粗粒度的早期排除。

    下面的例子演示如何在项目配置中用通配切片定义[*站点矩阵*](https://gohugo.io/quick-reference/glossary/#sites-matrix)：

```
[sites.matrix]
languages = [ "! no", "**" ]
versions = [ "! v1.2.3", "v1.*.*", "v2.*.*" ]
roles = [ "{member, guest}" ]
```

    此例中，`versions` 设置的计算结果为：`(非 v1.2.3) AND (v1.*.* OR v2.*.*)`。

global resource（全局资源）
:   *全局资源* 是[*统一文件系统*](https://gohugo.io/quick-reference/glossary/#unified-file-system)中 `assets` 目录下的文件。

hard link（硬链接）
:   *硬链接* 是文件系统的一项特性，它让多个文件名指向磁盘上的同一份数据。与只引用另一个文件路径的快捷方式或[*符号链接*](https://gohugo.io/quick-reference/glossary/#symbolic-link)不同，硬链接是底层内容的同等所有者：通过其中一个名字编辑文件，所有名字指向的内容都会更新；移动或删除其中一个路径，只要还有关联链接存在，文件本身依然完好。
:   参见：[详情](https://en.wikipedia.org/wiki/Hard_link)。

headless bundle（无头包）
:   *无头包* 是未发布的[*叶子包*](https://gohugo.io/quick-reference/glossary/#leaf-bundle)，或内容与资源可被其他页面引用的未发布[*分支包*](https://gohugo.io/quick-reference/glossary/#branch-bundle)。
:   参见：[详情](https://gohugo.io/content-management/build-options/)。

i18n（国际化）
:   参见[*国际化*](https://gohugo.io/quick-reference/glossary/#internationalization)。

IANA（互联网号码分配局）
:   *IANA* 是互联网号码分配局（Internet Assigned Numbers Authority）的缩写，是一家非营利组织，负责管理全球 IP 地址、自治系统号、DNS 根区、媒体类型等互联网协议相关资源的分配。
:   参见：[详情](https://www.iana.org/about)。

identifier（标识符）
:   *标识符* 是代表变量、方法、对象或字段的字符串。它必须符合 Go 的[语言规范](https://go.dev/ref/spec#Identifiers)：以字母或下划线开头，其后可以是零个或多个字母、数字或下划线。

info string（信息串）
:   *信息串* 是围栏代码块中紧跟开启[*代码围栏*](https://gohugo.io/quick-reference/glossary/#code-fence)之后的文本。第一个词指定代码示例的语言。Hugo 把其余内容按空格或逗号分隔解析为属性。
:   参见：[详情](https://spec.commonmark.org/current/#info-string)。

int（整型）
:   参见[*整数*](https://gohugo.io/quick-reference/glossary/#integer)。

integer（整数）
:   *整数* 是不带小数部分的数值数据类型。例如 `42` 就是整数。
:   参见：[详情](https://gohugo.io/quick-reference/data-types/#scalars)。

interleave（交织）
:   *交织*（动词）指在一个字符串的开头、结尾以及每两个字符之间插入另一个字符串。

internationalization（国际化）
:   *国际化* 指为使软件能够[*本地化*](https://gohugo.io/quick-reference/glossary/#localization)而做的设计与开发工作。

interpreted string literal（解释型字符串字面量）
:   *解释型字符串字面量* 是用双引号括起的字符序列，例如 `"foo"`。引号内可以出现除换行符和未转义双引号之外的任何字符。引号之间的文本构成该字面量的值，其中的反斜杠转义会被解释。
:   参见：[详情](https://go.dev/ref/spec#String_literals)。

interval（区间）
:   *区间* 是两个端点之间的一段数值范围：闭区间、开区间或半开区间。

    - *闭区间*用方括号表示，包含两个端点。例如 `[0, 1]` 表示 `0 <= x <= 1` 的区间。
    - *开区间*用圆括号表示，不包含两个端点。例如 `(0, 1)` 表示 `0 < x < 1` 的区间。
    - *半开区间*只包含一个端点。例如 `(0, 1]` 是*左开*区间，表示 `0 < x <= 1`；而 `[0, 1)` 是*右开*区间，表示 `0 <= x < 1`。
:   参见：[详情](https://en.wikipedia.org/wiki/Interval_(mathematics))。

kind（页面类型）
:   参见[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)。

l10n（本地化）
:   参见[*本地化*](https://gohugo.io/quick-reference/glossary/#localization)。

language（语言）
:   *语言* 是一个[*维度*](https://gohugo.io/quick-reference/glossary/#dimension)，用于支持内容的本地化与国际化。如果说[*版本*](https://gohugo.io/quick-reference/glossary/#version)关注生命周期、[*角色*](https://gohugo.io/quick-reference/glossary/#role)关注受众，那么语言维度则让同一个逻辑页面可以在项目内以不同语言环境呈现。

:   另见：[*默认语言*](https://gohugo.io/quick-reference/glossary/#default-language)。

layout（布局）
:   参见[*模板*](https://gohugo.io/quick-reference/glossary/#template)。

leaf bundle（叶子包）
:   *叶子包* 是包含 `index.md` 文件以及零个或多个[*页面资源*](https://gohugo.io/quick-reference/glossary/#page-resource)的目录。`index.md` 文件存放常规页面的 front matter 与内容。类比于物理上的树叶，叶子包位于[*分支包*](https://gohugo.io/quick-reference/glossary/#branch-bundle)的末端，没有后代。
:   参见：[详情](https://gohugo.io/content-management/organization/#leaf-bundles)。

lexer（词法分析器）
:   *词法分析器* 是一种软件组件，用于在输入文本中识别关键字、标识符、运算符、数字以及其他编程语言的基本构成单元。

list page（列表页）
:   *列表页* 是任何在[*上下文*](https://gohugo.io/quick-reference/glossary/#context)中接收页面[*集合*](https://gohugo.io/quick-reference/glossary/#collection)的[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)，包括首页、[*section 页面*](https://gohugo.io/quick-reference/glossary/#section-page)、[*分类法页面*](https://gohugo.io/quick-reference/glossary/#taxonomy-page)和[*术语页面*](https://gohugo.io/quick-reference/glossary/#term-page)。

localization（本地化）
:   *本地化* 指把站点调整为满足特定语言和地区要求的过程，包括翻译、日期格式、数字格式、货币格式和排序规则。
:   参见：[详情](https://gohugo.io/content-management/multilingual/)。

logical path（逻辑路径）
:   *逻辑路径* 是由文件路径推导出的页面或页面资源标识。它既不是文件路径也不是 URL。Hugo 从一个相对于 `content` 目录的文件路径出发，先去掉语言、角色、版本标识，再转为小写、把空格替换为连字符，从而得到逻辑路径。对于页面，Hugo 还会去掉文件扩展名以及 `index`、`_index` 文件名。并非由文件支撑的页面（如 `taxonomy` 和 `term` 页面）同样有逻辑路径。路径各段之间用斜杠（`/`）分隔。

    用于描述内容时，逻辑路径是[*逻辑树*](https://gohugo.io/quick-reference/glossary/#logical-tree)中两个[*节点*](https://gohugo.io/quick-reference/glossary/#node)之间的路径，可以是两者之间的相对路径，也可以是从树根算起的绝对路径。
:   参见：[详情](https://gohugo.io/content-management/organization/#logical-paths)。

logical tree（逻辑树）
:   *逻辑树* 是 Hugo 项目中[*节点*](https://gohugo.io/quick-reference/glossary/#node)按[*逻辑路径*](https://gohugo.io/quick-reference/glossary/#logical-path)组织成的层级结构。正如文件路径构成文件树，逻辑路径构成逻辑树。与文件树不同的是，逻辑树省略文件扩展名以及语言、角色、版本标识，把每个[*叶子包*](https://gohugo.io/quick-reference/glossary/#leaf-bundle)表示为单个节点，并包含 `taxonomy`、`term` 等不由文件支撑的页面。
:   参见：[详情](https://gohugo.io/content-management/organization/#logical-paths)。

map（映射）
:   *映射* 是无序的元素组，每个元素由一个唯一的键索引。
:   参见：[详情](https://go.dev/ref/spec#Map_types)。

Markdown attribute（Markdown 属性）
:   *Markdown 属性* 是附加在标题、段落或围栏代码块等 Markdown 元素上的键值对。键名可以是任意名称，如 `class`、`id` 或 `foo`，[*渲染钩子*](https://gohugo.io/quick-reference/glossary/#render-hook)可通过 `Attributes` 方法读取每个键值对。若没有渲染钩子，Hugo 会把 Markdown 属性渲染为 HTML 属性，但对段落、列表等部分元素会丢弃不是合法 HTML 属性的键。在围栏代码块上，Markdown 属性还可用于设置语法高亮选项，例如 `linenos`。
:   参见：[详情](https://gohugo.io/content-management/markdown-attributes/)。

Markdown render hook（Markdown 渲染钩子）
:   *Markdown 渲染钩子* 是覆盖标准 Markdown 渲染行为的[*模板*](https://gohugo.io/quick-reference/glossary/#template)。
:   参见：[详情](https://gohugo.io/render-hooks/)。

marshal（序列化）
:   *序列化*（动词）指把数据结构转换为可串行化的对象。例如你可以把一个[*映射*](https://gohugo.io/quick-reference/glossary/#map)序列化为 JSON 字符串。
:   参见：[详情](https://gohugo.io/functions/transform/remarshal/)。

media type（媒体类型）
:   *媒体类型*（旧称 MIME 类型）是用于标识文件格式和传输内容的两段式标识符。例如 HTML 内容的媒体类型是 `text/html`。
:   参见：[详情](https://gohugo.io/configuration/media-types/)。

method（方法）
:   *方法* 在[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)中使用并关联到一个[*对象*](https://gohugo.io/quick-reference/glossary/#object)，它接受零个或多个[*参数*](https://gohugo.io/quick-reference/glossary/#argument)，要么返回一个值，要么执行一个动作。例如 `IsHome` 是 `Page` 对象上的方法，当前页面是首页时返回 `true`。

:   另见：[*函数*](https://gohugo.io/quick-reference/glossary/#function)。

module（模块）
:   *模块* 是[*组件*](https://gohugo.io/quick-reference/glossary/#component)的打包组合，可包含[*原型*](https://gohugo.io/quick-reference/glossary/#archetype)、assets、content、data、templates、[*翻译表*](https://gohugo.io/quick-reference/glossary/#translation-table)和静态文件。模块可以是一个[*主题*](https://gohugo.io/quick-reference/glossary/#theme)、一个完整项目，或一个较小的组件集合。

mount（挂载）
:   *挂载* 是一种配置对象，把某个文件路径（源）映射到 Hugo[*统一文件系统*](https://gohugo.io/quick-reference/glossary/#unified-file-system)中某个[*组件*](https://gohugo.io/quick-reference/glossary/#component)路径（目标）。
:   参见：[详情](https://gohugo.io/configuration/module/)。

node（节点）
:   *节点* 是[*逻辑树*](https://gohugo.io/quick-reference/glossary/#logical-tree)中的任意页面。节点可以是[*分支*](https://gohugo.io/quick-reference/glossary/#branch)，其[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)为 `home`、`section`、`taxonomy` 或 `term`；也可以是页面类型为 `page` 的常规页面。

noop（空操作）
:   *空操作*（noop，no operation 的缩写）是不做任何事的语句。

object（对象）
:   *对象* 是带或不带关联[*方法*](https://gohugo.io/quick-reference/glossary/#method)的数据结构。
:   参见：[详情](https://gohugo.io/quick-reference/data-types/#hugo-objects)。

ordered dithering（有序抖动）
:   在图像处理中，*有序抖动* 是一种抖动方法：把每个像素与一张小型重复网格（称为阈值图）中对应位置的值比较，据此从调色板中选择颜色。由于每个像素的处理与相邻像素无关，这种方法产生规则的图案（如点阵或线纹），效果类似半色调印刷。
:   参见：[详情](https://en.wikipedia.org/wiki/Ordered_dithering)。

ordered taxonomy（有序分类法）
:   在[*分类法对象*](https://gohugo.io/quick-reference/glossary/#taxonomy-object)上调用 [`Alphabetical`](https://gohugo.io/methods/taxonomy/alphabetical/) 或 [`ByCount`](https://gohugo.io/methods/taxonomy/bycount/) 方法即可得到*有序分类法*：它是一个[*切片*](https://gohugo.io/quick-reference/glossary/#slice)，每个元素是一个对象，包含一个[*术语*](https://gohugo.io/quick-reference/glossary/#term)及与之关联的[*加权页面*](https://gohugo.io/quick-reference/glossary/#weighted-page)切片。

output format（输出格式）
:   *输出格式* 是一组设置，定义 Hugo 在构建期间如何渲染文件。例如 `html`、`json` 和 `rss` 都是内置输出格式。你可以创建多种输出格式，并按[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)控制其生成，或为特定页面启用一种或多种输出格式。
:   参见：[详情](https://gohugo.io/configuration/output-formats/)。

page bundle（页面包）
:   *页面包* 是包含一个索引文件（存放页面的 front matter 与内容）以及零个或多个[*页面资源*](https://gohugo.io/quick-reference/glossary/#page-resource)的目录。页面包分为两类：[*叶子包*](https://gohugo.io/quick-reference/glossary/#leaf-bundle)和[*分支包*](https://gohugo.io/quick-reference/glossary/#branch-bundle)。
:   参见：[详情](https://gohugo.io/content-management/organization/#page-bundles)。

page collection（页面集合）
:   *页面集合* 是 `Page` 对象构成的切片。

page kind（页面类型）
:   *页面类型* 是页面的分类，取 `home`、`page`、`section`、`taxonomy` 或 `term` 之一。
:   参见：[详情](https://gohugo.io/methods/page/kind/)。

page matcher（页面匹配器）
:   *页面匹配器* 是一组筛选条件，可按[*逻辑路径*](https://gohugo.io/quick-reference/glossary/#logical-path)、[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)、[*环境*](https://gohugo.io/quick-reference/glossary/#environment)或[*站点*](https://gohugo.io/quick-reference/glossary/#site)过滤页面。用它来定义 [cascade](https://gohugo.io/configuration/cascade/) 与 [permalink](https://gohugo.io/configuration/permalinks/) 的作用目标。

page resource（页面资源）
:   *页面资源* 是[*页面包*](https://gohugo.io/quick-reference/glossary/#page-bundle)中除索引文件之外、Hugo 不会渲染成页面的文件。用拥有该包的 `Page` 对象上的 `Resources` 方法访问页面资源。

page-relative（页面相对路径）
:   *页面相对路径* 相对于当前页面在内容层级中的位置解析，不以斜杠开头，例如 `old-name`、`./old-name` 和 `../old-name`。

:   另见：[*站点相对路径*](https://gohugo.io/quick-reference/glossary/#site-relative)、[*服务器相对路径*](https://gohugo.io/quick-reference/glossary/#server-relative)。

pager（分页器）
:   在[*分页*](https://gohugo.io/quick-reference/glossary/#pagination)过程中创建的*分页器*包含列表页的一个子集，以及指向其他分页器的导航链接。

paginate（分页）
:   *分页*（动词）指把列表页拆分为两个或多个子集。

pagination（分页）
:   *分页* 指对列表页执行[*分页*](https://gohugo.io/quick-reference/glossary/#paginate)操作的过程。
:   参见：[详情](https://gohugo.io/templates/pagination/)。

paginator（分页器集合）
:   *分页器集合* 是[*分页器*](https://gohugo.io/quick-reference/glossary/#pager)的集合。

parameter（参数）
:   *参数* 通常是站点级或页面级的用户自定义键值对，但也可指某一配置项或[*参数*](https://gohugo.io/quick-reference/glossary/#argument)。

partial（局部模板）
:   参见[*局部模板*](https://gohugo.io/quick-reference/glossary/#partial-template)。

partial decorator（局部装饰器）
:   *局部装饰器* 是一种特殊的[*局部模板*](https://gohugo.io/quick-reference/glossary/#partial-template)，充当[*包装组件*](https://gohugo.io/quick-reference/glossary/#wrapper-component)。普通局部模板把数据渲染进固定模板，而装饰器通过组合把整块内容包裹起来：它用 [`templates.Inner`](https://gohugo.io/functions/templates/inner/) 函数作为占位符，指定把外部内容注入到包装布局的哪个位置。
:   参见：[详情](https://gohugo.io/templates/partial-decorators/)。

partial template（局部模板）
:   *局部模板* 是从其他任何模板（包括[*短代码*](https://gohugo.io/quick-reference/glossary/#shortcode)、[*渲染钩子*](https://gohugo.io/quick-reference/glossary/#render-hook)和其他局部模板）中调用的[*模板*](https://gohugo.io/quick-reference/glossary/#template)。局部模板要么渲染输出，要么返回值；它也可以调用自身，例如用来[*遍历*](https://gohugo.io/quick-reference/glossary/#walk)某个数据结构。

permalink（永久链接）
:   *永久链接* 是已发布资源或已渲染页面的绝对 URL，包含协议和主机名。

pipe（管道符）
:   参见[*管道*](https://gohugo.io/quick-reference/glossary/#pipeline)。

pipeline（管道）
:   在[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)中，*管道* 是由值、[*函数*](https://gohugo.io/quick-reference/glossary/#function)调用或[*方法*](https://gohugo.io/quick-reference/glossary/#method)调用构成的、可以链式连接的序列。管道中的函数和方法可以接受多个[*参数*](https://gohugo.io/quick-reference/glossary/#argument)。

    用管道符（`|`）分隔一串命令即可构成链式管道。在[*链式管道*](https://gohugo.io/quick-reference/glossary/#chained-pipeline)中，每条命令的结果作为最后一个参数传给下一条命令，管道中最后一条命令的输出就是整个管道的值。

pretty URL（美观 URL）
:   *美观 URL* 是不含文件扩展名的 URL。

primary output format（主输出格式）
:   给定[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)的*主输出格式*，是 [outputs 配置](https://gohugo.io/configuration/outputs/)中的第一项。

processable image（可处理图片）
:   *可处理图片* 是具备下列[*媒体类型*](https://gohugo.io/quick-reference/glossary/#media-type)之一的图片文件：

    - `image/avif`
    - `image/bmp`
    - `image/gif`
    - `image/jpeg`
    - `image/png`
    - `image/tiff`
    - `image/webp`

    Hugo 能解码和编码这些图片格式，因此你可以使用适用于图片的任何[资源方法](https://gohugo.io/methods/resource/)，例如 `Width`、`Height`、`Crop`、`Fill`、`Fit`、`Filter`、`Process` 和 `Resize`。

    用 [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/) 函数判断 Hugo 是否能处理某张图片。

project（项目）
:   *项目* 是用于生成一个或多个[*站点*](https://gohugo.io/quick-reference/glossary/#site)的[*组件*](https://gohugo.io/quick-reference/glossary/#component)集合。项目可以只包含单个站点，但 Hugo 允许一个项目按[*语言*](https://gohugo.io/quick-reference/glossary/#language)、[*角色*](https://gohugo.io/quick-reference/glossary/#role)和[*版本*](https://gohugo.io/quick-reference/glossary/#version)生成站点矩阵。项目是所有站点共享资产与逻辑的父容器。

publication path（发布路径）
:   *发布路径* 是已发布文件相对于 `public` 目录的位置。对页面而言，Hugo 由 URL 路径、[*输出格式*](https://gohugo.io/quick-reference/glossary/#output-format)和项目配置推导发布路径。例如 URL 路径为 `/posts/post-1/` 的页面，Hugo 会发布到 `posts/post-1/index.html`。在多主机项目中，发布路径还以语言键开头。
:   参见：[详情](https://gohugo.io/content-management/organization/#url-paths)。

publish（发布）
:   参见[*构建*](https://gohugo.io/quick-reference/glossary/#build)。

raw string literal（原始字符串字面量）
:   *原始字符串字面量* 是用反引号括起的字符序列，例如 `` `bar` ``。反引号内可以出现除反引号之外的任何字符；反斜杠没有特殊含义，字符串可以包含换行。Go 会从原始字符串值中丢弃回车符（`\r`）。
:   参见：[详情](https://go.dev/ref/spec#String_literals)。

regular expression（正则表达式）
:   *正则表达式*（又称 *regex*）是定义搜索模式的字符序列。在模板或项目配置中定义正则表达式时，请使用 [RE2 语法](https://github.com/google/re2/wiki/syntax)。

regular page（常规页面）
:   *常规页面* 是[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)为 `page` 的页面。

:   另见：[*内容区页面*](https://gohugo.io/quick-reference/glossary/#section-page)。

relative permalink（相对永久链接）
:   *相对永久链接* 是已发布资源或已渲染页面的主机相对 URL。

remote resource（远程资源）
:   *远程资源* 是远程服务器上可通过 HTTP 或 HTTPS 访问的文件。

render hook（渲染钩子）
:   *渲染钩子* 是覆盖标准 Markdown 渲染行为的[*模板*](https://gohugo.io/quick-reference/glossary/#template)。
:   参见：[详情](https://gohugo.io/render-hooks/)。

resource（资源）
:   *资源* 是构建过程所消费、用于增强或生成内容、结构、行为或呈现的任何文件，例如图片、视频、内容片段、CSS、Sass、JavaScript 和数据。

    Hugo 支持三类资源：[*全局资源*](https://gohugo.io/quick-reference/glossary/#global-resource)、[*页面资源*](https://gohugo.io/quick-reference/glossary/#page-resource)和[*远程资源*](https://gohugo.io/quick-reference/glossary/#remote-resource)。

resource getter（资源获取器）
:   *资源获取器* 为基于路径的查找提供资源。常见的资源获取器包括：

    - 资源切片，例如 `slice $resource1 $resource2`
    - [`Resources.Mount`](https://gohugo.io/methods/page/resources/#mount) 的返回值

resource type（资源类型）
:   资源类型是资源[*媒体类型*](https://gohugo.io/quick-reference/glossary/#media-type)的主要类型。默认情况下，Markdown、HTML、AsciiDoc、Pandoc、reStructuredText 和 Emacs Org Mode 等内容文件的资源类型为 `page`。其他资源类型还有 `image`、`text`、`video` 等。可用 `Resource` 对象上的 [`ResourceType`](https://gohugo.io/methods/resource/resourcetype/) 方法获取资源类型。

role（角色）
:   *角色* 是一个[*维度*](https://gohugo.io/quick-reference/glossary/#dimension)，让同一逻辑页面可以按目标受众以不同形式呈现。如果说[*语言*](https://gohugo.io/quick-reference/glossary/#language)关注本地化、[*版本*](https://gohugo.io/quick-reference/glossary/#version)关注生命周期，那么角色维度则让项目无需复制内容即可生成页面的多种变体。

:   另见：[*默认角色*](https://gohugo.io/quick-reference/glossary/#default-role)。

rune（符文）
:   *符文* 是把单个字符表示为数字的一种方式。在 Hugo 和 Go 中，文本以字节序列存储。像 `x` 这样的基本字母只占一个字节，而 `ü` 这样的单个字符则由多个字节组成。符文把整个字符表示为一个值，无论它需要多少字节存储。

    符文是 32 位[*整数*](https://gohugo.io/quick-reference/glossary/#integer)的另一种叫法，存储的是 Unicode [*码点*](https://gohugo.io/quick-reference/glossary/#code-point)，即官方为该字符分配的编号。

    当你需要按字符而非按原始数据大小处理文本时，就是在与符文打交道。在[*模板*](https://gohugo.io/quick-reference/glossary/#template)中用[*符文字面量*](https://gohugo.io/quick-reference/glossary/#rune-literal)书写符文，例如 `'x'`、`'\n'` 或 `'ü'`。

rune literal（符文字面量）
:   *符文字面量* 是[*符文*](https://gohugo.io/quick-reference/glossary/#rune)在[*模板*](https://gohugo.io/quick-reference/glossary/#template)中的文本表示形式，由单引号括起的字符序列构成，例如 `'x'`、`'\n'` 或 `'ü'`。

    [*解释型字符串字面量*](https://gohugo.io/quick-reference/glossary/#interpreted-string-literal)和[*原始字符串字面量*](https://gohugo.io/quick-reference/glossary/#raw-string-literal)表示一串字符，而符文字面量表示的是标识某个 Unicode [*码点*](https://gohugo.io/quick-reference/glossary/#code-point)的单个[*整数*](https://gohugo.io/quick-reference/glossary/#integer)值。引号内可以出现除换行符和未转义单引号之外的任何字符。以反斜杠（`\`）开头的多字符序列用于编码特定值，例如 `\n` 表示换行，`\u00FC` 表示字母 `ü`。
:   参见：[详情](https://go.dev/ref/spec#Rune_literals)。

scalar（标量）
:   *标量* 是单个值，取[*字符串*](https://gohugo.io/quick-reference/glossary/#string)、[*整数*](https://gohugo.io/quick-reference/glossary/#integer)、[*浮点数*](https://gohugo.io/quick-reference/glossary/#floating-point)或[*布尔值*](https://gohugo.io/quick-reference/glossary/#boolean)之一。
:   参见：[详情](https://gohugo.io/quick-reference/data-types/#scalars)。

scope（作用域）
:   *作用域* 指代码中某个[*变量*](https://gohugo.io/quick-reference/glossary/#variable)或[*对象*](https://gohugo.io/quick-reference/glossary/#object)可被访问的特定范围。例如在一个[*模板*](https://gohugo.io/quick-reference/glossary/#template)中初始化的变量，在另一个模板中不可用。

section（内容区）
:   *内容区*（section）是顶层内容目录，或任何包含 `_index.md` 文件的内容目录。

section page（内容区页面）
:   *内容区页面* 是[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)为 `section` 的页面。它通常列出当前[*内容区*](https://gohugo.io/quick-reference/glossary/#section)内的[*常规页面*](https://gohugo.io/quick-reference/glossary/#regular-page)、其他内容区页面，或两者兼有。

seed（随机种子）
:   *随机种子* 是生成伪随机数的计算机算法的起点。使用同一种子，总是产生同一串数字，这对仿真、密码学和电子游戏等领域中的可重现性至关重要。
:   参见：[详情](https://en.wikipedia.org/wiki/Random_seed)。

segment（片段）
:   *片段*（segment）是站点的一个子集，可按[*逻辑路径*](https://gohugo.io/quick-reference/glossary/#logical-path)、[*站点矩阵*](https://gohugo.io/quick-reference/glossary/#sites-matrix)、[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)或[*输出格式*](https://gohugo.io/quick-reference/glossary/#output-format)筛选。
:   参见：[详情](https://gohugo.io/configuration/segments/)。

server-relative（服务器相对路径）
:   *服务器相对路径* 是生成站点中从 Web 服务器根目录算起的最终路径，总以斜杠开头，并计入 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 以及语言、[*角色*](https://gohugo.io/quick-reference/glossary/#role)、版本等[*内容维度*](https://gohugo.io/quick-reference/glossary/#content-dimension)前缀。例如 `/en/examples/old-name/` 就是服务器相对路径。

:   另见：[*页面相对路径*](https://gohugo.io/quick-reference/glossary/#page-relative)、[*站点相对路径*](https://gohugo.io/quick-reference/glossary/#site-relative)。

shortcode（短代码）
:   *短代码* 是在标记文本中调用的[*模板*](https://gohugo.io/quick-reference/glossary/#template)，可接受任意数量的[*参数*](https://gohugo.io/quick-reference/glossary/#argument)。在任何[*内容格式*](https://gohugo.io/quick-reference/glossary/#content-format)中都可以用短代码往内容里插入视频、图片、社交媒体嵌入等元素。
:   参见：[详情](https://gohugo.io/content-management/shortcodes/)。

site（站点）
:   *站点* 是[*项目*](https://gohugo.io/quick-reference/glossary/#project)的一个具体实例，代表[*语言*](https://gohugo.io/quick-reference/glossary/#language)、[*角色*](https://gohugo.io/quick-reference/glossary/#role)和[*版本*](https://gohugo.io/quick-reference/glossary/#version)的唯一组合。简单项目可能只含单个站点，但 Hugo 的多维内容模型允许同一套代码同时生成站点矩阵。

site root（站点根目录）
:   *站点根目录* 是当前[*站点*](https://gohugo.io/quick-reference/glossary/#site)相对于 `public` 目录的根目录，可能包含一个或多个内容[*维度*](https://gohugo.io/quick-reference/glossary/#dimension)前缀，例如[*语言*](https://gohugo.io/quick-reference/glossary/#language)、[*角色*](https://gohugo.io/quick-reference/glossary/#role)或[*版本*](https://gohugo.io/quick-reference/glossary/#version)。

    | 项目类型 | 站点根目录示例 |
    | --- | --- |
    | 单语言 | `/`、`/guest`、`/guest/v1.2.3` |
    | 多语言单主机 | `/en`、`/guest/en`、`/guest/v1.2.3/en` |
    | 多语言多主机 | `/en`、`/en/guest`、`/en/guest/v1.2.3` |

site-relative（站点相对路径）
:   *站点相对路径* 相对于 `content` 目录根解析，以斜杠开头。例如 `/old-name` 就是站点相对路径。

:   另见：[*页面相对路径*](https://gohugo.io/quick-reference/glossary/#page-relative)、[*服务器相对路径*](https://gohugo.io/quick-reference/glossary/#server-relative)。

sites complements（站点互补配置）
:   *站点互补配置* 是在内容 front matter 或文件挂载中定义的配置对象，用于指明与之互补的[*站点*](https://gohugo.io/quick-reference/glossary/#site)。该配置的结构是[*通配切片*](https://gohugo.io/quick-reference/glossary/#glob-slice)构成的映射。

sites matrix（站点矩阵）
:   *站点矩阵* 是在内容 front matter 或文件挂载中定义的配置对象，用于控制 Hugo 为哪些[*站点*](https://gohugo.io/quick-reference/glossary/#site)生成该内容。若在模板的文件挂载中定义，则控制该模板适用于哪些站点。在 Hugo 的多维内容模型中，该矩阵定义三个维度的交集：[*语言*](https://gohugo.io/quick-reference/glossary/#language)、[*角色*](https://gohugo.io/quick-reference/glossary/#role)和[*版本*](https://gohugo.io/quick-reference/glossary/#version)。配置结构是[*通配切片*](https://gohugo.io/quick-reference/glossary/#glob-slice)构成的映射。

:   另见：[*站点互补配置*](https://gohugo.io/quick-reference/glossary/#sites-complements)、[front matter: sites](https://gohugo.io/content-management/front-matter/#sites)、[模块挂载: sites](https://gohugo.io/configuration/module/#sites)、[片段: sites](https://gohugo.io/configuration/segments/#sites)。

slice（切片）
:   *切片* 是带编号的[*元素*](https://gohugo.io/quick-reference/glossary/#element)序列。与 Go 的[*数组*](https://gohugo.io/quick-reference/glossary/#array)数据类型不同，切片长度是动态的。切片中的元素可以是[*标量*](https://gohugo.io/quick-reference/glossary/#scalar)、数组、[*映射*](https://gohugo.io/quick-reference/glossary/#map)、页面或其他切片。
:   参见：[详情](https://go.dev/ref/spec#Slice_types)。

string（字符串）
:   *字符串* 是字节序列。例如 `"What is 6 times 7?"` 就是一个字符串。
:   参见：[详情](https://gohugo.io/quick-reference/data-types/#scalars)。

symbolic link（符号链接）
:   *符号链接*（又称 symlink）是按路径指向另一个文件或目录的文件。程序跟随符号链接时，读写的是目标而非链接本身。与[*硬链接*](https://gohugo.io/quick-reference/glossary/#hard-link)不同，符号链接并不指向数据本身；目标一旦移动或删除，链接就失效了。
:   参见：[详情](https://en.wikipedia.org/wiki/Symbolic_link)。

symlink（符号链接）
:   参见[*符号链接*](https://gohugo.io/quick-reference/glossary/#symbolic-link)。

taxonomic weight（分类权重）
:   *分类权重* 在 front matter 中定义，且对每种分类法各自独立，它决定[*分类法对象*](https://gohugo.io/quick-reference/glossary/#taxonomy-object)内所含页面集合的排序。
:   参见：[详情](https://gohugo.io/content-management/taxonomies/#taxonomic-weight)。

taxonomy（分类法）
:   *分类法* 是一组用于划分内容的[*术语*](https://gohugo.io/quick-reference/glossary/#term)。例如 `colors` 分类法可以包含 `red`、`green` 和 `blue` 三个术语。
:   参见：[详情](https://gohugo.io/content-management/taxonomies/)。

taxonomy object（分类法对象）
:   *分类法对象* 是[*术语*](https://gohugo.io/quick-reference/glossary/#term)及其对应[*加权页面*](https://gohugo.io/quick-reference/glossary/#weighted-page)构成的[*映射*](https://gohugo.io/quick-reference/glossary/#map)。

taxonomy page（分类法页面）
:   *分类法页面* 是[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)为 `taxonomy` 的页面，通常列出某个[*分类法*](https://gohugo.io/quick-reference/glossary/#taxonomy)下的[*术语*](https://gohugo.io/quick-reference/glossary/#term)。

template（模板）
:   *模板* 是含有[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)的文件，位于[*统一文件系统*](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `layouts` 目录中。
:   参见：[详情](https://gohugo.io/templates/)。

template action（模板动作）
:   *模板动作* 是[*模板*](https://gohugo.io/quick-reference/glossary/#template)中的数据求值或控制结构，由 `{{` 和 `}}` 界定。
:   参见：[详情](https://pkg.go.dev/text/template#hdr-Actions)。

term（术语）
:   *术语* 是[*分类法*](https://gohugo.io/quick-reference/glossary/#taxonomy)中的一个成员，用于划分内容。
:   参见：[详情](https://gohugo.io/content-management/taxonomies/)。

term page（术语页面）
:   *术语页面* 是[*页面类型*](https://gohugo.io/quick-reference/glossary/#page-kind)为 `term` 的页面，通常列出带有某个[*术语*](https://gohugo.io/quick-reference/glossary/#term)的[*常规页面*](https://gohugo.io/quick-reference/glossary/#regular-page)和[*内容区页面*](https://gohugo.io/quick-reference/glossary/#section-page)。

theme（主题）
:   *主题* 是一种[*模块*](https://gohugo.io/quick-reference/glossary/#module)，提供完整的一套[*组件*](https://gohugo.io/quick-reference/glossary/#component)，定义站点的布局、呈现和行为。每个主题都是模块，但并非每个模块都是主题。

time zone（时区）
:   *时区* 是观察同一本地时间的地理区域，用 [*IANA*](https://gohugo.io/quick-reference/glossary/#iana) 名称标识，例如 `America/Los_Angeles` 或 `Europe/Oslo`。由于夏令时，一个时区一年内可能有多个[*时区偏移*](https://gohugo.io/quick-reference/glossary/#time-zone-offset)。例如 `America/Los_Angeles` 冬季偏移为 `-08:00`，夏季为 `-07:00`。

    `PST`、`CET` 这样的字符串不是时区，而是时区缩写，且同一缩写可能指向多个时区。例如 `CST` 既可指偏移 `-06:00` 的 `America/Chicago`，也可指偏移 `+08:00` 的 `Asia/Shanghai`。
:   参见：[详情](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)。

time zone offset（时区偏移）
:   *时区偏移* 是本地时间与 [*UTC*](https://gohugo.io/quick-reference/glossary/#utc) 的差值，例如 `-07:00` 或 `+01:00`。仅凭偏移无法确定[*时区*](https://gohugo.io/quick-reference/glossary/#time-zone)或其缩写，因为许多时区共用同一偏移。例如 2023 年 7 月 15 日，`-07:00` 同时适用于缩写为 `PDT` 的 `America/Los_Angeles` 和缩写为 `MST` 的 `America/Phoenix`。
:   参见：[详情](https://en.wikipedia.org/wiki/UTC_offset)。

token（标记）
:   *标记*（token）是格式字符串中以冒号开头的标识符，渲染时会被替换为相应的值。在以下场景中使用标记：

    - 配置[文件缓存](https://gohugo.io/configuration/caches/#tokens)、[front matter](https://gohugo.io/configuration/front-matter/#tokens)和[永久链接](https://gohugo.io/configuration/permalinks/#tokens)
    - 本地化[日期](https://gohugo.io/functions/time/format/#localization)
    - 设置 front matter 中的 [`url`](https://gohugo.io/content-management/urls/#tokens)

translation table（翻译表）
:   *翻译表* 是 `i18n` 目录下的 JSON、TOML 或 YAML 文件，按 [RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646) 命名，存放单一语言的译文。

type（类型）
:   参见[*内容类型*](https://gohugo.io/quick-reference/glossary/#content-type)。

ugly URL（丑陋 URL）
:   *丑陋 URL* 是带文件扩展名的 URL。

unified file system（统一文件系统）
:   Hugo 的*统一文件系统*为七种[*组件*](https://gohugo.io/quick-reference/glossary/#component)类型分别提供分层视图：[*原型*](https://gohugo.io/quick-reference/glossary/#archetype)、assets、content、data、templates、[*翻译表*](https://gohugo.io/quick-reference/glossary/#translation-table)和静态文件。项目中的组件目录层叠在[*模块*](https://gohugo.io/quick-reference/glossary/#module)的组件目录之上；当多层中存在同名文件时，Hugo 使用层级最高的那一份。

unmarshal（反序列化）
:   *反序列化*（动词）指把可串行化的对象转换为数据结构。例如你可以把 JSON 文件反序列化为[*映射*](https://gohugo.io/quick-reference/glossary/#map)，然后在模板中访问它。
:   参见：[详情](https://gohugo.io/functions/transform/unmarshal/)。

UTC（协调世界时）
:   *UTC* 是协调世界时（Coordinated Universal Time）的缩写，是全球通用的时间标准，用于校准时钟与时间，也是全球民用时间与时区的基准。
:   参见：[详情](https://en.wikipedia.org/wiki/Coordinated_Universal_Time)。

variable（变量）
:   *变量* 是用户自定义的[*标识符*](https://gohugo.io/quick-reference/glossary/#identifier)，以 `$` 符号开头，代表任意数据类型的值，在[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)中初始化或赋值。例如 `$foo` 和 `$bar` 就是变量。

vendor（依赖内置）
:   *依赖内置*（vendor，动词）指把第三方依赖的源代码纳入项目仓库，而不是在需要时从外部包管理器下载。

    执行依赖内置时，你把依赖从临时缓存复制到一个专门的目录，并把它提交到版本控制系统中。

version（版本）
:   *版本* 是一个[*维度*](https://gohugo.io/quick-reference/glossary/#dimension)，代表内容的一个具体迭代、发布或生命周期阶段。如果说[*语言*](https://gohugo.io/quick-reference/glossary/#language)关注本地化、[*角色*](https://gohugo.io/quick-reference/glossary/#role)关注受众，那么版本维度则让你可以借助[语义化版本](https://semver.org/)同时维护同一内容的多份状态。

:   另见：[*默认版本*](https://gohugo.io/quick-reference/glossary/#default-version)。

view template（视图模板）
:   *视图模板* 是在 `Page` 对象上用 [`Render`](https://gohugo.io/methods/page/render/) 方法调用的模板。
:   参见：[详情](https://gohugo.io/templates/types/#view)。

walk（遍历）
:   *遍历*（walk，动词）指递归地走访嵌套数据结构。例如要渲染多级菜单，你可以遍历菜单项及其子项。

weight（权重）
:   *权重* 是用于在有序[*集合*](https://gohugo.io/quick-reference/glossary/#collection)中定位元素的数值。请用非零整数赋权重：较轻的元素浮到顶部，较重的沉到底部。未赋权重或权重为零的元素被 Hugo 放在集合末尾。可以给页面、菜单项、语言、[*角色*](https://gohugo.io/quick-reference/glossary/#role)、版本和输出格式赋权重。

weighted page（加权页面）
:   *加权页面* 存在于[*分类法对象*](https://gohugo.io/quick-reference/glossary/#taxonomy-object)内，是由两个[*元素*](https://gohugo.io/quick-reference/glossary/#element)构成的[*映射*](https://gohugo.io/quick-reference/glossary/#map)：一个 `Page` 对象，以及它在 front matter 中定义的[*分类权重*](https://gohugo.io/quick-reference/glossary/#taxonomic-weight)。用 `Page` 和 `Weight` 两个键访问这两个元素。

workspace（工作区）
:   *工作区* 是磁盘上[*模块*](https://gohugo.io/quick-reference/glossary/#module)的集合。
:   参见：[详情](https://gohugo.io/hugo-modules/use-modules/#workspace)。

wrapper component（包装组件）
:   *包装组件* 是一种接口模式，通过组合而非固定参数来包裹其他内容。它提供一个可复用的外壳，负责布局、样式或逻辑，让调用它的模板可以把任意内容注入组件内部。

:   另见：[*局部装饰器*](https://gohugo.io/quick-reference/glossary/#partial-decorator)。

zero time（零值时间）
:   零值时间是 0001 年 1 月 1 日 00:00:00 UTC。按 [RFC3339](https://www.rfc-editor.org/rfc/rfc3339) 格式化，零值时间为 0001-01-01T00:00:00-00:00。
