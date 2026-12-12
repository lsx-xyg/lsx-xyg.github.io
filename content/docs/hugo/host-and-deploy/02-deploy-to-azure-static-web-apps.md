---
title: "部署到 Azure Static Web Apps"
weight: 2
---

# 部署到 Azure Static Web Apps

把你的项目部署到 Azure Static Web Apps。

按本说明启用从 GitHub 仓库出发的持续部署。对于 GitLab、Bitbucket 等其他 Git 服务商，大体步骤相同。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://signup.live.com/)一个 Microsoft 账号。
2. [创建](https://azure.microsoft.com/free/)一个 Azure 账号。
3. [登录](https://portal.azure.com/) Azure 门户。
4. [创建](https://github.com/signup)一个 GitHub 账号。
5. [登录](https://github.com/login)你的 GitHub 账号。
6. 为你的项目[创建](https://github.com/new)一个 GitHub 仓库。
7. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 GitHub 仓库。
8. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
9. 把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

## 操作步骤

Step 1
:   创建一个 Azure 静态 Web 应用。

    1. 在 Azure 门户中打开 [Static Web Apps](https://portal.azure.com/#browse/Microsoft.Web%2FStaticSites)。
    2. 点击 **Create** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-01.png)
    3. 在 **Project details** 下，选择你的订阅，并选择一个或新建一个资源组。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-02.png)
    4. 在 **Static Web App details** 下，为站点输入一个 Name。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-03.png)
    5. 在 **Hosting plan** 下，选择 **Free**。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-04.png)
    6. 在 **Deployment details** 下，把部署源选为 **Other**，然后点击 **Review + create** 按钮。这样可以用 GitHub Actions token 部署，而不会自动生成默认的 workflow 文件。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-05.png)
    7. 等待校验完成，然后点击 **Create** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-06.png)
    8. 部署完成后，点击 **Go to resource** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-07.png)
    9. 把分配给你的 URL 复制到剪贴板。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-08.png)
    10. 在本地 Git 仓库根目录的项目配置文件中，把 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 设为该 URL，如下所示。

        hugo.

        yaml

        toml

        json

        ```
        baseURL: https://salmon-desert-04c512910.4.azurestaticapps.net/
        locale: en-US
        title: 'Hosting Test - Azure'
        ```

        ```
        baseURL = 'https://salmon-desert-04c512910.4.azurestaticapps.net/'
        locale = 'en-US'
        title = 'Hosting Test - Azure'
        ```

        ```
        {
           "baseURL": "https://salmon-desert-04c512910.4.azurestaticapps.net/",
           "locale": "en-US",
           "title": "Hosting Test - Azure"
        }
        ```
    11. Click the **Manage deployment token** link at the top of the page, and copy the deployment token to your clipboard.

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-09.png)

Step 2
:   把部署 token 添加到 GitHub Secrets。

    1. 打开你的 GitHub 仓库。
    2. 导航到 **Settings** > **Secrets and variables** > **Actions**。
    3. 点击 **New repository secret** 按钮。
    4. 在 Name 中输入 `AZURE_STATIC_WEB_APPS_API_TOKEN`。
    5. 把部署 token 粘贴到 Secret 字段。
    6. 点击 **Add secret** 按钮。

Step 3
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
concurrency:
  group: deployment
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
            --cacheDir "${{ runner.temp }}/.cache/hugo"

      - name: Cache save
        uses: actions/cache/save@v6
        with:
          path: ${{ runner.temp }}/.cache/hugo
          key: ${{ steps.cache-restore.outputs.cache-primary-key }}

      - name: Upload build artifact
        uses: actions/upload-artifact@v7
        with:
          name: build-artifact
          path: public
          retention-days: 1
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v8
        with:
          name: build-artifact
          path: public

      - name: Create Azure Static Web Apps config
        run: |
          cat << 'EOF' > staticwebapp.config.json
          {
            "responseOverrides": {
              "404": {
                "rewrite": "/404.html",
                "statusCode": 404
              }
            }
          }
          EOF

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Install SWA CLI
        run: npm install -g @azure/static-web-apps-cli --no-fund --no-audit --quiet

      - name: Deploy
        env:
          SWA_CLI_DEPLOYMENT_TOKEN: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
        run: swa deploy ./public --env production --api-location "" --swa-config-location ./
```

Step 4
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

Step 5
:   把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

Step 6
:   从 GitHub 主菜单选择 **Actions**。你会看到类似这样：
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-10.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-10.png)
Step 7
:   当 GitHub 完成构建和部署你的站点后，状态指示器的颜色会变为绿色。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-11.png)
:   When GitHub has finished building and deploying your site, the color of the status indicator will change to green.
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-azure-static-web-apps/azure-11.png)

今后每当你从本地 Git 仓库推送改动，GitHub 都会重新构建并部署你的站点。

## 相关资源

关于用 Azure Static Web Apps 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://learn.microsoft.com/en-us/azure/static-web-apps/overview)
- [自定义域名设置](https://learn.microsoft.com/en-us/azure/static-web-apps/custom-domain-external)
