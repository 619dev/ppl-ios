# Changelog / 更新日志

All notable changes and new features are recorded here. Historical entries below were migrated from the repository documentation.

所有重要版本改动和新特性统一记录于此。下方历史条目由仓库原有文档迁移而来。

## 3.2.0 (iOS build 62) — 2026-12-30

- 同步公共前端 `9779241`，群附件上传前加密，支持管理员重置身份后的重新登录和双重验证。
- 消息隐私改为个人信息页手动解锁，更新表情选择器和离线媒体缓存，页底版本取自软件包。
- Synced encrypted group attachments and identity recovery after an administrator reset, including two-factor sign-in.
- Updated the picker and offline cache. Profile now hosts the unlock reminder and displays the package version.

## 3.1.8 (iOS build 61) — 2026-11-26

- 同步公共前端 `db9fb80`，更新身份和消息状态、表情和贴纸、二维码扫描及语言选择的图标。
- 区分群聊待密钥和验证失败状态，兼容旧版缓存。
- Synced shared frontend icons from `db9fb80` and distinguished missing group keys from verification failures while preserving compatibility with cached messages.
- App、分享扩展、个人信息页底部和软件包版本统一为 3.1.8。

## 3.1.7 (iOS build 60) — 2026-11-20

- 同步 PaperPhoneLite 公共前端 `cb0fe15`，加入按账号隔离的媒体缓存、未登录自动删除设置及双重验证密码重置。
- 保留 Lite 的 Tor 连接、Keychain、Bark 和分享扩展。个人信息页、App、扩展、网络标识及软件包版本统一为 3.1.7。
- Synced the shared frontend at `cb0fe15` for account-scoped media caching, inactivity-based deletion settings, and authenticator-based password recovery.
- Kept Lite’s Tor transport, Keychain, Bark and Share Extension. Updated the Profile footer, app, extension, network identifier and package to 3.1.7.

## 3.1.5 (iOS build 59) — 2026-11-13

- 更新紧凑、标准和大屏手机的宽度断点。短屏和横屏登录页可滚动，触控发送按钮至少为 44 点，支持系统的减少动态效果、降低透明度和提高对比度设置。
- 支持从联系人资料页添加和移除好友，并在 WebSocket 重连或收到关系变更事件时刷新好友列表。配套 3.1.5 服务端启动时修复历史单向好友关系，并沿用现有自动删除设置。
- 新群消息强制使用签名 Sender Key 加密，成员变化时轮换密钥。分发与验签依赖服务器公布的成员公钥，群成员无需先完成私聊身份验证。文本外观密码仍可解锁受其保护的历史群消息，并可用于新私聊消息。

- Updated compact, standard, and large phone breakpoints. The sign-in screen scrolls in short and landscape windows, the touch send button has a 44-point minimum, and the app respects reduced motion, reduced transparency, and increased contrast.
- Add or remove friends from their profiles. The friend list refreshes on WebSocket reconnection and friendship change events. The companion 3.1.5 server repairs historical one-sided friendships on startup and carries over the existing auto-delete setting.
- New group messages require signed Sender Key encryption, with rotation on membership changes. Key distribution and signature checks use server-published member keys without requiring prior private identity verification. The text appearance password still unlocks older group messages protected by it and remains available for new private messages.

- Bumped the app, Share Extension, Profile footer, network user agent, and package metadata to 3.1.5.
- App、分享扩展、个人信息页底部、网络请求标识与软件包元数据统一更新为 3.1.5。

## 3.1.2 (iOS build 58) — 2026-10-20

- Fixed a blank screen after login: wait for local crypto hydration on the requested route instead of bouncing between login and chats and triggering WebKit’s history replacement limit. Added session-gate regression coverage.
- 修复登录后白屏：本地加密状态恢复期间显示加载页，避免登录页与聊天页循环跳转触发 WebKit 历史记录频率限制，并增加会话路由回归测试。

