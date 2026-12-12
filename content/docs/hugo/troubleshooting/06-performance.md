---
title: "性能"
weight: 6
---

# 性能

评估并改进项目构建的性能。

## 病毒扫描

病毒扫描器是系统防护的重要组成部分，但它们会严重拖慢像 Hugo 这样频繁读写磁盘的应用。例如，使用 Microsoft Defender Antivirus 时，某些项目的构建时间可能增加 400% 甚至更多。

在你构建项目之前，病毒扫描器已经评估过项目目录中的文件了。构建期间再次扫描它们没有必要。要提升性能，请把 Hugo 的可执行文件加入病毒扫描器的**进程排除**列表。

例如，使用 Microsoft Defender Antivirus 时，走这个导航路径：

**开始** > **设置** > **隐私和安全性** > **Windows 安全中心** > **打开 Windows 安全中心** > **病毒和威胁防护** > **管理设置** > **添加或删除排除项** > **添加排除项** > **进程**

然后输入 `hugo.exe` 并点击**添加**按钮。

病毒扫描排除项很常见，但更改这些设置时要谨慎，详见 [Microsoft Defender Antivirus 文档](https://support.microsoft.com/en-us/topic/how-to-add-a-file-type-or-process-exclusion-to-windows-security-e524cbc2-3975-63c2-f9d1-7c2eb5331e53)。

其它病毒扫描器有类似的排除机制，详见它们各自的文档。

## 模板指标

Hugo 很快，但低效的模板会降低性能。启用模板指标，以确定哪些模板耗时最多，并找出缓存机会：

```
hugo build --templateMetrics --templateMetricsHints
```

结果大致如下：

{{< details summary="模板指标输出示例" >}}

```
Template Metrics:

       cumulative       average       maximum      cache  percent  cached  total  
         duration      duration      duration  potential   cached   count  count  template
       ----------      --------      --------  ---------  -------  ------  -----  --------
         14.95  s      20.54 ms     278.74 ms          0        0       0    728  single.html
          3.20  s       4.03 ms      33.23 ms         99        0       0    793  _partials/layouts/header/header.html
          2.91  s       3.67 ms      29.58 ms         34        0       0    793  _partials/layouts/head/head.html
          1.82  s       2.30 ms      23.97 ms        100        0       0    793  _partials/layouts/head/head-js.html
          1.54  s     231.79 µs      23.49 ms          0        0       0   6632  _markup/render-link.html
          1.37  s       1.73 ms      19.99 ms         91        0       0    793  _partials/layouts/header/qr.html
        898.03 ms     338.24 µs      28.84 ms          0        0       0   2655  _markup/render-codeblock.html
        828.14 ms      13.15 ms      42.49 ms          0        0       0     63  list.html
        648.23 ms     817.44 µs      18.71 ms        100        0       0    793  _partials/layouts/footer.html
        624.87 ms     787.98 µs      18.88 ms         23        0       0    793  _partials/opengraph/opengraph.html
        515.61 ms       1.44 ms      23.17 ms          0        0       0    359  _shortcodes/code-toggle.html
        431.74 ms     544.44 µs      16.66 ms        100        0       0    793  _partials/layouts/search/input.html
        361.07 ms     227.66 µs       3.56 ms         58        0       0   1586  _partials/_inline/qr
        353.60 ms     445.90 µs      17.17 ms         18        0       0    793  _partials/schema.html
        292.99 ms     369.00 µs      18.63 ms         99        0       0    794  _partials/layouts/home/sponsors.html
        282.03 ms     355.64 µs      15.65 ms         28        0       0    793  _partials/twitter_cards.html
        279.74 ms     279.74 ms     279.74 ms        100        0       0      1  _partials/helpers/linkcss.html
        230.48 ms     642.01 µs       9.04 ms          0        0       0    359  _markup/render-blockquote.html
        227.22 ms     287.25 µs      12.19 ms         38        0       0    791  _partials/layouts/docsheader.html
        206.41 ms     260.29 µs      10.04 ms        100        0       0    793  _partials/layouts/header/mobilemenu.html
        202.75 ms     127.83 µs      15.57 ms         75        0       0   1586  _partials/helpers/linkjs.html
        152.33 ms     192.09 µs      16.63 ms        100        0       0    793  _partials/layouts/search/results.html
        137.02 ms     172.78 µs      10.88 ms        100        0       0    793  _partials/layouts/header/githubstars.html
        121.06 ms     152.66 µs       1.55 ms          0        0       0    793  _partials/opengraph/get-featured-image.html
        120.00 ms     165.07 µs       2.71 ms         15        0       0    727  _partials/layouts/in-this-section.html
        116.10 ms     607.86 µs      11.93 ms          0        0       0    191  _shortcodes/new-in.html
         84.77 ms      29.47 µs       5.92 ms        100        0       0   2876  _partials/inline/h-rh-l/validate-fragment.html
         71.97 ms      80.51 µs       2.81 ms          0        0       0    894  _partials/inline/h-rh-l/get-glossary-link-attributes.html
         70.27 ms      88.84 µs       5.66 ms         42        0       0    791  _partials/layouts/breadcrumbs.html
         53.72 ms       1.68 ms       8.50 ms          0        0       0     32  _shortcodes/img.html
         50.23 ms      63.34 µs       4.77 ms          0        0       0    793  _partials/layouts/hooks/body-main-start.html
         48.01 ms      48.01 ms      48.01 ms          0        0       0      1  home.html
         42.23 ms      42.23 ms      42.23 ms          0        0       0      1  404.html
         41.13 ms      56.50 µs       2.49 ms          5        0       0    728  _partials/layouts/toc.html
         39.26 ms      24.75 µs       1.28 ms         99        0       0   1586  _partials/_funcs/get-page-images.html
         24.70 ms      31.15 µs       1.09 ms        100        0       0    793  _partials/helpers/gtag.html
         23.87 ms       2.39 ms      10.01 ms          0        0       0     10  _markup/render-codeblock-goat.html
         22.62 ms      96.24 µs       2.12 ms         80        0       0    235  _partials/layouts/blocks/feature-state.html
         21.58 ms       9.07 µs       3.63 ms        100      100    2378   2380  _partials/helpers/funcs/get-github-info.html
         21.19 ms      29.10 µs     902.28 µs         97        0       0    728  _partials/layouts/page-edit.html
         20.03 ms      90.24 µs       1.49 ms          0        0       0    222  _shortcodes/include.html
         20.02 ms      27.50 µs     593.31 µs         97        0       0    728  _partials/layouts/related.html
         19.91 ms      19.91 ms      19.91 ms          0        0       0      1  /news/_content.gotmpl
         19.83 ms     450.58 µs       4.69 ms          0        0       0     44  _shortcodes/deprecated-in.html
         18.70 ms      18.70 ms      18.70 ms        100        0       0      1  _partials/helpers/funcs/get-remote-data.html
         17.03 ms      74.37 µs       1.80 ms          0        0       0    229  _markup/render-table.html
         10.61 ms      13.38 µs       2.29 ms         90        0       0    793  _partials/layouts/blocks/modal.html
         10.14 ms      12.79 µs       1.17 ms        100        0       0    793  _partials/layouts/header/mastodon.html
          9.57 ms       9.57 ms       9.57 ms          0        0       0      1  sitemap.xml
          9.35 ms      24.68 µs     637.73 µs         50        0       0    379  _partials/layouts/blocks/alert.html
          6.96 ms       8.77 µs     935.10 µs         99        0       0    794  _partials/layouts/search/button.html
          5.38 ms       2.69 ms       3.20 ms          0        0       0      2  _shortcodes/quick-reference.html
          5.32 ms       9.92 µs       1.03 ms         75        0       0    536  _partials/docs/functions-signatures.html
          5.13 ms       6.47 µs       1.36 ms        100        0       0    793  _partials/layouts/hooks/body-end.html
          5.02 ms     152.09 µs       1.22 ms          0        0       0     33  _shortcodes/glossary-term.html
          4.65 ms     132.78 µs       1.71 ms          2        0       0     35  _partials/inline/get-resource.html
          3.98 ms       1.99 ms       3.56 ms          0        0       0      2  _shortcodes/datatable.html
          3.89 ms     388.92 µs     929.41 µs          0        0       0     10  _shortcodes/render-list-of-pages-in-section.html
          3.80 ms       2.39 µs     963.41 µs        100        0       0   1586  _partials/layouts/header/theme.html
          3.44 ms       6.42 µs     795.02 µs         19        0       0    536  _partials/docs/functions-aliases.html
          3.10 ms       3.10 ms       3.10 ms          0        0       0      1  _shortcodes/glossary.html
          2.57 ms       4.80 µs     256.63 µs         88        0       0    536  _partials/docs/functions-return-type.html
          2.54 ms       2.54 ms       2.54 ms        100        0       0      1  _partials/layouts/home/opensource.html
          1.97 ms       2.48 µs     501.94 µs        100        0       0    793  _partials/layouts/icons.html
          1.85 ms      32.98 µs     178.18 µs          0        0       0     56  _shortcodes/eturl.html
          1.74 ms       1.74 ms       1.74 ms          0        0       0      1  home.redir
          1.70 ms     340.42 µs     596.87 µs          0        0       0      5  _shortcodes/qr.html
          1.65 ms     235.82 µs       1.03 ms          0        0       0      7  _markup/render-passthrough.html
          1.53 ms       1.53 ms       1.53 ms          0        0       0      1  _shortcodes/syntax-highlighting-styles.html
          1.51 ms       1.51 ms       1.51 ms          0        0       0      1  _shortcodes/root-configuration-keys.html
          1.45 ms       1.82 µs     839.08 µs        100        0       0    793  _partials/layouts/templates.html
          1.34 ms       1.34 ms       1.34 ms        100        0       0      1  _partials/helpers/validation/validate-keywords.html
          1.30 ms       1.30 ms       1.30 ms          0        0       0      1  _shortcodes/per-lang-config-keys.html
          1.18 ms      21.89 µs      76.24 µs          0        0       0     54  _markup/render-image.html
          1.15 ms       1.46 µs      36.50 µs        100        0       0    793  _partials/layouts/search/algolialogo.html
        775.57 µs     775.57 µs     775.57 µs        100        0       0      1  _partials/helpers/picture.html
        748.41 µs     374.21 µs     402.25 µs          0        0       0      2  list.rss.xml
        718.91 µs     718.91 µs     718.91 µs          0        0       0      1  _shortcodes/figure.html
        696.14 µs     232.04 µs     263.44 µs          0        0       0      3  _shortcodes/newtemplatesystem.html
        676.21 µs     852.00 ns      16.23 µs        100        0       0    793  _partials/layouts/head/speculationrules.html
        618.07 µs     618.07 µs     618.07 µs          0        0       0      1  _shortcodes/chroma-lexers.html
        605.82 µs     763.00 ns      29.52 µs        100        0       0    793  _partials/layouts/hooks/body-start.html
        444.33 µs     222.17 µs     342.78 µs          0        0       0      2  _shortcodes/highlight.html
        398.33 µs     398.33 µs     398.33 µs          0        0       0      1  _shortcodes/render-table-of-pages-in-section.html
        243.64 µs     121.82 µs     125.32 µs          0        0       0      2  _shortcodes/youtube.html
        235.46 µs      39.24 µs      66.03 µs          0        0       0      6  _shortcodes/current-go-version.html
        229.98 µs      12.78 µs      39.15 µs          0        0       0     18  _shortcodes/get-page-desc.html
        193.19 µs       8.05 µs      34.85 µs         52        0       0     24  _partials/layouts/date.html
        184.80 µs     184.80 µs     184.80 µs          0        0       0      1  _shortcodes/x.html
        125.61 µs     125.61 µs     125.61 µs          0        0       0      1  _shortcodes/details.html
        106.29 µs     106.29 µs     106.29 µs          0        0       0      1  _shortcodes/hl.html
         81.00 µs      81.00 µs      81.00 µs          0        0       0      1  _shortcodes/syntax-highlighting-styles-light-with-counterpart.html
         47.32 µs      23.66 µs      40.66 µs          0        0       0      2  _shortcodes/param.html
         42.67 µs      42.67 µs      42.67 µs        100        0       0      1  _partials/layouts/home/features.html
         37.00 µs      37.00 µs      37.00 µs          0        0       0      1  _shortcodes/instagram.html
         35.17 µs      35.17 µs      35.17 µs          0        0       0      1  _shortcodes/vimeo.html
          1.95 µs       1.95 µs       1.95 µs          0        0       0      1  home.headers
          1.81 µs     258.00 ns     977.00 ns          0        0       0      7  _shortcodes/module-mounts-note.html
```
{{< /details >}}

从左到右，各列的含意是：

cumulative duration（累计耗时）
:   执行该模板所花费的累计时间。

average duration（平均耗时）
:   执行该模板所花费的平均时间。

maximum duration（最大耗时）
:   执行该模板所花费的最长时间。

cache potential（缓存潜力）
:   产生与第一次执行相同输出的执行所占的百分比。对于缓存潜力为 100% 的 *partial* 模板，应改用 [`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/) 函数而不是 [`partials.Include`](https://gohugo.io/functions/partials/include/) 函数来调用，详见[缓存](#缓存)。

    Hugo 通过把每次执行的渲染输出与第一次执行的输出相比较来计算缓存潜力。它无法检测副作用（例如对 [`fmt.Warnf`](https://gohugo.io/functions/fmt/warnf/) 或 [`fmt.Errorf`](https://gohugo.io/functions/fmt/errorf/) 函数的调用），也无法检测对执行顺序的依赖（例如基于 [`IsHome`](https://gohugo.io/methods/page/ishome/) 方法的条件判断）。一个执行校验、日志记录或基于上下文的条件逻辑的 *partial* 模板，可能显示 100% 缓存潜力，但缓存它会把该行为对除第一次调用之外的所有调用都抑制掉。在用 `partials.IncludeCached` 函数调用该模板之前，请先审查模板的逻辑。

percent cached（缓存比例）
:   Hugo 缓存渲染结果的次数除以 Hugo 执行该模板的次数。

cached count（缓存次数）
:   Hugo 缓存渲染结果的次数。

total count（执行次数）
:   Hugo 执行该模板的次数。

template（模板）
:   该模板的路径，相对于 `layouts` 目录。

Hugo 会同时构建多个页面。由于这种并行性，"cumulative duration"（累计耗时）各值之和通常大于构建项目实际花费的时间。

## 缓存

在构建期间，Hugo 会多次执行某些 *partial* 模板，例如侧边栏或菜单。取决于 *partial* 模板的内容和期望的输出，缓存可以减少执行次数。用 `partials.IncludeCached` 函数来缓存 *partial* 模板的结果。

要为 *partial* 模板创建带缓存的变体，请在 `partials.IncludeCached` 函数的上下文参数之后传递额外参数。

## 定时器

用 [`debug.Timer`](https://gohugo.io/functions/debug/timer/) 函数测量一段代码的执行时间，找出模板中的性能瓶颈。

---
