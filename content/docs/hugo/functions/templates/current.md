---
title: "templates.Current"
weight: 1
---

# templates.Current

返回当前正在执行的模板的信息。

语法
:   templates.Current

返回值
:   tpl.CurrentTemplateInfo

## 用法

`templates.Current` 函数返回当前正在执行的模板的信息，用于调试复杂的模板层级、理解渲染时的执行顺序。

`CurrentTemplateInfo` 对象上有下列方法：

`Ancestors`
:   （`tpl.CurrentTemplateInfos`）返回一个切片，内含当前执行链上每个模板的信息，从当前模板的父模板开始，到最早被调用的模板结束。切片不包含用 `define` 和 `block` 应用的基模板。要按执行顺序排列，可在结果上链式调用 `Reverse` 方法。

`Base`
:   （`tpl.CurrentTemplateInfoCommonOps`）返回表示应用于当前模板的基模板的对象；没有基模板时返回 `nil`。

`Filename`
:   （`string`）返回当前模板的绝对路径。对于[内嵌模板](https://gohugo.io/quick-reference/glossary/#embedded-template)，该值为空。

`Name`
:   （`string`）返回当前模板的名称，通常是相对于 `layouts` 目录的路径。

`Parent`
:   （`tpl.CurrentTemplateInfo`）返回表示当前模板父模板的对象；没有父模板时返回 `nil`。

## 示例

下列示例仅在项目配置中的 `debug` 参数为 `true` 时才展示模板执行情况：

```
params:
  debug: true
```

```
[params]
  debug = true
```

```
{
   "params": {
      "debug": true
   }
}
```

### 边界

标记模板开始与结束执行的位置：

layouts/page.html

```
{{ define "main" }}
  {{ if site.Params.debug }}
    <div class="debug">[entering {{ templates.Current.Filename }}]</div>
  {{ end }}

  <h1>{{ .Title }}</h1>
  {{ .Content }}

  {{ if site.Params.debug }}
    <div class="debug">[leaving {{ templates.Current.Filename }}]</div>
  {{ end }}
{{ end }}
```

### 调用栈

显示导向当前模板的模板调用链，这里用一个遍历其祖先的局部模板实现：

layouts/\_partials/template-call-stack.html

```
{{ with templates.Current }}
  <div class="debug">
    {{ range .Ancestors }}
      {{ .Filename }}<br>
      {{ with .Base }}
        {{ .Filename }}<br>
      {{ end }}
    {{ end }}
  </div>
{{ end }}
```

从任意模板调用该局部模板：

layouts/\_partials/footer/copyright.html

```
{{ if site.Params.debug }}
  {{ partial "template-call-stack.html" . }}
{{ end }}
```

输出结果：

```
/home/user/project/layouts/_partials/footer/copyright.html
/home/user/project/themes/foo/layouts/_partials/footer.html
/home/user/project/layouts/page.html
/home/user/project/themes/foo/layouts/baseof.html
```

在 `Ancestors` 方法后链式调用 `Reverse` 方法，把条目顺序反转：

layouts/\_partials/template-call-stack.html

```
{{ with templates.Current }}
  <div class="debug">
    {{ range .Ancestors.Reverse }}
      {{ with .Base }}
        {{ .Filename }}<br>
      {{ end }}
      {{ .Filename }}<br>
    {{ end }}
  </div>
{{ end }}
```

### VS Code

渲染在 Visual Studio Code 中打开模板的链接，这里用局部模板生成使用 `vscode` URI 方案的 `a` 元素：

layouts/\_partials/template-open-in-vs-code.html

```
{{ with templates.Current.Parent }}
  <div class="debug">
    <a href="vscode://file/{{ .Filename }}">{{ .Name }}</a>
    {{ with .Base }}
      <a href="vscode://file/{{ .Filename }}">{{ .Name }}</a>
    {{ end }}
  </div>
{{ end }}
```

从任意模板调用该局部模板：

layouts/page.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}

  {{ if site.Params.debug }}
    {{ partial "template-open-in-vs-code.html" . }}
  {{ end }}
{{ end }}
```

把整个调用栈渲染为链接：

layouts/\_partials/template-call-stack.html

```
{{ with templates.Current }}
  <div class="debug">
    {{ range .Ancestors }}
      <a href="vscode://file/{{ .Filename }}">{{ .Filename }}</a><br>
      {{ with .Base }}
        <a href="vscode://file/{{ .Filename }}">{{ .Filename }}</a><br>
      {{ end }}
    {{ end }}
  </div>
{{ end }}
```