- Ported iPhone 17 / Duo adaptations from Plus iOS commit `1a78a3d`: native safe areas, keyboard avoidance, landscape, scene lifecycle, adaptive conversation sidebar, and scrollable two-column login.
- Preserved Lite's Tor integration and custom routing. Updated the app, Share Extension, Profile footer, network user agent, and package metadata to 3.1.2 (58).
- Updated all maintained guides and device acceptance notes. Frontend, security/localization checks, and Xcode 27.1 simulator compilation passed for the adaptation; Duo outer-display login was inspected. Folding, keyboard, signed-in flows, and physical-device checks remain pending.
- 吸收 Plus iOS 提交 `1a78a3d` 的 iPhone 17 / Duo 适配，包括原生安全区、键盘避让、横屏、场景生命周期、自适应会话侧栏及可滚动双栏登录页。
- 保留 Lite 的 Tor 集成与自定义路由；App、分享扩展、个人信息页底部、网络请求标识及软件包版本统一更新为 3.1.2（58）。
- 更新全部维护中的说明及设备验收记录。适配已通过前端、安全、多语言检查和 Xcode 27.1 模拟器编译，已检查 Duo 外屏登录页；折叠、键盘、已登录流程及真机验收仍待完成。

---

## 3.1.1 (iOS build 57) — 2026-10-17

- Removed the unused proxy settings entry and subpage from Profile.
- Updated the app, Share Extension, Profile footer, network user agent, and package metadata to 3.1.1 (57).
- 移除个人信息页已无用途的代理设置入口与子页面。
- App、分享扩展、个人信息页底部、网络请求标识及软件包版本统一更新为 3.1.1（57）。

---

## 3.1.0 (iOS build 56) — 2026-10-17

- Updated all maintained guides and in-app disclosures for identity verification, server compatibility, and the actual signing/encryption path; corrected the Node.js requirement to 22+.
- Documented successful frontend/security/localization checks and unsigned iOS compilation, plus pending live-device testing and the local simulator mismatch.
- 更新全部维护中的说明及应用内声明，补充身份验证、服务端兼容和实际签名加密路径，将 Node.js 要求更正为 22+。
- 记录前端、安全、翻译及无签名 iOS 编译验证结果，并说明真机联调待完成及本机模拟器不匹配问题。

- Synchronized upstream `9bf6aaf` (3.1.0), adding signed private messages, contact identity verification, and identity-change notices.
- Added signed groups, trusted-member checks, sender-key rotation, and offline history recovery across key epochs.
- Improved paginated message sync, cache-before-cursor persistence, and account isolation.
- Added security text in eight languages and the upstream security regression tests.
- Preserved iOS Tor, Keychain, Bark, local notifications, Share Extension, and iPad adaptations; updated to 3.1.0 (56).

- 同步上游 `9bf6aaf`（3.1.0），加入私聊消息签名、联系人身份验证与身份变化提示。
- 加入群组签名、可信成员校验、发送密钥轮换及多密钥时期的离线历史恢复。
- 完善消息分页同步、缓存落盘后推进游标及跨账号任务隔离。
- 补充八种语言的安全提示和上游安全回归测试。
- 保留 iOS Tor、Keychain、Bark、本地通知、分享扩展与 iPad 适配；版本更新为 3.1.0（56）。

---

## 3.0.22 (iOS build 55) — 2026-09-20

- Fixed the iOS Bark settings page so a slow status request no longer leaves the Save action unavailable.
- Prevented stale Bark status responses from overwriting a newly saved configuration or updating the page after it has been closed.
- Made the Bark save and test controls explicit non-submit buttons to avoid default iOS WebView form behavior.
- Standardized the full PaperPhoneLite product name in Bark guidance across Chinese, English, Japanese, Korean, French, German, Russian, and Spanish.
- Updated the app, Share Extension, network user agent, package metadata, and Profile-page footer to 3.0.22; incremented the iOS build number to 55.

- 修复 iOS Bark 设置页因状态查询长时间未返回而导致保存按钮无法使用的问题。
- 修复旧的 Bark 状态响应覆盖刚保存配置或在页面关闭后继续回写状态的问题。
- Bark 保存和测试按钮明确使用普通按钮行为，避免 iOS WebView 默认表单行为干扰。
- 中文、英文、日文、韩文、法文、德文、俄文和西班牙文的 Bark 说明统一使用完整产品名 PaperPhoneLite。
- App、分享扩展、网络请求标识、软件包元数据及个人信息页面底部版本统一更新为 3.0.22，iOS 构建号更新为 55。

---

## 3.0.21 (iOS build 54) — 2026-09-12

