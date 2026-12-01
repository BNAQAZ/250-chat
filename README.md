# 250

<img src="250-Mac/Resources/250-mark.png" alt="250 应用图标" width="88" height="88">

250 是面向 Mac、iPhone 和 iPad 的原生聊天客户端。Mac 界面使用 AppKit，iPhone 和 iPad 界面使用 UIKit。应用通过 URLSession 连接网站，使用网站管理员提供的账号登录。[250 网站](https://chat.njdxzzz.com/)

## 功能

- 查看历史记录，新建、重命名和删除对话。
- 选择聊天模型，实时查看生成中的回复。附件和网页搜索的可用性取决于网站及所选模型。
- Mac 端提供 English、繁體中文、简体中文、한국어、日本語和粵語。登录页右上角和菜单栏 **250 → 语言** 都可以切换，选择即时生效并在下次启动时保留。
- iPhone Duo 展开时可以并排查看对话列表和聊天，窄屏时切换为单栏，半折叠时界面避开折痕。

## 系统要求与测试包

| 平台 | 版本 | 系统要求 | 测试包 |
| --- | --- | --- | --- |
| Mac | 1.0 | macOS 13 或更高版本，支持 Apple 芯片和 Intel | `250-macOS.zip` |
| iPhone 和 iPad | 2.0.2 | iOS 15 或 iPadOS 15 及以上 | `250.ipa` |

Mac 测试包采用临时签名，尚未经过 Apple 公证。需要在本机测试时，可以直接从 Xcode 运行。iPhone 和 iPad 的 IPA 需要签名后才能安装。

## 从源码运行

### Mac

1. 在 Xcode 15 或更高版本中打开 Mac 的 `250.xcodeproj`。[Mac 工程](250-Mac/250.xcodeproj)
2. 选择 `250` 方案和 **My Mac**，按 **⌘R**。

### iPhone 和 iPad

1. 在 Xcode 27.1 或更高版本中打开移动端的 `250.xcodeproj`，使用该版本的 SDK 启用完整的 iPhone Duo 布局适配。[移动端工程](Chat250/250.xcodeproj)
2. 在 **Signing & Capabilities** 中开启自动签名并选择你的 **Team**。如果 Xcode 提示 Bundle Identifier 已被使用，换成自己的标识符。
3. 连接 iPhone 或 iPad，在 Xcode 中选择该设备，按 **⌘R**。[Apple 实机运行说明](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices)

## 登录状态

登录通过网站的 Clerk 服务完成，登录会话保存在系统钥匙串。iOS 2.0.2 已修正原生登录请求同时发送 `Origin` 和 `Authorization` 的问题。

iOS 端曾遇到网站的 `/api/session` 返回 HTTP 401，Mac 端登录仍待实机验证。如果网站持续拒绝登录会话，请联系网站管理员检查 Clerk 会话和服务端验签。反馈时提供设备、系统版本、应用版本与报错文字即可，请遮盖账号并勿附上密码或会话令牌。
