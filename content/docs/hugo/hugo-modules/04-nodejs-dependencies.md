---
title: "Node.js 依赖"
weight: 4
---

# Node.js 依赖

如何在 Hugo 模块中管理 Node 依赖。

需要 Node 包的模块（例如用于 Tailwind CSS）可以在模块根目录的标准 `package.json` 中声明这些依赖。Hugo 会把所有模块的依赖整合到一个 [npm workspace](https://docs.npmjs.com/cli/using-npm/workspaces) 中，因此你只需在项目级别执行一次 `npm install`。

## 声明依赖

每个模块在其根目录的 `package.json` 文件中用标准的 `dependencies` 和 `devDependencies` 字段声明其 Node 依赖。

我们在 Hugo [v0.159.0](https://github.com/gohugoio/hugo/releases/tag/v0.159.0) 中大幅改进了这一设置，但仍在搜索路径中保留了旧的 `package.hugo.json`。这主要是为了尽可能保持向后兼容，但在某些情况下，为 Hugo 保留一组单独的 Node 依赖也可能有用。

## 整合依赖

运行 [`hugo mod npm pack`](https://gohugo.io/commands/hugo_mod_npm_pack/) 收集所有模块的 Node 依赖，并把它们写入 `packages/hugoautogen/package.json`。Hugo 还会在你项目根目录的 `package.json` 中添加一个指向这个自动生成包的 `workspaces` 条目。

生成的项目结构：

```
project/
├── package.json                      # 你项目的 package.json（已更新 workspaces 条目）
├── packages/
│   └── hugoautogen/
│       ├── package.json              # 自动生成，包含整合后的模块依赖
│       └── hugo_packagemeta.json     # 用于检测过期状态的元数据和校验和
└── ...
```

在 Hugo < v0.159.0 中，Hugo 会把依赖写入项目的 package.json，因此如果你曾用旧版 Hugo 对项目运行过 `hugo mod npm pack`，现在正是彻底整理项目 `package.json` 文件的好时机：这个文件中只需要保留直接的 Node 依赖，所有来自导入模块的传入依赖都会被写入 `packages/hugoautogen/package.json`。

合并时，**从项目开始的最顶层版本优先**。如果某个模块声明了 `tailwindcss@4.1`，而你的项目已经有 `tailwindcss@4.0`，项目版本胜出，模块依赖会被排除在生成的工作区包之外。

## 过期检测

当 Hugo 检测到正在使用的一个或多个模块中的 npm 依赖配置发生变化时，你会在控制台看到一条警告：

```
WARN  npm dependencies are out of sync, please run "hugo mod npm pack" (you may also want to run "npm install" after that)
```

这确保你不会在更新模块版本后忘记重新运行 `hugo mod npm pack`。
