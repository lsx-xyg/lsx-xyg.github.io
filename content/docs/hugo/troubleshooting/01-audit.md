---
title: "站点审计"
weight: 1
---

# 站点审计

在部署生产站点之前运行此审计。

有些状况会在已发布的站点中产生错误，而 Hugo 在构建期间检测不到。在最终构建之前运行这条命令，把它们找出来。

```text
HUGO_MINIFY_TDEWOLFF_HTML_KEEPCOMMENTS=true HUGO_ENABLEMISSINGTRANSLATIONPLACEHOLDERS=true hugo && grep -inorE "<\!-- raw HTML omitted -->|ZgotmplZ|\[i18n\]|\(<nil>\)|(&lt;nil&gt;)|hahahugo" public/
```

*已在 GNU Bash 5.1 和 GNU grep 3.7 上测试。*

## 输出示例

![站点审计终端输出](https://gohugo.io/troubleshooting/audit/screen-capture.png)

## 说明

上面的命令使用了这些环境变量、`grep` 选项和模式。

### 环境变量

`HUGO_MINIFY_TDEWOLFF_HTML_KEEPCOMMENTS=true`
:   即使启用了压缩，也保留 HTML 注释。它的优先级高于项目配置中的 `minify.tdewolff.html.keepComments`。如果你压缩时不保留 HTML 注释，审计就无法检测到被省略的原始 HTML。

`HUGO_ENABLEMISSINGTRANSLATIONPLACEHOLDERS=true`
:   当翻译缺失时，显示占位符而不是默认值或空字符串。它的优先级高于项目配置中的 `enableMissingTranslationPlaceholders`。

### grep 选项

`-i, --ignore-case`
:   忽略模式与输入数据中的大小写差异，使仅在大小写上不同的字符也能互相匹配。

`-n, --line-number`
:   在输出的每一行前面加上该行在其输入文件中的行号（从 1 开始）。

`-o, --only-matching`
:   只输出匹配行中匹配到的非空部分，每个部分单独一行。

`-r, --recursive`
:   递归读取每个目录下的所有文件，仅在符号链接出现在命令行上时才跟随它。

`-E, --extended-regexp`
:   把模式解释为扩展正则表达式。

### 模式

`<!-- raw HTML omitted -->`
:   默认情况下，Hugo 会在渲染前把原始 HTML 从 Markdown 中移除，并在其位置留下这条 HTML 注释。

`ZgotmplZ`
:   一个特殊值，表示运行时有不安全内容进入了 CSS 或 URL 上下文，详见 Go [`html/template`](https://pkg.go.dev/html/template) 包的文档。

`[i18n]`
:   当翻译缺失时，Hugo 用它代替默认值或空字符串渲染出的占位符。

`(<nil>)`
:   当你把 `nil` 值传给 [`fmt.Printf`](https://gohugo.io/functions/fmt/printf/) 函数时，Hugo 渲染出的字符串。

`(&lt;nil&gt;)`
:   上一个模式的转义形式。当你没有把 `fmt.Printf` 函数的返回值传给 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数时，Hugo 会渲染这个字符串。

`HAHAHUGO`
:   在某些条件下，渲染后的短代码可能包含由 `HAHAHUGO` 与 `SHORTCODE` 拼接而成的标记的全部或一部分（大写或小写）。这在所有情况下都难以检测，但对输出做不区分大小写的 `HAHAHUGO` 搜索，很可能找出其中大部分而不产生误报。