- Synchronized the managed file-storage changes from the PaperPhoneLite 3.0.21 web frontend while preserving the iOS Tor, Keychain, Bark, local-notification, Share Extension, and iPad adaptations.
- Normalized nested `avatar` and `from_avatar` fields in API responses so relative friend, group, and group-message avatar paths resolve against the configured PaperPhoneLite server.
- Added an explicit storage class to file uploads. User and group avatars now use permanent storage, while ordinary chat attachments remain temporary.
- Added a rendering-side normalization safeguard for group-message sender avatars.
- Updated the app, Share Extension, network user agent, package metadata, and Profile-page footer to 3.0.21; incremented the iOS build number to 54.

- 同步 PaperPhoneLite Web 前端 3.0.21 的托管文件存储更新，同时保留 iOS 的 Tor、Keychain、Bark、本地通知、分享扩展和 iPad 适配。
- 递归规范化 API 响应中的 `avatar` 与 `from_avatar` 字段，使好友头像、群头像和群聊成员头像的相对路径始终基于当前配置的 PaperPhoneLite 服务器解析。
- 文件上传新增明确的存储类别：用户头像和群头像改用永久存储，普通聊天附件继续使用临时存储。
- 群聊消息发送者头像在渲染时增加路径规范化兜底。
- App、分享扩展、网络请求标识、软件包元数据及个人信息页面底部版本统一更新为 3.0.21，iOS 构建号更新为 54。

---

## 3.0.17 (iOS build 52) — 2026-09-01

- Added optional Bark background-message alerts for iOS, with configuration, status, testing, and removal controls on the Profile page.
- Validates Bark endpoints before submission and keeps device keys out of WebView storage; the selected PaperPhoneLite server stores the endpoint.
- Limits Bark notification payloads to the sender name and a generic new-message alert, without message content.
- Added Bark UI strings across Chinese, English, Japanese, Korean, French, German, Russian, and Spanish.
- Updated the privacy policy, terms of use, and bilingual project documentation to describe Bark, APNs involvement, metadata exposure, and suspended-app behavior.
- Updated the application and Share Extension versions to 3.0.17 and incremented the iOS build number to 52.

- iOS 新增可选的 Bark 后台消息提醒，可在个人信息页面查看状态、配置、测试和停用。
- Bark 地址提交前会进行校验，设备密钥不会保存在 WebView 存储中；地址由当前选择的 PaperPhoneLite 服务器保存。
- Bark 通知仅包含发件人名称和通用的新消息提示，不包含消息正文。
- 为中文、英文、日文、韩文、法文、德文、俄文和西班牙文补充 Bark 界面文案。
- 更新隐私政策、使用条款和中英文项目文档，说明 Bark、APNs 参与、元数据风险及应用挂起后的通知行为。
- App 与分享扩展版本统一更新为 3.0.17，iOS 构建号递增至 52。

---

## 3.0.16 (iOS build 51) — 2026-08-21

- Fixed native Tor startup for persisted signed-in sessions so cold launches no longer remain stuck in WebSocket reconnection.
- Native Tor now starts at the application root, and WebSocket recovery is triggered immediately after the WebKit proxy becomes ready.
- Improved the startup text-appearance password prompt so its visibility stays synchronized with the actual encryption lock state.
- Prevented access-token refreshes from rehydrating presentation encryption and silently clearing a password that was just unlocked.
- Restored or reprovisioned missing local identity keys during persisted-session startup, and fetches missing recipient public keys before private-message encryption.
- Made native Tor control authentication recover from stale simulator cookies and startup cookie-replacement races instead of remaining permanently offline.
- Reconciles the iOS public identity with its local private key after Tor/network recovery, fixing Android messages encrypted to a stale server-side iOS public key.
- Realigned the iOS private-message envelope, KEM fallback, key bundle, and live/history decrypt paths exactly with the working Android client implementation.
- Verified the final build on a fully erased simulator with fresh application data, WebView storage, Keychain, and DerivedData; login, Tor connectivity, bidirectional encrypted messaging, and file transfer all passed.
- Updated the application and Share Extension versions to 3.0.16 and incremented the iOS build number to 51.

