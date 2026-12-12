---
title: "部署到 GitHub Pages"
weight: 6
---

# 部署到 GitHub Pages

把你的项目部署到 GitHub Pages。

按本说明启用从 GitHub 仓库到 GitHub Pages 的持续部署。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 站点类型

GitHub Pages 站点有三种类型：project（项目）、user（用户）和 organization（组织）。项目站点连接到 GitHub 上托管的特定项目。用户站点和组织站点连接到 GitHub.com 上的特定账号。

参见 [GitHub Pages 文档](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages#types-of-github-pages-sites)，了解关于仓库所有权和命名的要求。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://github.com/signup)一个 GitHub 账号。
2. [登录](https://github.com/login)你的 GitHub 账号。
3. 为你的项目[创建](https://github.com/new)一个 GitHub 仓库。
4. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 GitHub 仓库。
5. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
6. 把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

## 操作步骤

Step 1
:   访问你的 GitHub 仓库。从主菜单选择 **Settings** > **Pages**。屏幕中央会出现：
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-01.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-01.png)

    把 **Source** 改为 `GitHub Actions`。改动立即生效，无需点击 Save 按钮。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-02.png)

    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-02.png)

Step 2
:   在 `.github/workflows` 目录创建 `hugo.yaml` 文件，按需调整工具版本和时区。

    `.github/workflows/hugo.yaml`

```
name: Build and deploy
env:
  # Define tool versions
  DART_SASS_VERSION: 1.108.2
  GO_VERSION: 1.27.4
  HUGO_VERSION: 0.171.2
  NODE_VERSION: 26.14.0

  # Set the build time zone
  TZ: Europe/Oslo
on:
  push:
    branches:
      - main
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
defaults:
  run:
    shell: bash
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          submodules: recursive
          fetch-depth: 0
          lfs: false

      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v6

      - name: Create a local tools directory
        run: |
          mkdir -p "${HOME}/.local"

      - name: Install Go
        if: hashFiles('go.mod') != ''
        uses: actions/setup-go@v7
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: false

      - name: Install Node.js
        if: hashFiles('package-lock.json') != ''
        uses: actions/setup-node@v7
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Install Dart Sass
        run: |
          echo "Installing Dart Sass ${DART_SASS_VERSION}..."
          curl -sfL --output-dir "${{ runner.temp }}" -O "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          tar -C "${HOME}/.local" -xf "${{ runner.temp }}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          echo "${HOME}/.local/dart-sass" >> "${GITHUB_PATH}"

      - name: Install Hugo
        run: |
          echo "Installing Hugo ${HUGO_VERSION}..."
          curl -sfL --output-dir "${{ runner.temp }}" -O "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
          mkdir "${HOME}/.local/hugo"
          tar -C "${HOME}/.local/hugo" -xf "${{ runner.temp }}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
          echo "${HOME}/.local/hugo" >> "${GITHUB_PATH}"

      - name: Log tool versions
        run: |
          echo "Logging tool versions..."
          command -v sass &> /dev/null && echo "Dart Sass: $(sass --version)" || echo "Dart Sass: not installed"
          command -v go &> /dev/null && echo "Go: $(go version)" || echo "Go: not installed"
          command -v hugo &> /dev/null && echo "Hugo: $(hugo version)" || echo "Hugo: not installed"
          command -v node &> /dev/null && echo "Node.js: $(node --version)" || echo "Node.js: not installed"

      - name: Configure Git
        run: |
          echo "Configuring Git..."
          git config --global core.quotepath false

      - name: Fetch full Git history
        run: |
          if [[ $(git rev-parse --is-shallow-repository) == true ]]; then
            echo "Fetching full Git history..."
            git fetch --unshallow
          fi

      - name: Initialize Git submodules
        run: |
          if [[ -f .gitmodules ]]; then
            echo "Initializing Git submodules..."
            git submodule update --init --recursive
          fi

      - name: Install Node.js dependencies
        run: |
          if [[ -f package-lock.json ]]; then
            echo "Installing Node.js dependencies..."
            npm ci
          fi

      - name: Cache restore
        id: cache-restore
        uses: actions/cache/restore@v6
        with:
          path: ${{ runner.temp }}/.cache/hugo
          key: hugo-${{ github.run_id }}
          restore-keys: hugo-

      - name: Build
        run: |
          echo "Building the project..."
          hugo build \
            --gc \
            --minify \
            --baseURL "${{ steps.pages.outputs.base_url }}/" \
            --cacheDir "${{ runner.temp }}/.cache/hugo"

      - name: Cache save
        uses: actions/cache/save@v6
        with:
          path: ${{ runner.temp }}/.cache/hugo
          key: ${{ steps.cache-restore.outputs.cache-primary-key }}

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v5
        with:
          include-hidden-files: false
          path: ./public
  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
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
:   从 GitHub 主菜单选择 **Actions**。你会看到类似这样：
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-03.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-03.png)

Step 6
:   当 GitHub 完成构建和部署你的站点后，状态指示器的颜色会变为绿色。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-04.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-04.png)

Step 7
:   点击如上所示的提交消息。在 deploy 步骤下，你会看到指向你线上站点的链接。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-05.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-github-pages/gh-pages-05.png)

今后每当你从本地 Git 仓库推送改动，GitHub Pages 都会重新构建并部署你的站点。

## 相关资源

关于用 GitHub Pages 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://docs.github.com/en/pages)
- [自定义域名设置](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
