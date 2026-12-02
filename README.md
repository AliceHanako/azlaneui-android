# 自动将网页面板转换为 APK

**如果当前版本不是最新版本，可以通过提交 Issue 获取最新构建。**

原 README 内容：

![横幅](https://res.cloudinary.com/https-webdrip-in/image/upload/v1684903509/hackathon-github_wa82y1.png)

## 简介

action-capacitor-android 提供了一种简便的方案，可将 Web 应用转换为 Android 应用。借助自定义 GitHub Action，开发者可以自动完成转换流程，生成用于发布到 Play 商店的签名 `.aab` 文件，以及用于测试的 `.apk` 文件。

该自动化流程简化了开源项目或个人项目的部署步骤，让开发者能够轻松将 Web 应用转换为功能完整的 Android 应用，从而加快发布流程，改善开发体验。

## 如何使用此 GitHub Action

### 步骤 0：将此 Action 克隆到你的仓库

### 步骤 1：安装 Capacitor 依赖并修改 Action 中的分支名称

首先，在前端项目目录中安装用于将 Web 应用转换为 Android 应用的依赖：

```bash
npm i @capacitor/core
npm i -D @capacitor/cli
npm i @capacitor/android
```

修改 `.github/workflows/create-android.yml` 中的分支名称。

**默认分支为 `master`：**

```yaml
on:
  push:
    branches:
      # TODO：修改为你希望运行 Action 的分支
      - master
```

### 步骤 2：如果前端项目位于仓库的子目录中，请修改默认目录

如果客户端项目不在子目录中，请注释掉以下三行：

```yaml
jobs:
  build:
    name: Build APK
    runs-on: ubuntu-latest
    # TODO：设置默认目录。如果项目不在子目录中，请注释此配置
    defaults:
      run:
        working-directory: ./frontend
```

### 步骤 3：修改前端项目的构建命令

默认构建命令为 `npm run build`。如果你使用的框架需要其他构建命令，请修改工作流文件中的对应命令。

### 步骤 4：在仓库根目录创建资源文件夹，用于生成启动画面

如果没有添加 `resources` 文件夹，系统将使用 Ionic 默认图标。

```text
resources/
├── icon-only.png
├── icon-foreground.png
├── icon-background.png
├── splash.png
└── splash-dark.png
```

- 图标文件尺寸至少为 `1024 × 1024` 像素。
- 启动画面文件尺寸至少为 `2732 × 2732` 像素。
- 文件格式可以是 `jpg` 或 `png`。
- 只添加 `icon.png` 和 `splash.png` 也可以正常使用。

### 步骤 5：为生产构建生成 Keystore 密钥库

你可能已经有用于签署应用发布版本的密钥库。如果还没有，可以按以下步骤创建：

1. 进入你希望存放密钥库的目录。
2. 运行以下命令：

```bash
keytool -genkey -v -keystore ./release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias release
```

按照提示填写信息。当系统询问信息是否正确时，输入 `yes` 保存密钥库。如果你在仓库目录中生成密钥库，请记得将它加入 `.gitignore`，以免意外提交。密钥库应妥善保密。

3. 要在 Action 中使用密钥库，需要先将其转换为 Base64 字符串。

Linux 用户可以使用大多数发行版预装的 `base64` 命令：

```bash
base64 android/release.jks > android/release.jks.base64
```

Windows 用户可以按以下步骤操作：

1. 按 `Windows + R`，输入 `cmd` 并按回车，打开命令提示符。
2. 使用 `cd` 命令进入二进制文件所在目录。例如，文件位于 `C:\MyFiles` 时，输入：

```cmd
cd C:\MyFiles
```

3. 运行以下命令，将文件转换为 Base64：

```cmd
CertUtil -encode release.jks release.jks.b64
```

### 步骤 6：创建 GitHub Actions Secrets

打开 `release.jks.base64` 后，你会看到一段文本内容。

接下来，将它添加为名为 `RELEASE_KEYSTORE` 的 Secret：

进入 **Settings → Secrets and actions → Actions → New repository secret**。

- 创建名为 `RELEASE_KEYSTORE` 的仓库 Secret，并粘贴 Base64 文件的内容。不要包含文件中的 `BEGIN CERTIFICATE` 首行，只添加文件内容。
- 创建第二个 Secret：`RELEASE_KEYSTORE_PASSWORD`，内容为创建密钥库时使用的密码。
- 创建第三个 Secret：`ACCESS_TOKEN`，用于将文件发布到 Release。
  - 按照[这份指南](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)创建 Personal Access Token。

![Actions Secret](https://res.cloudinary.com/https-webdrip-in/image/upload/v1684861742/action-capacitor-secrets_s3kn47.png)

## 演示仓库和应用

Web 应用：https://pokecards.pages.dev/

Android 应用发布页面：https://github.com/Narottam04/PokeCards/releases/tag/2023-05-23-17_45_41%2B0000

**使用 GitHub Actions 将 Web 应用转换为 Android 应用的演示**

此演示应用使用 Eleventy.js（11ty）构建，并通过 action-capacitor-android 转换为 Android 应用。你可以从上方的 GitHub Release 页面下载应用。

https://github.com/Narottam04/action-capacitor-android/assets/74066540/d1943e0e-ee30-4ec3-bf30-5232a9fc39ef
