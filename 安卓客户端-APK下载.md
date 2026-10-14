# 安卓客户端 APK 下载

安卓 APP（Capacitor 原生壳）已发布 **v1.1.4**，服务器地址已内置，打开即用。

## 下载
- **直接下载**：[app-debug.apk（v1.1.4）](https://github.com/hanyuestar/travel-expense/releases/download/v1.1.4/app-debug.apk)
- 备用地址（Release 页面）：<https://github.com/hanyuestar/travel-expense/releases/tag/v1.1.4>

## 安装
1. 将 `app-debug.apk` 传到手机（或直接用手机浏览器打开上面的下载链接）。
2. 允许「未知来源」应用安装（设置 → 安全 → 安装未知应用 → 允许对应来源）。
3. 点击安装，打开即用——**无需填写服务器地址**。

> ℹ️ 每次发版**无需重新下载 APK**：App 启动时会自动热更新 Web 层（离线记账等功能随服务端升级即到）。仅当原生壳有改动时才需要装新包。

## 服务端配合（关键）
APP 跨域直连你的自托管服务器，需要服务端开启：
- `COOKIE_SECURE=true`
- `ALLOWED_ORIGINS=*`

否则会出现「登录成功但刷新又退出」「API 被 CORS 拒绝」。详见仓库 `README.md` 的「环境变量」与「📱 安卓客户端」章节。

## Web 热更新链路（App 的更新从哪来）

App 运行时的自动更新**只读取你自己部署的服务端**，不读取 GitHub 仓库。GitHub 仅用于**构建期**发布 APK 与镜像。

```mermaid
flowchart LR
  A["安卓 App<br/>内置 serverBaseUrl"] -->|GET /api/app/manifest| B["你部署的服务端"]
  B -->|GET /api/app/file?path=...| C["public/ 前端文件<br/>sha256 校验 + 热替换"]
  G["GitHub 仓库 / Release<br/>CI 出 APK · 推镜像"] -.->|运行时不读取| A
```

**执行流程**（App 启动后由后台线程静默完成）：

1. 先加载上次已下载的版本（`files/www`，若存在），避免启动闪烁。
2. 请求 `<你的服务器>/api/app/manifest`，取得每个 Web 文件的 `sha256` 与整体 `version` 指纹。
3. 与本地已下载版本的指纹比对，一致则本次不更新。
4. 不一致 → 全量下载到临时目录 `www-new`，并逐文件校验 `sha256`。
5. 重新注入内置服务器地址 → 原子替换 `www` 目录 → `setServerBasePath()` 热刷新。

**三个要点**：

- **前端「最新版」取决于你的服务器**：App 会自动对齐服务端 `public/` 目录里的内容，更新前端即更新服务器上的文件。
- **只能热更新 Web 层**：`public/` 之外的 Java / 原生改动必须重装 APK（重新走 GitHub Release）。
- **版本指纹来自服务器文件内容**：服务端以 `public/` 内容哈希作为 `version`（前 12 位），只要服务器端前端变了，指向它的 App 下次启动就会自动更新。

## 自己构建
参考仓库 `README.md`「📱 安卓客户端」的「自己构建」一节。
