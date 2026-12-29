# Wuyu 微信模块

[下载 1.1 公开测试版](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/tag/v1.1) · [更新日志](./CHANGELOG.md) · [全部版本](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases)

Wuyu 1.1 增加微信设置入口、两套独立的玻璃开关和原生群发入口，修复了关闭消息显示时跳过 DEX 解析的问题。**当前为公开测试版，尚未真机验收。**

## 选择安装包

适用于 Android 9 及以上的 arm64 设备。请按 **LSPosed 的 API 版本** 选择一个 APK，两个 APK 使用相同的包名 `dev.wuyu.wx`，无法并存。

| 使用环境 | 下载 | 用途 |
| --- | --- | --- |
| LSPosed API 100 | [兼容版 APK](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/download/v1.1/Wuyu-1.1-LSPosed-API100.apk) | 消息显示、外观和群发 |
| LSPosed API 101–102 | [标准版 APK](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/download/v1.1/Wuyu-1.1-LSPosed-API101-102.apk) | 消息显示、外观和群发 |
| Zygisk arm64 | [可选 ZIP](https://github.com/wuyu-baiyang/Wuyu-WX-Releases/releases/download/v1.1/Wuyu-1.1-Zygisk-arm64.zip) | 仅检测 Wuyu 的运行环境 |

单独刷入 ZIP 无法启用聊天功能。GitHub 自动生成的 Source code 压缩包只包含发布文档，无法安装。

## 首次使用

1. 安装对应的 APK，在 LSPosed 里启用 Wuyu，作用域只选微信。升级 1.0 时请使用相同包名和签名的版本。
2. 彻底退出并重启微信。首次启动后台解析 DEX，之后优先读取缓存。从微信「我 → 设置 → Wuyu」或桌面打开模块。
3. 在「外观」分别启用 Wuyu 和微信的玻璃效果。在「首页 → 消息显示」设置时间和详情。长按新增的标签可查看详情。
4. 在「群发」开启群发入口，点「新建群发」。若只打开微信，可从微信「我 → 设置 → 通用 → 辅助功能 → 群发助手」进入。选人后编辑文字或选择视频号视频，请在微信确认发送前核对收件人。
5. 如未出现入口，查看 Wuyu「诊断」中的最近解析状态、版本与签名提示，检查 LSPosed 作用域后重启微信。若微信启动异常，在框架中停用 Wuyu 后重启微信。

撤回演练仅使用虚构样本，无法拦截、保存或恢复微信已撤回的消息。模块不代选收件人，也不在后台自动发送。

## 测试范围

目前仅离线核对了微信 Android 国内 arm64 版 8.0.79（3200）、8.0.80（3220）和 8.0.81（3240）的消息结构和相关界面类。尚未在真机上验证，Google Play 版及其他版本也未验证。完整测试范围与文件校验值见[更新日志](./CHANGELOG.md)。

如需接收版本通知，请在仓库页面选择 **Watch → Custom → Releases**。
