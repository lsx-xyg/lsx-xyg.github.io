---
title: "部署到 Cloudflare"
weight: 3
---

# 部署到 Cloudflare

把你的项目部署到 Cloudflare。

按本说明启用从 GitHub 仓库出发的持续部署。对于 GitLab、Bitbucket 等其他 Git 服务商，大体步骤相同。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://dash.cloudflare.com/sign-up)一个 Cloudflare 账号。
2. [登录](https://dash.cloudflare.com/login)你的 Cloudflare 账号。
3. [创建](https://github.com/signup)一个 GitHub 账号。
4. [登录](https://github.com/login)你的 GitHub 账号。
5. 为你的项目[创建](https://github.com/new)一个 GitHub 仓库。
6. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 GitHub 仓库。
7. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
8. 把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

## 操作步骤

Step 1
:   在项目根目录创建 `wrangler.jsonc` 文件。

    `wrangler.jsonc`

```
{
  // Set this to the name of your project.
  "name": "test",
  // Set this to today's date in YYYY-MM-DD format.
  "compatibility_date": "2026-06-19",
  "build": {
    "command": "chmod a+x build.sh && ./build.sh"
  },
  "assets": {
    "directory": "./public",
    "not_found_handling": "404-page"
  }
}
```

Step 2
:   在项目根目录创建 `build.sh` 文件，按需调整工具版本和时区。

    `build.sh`

```
#!/usr/bin/env bash

#------------------------------------------------------------------------------
# @file
# Builds a Hugo project hosted on a Cloudflare Worker.
#------------------------------------------------------------------------------

# Exit on error, undefined variables, or pipe failures
set -euo pipefail

# Define tool versions
DART_SASS_VERSION=1.108.2
GO_VERSION=1.27.4
HUGO_VERSION=0.171.2
NODE_VERSION=26.14.0

# Set the build time zone
TZ=Europe/Oslo

# Set the build cache directory
HUGO_CACHEDIR="${PWD}/.cache/hugo"

# Perform cleanup
cleanup() {
  if [[ -n "${build_temp_dir:-}" && -d "${build_temp_dir}" ]]; then
    rm -rf "${build_temp_dir}"
  fi
}

# Register the cleanup trap
trap cleanup EXIT SIGINT SIGTERM

main() {
  # Export the build time zone
  export TZ

  # Export the build cache directory
  export HUGO_CACHEDIR

  # Create a temporary directory for downloads
  build_temp_dir=$(mktemp -d)

  # Create a local tools directory
  mkdir -p "${HOME}/.local"

  # Install Dart Sass
  echo "Installing Dart Sass ${DART_SASS_VERSION}..."
  curl -sfL --output-dir "${build_temp_dir}" -O "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
  tar -C "${HOME}/.local" -xf "${build_temp_dir}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
  export PATH="${HOME}/.local/dart-sass:${PATH}"

  # Install Go
  if [[ -f "go.mod" ]]; then
    echo "Installing Go ${GO_VERSION}..."
    curl -sfL --output-dir "${build_temp_dir}" -O "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz"
    tar -C "${HOME}/.local" -xf "${build_temp_dir}/go${GO_VERSION}.linux-amd64.tar.gz"
    export PATH="${HOME}/.local/go/bin:${PATH}"
  fi

  # Install Hugo
  echo "Installing Hugo ${HUGO_VERSION}..."
  curl -sfL --output-dir "${build_temp_dir}" -O "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
  mkdir -p "${HOME}/.local/hugo"
  tar -C "${HOME}/.local/hugo" -xf "${build_temp_dir}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
  export PATH="${HOME}/.local/hugo:${PATH}"

  # Install Node.js
  if [[ -f "package-lock.json" ]]; then
    echo "Installing Node.js ${NODE_VERSION}..."
    curl -sfL --output-dir "${build_temp_dir}" -O "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.gz"
    tar -C "${HOME}/.local" -xf "${build_temp_dir}/node-v${NODE_VERSION}-linux-x64.tar.gz"
    export PATH="${HOME}/.local/node-v${NODE_VERSION}-linux-x64/bin:${PATH}"
  fi

  # Log tool versions
  echo "Logging tool versions..."
  command -v sass &> /dev/null && echo "Dart Sass: $(sass --version)" || echo "Dart Sass: not installed"
  command -v go &> /dev/null && echo "Go: $(go version)" || echo "Go: not installed"
  command -v hugo &> /dev/null && echo "Hugo: $(hugo version)" || echo "Hugo: not installed"
  command -v node &> /dev/null && echo "Node.js: $(node --version)" || echo "Node.js: not installed"

  # Configure Git
  echo "Configuring Git..."
  git config --global core.quotepath false

  # Fetch full Git history
  if [[ $(git rev-parse --is-shallow-repository) == true ]]; then
    echo "Fetching full Git history..."
    git fetch --unshallow
  fi

  # Initialize Git submodules
  if [[ -f .gitmodules ]]; then
    echo "Initializing Git submodules..."
    git submodule update --init --recursive
  fi

  # Install Node.js dependencies
  if [[ -f package-lock.json ]]; then
    echo "Installing Node.js dependencies..."
    npm ci
  fi

  # Build the project
  echo "Building the project..."
  hugo build --gc --minify
}

main "$@"
```

Step 3
:   在本地 Git 仓库根目录的项目配置文件中，把图像缓存位置设为 [`cacheDir`](https://gohugo.io/configuration/all/#cachedir)，如下所示。

    hugo.

    yaml

    toml

    json

```
caches:
  images:
    dir: :cacheDir/images
```

```
[caches]
  [caches.images]
    dir = ':cacheDir/images'
```

```
{
   "caches": {
      "images": {
         "dir": ":cacheDir/images"
      }
   }
}
```

    更多信息参见[配置文件缓存](https://gohugo.io/configuration/caches/)。

Step 4
:   把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

Step 5
:   在 Cloudflare [仪表盘](https://dash.cloudflare.com/)右上角，点击 **Add** 按钮并从下拉菜单中选择 "Workers"。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-01.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-01.png)

Step 6
:   如果提示，请验证你的账号。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-02.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-02.png)

Step 7
:   在 "Create a Worker" 页面的 "Ship something new" 标题下，点击 **Connect GitHub** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-03.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-03.png)

Step 8
:   选择你要安装 Cloudflare Workers and Pages 应用的 GitHub 账号。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-04.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-04.png)

Step 9
:   授权 Cloudflare Workers and Pages 应用访问所有仓库或仅选定仓库，然后点击 **Install & Authorize** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-05.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-05.png)

Step 10
:   在 "Create a Worker" 页面的 "Select a repository" 标题下，选择要部署的仓库，然后点击 **Next** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-06.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-06.png)

Step 11
:   在 "Create a Worker" 页面的 "Set up your application" 标题下，执行以下步骤：

    1. 提供一个 **Project name**。
    2. 把 **Build command** 留空，并确保 **Deploy command** 为 `npx wrangler deploy`。
    3. 展开 **Advanced settings** 面板。
    4. 在 **Variable name** 字段中输入 `SKIP_DEPENDENCY_INSTALL`。
    5. 在 **Variable value** 字段中输入 `true`。
    6. 点击 **Deploy** 按钮。

Step 12
:   等待站点构建并部署完成，然后点击屏幕左上角的 **Visit** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-07.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-cloudflare/cloudflare-07.png)

今后每当你从本地 Git 仓库推送改动，Cloudflare 都会重新构建并部署你的站点。

## 构建缓存

[步骤 2](#step-2) 中展示的构建脚本会把 Hugo 的 [`cacheDir`](https://gohugo.io/configuration/all/#cachedir) 设为 Cloudflare 构建缓存所要求的路径，而该缓存默认是禁用的。要启用 Cloudflare 构建缓存，你必须完成两步。

首先，你的项目必须在项目根目录同时拥有 `package.json` 和 `package-lock.json` 文件。如果你只有 `package.json` 文件，请运行 `npm install` 生成对应的 `package-lock.json` 文件。如果你的项目不需要任何 Node.js 包，请运行 `npm init -y && npm install` 创建这两个文件。

其次，你必须在项目仪表盘中启用构建缓存。

1. 在[仪表盘](https://dash.cloudflare.com/)中导航到 Workers & Pages Overview。
2. 找到你的 Workers 项目。
3. 进入 **Settings** > **Build** > **Build cache**。
4. 点击 **Enable** 按钮。

## 定时构建

如果你的站点在构建时使用 [`resources.GetRemote`](https://gohugo.io/functions/resources/getremote/) 获取外部数据，那么该数据在站点构建时会被嵌入静态 HTML。没有定时构建的话，只有有人向仓库提交代码时数据才会刷新。要让内容保持最新，你可以创建一个 Cloudflare 部署钩子，并从 GitHub Actions 工作流中调用它，从而按计划触发重新构建。

Step 1
:   在 Cloudflare [仪表盘](https://dash.cloudflare.com/)中进入 **Workers & Pages**。选择你的项目，然后导航到 **Settings** > **Builds** > **Deploy Hooks**。点击 **Create deploy hook**，提供一个名称（例如 `github-cron`），并复制生成的 URL。

Step 2
:   在你的 GitHub 仓库中进入 **Settings** > **Secrets and variables** > **Actions**。点击 **New repository secret**，命名为 `CLOUDFLARE_DEPLOY_HOOK`，把部署钩子 URL 作为值粘贴进去并保存。

Step 3
:   在你的仓库中创建一个 GitHub Actions workflow 文件。

    `.github/workflows/scheduled-cloudflare-deploy.yaml`

```
name: github-cron
on:
  schedule:
    - cron: "42 7 * * *"
      timezone: Etc/UTC

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Cloudflare deploy hook
        run: curl -X POST "${{ secrets.CLOUDFLARE_DEPLOY_HOOK }}"
```

    调整 [`cron`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) 表达式以设置你想要的构建计划。在上面的例子中，该任务被安排为每天 UTC 时间 7:42 运行。

Step 4
:   把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

在 GitHub Actions 工作流运行负载很高时，schedule 事件可能会被延迟。高负载时段包括每个整点开始的时候。如果负载足够高，部分排队任务可能被丢弃。要降低延迟的概率，请把工作流安排在非整点时间运行，或使用专用的第三方调度服务，例如 [Google Cloud Scheduler](https://docs.cloud.google.com/scheduler/docs/overview) 或 [cron-job.org](https://cron-job.org/en/)。

## 相关资源

关于用 Cloudflare Workers 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://developers.cloudflare.com/workers/)
- [自定义域名设置](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
