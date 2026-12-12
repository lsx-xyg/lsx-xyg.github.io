---
title: "用 Hugo 部署"
weight: 12
---

# 用 Hugo 部署

用 Hugo 把站点部署到云存储桶。

按本说明用 `hugo deploy` 命令把站点部署到 Amazon S3 存储桶、Azure Blob Storage 容器或 Google Cloud Storage 存储桶。

## 部署约束

部署 Hugo 站点不只是把文件复制到主机。例如，典型的 FTP 客户端不会删除服务器上的孤儿文件，而且按修改时间和大小来比较文件。

- **部署必须删除孤儿文件。** 当你重命名页面、修改其固定链接或删除内容时，Hugo 不会从本地 `public` 目录中移除对应的文件。当页面变成草稿、过期，或发布日期被改为未来日期时，Hugo 也会把该页面的文件留在原处。要移除这些文件，请在构建前清空 `public` 目录，或用 `--cleanDestinationDir` 标志、或启用 `cleanDestinationDir` 配置项来构建。除非你的部署过程也会从主机上移除它们，否则旧页面会继续在线。
- **部署应按校验和比较文件。** Hugo 每次构建都会更新 `public` 目录中所有文件的修改时间，所以按修改时间比较的工具每次都会传输整个站点。而只比较文件大小的工具可能漏掉已更改的文件，因为编辑文本并不总会改变文件大小。

`hugo deploy` 命令同时满足这两项要求。

## 前置条件

继续之前，请完成以下任务：

1. 创建一个 Hugo 项目，并用 `hugo server` 命令测试它。
2. 把项目配置中的 [`baseURL`](https://gohugo.io/configuration/all/#baseurl) 设为生产站点的 URL。
3. 安装带部署功能的 Hugo 版本。详见[安装](https://gohugo.io/installation/)章节。
4. 创建一个存储桶或容器。要直接从它提供站点服务，请把它配置为托管静态网站。参见 [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)、[Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website) 或 [Google Cloud Storage](https://cloud.google.com/storage/docs/hosting-static-website) 的文档。
5. 安装你的云服务商的命令行工具，然后用它登录。Hugo 会使用该工具存储在本地机器上的凭据。

   - **Amazon S3**：安装 2.32.0 或更高版本的 [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)，然后运行 [`aws login`](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html) 命令。你的 IAM 用户、角色或组必须附加 [SignInLocalDevelopmentAccess](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/SignInLocalDevelopmentAccess.html) 托管策略。
   - **Azure Blob Storage**：安装 [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)，然后运行 [`az login`](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli) 命令。你的账号必须在存储账户上具有 [Storage Blob Data Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-contributor) 角色。
   - **Google Cloud Storage**：安装 [Google Cloud CLI](https://cloud.google.com/sdk/docs/install)，然后运行 [`gcloud auth application-default login`](https://cloud.google.com/sdk/gcloud/reference/auth/application-default/login) 命令。

如果要从 CI/CD 流水线或其他无法登录的环境部署，请改用环境变量提供凭据：

- Amazon S3：[AWS 环境变量](https://docs.aws.amazon.com/sdkref/latest/guide/environment-variables.html)
- Azure Blob Storage：[Azure 凭据链](https://learn.microsoft.com/en-us/azure/developer/go/sdk/authentication/credential-chains)
- Google Cloud Storage：[应用默认凭据](https://cloud.google.com/docs/authentication/application-default-credentials)

## 操作步骤

Step 1
:   在项目配置中创建一个部署目标，按需调整各项值。

```yaml
deployment:
  targets:
  - name: production
    url: s3://my-bucket?region=us-west-1
```

```toml
[deployment]
  [[deployment.targets]]
    name = 'production'
    url = 's3://my-bucket?region=us-west-1'
```

```json
{
   "deployment": {
      "targets": [
         {
            "name": "production",
            "url": "s3://my-bucket?region=us-west-1"
         }
      ]
   }
}
```

    把 `name` 设为任意你选定的名称。把 `url` 设为存储桶或容器的[目标 URL](https://gohugo.io/configuration/deployment/#destination-urls)。URL 的格式取决于你的云服务商：

    - Amazon S3：`s3://my-bucket?region=us-west-1`
    - Azure Blob Storage：`azblob://my-container?storage_account=my-account`
    - Google Cloud Storage：`gs://my-bucket`

Step 2
:   从项目根目录构建站点。

```text
hugo build --cleanDestinationDir --gc --minify
```

Step 3
:   部署站点。

```text
hugo deploy
```

    要在不修改存储桶或容器任何内容的情况下预览变更，请给 `hugo deploy` 命令加上 `--dryRun` 标志。

    `hugo deploy` 命令不会上传 `.DS_Store` 文件，也不会上传 `.git` 这类隐藏目录中的文件。它会上传 [`.well-known`](https://www.rfc-editor.org/info/rfc8615/) 目录中的文件。

## 命令行标志

`hugo build` 命令使用这些标志：

`--cleanDestinationDir`
:   从 `public` 目录中移除孤儿文件。参见[配置构建](https://gohugo.io/configuration/build/)。

`--gc`
:   从文件缓存中移除未使用的文件。参见[配置文件缓存](https://gohugo.io/configuration/caches/)。

`--minify`
:   压缩输出。参见[配置压缩](https://gohugo.io/configuration/minify/)。

`hugo deploy` 命令按大小和 MD5 校验和比较文件，并删除存储桶或容器中在本地 `public` 目录里不存在的文件。按需使用这些标志：

`--confirm`
:   列出变更并在应用之前提示确认。

`--dryRun`
:   列出变更但不应用。

`--force`
:   上传每一个文件，即使它没有变化。

`--maxDeletes`
:   设置要删除的文件数上限，或设为 `-1` 取消限制。默认为 `256`。如果一次部署要删除的文件数超过此上限，Hugo 会照常上传文件，但跳过所有删除并记录一条警告。

`--target`
:   指定部署目标的名称。默认为项目配置中的第一个目标。

## 相关资源

关于用 Hugo 部署站点的更多信息，请参阅文档：

- [配置部署](https://gohugo.io/configuration/deployment/)，包括文件包含与排除、HTTP 头、上传顺序以及 CDN 缓存失效
- [`hugo deploy`](https://gohugo.io/commands/hugo_deploy/) 命令参考
