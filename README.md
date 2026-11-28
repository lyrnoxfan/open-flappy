<div align="center">

# Open Flappy

**Flappy Bird 换皮整蛊小游戏完整方案 —— 网页版 + Android App + 批量生成工作台**

[![Language](https://img.shields.io/badge/language-HTML-orange)](#)
[![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Android-lightgrey)](#)
[![License](https://img.shields.io/badge/license-MIT-blue)](#)

</div>

上传图片、填表单，一键生成专属整蛊小游戏。项目由三部分组成：单文件网页版、纯离线的 Android App，以及基于 Cloudflare Worker 的批量生成工作台，换皮改文案即可产出定制版本。

![预览](docs/preview.png)

## ✨ 功能特性

- **一键换皮**：`game/index.html` 内集中了「换皮区」，替换 `assets/` 下的图片、修改标题与结算文案即可完成定制。
- **单文件网页版**：一个 `index.html` 承载全部逻辑与样式，无框架、无构建，可直接静态托管。
- **纯离线 Android App**：WebView 加载本地 `assets/www/`，玩法与网页版一致，零权限、完全离线。
- **批量生成工作台**：网页表单填配置、上传素材，生成 `https://your-studio.example.com/g/<代号>/` 专属链接，版本与素材存放在 KV，工作台以 Basic Auth 保护。
- **Canvas 2D 渲染**：基于 `requestAnimationFrame` 的游戏循环，含跳跃音效、云与樱花花瓣粒子背景。
- **本地存档**：最佳成绩与静音偏好保存在 `localStorage`。
- **CI 自动构建**：GitHub Actions 推送即构建 Debug APK 并上传产物。

## 🧱 技术栈 / 架构

- **网页版（game/）**：原生 HTML5 Canvas + 原生 JavaScript，无第三方框架。
- **Android（android/）**：Kotlin + WebView；AGP 9.4.0、Java 17、`minSdk 28` / `targetSdk 36`。
- **工作台（studio/）**：Cloudflare Workers + KV 存储，配套 Python 部署脚本。
- **CI（.github/workflows/）**：GitHub Actions 构建 Android Debug APK。

## 🚀 快速开始

### 网页版

将 `game/` 目录作为静态站点部署即可（Cloudflare Pages / GitHub Pages 等）。

### Android App

工程未附带 Gradle Wrapper，使用已安装的 Gradle 构建（CI 使用 9.7.1）：

```bash
cd android
gradle assembleDebug
# 已生成 wrapper 时也可用：./gradlew assembleDebug
```

产物位于 `android/app/build/outputs/apk/debug/*.apk`。包名 `com.example.flappydot`、应用名「xx快跳」，可按需修改。

### 批量生成工作台

```bash
cd studio
# 建 KV namespace，并将其 ID 填入环境变量
export CF_ACCOUNT_ID=your-account-id
export CF_API_TOKEN=your-api-token
export CF_KV_NAMESPACE_ID=your-kv-namespace-id
python3 seed.py default-assets   # 把默认素材灌进 KV
python3 deploy.py                # 打包 studio.html / game.html 并部署 Worker
```

## 📂 目录结构

```
open-flappy/
├── game/                 # 网页版：单文件 Canvas 游戏（index.html）
├── android/              # Android App：WebView 加载本地网页，纯离线零权限
│   └── app/src/main/assets/www/   # 内嵌的游戏页面与素材
├── studio/               # Cloudflare Worker 批量生成工作台
│   ├── src/index.js      # Worker 路由与 API
│   ├── seed.py           # 灌入默认素材到 KV
│   └── deploy.py         # 打包并部署 Worker
├── docs/                 # 预览图
└── .github/workflows/    # Android APK 自动构建
```

## 📄 许可

MIT License.
