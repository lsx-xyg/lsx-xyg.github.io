---
title: "部署到 Netlify"
weight: 8
---

# 部署到 Netlify

把你的项目部署到 Netlify。

按本说明启用从 GitHub 仓库出发的持续部署。对于 GitLab、Bitbucket 等其他 Git 服务商，大体步骤相同。

不要把 `public` 目录的内容提交到仓库。构建项目时 Hugo 会重新生成这个目录。

## 前置条件

继续之前，请完成以下任务：

1. [创建](https://app.netlify.com/signup)一个 Netlify 账号。
2. [登录](https://app.netlify.com/login)你的 Netlify 账号。
3. [创建](https://github.com/signup)一个 GitHub 账号。
4. [登录](https://github.com/login)你的 GitHub 账号。
5. 为你的项目[创建](https://github.com/new)一个 GitHub 仓库。
6. 为你的项目[创建](https://git-scm.com/docs/git-init)一个本地 Git 仓库，并用 [remote](https://git-scm.com/docs/git-remote) 指向你的 GitHub 仓库。
7. 在本地 Git 仓库中创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
8. 把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

## 操作步骤

Step 1
:   在项目根目录创建 `netlify.toml` 文件，按需调整工具版本和时区。

    `netlify.toml`：

```toml
[build.environment]
GO_VERSION = "1.27.4"
HUGO_VERSION = "0.171.2"
NODE_VERSION = "26.14.0"
TZ = "Europe/Oslo"

[build]
publish = "public"
command = """\
  git config --global core.quotepath false && \
  hugo build --gc --minify --baseURL "${URL}"
  """
```

    如果你的项目需要 Dart Sass 把 Sass 转译为 CSS，请设置 `DART_SASS_VERSION`，并在构建步骤中包含 Dart Sass 的安装。

    `netlify.toml`：

```toml
[build.environment]
DART_SASS_VERSION = "1.108.2"
GO_VERSION = "1.27.4"
HUGO_VERSION = "0.171.2"
NODE_VERSION = "26.14.0"
TZ = "Europe/Oslo"

[build]
publish = "public"
command = """\
  curl -sfLO "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz" && \
  tar -C "${HOME}/.local" -xf "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz" && \
  rm "dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz" && \
  export PATH="${HOME}/.local/dart-sass:${PATH}" && \
  git config --global core.quotepath false && \
  hugo build --gc --minify --baseURL "${URL}"
  """
```

Step 2
:   在本地 Git 仓库根目录的项目配置文件中，把图像缓存位置设为 [`cacheDir`](https://gohugo.io/configuration/all/#cachedir)，如下所示。

```yaml
caches:
  images:
    dir: :cacheDir/images
```

```toml
[caches]
  [caches.images]
    dir = ':cacheDir/images'
```

```json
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
:   把改动提交到本地 Git 仓库并推送到 GitHub 仓库。

Step 4
:   在 Netlify 仪表盘右上角，点击 **Add new project** 按钮，选择 "Import an existing project"。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-01.png)

Step 5
:   连接到 GitHub。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-02.png)

Step 6
:   点击 "Authorize Netlify" 按钮，允许 Netlify 应用访问你的 GitHub 账号。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-03.png)

Step 7
:   点击 **Configure Netlify on GitHub** 按钮。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-04.png)

Step 8
:   选择你要安装 Netlify 应用的 GitHub 账号。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-05.png)

Step 9
:   授权 Netlify 应用访问所有仓库或仅选定仓库，然后点击 Install 按钮。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-06.png)

    浏览器会重定向到 Netlify 仪表盘。

Step 10
:   点击你要导入的仓库名称。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-07.png)

Step 11
:   在 "Review configuration" 页面输入项目名称，保持其余设置为默认值，然后点击 **Deploy** 按钮。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-08.png)

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-09.png)

Step 12
:   部署完成后，点击指向你已发布站点的链接。

    ![截图](https://gohugo.io/host-and-deploy/deploy-to-netlify/netlify-10.png)

今后每当你从本地 Git 仓库推送改动，Netlify 都会重新构建并部署你的站点。

## 相关资源

关于用 Netlify 托管和管理站点的更多信息，请参阅官方文档：

- [通用文档](https://docs.netlify.com/)
- [自定义域名设置](https://docs.netlify.com/domains-https/custom-domains/)
