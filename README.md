# 轻语输入法 · 更新源

这个仓库只做一件事：给「轻语输入法」App 内置热更新提供 `manifest.json` 与 APK。

- `manifest.json`：版本号、下载地址、SHA-256、更新说明
- `qingyu-ime.apk`：签名安装包（覆盖安装，签名不变）

App 会依次尝试 jsDelivr 与 raw.githubusercontent 两个源：

```
https://cdn.jsdelivr.net/gh/rexinn60-bot/qingyu-ime-release@main/manifest.json
https://raw.githubusercontent.com/rexinn60-bot/qingyu-ime-release/main/manifest.json
```

发新版只需替换 APK、改 manifest 的 `versionCode`/`versionName`/`size`/`sha256`/`notes`，提交即可。
