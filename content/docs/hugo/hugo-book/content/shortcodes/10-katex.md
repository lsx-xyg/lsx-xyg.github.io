---
title: "KaTeX 数学公式"
weight: 10
---

# KaTeX 数学公式

用 [KaTeX](https://katex.org/) 渲染数学排版。

**激活方式**

首次使用短代码或 `katex` 代码块时，KaTeX 样式会自动包含在页面中。要使用定界符（delimiters），需要配置 [passthrough](#passthrough)。

**块级渲染**

有三种等效的显示数学公式渲染方式：

- **短代码**

  ```
  &#123;&#123;< katex displayMode=true >&#125;&#125;
  f(x) = \int_{-\infty}^\infty
  \hat f(\xi)\,e^{2 \pi i \xi x}\,d\xi
  &#123;&#123;< /katex >&#125;&#125;
  ```

- **代码块**

  ````markdown
  ```katex
  f(x) = \int_{-\infty}^\infty
  \hat f(\xi)\,e^{2 \pi i \xi x}\,d\xi
  ```
  ````

- **美元符号定界符**

  ```
  $$
  f(x) = \int_{-\infty}^\infty
  \hat f(\xi)\,e^{2 \pi i \xi x}\,d\xi
  $$
  ```

**行内渲染**

| 语法 | 输出 |
| --- | --- |
| `{{</* katex >*/>}}\pi(x){{</* /katex >*/>}}` | π(x) |
| `\\( \pi(x) \\)` | π(x) |

**参数**

短代码和代码块参数与 `transform.ToMath` 的原始参数相同，见 Hugo [文档](https://gohugo.io/functions/transform/tomath/#options)。

**Passthrough（透传）**

Hugo 提供了一个 hook，可在不使用代码块或短代码的情况下把数学公式作为透传内容渲染，见 Hugo 文档中的[配置示例](https://gohugo.io/functions/transform/tomath/#example)。

`hugo.yaml`

```yaml
markup:
  goldmark:
    extensions:
      passthrough:
        enable: true
        delimiters:
          block:
          - ['\[', '\]']
          - ['$$', '$$']
          inline:
          - ['\(', '\)']
```

`layouts/_markup/render-passthrough.html`

```
&#123;&#123;/*- $opts := dict "displayMode" (eq .Type "block") -*/&#125;&#125;
&#123;&#123;/*- (transform.ToMath .Inner $opts) -*/&#125;&#125;
```

---