- 修复已有登录会话冷启动时未启动内置 Tor、导致 WebSocket 一直重连的问题。
- 内置 Tor 现于应用根层启动，并在 WebKit 代理就绪后立即触发 WebSocket 恢复连接。
- 改进启动时的文本外观密码弹窗，使其显示状态始终与实际加密锁定状态同步。
- 修复访问令牌刷新时重复加载文本外观加密状态、静默清除刚解锁密码的问题。
- 已有会话启动时自动恢复或重新生成缺失的本地身份密钥，并在私聊加密前补取缺失的接收方公钥。
- 修复模拟器残留 Tor 控制认证 cookie 或启动时 cookie 替换竞态导致永久离线的问题，认证失败后会重新读取并重试。
- 网络或 Tor 恢复后自动校验并同步 iOS 本地私钥对应的服务端公钥，修复 Android 使用服务端旧公钥加密、导致 iOS 无法解密新消息的问题。
- iOS 私聊消息封装、KEM 回退、密钥结构以及实时/历史消息解密路径已与运行正常的 Android 客户端实现逐项对齐。
- 最终构建已在完全抹除、重新生成应用数据、WebView 存储、Keychain 和 DerivedData 的模拟器上验证；登录、Tor 联网、双向加密消息与文件传输均正常。
- App 与分享扩展版本统一更新为 3.0.16，iOS 构建号递增至 51。

---

## 3.0.15 (iOS build 50) — 2026-08-21

- Synchronized the shared client updates from PaperPhoneLite 3.0.15 while preserving the iOS Tor, Keychain, notifications, Share Extension, calling, and iPad adaptations.
- Fixed received attachments remaining as styled ciphertext after private-chat or Sender Key decryption, restoring filenames and download access across devices.
- Added a startup password prompt for signed-in accounts with text appearance encryption enabled, including localized incorrect-password feedback in all eight supported languages.
- Updated the application version to 3.0.15 and incremented the iOS build number to 50.

- 同步 PaperPhoneLite 3.0.15 的共享客户端更新，并保留 iOS 的 Tor、Keychain、本地通知、分享扩展、通话和 iPad 适配。
- 修复私聊或 Sender Key 解密后，收到的附件仍停留在文本外观密文状态的问题，恢复跨设备文件名显示和下载访问。
- 已登录账号启用文本外观加密时，App 启动后提示输入密码，并为全部八种语言补充密码错误提示。
- 应用版本更新为 3.0.15，iOS 构建号递增至 50。

---

## 3.0.13 (iOS build 49) — 2026-08-21

- Synchronized the shared chat reliability updates from PaperPhoneLite Android 3.0.13.
- Prevented rapid duplicate message sends, file uploads, and attachment saves with synchronous operation guards.
- File messages now show an in-progress clock and disable the active download button while the authenticated attachment is being prepared for the iOS share/save sheet.
- Updated the application version to 3.0.13 and incremented the iOS build number to 49.

- 同步 PaperPhoneLite Android 3.0.13 的聊天可靠性更新。
- 使用同步操作锁防止快速重复发送消息、上传文件和保存附件。
- 鉴权附件正在准备并调起 iOS 分享/存储面板时，文件消息显示处理中图标并禁用当前下载按钮。
- 应用版本更新为 3.0.13，iOS 构建号递增至 49。

---

## 3.0.12 (iOS build 48) — 2026-08-21

- Synchronized the shared client with PaperPhoneLite upstream 3.0.12.
- Added authenticated attachment downloads through the configured PaperPhoneLite server, including one automatic access-token refresh and retry.
- File messages now open the native iOS share/save sheet when supported, with an in-WebView download fallback.
- Restricted attachment downloads to same-origin `/api/files/` URLs so onion links are not handed to the system browser and cross-origin files are rejected.
- Added localized download-failure messages for Chinese, English, Japanese, Korean, French, German, Russian, and Spanish.
- Updated the application version to 3.0.12 and incremented the iOS build number to 48 while preserving the existing Tor, Keychain, notifications, Share Extension, and iPad adaptations.

- 公共客户端代码同步至 PaperPhoneLite 上游 3.0.12。
- 新增通过当前 PaperPhoneLite 服务器鉴权下载附件；访问令牌过期时会自动刷新一次并重试。
- 文件消息在环境支持时调起 iOS 系统分享/存储面板，并保留 WebView 内下载回退。
- 附件下载仅允许当前服务器同源的 `/api/files/` 地址，避免将 onion 链接交给系统浏览器，并拒绝跨来源文件。
- 为中文、英文、日文、韩文、法文、德文、俄文和西班牙文补充下载失败提示。
- 应用版本更新为 3.0.12，iOS 构建号递增至 48，同时保留现有 Tor、Keychain、本地通知、分享扩展和 iPad 适配。

---

## 3.0.8 (iOS build 47) — 2026-08-19

