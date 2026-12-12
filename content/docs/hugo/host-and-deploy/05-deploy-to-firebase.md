---
title: "部署到 Firebase"
weight: 5
---

# 部署到 Firebase

把你的项目部署到 Firebase。

按本说明启用从 GitHub 仓库出发的持续部署。对于 GitLab、Bitbucket 等其他 Git 服务商，大体步骤相同。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://accounts.google.com/)一个 Google 账号。
2. [登录](https://accounts.google.com/)你的 Google 账号。
3. [创建](https://github.com/signup)一个 GitHub 账号。
4. [登录](https://github.com/login)你的 GitHub 账号。
5. 为你的项目[创建](https://github.com/new)一个 GitHub 仓库。
6. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 GitHub 仓库。
7. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
8. 把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

## 操作步骤

Step 1
:   创建一个 Firebase 项目。

    1. 访问 [Firebase 控制台](https://console.firebase.google.com/)。
    2. 点击 **Get started by setting up a Firebase project**。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-01.png)
    3. 输入项目名称；如果你的 Google 账号关联了 Google Workspace 或 Cloud Identity 组织，请选择一个父资源。然后点击 **Continue** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-02.png)
    4. 为此项目禁用 Gemini，然后点击 **Continue** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-03.png)
    5. 为此项目禁用 Google Analytics，然后点击 **Create project** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-04.png)
    6. Firebase 项目准备就绪后，点击 **Continue** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-05.png)
    7. 从侧边栏菜单选择 **Settings** > **General**，记下 Project ID。本流程稍后需要用到该 Project ID。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-06.png)
    8. 从侧边栏菜单选择 **Settings** > **Service accounts**。在页面底部点击 **Generate new private key** 按钮，然后点击 **Generate key** 按钮。

       ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-07.png)
    9. 把生成的 JSON 文件下载到项目目录之外的任意位置。

Step 2
:   把私钥添加到 GitHub Secrets。

    1. 打开你的 GitHub 仓库。
    2. 导航到 **Settings** > **Secrets and variables** > **Actions**。
    3. 点击 **New repository secret** 按钮。
    4. 在 Name 中输入 `FIREBASE_SERVICE_ACCOUNT_KEY`。
    5. 把下载的 JSON 文件内容粘贴到 Secret 字段。
    6. 点击 **Add secret** 按钮。
    7. 删除已下载的 JSON 文件。

Step 3
:   在 `.github/workflows` 目录创建 `hugo.yaml` 文件，按需调整工具版本和时区。把 `FIREBASE_PROJECT_ID` 设为你在本流程前面记下的 Project ID。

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

  # Set the Firebase Project ID.
  FIREBASE_PROJECT_ID: hosting-firebase-17fe0
on:
  push:
    branches:
      - main
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: write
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

      - name: Create Firebase Hosting config
        run: |
          cat << 'EOF' > firebase.json
          {
            "hosting": {
              "public": "public"
            }
          }
          EOF

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Install Firebase CLI
        run: npm install -g firebase-tools --no-fund --no-audit --quiet

      - name: Deploy
        env:
          FIREBASE_SERVICE_ACCOUNT_KEY: ${{ secrets.FIREBASE_SERVICE_ACCOUNT_KEY }}
        run: |
          echo "$FIREBASE_SERVICE_ACCOUNT_KEY" > "${RUNNER_TEMP}/gcp_key.json"
          export GOOGLE_APPLICATION_CREDENTIALS="${RUNNER_TEMP}/gcp_key.json"
          firebase deploy --only hosting --project "${FIREBASE_PROJECT_ID}"
```

Step 4
:   在本地 Git 仓库根目录的项目配置文件中，把 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 设为分配给你的 URL，如下所示。该 URL 由你在本流程前面记下的 Project ID 加上 `web.app` 域名构成。

    hugo.

    yaml

    toml

    json

```
baseURL: https://hosting-firebase-17fe0.web.app/
locale: en-US
title: 'Hosting Test - Firebase'
```

```
baseURL = 'https://hosting-firebase-17fe0.web.app/'
locale = 'en-US'
title = 'Hosting Test - Firebase'
```

```
{
   "baseURL": "https://hosting-firebase-17fe0.web.app/",
   "locale": "en-US",
   "title": "Hosting Test - Firebase"
}
```

Step 5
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

Step 6
:   把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

Step 7
:   从 GitHub 主菜单选择 **Actions**。你会看到类似这样：
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-08.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-08.png)

Step 8
:   当 GitHub 完成构建和部署你的站点后，状态指示器的颜色会变为绿色。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-09.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-firebase/firebase-09.png)

今后每当你从本地 Git 仓库推送改动，GitHub 都会重新构建并部署你的站点。

## 相关资源

关于用 Firebase Hosting 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://firebase.google.com/docs/hosting)
- [自定义域名设置](https://firebase.google.com/docs/hosting/custom-domain)
