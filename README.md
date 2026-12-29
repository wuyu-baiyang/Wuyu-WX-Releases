# Wuyu 微信模块

[下载 1.0 公开测试版](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/tag/v1.0) · [更新日志](./CHANGELOG.md) · [全部版本](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases)

Wuyu 可以在聊天消息旁显示时间，长按新增的标签可查看消息详情。**撤回演练仅使用虚构样本，无法拦截、保存或恢复微信已撤回的消息。**

## 选择安装包

适用于 Android 9 及以上的 arm64 设备。请按 **LSPosed 的 API 版本** 选择一个 APK，两个 APK 使用相同的包名 `dev.wuyu.wx`，无法并存。

| 使用环境 | 下载 | 用途 |
| --- | --- | --- |
| LSPosed API 100 | [兼容版 APK](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/download/v1.0/Wuyu-1.0-LSPosed-API100.apk) | 聊天消息时间和详情 |
| LSPosed API 101–102 | [标准版 APK](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/download/v1.0/Wuyu-1.0-LSPosed-API101-102.apk) | 聊天消息时间和详情 |
| Zygisk arm64 | [可选 ZIP](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/download/v1.0/Wuyu-1.0-Zygisk-arm64.zip) | 仅检测 Wuyu 的运行环境 |

单独刷入 ZIP 无法启用聊天功能。GitHub 自动生成的 Source code 压缩包只包含发布文档，无法安装。

## 首次使用

1. 安装对应的 APK，在 LSPosed 里启用 Wuyu，作用域仅选择微信。
2. 打开 Wuyu 的「消息」页面，按需开启消息时间和详情。两项默认关闭。
3. 完整退出并重新启动微信，进入聊天查看标签。可在 Wuyu 的「诊断」页面查看最近回报。更改设置后，若旧消息未刷新，退出聊天再进入。
4. 如需移除标签，关闭时间和详情两个开关。若微信启动异常，在 LSPosed 中停用 Wuyu 后重启微信。

## 测试范围

目前仅离线核对了微信 Android 国内 arm64 版 8.0.79（3200）、8.0.80（3220）和 8.0.81（3240）的消息结构。尚未在真机上验证，Google Play 版及其他版本也未验证。完整测试范围与文件校验值见[更新日志](./CHANGELOG.md)。

如需接收版本通知，请在仓库页面选择 **Watch → Custom → Releases**。
