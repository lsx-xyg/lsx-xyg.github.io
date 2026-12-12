---
title: "部署到 AWS Amplify"
weight: 1
---

# 部署到 AWS Amplify

把你的项目部署到 AWS Amplify。

按本说明启用从 GitHub 仓库出发的持续部署。对于 GitLab、Bitbucket 等其他 Git 服务商，大体步骤相同。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://aws.amazon.com/resources/create-account/)一个 AWS 账号。
2. [登录](https://console.aws.amazon.com/)你的 AWS 账号。
3. [创建](https://github.com/signup)一个 GitHub 账号。
4. [登录](https://github.com/login)你的 GitHub 账号。
5. 为你的项目[创建](https://github.com/new)一个 GitHub 仓库。
6. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 GitHub 仓库。
7. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
8. 把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

## 操作步骤

Step 1
:   在项目根目录创建 `amplify.yml` 文件，按需调整工具版本和时区。

    `amplify.yml`

```
version: 1
env:
  variables:
    # Define tool versions
    DART_SASS_VERSION: 1.108.2
    GO_VERSION: 1.27.4
    HUGO_VERSION: 0.171.2
    NODE_VERSION: 26.14.0

    # Set the build time zone
    TZ: Europe/Oslo

    # Set the build cache directory
    HUGO_CACHEDIR: ${PWD}/.cache/hugo
frontend:
  phases:
    preBuild:
      commands:
        # Create a temporary directory for downloads
        - build_temp_dir=$(mktemp -d)

        # Create a local tools directory
        - mkdir -p "${HOME}/.local"

        # Install Dart Sass
        - |
          echo "Installing Dart Sass ${DART_SASS_VERSION}..."
          curl -sfL --output-dir "${build_temp_dir}" -O "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          tar -C "${HOME}/.local" -xf "${build_temp_dir}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
          export PATH="${HOME}/.local/dart-sass:${PATH}"

        # Install Go
        - |
          if [[ -f "go.mod" ]]; then
            echo "Installing Go ${GO_VERSION}..."
            curl -sfL --output-dir "${build_temp_dir}" -O "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz"
            tar -C "${HOME}/.local" -xf "${build_temp_dir}/go${GO_VERSION}.linux-amd64.tar.gz"
            export PATH="${HOME}/.local/go/bin:${PATH}"
          fi

        # Install Hugo
        - |
          echo "Installing Hugo ${HUGO_VERSION}..."
          curl -sfL --output-dir "${build_temp_dir}" -O "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
          mkdir -p "${HOME}/.local/hugo"
          tar -C "${HOME}/.local/hugo" -xf "${build_temp_dir}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
          export PATH="${HOME}/.local/hugo:${PATH}"

        # Install Node.js
        - |
          if [[ -f "package-lock.json" ]]; then
            echo "Installing Node.js ${NODE_VERSION}..."
            curl -sfL --output-dir "${build_temp_dir}" -O "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.gz"
            tar -C "${HOME}/.local" -xf "${build_temp_dir}/node-v${NODE_VERSION}-linux-x64.tar.gz"
            export PATH="${HOME}/.local/node-v${NODE_VERSION}-linux-x64/bin:${PATH}"
          fi

        # Log tool versions
        - |
          echo "Logging tool versions..."
          command -v sass &> /dev/null && echo "Dart Sass: $(sass --version)" || echo "Dart Sass: not installed"
          command -v go &> /dev/null && echo "Go: $(go version)" || echo "Go: not installed"
          command -v hugo &> /dev/null && echo "Hugo: $(hugo version)" || echo "Hugo: not installed"
          command -v node &> /dev/null && echo "Node.js: $(node --version)" || echo "Node.js: not installed"

        # Configure Git
        - |
          echo "Configuring Git..."
          git config --global core.quotepath false

        # Fetch full Git history
        - |
          if [[ $(git rev-parse --is-shallow-repository) == true ]]; then
            echo "Fetching full Git history..."
            git fetch --unshallow
          fi

        # Initialize Git submodules
        - |
          if [[ -f .gitmodules ]]; then
            echo "Initializing Git submodules..."
            git submodule update --init --recursive
          fi

        # Install Node.js dependencies
        - |
          if [[ -f package-lock.json ]]; then
            echo "Installing Node.js dependencies..."
            npm ci
          fi
    build:
      commands:
        # Build the project
        - |
          echo "Building the project..."
          hugo build --gc --minify
  artifacts:
    baseDirectory: public
    files:
      - '**/*'
  cache:
    paths:
      - .cache/hugo/**/*
```

Step 2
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

Step 3
:   提交改动并推送到你的 GitHub 仓库。

```
git add -A
git commit -m "Create amplify.yml"
git push
```

Step 4
:   登录你的 AWS 账号，导航到 [Amplify 控制台](https://console.aws.amazon.com/amplify/apps)，然后点击 **Deploy an app** 按钮。

Step 5
:   选择源码服务商，然后点击 **Next** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-01.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-01.png)

Step 6
:   授权 AWS Amplify 访问你的 GitHub 账号。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-02.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-02.png)

Step 7
:   选择你的个人账号或相关组织。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-03.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-03.png)

Step 8
:   授权访问一个或多个仓库。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-04.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-04.png)

Step 9
:   选择一个仓库和分支，然后点击 **Next** 按钮。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-05.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-05.png)

Step 10
:   在 "App settings" 页面滚动到底部，然后点击 **Next** 按钮。Amplify 会读取你在步骤 1–3 中创建的 `amplify.yml` 文件，而不是使用这个页面上的值。

Step 11
:   在 "Review" 页面滚动到底部，然后点击 **Save and deploy** 按钮。

Step 12
:   站点部署完成后，点击 **Visit deployed URL** 按钮查看已发布的站点。
    ![截图](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-06.png)
    ![screen capture](https://gohugo.io/host-and-deploy/deploy-to-aws-amplify/amplify-06.png)

## 相关资源

关于用 AWS Amplify 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [自定义域名设置](https://docs.aws.amazon.com/amplify/latest/userguide/custom-domains.html)
