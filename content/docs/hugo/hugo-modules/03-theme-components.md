---
title: "主题组件"
weight: 3
---

# 主题组件

Hugo 通过主题组件提供高级主题支持。

一个项目可以把主题配置为任意数量主题组件的组合：

hugo.

yaml

toml

json

```
theme:
- my-shortcodes
- base-theme
- hyde
```

```
theme = ['my-shortcodes', 'base-theme', 'hyde']
```

```
{
   "theme": [
      "my-shortcodes",
      "base-theme",
      "hyde"
   ]
}
```

你甚至可以嵌套这种结构，让主题组件在它自己的 `hugo.toml` 中包含其他主题组件（主题继承）。

上面 `hugo.toml` 中的主题定义示例创建了一个包含 3 个主题组件的主题，优先级从左到右。

对于任何给定的文件、数据条目等，Hugo 会先在项目中查找，然后是 `my-shortcodes`，接着是 `base-theme`，最后是 `hyde`。

Hugo 使用两种不同的算法来合并文件系统，取决于文件类型：

- 对于 `i18n` 和 `data` 文件，Hugo 使用文件内部的翻译 ID 和数据键进行深度合并。
- 对于 `static`、`layouts`（模板）和 `archetypes` 文件，按文件级别合并。因此会选择最左侧的文件。

上面 `theme` 定义中使用的名字必须匹配 `/your-site/themes` 中的一个目录，例如 `/your-site/themes/my-shortcodes`。

还要注意，作为主题一部分的组件可以有自己的配置文件，例如 `hugo.toml`。目前主题组件可配置的内容有一些限制：

- `params`（全局和每种语言）
- `menu`（全局和每种语言）
- `outputformats` 和 `mediatypes`

同样的规则也适用于此：具有相同 ID 的最左侧参数/菜单等会胜出。上面提到的支持中还有一些隐藏的实验性命名空间支持，我们将来会努力改进它，但鼓励主题作者创建自己的命名空间以避免命名冲突。
