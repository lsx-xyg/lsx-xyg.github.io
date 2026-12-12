---
title: "部署到 Codeberg Pages"
weight: 4
---

# 部署到 Codeberg Pages

把你的项目部署到 Codeberg Pages。

按本说明启用从 Codeberg 仓库到 Codeberg Pages 的持续部署。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://codeberg.org/user/sign_up)一个 Codeberg 账号。
2. [登录](https://codeberg.org/user/login)你的 Codeberg 账号。
3. 为你的项目[创建](https://codeberg.org/repo/create)一个 Codeberg 仓库。
4. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 Codeberg 仓库。
5. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
6. 把改动提交到本地 Git 仓库并推送到 Codeberg 仓库。

## 操作步骤

Step 1
:   访问你的 Codeberg 仓库。进入 **Settings** > **Units** > **Overview**。启用 **Actions**，然后点击 **Save Settings** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-01.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-01.png)

Step 2
:   在 `.forgejo/workflows` 目录创建 `hugo.yaml` 文件，按需调整工具版本和时区。

    `.forgejo/workflows/hugo.yaml`

```
name: Build and deploy
on:
  push:
    branches:
      - main
  workflow_dispatch:
concurrency:
  group: ${{ forgejo.workflow }}-${{ forgejo.ref }}
  cancel-in-progress: true
jobs:
  build_and_deploy:
    name: Build and deploy
    runs-on: codeberg-small
    env:
      # Define tool versions
      DART_SASS_VERSION: 1.108.2
      GO_VERSION: 1.27.4
      HUGO_VERSION: 0.171.2
      NODE_VERSION: 26.14.0

      # Set the build time zone
      TZ: Europe/Oslo

      # Set the Hugo base URL
      HUGO_BASEURL: https://${{ forgejo.event.repository.owner.username }}.codeberg.page/${{ forgejo.event.repository.name }}/
    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          submodules: recursive
          fetch-depth: 0
          lfs: false

      - name: Create a local tools directory
        run: |
          mkdir -p "${HOME}/.local"

      - name: Install Dart Sass
        run: |
          echo "Installing Dart Sass ${DART_SASS_VERSION}..."
          curl -sfL --output-dir "${{ runner.temp }}" -O "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          tar -C "${HOME}/.local" -xf "${{ runner.temp }}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          echo "${HOME}/.local/dart-sass" >> "${FORGEJO_PATH}"

      - name: Install Go
        run: |
          if [[ -f "go.mod" ]]; then
            echo "Installing Go ${GO_VERSION}..."
            curl -sfL --output-dir "${{ runner.temp }}" -O "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz"
            tar -C "${HOME}/.local" -xf "${{ runner.temp }}/go${GO_VERSION}.linux-amd64.tar.gz"
            echo "${HOME}/.local/go/bin" >> "${FORGEJO_PATH}"
          fi

      - name: Install Hugo
        run: |
          echo "Installing Hugo ${HUGO_VERSION}..."
          curl -sfL --output-dir "${{ runner.temp }}" -O "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
          mkdir "${HOME}/.local/hugo"
          tar -C "${HOME}/.local/hugo" -xf "${{ runner.temp }}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
          echo "${HOME}/.local/hugo" >> "${FORGEJO_PATH}"

      - name: Install Node.js
        run: |
          if [[ -f "package-lock.json" ]]; then
            echo "Installing Node.js ${NODE_VERSION}..."
            curl -sfL --output-dir "${{ runner.temp }}" -O "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.gz"
            tar -C "${HOME}/.local" -xf "${{ runner.temp }}/node-v${NODE_VERSION}-linux-x64.tar.gz"
            echo "${HOME}/.local/node-v${NODE_VERSION}-linux-x64/bin" >> "${FORGEJO_PATH}"
          fi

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
          key: hugo-${{ forgejo.run_id }}
          restore-keys: hugo-

      - name: Build
        run: |
          echo "Building the project..."
          hugo build \
            --gc \
            --minify \
            --cacheDir "${{ runner.temp }}/.cache/hugo"

      - name: Cache save
        uses: actions/cache/save@v6
        with:
          path: ${{ runner.temp }}/.cache/hugo
          key: ${{ steps.cache-restore.outputs.cache-primary-key }}

      - name: Deploy
        uses: actions/git-pages@v2
        with:
          site: ${{ env.HUGO_BASEURL }}
          token: ${{ forgejo.token }}
          source: public/

      - name: Print base URL
        run: |
          echo "Base URL: ${HUGO_BASEURL}"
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
:   把改动提交到本地 Git 仓库并推送到 Codeberg 仓库。

Step 5
:   从 Codeberg 主菜单选择 **Actions**。你会看到类似这样：
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-02.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-02.png)

Step 6
:   Codeberg 完成构建和部署你的站点后，状态指示器的颜色会变为绿色。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-03.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-03.png)

Step 7
:   点击如上所示的提交消息。在 "Print base URL" 步骤下，你会看到指向你线上站点的链接。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-04.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-codeberg-pages/cb-pages-04.png)

今后每当你从本地 Git 仓库推送改动，Codeberg Pages 都会重新构建并部署你的站点。

## baseURL

Codeberg Pages 的站点 URL 有三种形式：

| 站点类型 | URL | 说明 |
| --- | --- | --- |
| 项目站点 | `https://owner.codeberg.page/repo/` | 默认形式，无需修改工作流 |
| 用户/组织站点 | `https://owner.codeberg.page/` | 仓库必须命名为 `pages` |
| 自定义域名 | `https://custom-domain.org/` | 需要额外修改工作流，见下文 |

示例工作流中的 `HUGO_BASEURL` 环境变量针对项目站点，会根据仓库所有者的用户名和仓库名自动计算 URL。其它配置请按下文所述调整工作流。

用户/组织站点，把 `HUGO_BASEURL` 设为：

```
https://${{ forgejo.event.repository.owner.username }}.codeberg.page/
```

自定义域名，把 `HUGO_BASEURL` 设为：

```
https://custom-domain.org/
```

并在 Deploy 步骤中添加 `server` 参数：

```
- name: Deploy
  uses: actions/git-pages@v2
  with:
    site: ${{ env.HUGO_BASEURL }}
    server: codeberg.page
    token: ${{ forgejo.token }}
    source: public/
```

更多信息参见 [Codeberg 文档](https://docs.codeberg.org/codeberg-pages/forgejo-actions/)。

## 选择 runner

Codeberg 提供三种[托管 runner](https://codeberg.org/actions/meta#available-runners)，每种都有对应的 `-lazy` 变体，队列等待时间可能更长，但有助于分摊共享基础设施的负载。上面的示例工作流使用 `codeberg-small`，原因如下：

| Runner | 说明 |
| --- | --- |
| `codeberg-tiny` | 2 分钟的最长运行时间不足以完成图像处理。Hugo 会缓存处理过的图像，但预热该缓存的首次运行可能超过这个限制。 |
| `codeberg-small` | 对于图像处理量中等的项目，这是一个合理的折中选择。负载重时队列时间可能超过 30 分钟。如果你的部署对时间不敏感，可以考虑改用 `codeberg-small-lazy`。 |
| `codeberg-medium` | 这些 runner 需求很高，队列时间对日常部署来说不切实际。 |

## 相关资源

关于用 Codeberg Pages 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://docs.codeberg.org/codeberg-pages/)
- [自定义域名设置](https://docs.codeberg.org/codeberg-pages/using-custom-domain/)
