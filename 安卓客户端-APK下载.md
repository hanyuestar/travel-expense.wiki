# 安卓客户端 APK 下载

安卓 APP（Capacitor 原生壳）已发布 **v1.0.5**，服务器地址已内置，打开即用。

## 下载
- **直接下载**：[app-debug.apk（v1.0.5）](https://github.com/hanyuestar/travel-expense/releases/download/v1.0.5/app-debug.apk)
- 备用地址（Release 页面）：<https://github.com/hanyuestar/travel-expense/releases/tag/v1.0.5>

## 安装
1. 将 `app-debug.apk` 传到手机（或直接用手机浏览器打开上面的下载链接）。
2. 允许「未知来源」应用安装（设置 → 安全 → 安装未知应用 → 允许对应来源）。
3. 点击安装，打开即用——**无需填写服务器地址**。

## 服务端配合（关键）
APP 跨域直连你的自托管服务器，需要服务端开启：
- `COOKIE_SECURE=true`
- `ALLOWED_ORIGINS=*`

否则会出现「登录成功但刷新又退出」「API 被 CORS 拒绝」。详见仓库 `README.md` 的「环境变量」与「📱 安卓客户端」章节。

## 自己构建
参考仓库 `README.md`「📱 安卓客户端」的「自己构建」一节。