- Added native responsive layouts for every supported iPad size, orientation, Split View width, and Stage Manager window size.
- Replaced the phone-width authentication surface on full-size iPads with a spacious two-column brand and sign-in layout; compact iPad windows automatically use a full-width single-column layout.
- Adapted headers, lists, search, chat spacing and bubble widths, input bars, modals, and the floating tab bar for iPad displays.

- 新增适用于全部受支持 iPad 尺寸、横竖屏、分屏宽度和台前调度窗口尺寸的响应式布局。
- 全尺寸 iPad 登录与注册页改为品牌区和表单区双栏布局；较窄的 iPad 窗口自动切换为满宽单栏布局。
- 同步适配页面标题、列表、搜索、聊天间距与气泡宽度、输入栏、弹窗和悬浮底部导航。

---

## 3.0.8 (iOS build 46) — 2026-08-19

- Rebased the iOS client on PaperPhoneLite 3.0.8 and aligned its application identity with `com.fm619tech.paperphonelite`.
- Embedded Tor for all onion-service application traffic. Login and registration now start Tor automatically, then obtain and activate a Tor Project Moat WebTunnel bridge when direct bootstrap does not complete in time.
- Corrected native WebView routing so registration and login requests use the embedded Tor SOCKS path instead of failing through the default network stack.
- Removed APNs integration and all remote-push claims. Notifications are local only and require the app to have already received the event while running.
- Updated the app icon and light/dark launch artwork to match the Android PaperPhoneLite client.
- Updated multilingual Tor/WebTunnel status and error copy, privacy disclosures, licensing notes, build instructions, and release documentation.

- iOS 客户端重新基于 PaperPhoneLite 3.0.8 整合，应用标识统一为 `com.fm619tech.paperphonelite`。
- 所有 onion service 业务流量均通过内嵌 Tor。登录和注册页会自动启动 Tor；直连未及时完成时，自动从 Tor Project Moat 获取并启用 WebTunnel 网桥。
- 修正原生 WebView 路由，使注册和登录请求走内嵌 Tor SOCKS 通道，不再错误使用系统默认网络栈而出现 `Load failed`。
- 移除 APNs 集成及所有远程推送表述；通知仅在应用运行且已收到事件后由设备本地生成。
- App 图标及浅色、深色启动画面与 Android PaperPhoneLite 客户端保持一致。
- 更新八种语言的 Tor/WebTunnel 状态和错误提示，以及隐私声明、许可说明、构建步骤和发布文档。

---

## 2.4.7

- Fixed E2EE safety-number mismatches by deriving both views from the same pair of published identity keys; text appearance and its extra password remain independent of the E2EE safety number.
- Fixed one-to-one video calls that could play audio while leaving the remote video black; remote LiveKit tracks now use native track attachment and explicit mobile playback.
- Fixed the call-duration race that could leave an established call at `00:00`.
- Added ordered multi-image sending with a maximum of 20 images per selection and per-image upload progress.
- Added per-account, per-conversation scroll-position memory and a one-tap button to jump to the latest message.
- Updated the application and native platform versions to `2.4.7`.

- 修复 E2EE 安全号码不一致：双方现在基于服务器发布的同一对身份公钥计算；文本外观及其额外密码仍与 E2EE 安全号码相互独立。
- 修复私聊视频通话只有声音、远端画面黑屏的问题；远端 LiveKit 媒体改用原生轨道绑定，并显式兼容移动端播放。
- 修复通话已经接通但计时器停留在 `00:00` 的事件竞态。
- 新增多图片发送：一次最多选择 20 张，保持选择顺序并显示逐张上传进度。
- 新增按账号、按会话保存屏幕滚动位置，以及一键跳到最新消息按钮。
- 应用及原生平台版本统一更新为 `2.4.7`。

---

# Historical entries from README.md

## 2.4.6 更新说明

- 文本外观现已明确定位为原有端对端加密之上的额外保险：消息正文先由共享额外密码加密并转换为所选外观，再进入私聊 E2EE（X25519 / ML-KEM-768）或群聊 Sender Key 加密链路。
- 私聊双方或群内所有成员需要自行约定并设置相同的额外密码；密码不会上传服务器或自动同步。
- 密码不一致时，原有 E2EE 和消息送达仍正常，但接收方只能看到文本外观密文，无法查看原文。
- 该功能不会替代、绕过或降级原有 E2EE；个人信息 > 消息隐私页面的 8 种语言说明已同步更新。

## 2.4.4 更新说明

- 修复额外加密锁定状态下错误显示“设置密码”的问题；现在显示“输入解锁密码”，并同步全部 8 种语言。

