---
title: "函数"
bookCollapseSection: true
weight: 45
---

# 函数

Hugo 的模板函数按命名空间分组。函数在[模板动作](https://gohugo.io/quick-reference/glossary/#template-action)中使用，接受一个或多个参数并返回一个值；与[方法](https://gohugo.io/quick-reference/glossary/#method)不同，函数不依附于某个对象。

调用函数时可以直接使用完整名称 `strings.Count`，也可以使用别名 `count`：

```go-html-template
{{ strings.Count "a" "aaabaab" }} → 5
{{ "aaabaab" | count "a" }} → 5
```

## 本目录已收录

| 命名空间 | 内容 | 页数 |
| --- | --- | --- |
| [strings](strings/) | 字符串查找、替换、裁剪、大小写、截断、统计 | 32 |
| [collections](collections/) | 切片与映射的追加、合并、过滤、排序、分组、去重 | 27 |
| [math](math/) | 算术、三角函数、取整、随机数与统计计算 | 30 |
| [images](images/) | 图像滤镜、变换、元数据、文本与二维码 | 26 |
| [compare](compare/) | `eq`、`ne`、`gt`、`ge`、`lt`、`le`、`default`、`cond` | 8 |
| [fmt](fmt/) | Printf 风格格式化与构建日志 | 7 |
| [path](path/) | 路径拆解与拼接 | 7 |
| [cast](cast/) | 字符串、整数、浮点数互转 | 3 |
| [transform](transform/) | 语法高亮、Markdown/HTML 互转、转义、数学渲染、数据序列化 | 14 |
| [resources](resources/) | 获取、连接、复制、压缩、指纹化与发布资源 | 13 |
| [urls](urls/) | 构造绝对/相对 URL、锚点与 slug、解析 URL、跨语言引用 | 12 |
| [reflect](reflect/) | 判断值的类型：映射、切片、页面、站点、资源 | 8 |
| [hugo](hugo/) | 版本、构建日期、运行环境、项目目录、数据目录、依赖与全局存储 | 18 |
| [go-template](go-template/) | if、with、range、define、block、return、try 等模板控制结构 | 17 |
| [css](css/) | 打包、PostCSS、Sass、Tailwind CSS 与语法高亮样式表 | 7 |
| [lang](lang/) | 数字、货币、百分比格式化，页面集合合并与 i18n 翻译 | 7 |
| [templates](templates/) | 当前模板信息、推迟执行、模板存在性、装饰器内容块 | 4 |
| [partials](partials/) | 执行局部模板并返回结果，支持缓存 | 2 |
| [global](global/) | 在任意上下文访问当前页面与站点 | 2 |
| [time](time/) | 日期时间解析与格式化、时区、时长、当前时间 | 6 |
| [safe](safe/) | 声明安全的 CSS、HTML、属性、JavaScript、URL | 6 |
| [encoding](encoding/) | base64、十六进制编解码与对象转 JSON | 5 |
| [crypto](crypto/) | MD5、SHA1、SHA256 校验和与 HMAC | 5 |
| [hash](hash/) | FNV32a 与 xxHash 非加密哈希 | 2 |
| [inflect](inflect/) | 英文单复数转换与人类可读化 | 3 |
| [debug](debug/) | 转储对象、统计耗时、可视化空白 | 3 |
| [os](os/) | 读写文件、列目录、文件信息、环境变量 | 5 |
| [js](js/) | esbuild 打包转译、Babel 转译、批次构建 | 3 |
| [diagrams](diagrams/) | 从 GoAT 标记生成 SVG 图表 | 1 |
| [openapi3](openapi3/) | 反序列化 OpenAPI 描述 | 1 |

合计 **284 个函数页**，官方 `functions` 分类的 315 个页面已全部覆盖（284 个函数页 + 31 个命名空间索引页）。

## 常用速查

| 需求 | 函数 |
| --- | --- |
| 截断字符串且不留半个标签 | [`strings.Truncate`](strings/truncate/) |
| 批量替换（多个字符串对） | [`strings.ReplacePairs`](strings/replacepairs/) |
| 正则替换并引用捕获组 | [`strings.ReplaceRE`](strings/replacere/) |
| 统计 CJK 字数 | [`strings.CountWords`](strings/countwords/) |
| 拼装带分隔符的列表 | [`collections.Delimit`](collections/delimit/) |
| 给参数设默认值 | [`compare.Default`](compare/default/) |
| 按条件二选一 | [`compare.Conditional`](compare/conditional/) |
| 格式化后写入构建日志 | [`fmt.Warnf`](fmt/warnf/) |
| 多行代码加语法高亮 | [`transform.Highlight`](transform/highlight/) |
| 打包多个 CSS/JS 文件 | [`resources.Concat`](resources/concat/) |
| 给静态资源加哈希指纹 | [`resources.Fingerprint`](resources/fingerprint/) |
| 生成页面绝对链接 | [`urls.Ref`](urls/ref/) |
| 判断值是否为页面 | [`reflect.IsPage`](reflect/ispage/) |
| 读 data 目录中的数据 | [`hugo.Data`](hugo/data/) |
| 判断是否生产环境 | [`hugo.IsProduction`](hugo/isproduction/) |
| 跨短代码共享状态 | [`hugo.Store`](hugo/store/) |
| 打包并按目标浏览器转换 CSS | [`css.Build`](css/build/) |
| Sass 转 CSS | [`css.Sass`](css/sass/) |
| 生成语法高亮样式表 | [`css.ChromaStyles`](css/chromastyles/) |
| 本地化数字与货币 | [`lang.FormatNumber`](lang/formatnumber/) |
| 取翻译字符串 | [`lang.Translate`](lang/translate/) |
| 格式化日期 | [`time.Format`](time/format/) |
| 转换时区 | [`time.In`](time/in/) |
| 计算 SHA256 | [`crypto.SHA256`](crypto/sha256/) |
| 输出对象结构调试 | [`debug.Dump`](debug/dump/) |
| 读文件内容 | [`os.ReadFile`](os/readfile/) |
| 判断文件是否存在 | [`os.FileExists`](os/fileexists/) |
| 读环境变量 | [`os.Getenv`](os/getenv/) |
| 声明可信 HTML 片段 | [`safe.HTML`](safe/html/) |
| 打包 JS/TS | [`js.Build`](js/build/) |
| 跨模板汇总脚本 | [`js.Batch`](js/batch/) |
| 推迟到渲染结束执行 | [`templates.Defer`](templates/defer/) |
| 渲染装饰器包裹的内容 | [`templates.Inner`](templates/inner/) |

> 说明：函数名、参数占位符与代码示例保持原文，正文说明已译为中文。`functions` 分类至此全部译完。
