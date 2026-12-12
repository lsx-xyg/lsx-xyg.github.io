---
title: "部署到 GitLab Pages"
weight: 7
---

# 部署到 GitLab Pages

把你的项目部署到 GitLab Pages。

按本说明启用从 GitLab 仓库到 GitLab Pages 的持续部署。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://gitlab.com/users/sign_up)一个 GitLab 账号。
2. [登录](https://gitlab.com/users/sign_in)你的 GitLab 账号。
3. 为你的项目[创建](https://gitlab.com/projects/new)一个 GitLab 仓库。
4. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 引用你的 GitLab 仓库。
5. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
6. 把改动提交到本地 Git 仓库并推送到 GitLab 仓库。

## baseURL

如果你使用默认的 GitLab Pages URL（例如 `https://<YourUsername>.gitlab.io/<your-hugo-site>/`）而不是自定义域名，那么项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 必须反映 GitLab Pages 仓库的完整 URL。

## 操作步骤

Step 1
:   在项目根目录创建 `.gitlab-ci.yml` 文件，按需调整工具版本和时区。

    `.gitlab-ci.yml`

```
variables:
  # Define tool versions
  DART_SASS_VERSION: 1.108.2
  GO_VERSION: 1.27.4
  HUGO_VERSION: 0.171.2
  NODE_VERSION: 26.14.0

  # Set the build timezone
  TZ: Europe/Oslo

  # Set the build cache directory
  HUGO_CACHEDIR: ${CI_PROJECT_DIR}/.cache/hugo

  # Set the repository clone and fetch strategy
  GIT_DEPTH: 0
  GIT_STRATEGY: clone
  GIT_SUBMODULE_STRATEGY: recursive
cache:
  key: ${CI_COMMIT_REF_SLUG}
  fallback_keys:
    - ${CI_DEFAULT_BRANCH}
  paths:
    - .cache/hugo
image:
  name: buildpack-deps:bookworm
pages:
  stage: deploy
  script:
    - chmod a+x build.sh && ./build.sh
  artifacts:
    paths:
      - public
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

Step 2
:   在项目根目录创建 `build.sh` 文件。

    `build.sh`

```
#!/usr/bin/env bash

#------------------------------------------------------------------------------
# @file
# Builds a Hugo project hosted on GitLab Pages.
#------------------------------------------------------------------------------

# Exit on error, undefined variables, or pipe failures
set -euo pipefail

# Perform cleanup
cleanup() {
  if [[ -n "${build_temp_dir:-}" && -d "${build_temp_dir}" ]]; then
    rm -rf "${build_temp_dir}"
  fi
}

# Register the cleanup trap
trap cleanup EXIT SIGINT SIGTERM

main() {
  # Create a temporary directory for downloads
  build_temp_dir=$(mktemp -d)

  # Create a local tools directory
  mkdir -p "${HOME}/.local"

  # Install utilities
  echo "Installing utilities..."
  apt-get update > /dev/null
  apt-get install -y brotli > /dev/null

  # Install Dart Sass
  echo "Installing Dart Sass ${DART_SASS_VERSION}..."
  curl -sfLO --output-dir "${build_temp_dir}" "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
  tar -C "${HOME}/.local" -xf "${build_temp_dir}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz"
  export PATH="${HOME}/.local/dart-sass:${PATH}"

  # Install Go
  if [[ -f "${CI_PROJECT_DIR}/go.mod" ]]; then
    echo "Installing Go ${GO_VERSION}..."
    curl -sfLO --output-dir "${build_temp_dir}" "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz"
    tar -C "${HOME}/.local" -xf "${build_temp_dir}/go${GO_VERSION}.linux-amd64.tar.gz"
    export PATH="${HOME}/.local/go/bin:${PATH}"
  fi

  # Install Hugo
  echo "Installing Hugo ${HUGO_VERSION}..."
  curl -sfLO --output-dir "${build_temp_dir}" "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
  mkdir -p "${HOME}/.local/hugo"
  tar -C "${HOME}/.local/hugo" -xf "${build_temp_dir}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz"
  export PATH="${HOME}/.local/hugo:${PATH}"

  # Install Node.js
  if [[ -f "${CI_PROJECT_DIR}/package-lock.json" ]]; then
    echo "Installing Node.js ${NODE_VERSION}..."
    curl -sfLO --output-dir "${build_temp_dir}" "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.gz"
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
  hugo build --gc --minify --baseURL "${CI_PAGES_URL}"

  # Compress published files
  echo "Compressing published files..."
  find public/ -type f -regextype posix-extended -regex '.+\.(cjs|css|html|js|json|mjs|svg|txt|xml)$' -print0 > "${build_temp_dir}/files.txt"
  xargs --null --max-procs=0 --max-args=1 brotli --quality=10 --force --keep < "${build_temp_dir}/files.txt"
  xargs --null --max-procs=0 --max-args=1 gzip -9 --force --keep < "${build_temp_dir}/files.txt"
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
:   把改动提交到本地 Git 仓库并推送到 GitLab 仓库。

Step 5
:   在你的 GitLab 仓库中导航到 **Build** > **Pipelines**，跟踪构建页面的 CI 流水线。

Step 6
:   流水线通过后，你的新网站即可通过 `https://<YourUsername>.gitlab.io/<your-hugo-site>/` 访问。

今后每当你从本地 Git 仓库推送改动，GitLab Pages 都会重新构建并部署你的站点。

## 相关资源

关于用 GitLab Pages 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://docs.gitlab.com/ee/user/project/pages/)
- [自定义域名设置](https://docs.gitlab.com/user/project/pages/custom_domains_ssl_tls_certification/)