- 修复关闭额外文本外观加密时未验证密码的安全问题；现在即使已解锁，也必须重新输入正确的额外密码才能关闭。
- 文本外观现已隐藏协议元数据，发送中的本地缓存不再保留消息原文。
- 额外聊天记录加密已移至个人信息 > 消息隐私，并全局应用于所有聊天。

- 加密发送改为失败即停止，不再因加密或密钥分发错误回退为明文；消息会显示实际采用的 `PQ v2`、`X25519 ↓` 或 `SK vN`。
- 新增可选聊天记录额外密码、8 种文本外观编码，以及应用离开前台 5/15/30/60 分钟后的自动锁定。
- 未解锁或密码错误时仅显示文本外观密文；身份私钥与 Sender Key 继续由 iOS Keychain 保护，并补齐 8 种语言界面。

## 2.4.0 更新说明

- 新增 iOS 系统分享扩展，可从“文件”、照片及其他应用将文件发送给 PaperPhoneLite 联系人。

## 2.3.9 更新说明

- 修复历史单向好友记录导致“已是好友”但联系人列表不可见、无法聊天的问题；再次添加时会自动补齐双向关系并立即刷新好友列表。

## 2.3.8 更新说明

- 修复在相机权限弹窗期间关闭扫码器后，摄像头仍可能保持运行的问题。
- 修复扫码页返回按钮的触控层级，确保 iOS 上可以可靠关闭扫码器。
- 好友搜索结果会标记并禁用已经是好友的用户，避免重复发送好友申请。

## 2.3.7 更新说明

- 修复新安装或保留登录态升级后，本机缺少身份私钥时应用无法启动的问题。
- 启动时会安全恢复或初始化身份密钥，并清理迁移过程中遗留的无效 Keychain 数据。
- 服务端暂时不可用时不再阻塞本地安全状态初始化，恢复联网后可继续完成密钥同步。

---

---

# Historical entries from README_EN.md

## What's New in 2.4.6

- Text appearance is now clearly documented as extra insurance above the existing end-to-end encryption: the shared extra password encrypts and renders the body first, followed by private-chat E2EE (X25519 / ML-KEM-768) or group Sender Key encryption.
- Both private-chat participants, or every group member, must agree on and configure the same extra password; it is never uploaded or synchronized.
- If passwords differ, E2EE and delivery still work, but recipients see only styled ciphertext and cannot read the original body.
- This feature never replaces, bypasses, or downgrades the original E2EE; the Profile > Message privacy explanation is updated in all eight UI languages.

## What's New in 2.4.4

- Fixed the locked extra-encryption dialog so it requests the unlock password instead of asking users to set one, across all eight languages.

- Fixed a security issue that allowed extra text-appearance encryption to be disabled without password verification; the correct extra password must now be re-entered even while unlocked.
- Text appearance now hides protocol metadata and optimistic caches no longer retain original message bodies.
- Extra message-history encryption moved to Profile > Message privacy and applies globally to all chats.

- Encrypted sends now fail closed instead of falling back to plaintext, and each message reports its actual `PQ v2`, `X25519 ↓`, or `SK vN` protocol.
- Added an optional chat-history password, eight presentation codecs, and automatic locking 5/15/30/60 minutes after leaving the foreground.
- Locked or incorrectly unlocked histories show presentation ciphertext only; identity private keys and Sender Keys remain protected by iOS Keychain, with complete UI copy in all eight languages.

## What's New in 2.4.0

- Added an iOS Share Extension for sending files from Files, Photos, and other apps to PaperPhoneLite contacts.

## What's New in 2.3.9

- Fixed legacy one-way friendship records causing an “Already friends” message while the contact remained invisible and unavailable for chat; adding the user again now repairs both directions and refreshes the contact list immediately.

## What's New in 2.3.8

- Fixed the camera potentially remaining active when the scanner is closed during the permission prompt.
- Fixed the scanner back button's touch layering for reliable closing on iOS.
- Existing friends are now identified and disabled in user search results to prevent duplicate requests.

## What's New in 2.3.7

- Fixed an app startup failure on fresh installs or upgrades that retained a session without a local identity key.
- Identity keys are now securely restored or initialized during startup, and invalid Keychain data left by interrupted migrations is removed.
- Temporary server unavailability no longer blocks local secure-state initialization; key synchronization can continue after connectivity is restored.

---
