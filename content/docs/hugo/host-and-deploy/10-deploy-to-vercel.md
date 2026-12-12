---
title: "部署到 Vercel"
weight: 10
---

# 部署到 Vercel

把你的项目部署到 Vercel。

按本说明启用从 GitHub 仓库出发的持续部署。对于 GitLab、Bitbucket 等其他 Git 服务商，大体步骤相同。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://vercel.com/signup)一个 Vercel 账号。
2. [登录](https://vercel.com/login)你的 Vercel 账号。
3. [创建](https://github.com/signup)一个 GitHub 账号。
4. [登录](https://github.com/login)你的 GitHub 账号。
5. 为你的项目[创建](https://github.com/new)一个 GitHub 仓库。
6. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 GitHub 仓库。
7. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
8. 把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

## 操作步骤

Step 1
:   在项目根目录创建 `vercel.json` 文件。

    `vercel.json`

```
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "installCommand": "",
  "buildCommand": "chmod a+x build.sh && ./build.sh",
  "outputDirectory": "public"
}
```

Step 2
:   在项目根目录创建 `build.sh` 文件，按需调整工具版本和时区。

    `build.sh`

```
#!/usr/bin/env bash

#------------------------------------------------------------------------------
# @file
# Builds a Hugo project hosted on Vercel.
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
HUGO_CACHEDIR="${PWD}/.vercel/cache/hugo"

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
:   在 Vercel 仪表盘右上角，点击 **Add New** 按钮并从下拉菜单中选择 "Project"。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-01.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-01.png)

Step 6
:   点击 "Continue with GitHub" 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-02.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-02.png)

Step 7
:   点击 **Authorize Vercel** 按钮，允许 Vercel 应用访问你的 GitHub 账号。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-03.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-03.png)

Step 8
:   点击 **Install** 按钮安装 Vercel 应用。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-04.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-04.png)

Step 9
:   选择你要安装 Vercel 应用的 GitHub 账号。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-05.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-05.png)

Step 10
:   授权 Vercel 应用访问所有仓库或仅选定仓库，然后点击 **Install** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-06.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-06.png)

    浏览器会重定向到 Vercel 仪表盘。

Step 11
:   点击你的 GitHub 仓库名右侧的 **Import** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-07.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-07.png)

Step 12
:   在 "New Project" 页面保持默认设置，点击 **Deploy** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-08.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-08.png)

Step 13
:   部署完成后，点击页面底部的 **Continue to Dashboard** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-09.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-09.png)

Step 14
:   在 "Production Deployment" 页面，点击指向你已发布站点的链接。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-10.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-vercel/vercel-10.png)

今后每当你从本地 Git 仓库推送改动，Vercel 都会重新构建并部署你的站点。

## 相关资源

关于用 Vercel 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://vercel.com/docs)
- [自定义域名设置](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
