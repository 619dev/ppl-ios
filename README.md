# PaperPhoneLite iOS 客户端

PaperPhoneLite 的 iOS 客户端。项目使用 React、TypeScript、Vite 与 Capacitor 构建，公共前端以上游 [619dev/PaperPhoneLite](https://github.com/619dev/PaperPhoneLite) 的 `client/` 目录为基线，并参考同版本 Android 客户端进行平台适配。当前版本为 PaperPhoneLite iOS 3.1.7。

[English](README_EN.md) · [更新日志](changelog.md) · [AGPL-3.0 许可证](LICENSE)

当前 iOS 版本：`3.1.7 (60)`；Bundle ID：`com.fm619tech.paperphonelite`。

## 3.1.7 更新摘要

- 在「个人信息 → 账号删除」中选择连续未登录 3、6、12、24 或 36 个月后自动删除。默认 12 个月，每次成功登录后服务端重新计时。立即删除需验证账号密码。
- 已开启双重验证的账号可在登录页通过「忘记密码」使用认证器当前验证码重置密码。重置后旧设备会话失效。
- 头像与附件按账号缓存，离线时可读取已有缓存，重连后会重新验证。

- 更新紧凑、标准和大屏手机的宽度断点。短屏和横屏登录页可滚动，触控发送按钮至少为 44 点，支持系统的减少动态效果、降低透明度和提高对比度设置。
- 支持从联系人资料页添加和移除好友，并在 WebSocket 重连或收到关系变更事件时刷新好友列表。配套服务端启动时修复历史单向好友关系，并沿用现有自动删除设置。
- 新群消息强制使用签名 Sender Key 加密，成员变化时轮换密钥。分发与验签依赖服务器公布的成员公钥，群成员无需先完成私聊身份验证。文本外观密码仍可解锁受其保护的历史群消息，并可用于新私聊消息。

## 隐私与网络模型

PaperPhoneLite 的生产服务运行在 Tor v3 onion service 上。服务器的公开 IP 由 Tor 隐藏，Android 与 iOS 客户端均使用内嵌 Tor 访问 `.onion` 地址，不提供应用服务器的明网回退。应用每次启动都会启动 Tor，包括直接恢复已有登录会话；直连 20 秒仍未建链时，客户端会从 Tor Project Moat 获取 WebTunnel 网桥并自动切换。WebTunnel 仅用于帮助建立 Tor 线路，应用业务流量仍通过内嵌 Tor 访问 onion service。

本应用自身不注册 Apple Push Notification service（APNs）设备令牌。iOS 用户可选择配置 Bark：PaperPhoneLite 服务器仅向 Bark 发送发件人名称和通用的新消息提示，再由 Bark App 通过 APNs 显示通知。不开启 Bark 时，应用被 iOS 挂起或终止后不会收到后台远程消息通知；应用运行并连接时仍可生成本地通知和应用内提醒。

项目也不集成 FCM、Firebase、OneSignal 或 Web Push。Android 可选择 ntfy，iOS 可选择 Bark；这些独立第三方服务的隐私政策和元数据风险由所选实例决定。

## 实际功能

- 私聊与群聊、联系人和群组管理
- 文字、图片、视频、语音、文件、表情与贴纸消息
- 通过当前 PaperPhoneLite 服务器鉴权下载附件，并在 iOS 系统分享面板中保存或转发文件
- X25519 密钥协商、XSalsa20-Poly1305 消息加密与 Ed25519 消息签名
- 签名群聊 Sender Key、成员身份校验与密钥轮换
- 可选的额外私聊消息密码与八种密文文本外观
- 消息同步、离线缓存、自动删除和缓存清理
- 二维码、TOTP 两步验证、恢复码和设备会话管理
- 多服务器与代理配置、Tor-only onion 地址校验
- 登录和注册前自动建立 Tor 线路，并自动获取 WebTunnel 网桥回退
- 中、英、日、韩、法、德、俄、西八种界面语言
- iOS Keychain 身份密钥保护、系统分享扩展
- 应用运行时的本地通知和未读角标

本 Lite 客户端不提供朋友圈、时间线、公开内容发布、语音通话、视频通话或会议功能。仓库中可能保留尚未接入路由的历史组件，它们不属于当前发布功能。

## 通知限制

| 平台/状态 | 行为 |
|---|---|
| iOS 应用运行且 WebSocket 已连接 | 应用内提醒；获得本地通知权限后可显示本地系统通知 |
| iOS 应用被系统挂起或终止 | 配置 Bark 后由 Bark App 提醒；否则重新打开后同步消息 |
| Android | 可选 ntfy，具体取决于客户端和服务器配置 |

本地通知由设备根据已通过 Tor/WebSocket 收到的消息生成，不经过 APNs。主屏角标仅反映应用本地已知的未读数，不代表后台接收能力。

## 安全边界

端到端加密保护消息内容，但不会隐藏账号关系、群成员、时间、消息类型、大小和投递状态等服务运行所需元数据，也不能防止设备失陷、截图或收件人保存和转发。Tor 用于降低网络地址暴露，但不保证绝对匿名，也不能消除设备指纹或账号行为形成的关联。进行敏感通信前应独立核对安全号码。

额外消息密码不会上传或自动同步。密码只在解锁期间保留于进程内存，本地保存盐和验证数据。它是原有端到端加密之上的附加层，不能替代设备锁、强密码或系统安全存储。

## 身份验证与版本兼容

双方在“消息隐私”中启用并解锁线下约定的同一文本外观密码，再从联系人资料页进行身份验证。协议验证文本固定为 `paperphone.app`；双方验证与签名回执完成后显示绿色对勾。不要通过聊天或其他线上渠道发送这个密码。身份密钥变化后需要重新验证；安全号码也应通过独立渠道核对。

3.1.0 的签名私聊使用 X25519、XSalsa20-Poly1305 与 Ed25519。代码保留 ML-KEM 协议支持，但当前发送路径未启用 ML-KEM，不能据此宣称当前消息具备后量子保护。群组密钥分发和新消息绑定成员身份、群组及密钥时期；历史无签名消息不等同于已验证消息。

请配套升级至 PaperPhoneLite 3.1.7 服务端与客户端。旧版群聊客户端可能无法处理新版群聊流程。群消息上的签名标记表示签名与服务器公布的公钥匹配。客户端上游基线为 `cb0fe15`，好友关系迁移由服务端执行。

## 技术栈

- React 19、TypeScript 5.7、Vite 6、Zustand
- Capacitor 8、iOS 17+
- Tor 0.4.9.11、IPtProxy 5.5.1（WebTunnel）
- libsodium-wrappers-sumo、crystals-kyber-js
- iOS Keychain、CryptoKit AES-256-GCM
- `@capacitor/local-notifications`：仅限设备本地通知
- `@capawesome/capacitor-badge`：本地未读角标

项目不依赖 `@capacitor/push-notifications`。

## 构建

要求 Node.js 22+、npm 9+、CocoaPods、Xcode 27.1+ 与 macOS。

```bash
git clone https://github.com/619dev/ppl-ios
cd ppl-ios
npm ci
npm run build
npx cap sync ios
(cd ios/App && pod install)
```

随后使用 Xcode 打开 `ios/App/App.xcworkspace`（不要打开 `.xcodeproj`），配置自己的签名并运行。任何 `.p8`、`.mobileprovision`、IPA 和其他签名材料都不应提交到源码仓库。

命令行构建也必须指定 `ios/App/App.xcworkspace`；直接构建 `.xcodeproj` 不会把 CocoaPods 中的 Tor 与 IPtProxy target 加入完整依赖图，干净环境下会出现模块无法解析。

App Store 发行包使用 Bundle ID `com.fm619tech.paperphonelite`；分享扩展使用 `com.fm619tech.paperphonelite.share`。归档和上传需要发行者自己的 Apple Distribution 证书、对应 App Store provisioning profiles，以及 App Store Connect 权限。

附件下载只接受当前已配置服务器同源的 `/api/files/` 地址，并携带当前登录令牌；令牌过期时客户端会先刷新会话再重试。此限制可防止附件按钮把 onion URL 交给系统浏览器，或下载其他来源的非预期内容。

## 验证与开发

在仓库根目录运行：

```bash
npm run test:security
npm run test:i18n
npm run build
npx cap sync ios
xcodebuild -workspace ios/App/App.xcworkspace -scheme App \
  -configuration Debug -sdk iphoneos -destination 'generic/platform=iOS' \
  -derivedDataPath /tmp/ppl-ios-317-derived CODE_SIGNING_ALLOWED=YES build
```

测试范围与限制见 [测试说明](tests/README.md) 与 [设备适配验收记录](tests/ios-device-compatibility.md)。本次适配已通过前端构建、安全回归、92 个安全文本键的八语言检查，以及 Xcode 27.1 无签名模拟器构建；Duo 外屏登录页已启动并截图检查。内屏、折叠切换、软件键盘与已登录双栏流程仍待验收。无签名产物不能直接用于发行，真机与服务器联调尚未完成。

Capacitor 插件通过 Swift Package Manager 接入，Tor 与 IPtProxy 通过 CocoaPods 接入。必须保留两套依赖并使用 workspace 构建；修改前端后重新构建并执行 `cap sync ios`，以更新原生项目内的资源。

## 数据与自托管责任

账号及路由元数据、加密消息和附件由用户选择的 PaperPhoneLite 服务器处理。用户头像和群头像使用永久存储类别，普通聊天附件使用临时存储类别；实际清理和保留策略由服务端决定。服务器运营者负责 onion service、数据存储、备份、保留期限、访问控制、适用法律和可选 ntfy 配置。项目不运营统一消息服务，也不提供官方 APNs 中继。

应用内完整说明见“隐私政策”和“使用条款”。

## 许可证

本仓库按 [GNU Affero General Public License v3.0](LICENSE) 发布，与 PaperPhoneLite 上游保持一致。您可以运行、研究、修改和再分发软件；分发修改版或通过网络向用户提供修改后的服务时，必须遵守 AGPL-3.0 的相应源码提供义务。许可证不提供质量、安全、适销性或特定用途保证；准确权利与义务以 [LICENSE](LICENSE) 原文为准。

第三方依赖仍适用各自许可证。Apple、Tor Project、ntfy 及其他第三方不因被提及而成为本项目的运营者或担保方。
