# douyin（刷一刷）

仿抖音的短视频 App「刷一刷」，全部功能都在 `SMC/index.html` 里，通过 WKWebView 装进 iOS App。

## 自动打包 IPA
推送到 main 后，GitHub Actions 会自动在云端 Mac 上编译并生成未签名的 `SMC.ipa`：
打开仓库的 **Actions** → **Build SMC.ipa** → 最新一次运行 → 页面底部 **Artifacts** 下载 `SMC-ipa.zip`，解压得到 `SMC.ipa`。

未签名的 IPA 需要用 Sideloadly / AltStore / 爱思助手 用自己的 Apple ID 签名后才能装到 iPhone 上（免费 Apple ID 签名有效期 7 天）。

## 用 Mac 自己编译
Xcode 打开 `SMC.xcodeproj`，Signing & Capabilities 选自己的 Team，连接 iPhone 运行，或 Product → Archive 导出 IPA。
