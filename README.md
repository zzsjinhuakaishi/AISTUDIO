# AISTUDIO · 用手机打开 Google AI Studio

**从手机桌面选 Gemini 模型，一键开始对话，或接着聊电脑上保存在 AI Studio 的记录。** 也可以直达图片、视频、实时语音和用量页面。

AISTUDIO 是独立开发的手机快捷入口。选模型和找工具用手机原生菜单，登录和聊天在 Google 官方网页里完成。普通网页对话无需填写 API 密钥。

| 你的设备 | 下载安装包 | 第一次打开 |
| --- | --- | --- |
| 安卓 8.0 及以上 | [下载 APK](https://github.com/zzsjinhuakaishi/AISTUDIO/raw/refs/heads/main/AISTUDIO-3.0-Android.apk)，手机点开安装 | 直接点「开始对话」，不确定选哪个模型就先用 Helium |
| iPhone · iOS 16 及以上 | [电脑下载 IPA](https://github.com/zzsjinhuakaishi/AISTUDIO/raw/refs/heads/main/AISTUDIO-3.0-iPhone.ipa)，需自行签名 | 首次直达 Helium，点「完成」回到模型菜单 |

**[查看三页手机使用说明（PDF）](./AISTUDIO-Guide.pdf)** · 第 1 页讲怎么用，第 2 页讲 iPhone 安装和续签，第 3 页讲安卓安装。

<a href="https://github.com/zzsjinhuakaishi/AISTUDIO"><img src="./Download-QR.png" width="130" alt="手机扫码打开 AISTUDIO 下载页"></a>

手机扫码即可打开本下载页。安卓可在手机上下载安装，iPhone 需要电脑签名。

## 第一次怎么聊

1. 在 Google 页面登录平时用 AI Studio 的个人账号。手机可能需要重新登录。
2. 发一条消息。想调思考强度，在官网的 Run settings 里找 Thinking level。可选档位以所用模型为准。
3. 想接着聊，iPhone 点「完成」，安卓点关闭或返回键，再点「历史对话」。这里只能找到同一账号在 AI Studio 保存的记录。

**用已有的 Google AI 会员**　登录有相应权益的账号。若已关联付费 API 密钥，要用会员时选网页订阅额度。不同套餐的模型和额度以 Google 页面为准，选择付费 API 或部分工具可能另行计费。[查看 Google 官方说明](https://aistudio.google.com/docs/google-ai-plans)

## iPhone 怎么装

本页提供未签名的 IPA。需要一台电脑、一根数据线和自己的 Apple 账号。只用手机扫码或点开 IPA 无法直接安装，无需安装 Safari 扩展。

以 Windows 为例，按下面四步操作。

1. **在电脑准备工具。** 下载上面的 IPA，保留原文件。在 [Sideloadly 官网](https://sideloadly.io/) 选 Windows。常见的 64 位电脑按官网提示先安装 Web iTunes 64-bit 和 Web iCloud，再安装 Sideloadly。
2. **连接并签名。** 解锁 iPhone，用数据线接入电脑，在手机上点「信任」。把 IPA 拖到 Sideloadly，核对设备，填写自己的 Apple 账号。要自动续签时勾选自动刷新，点 Start，按提示完成验证。
3. **在手机上确认。** 如果提示开发者模式，打开「设置 → 隐私与安全性 → 开发者模式」，按提示重启并确认。若提示开发者未受信任，到「设置 → 通用 → VPN 与设备管理」核对并信任自己的签名账号。
4. **从主屏幕打开。** 用 Google 账号登录 AI Studio。点「完成」可以换模型，或关闭「启动时直接进入对话」。

免费 Apple 账号签名通常 7 天到期。自动续签需要电脑上的 Sideloadly 后台运行，能通过 USB 或同一 Wi-Fi 发现手机。无线续签先在 iTunes 设备「摘要」开启通过 Wi-Fi 同步。过期后用原 Apple 账号和同一应用标识重新签名安装。[续签说明](https://sideloadly.io/faq)

## 安卓怎么装

在手机下载上面的 APK，打开浏览器下载记录，点文件安装。若系统要求授权，仅为本次打开文件的浏览器或文件管理器开启「允许来自此来源的应用」，装好后可关闭。保留系统安全检查。

首次开始对话后，再次冷启动默认直达菜单里选过的模型。要每次先看菜单，关闭「下次启动直接进入对话」。不同浏览器可能会在应用内打开标签页或单独打开网页。

## 使用范围

- 先用手机打开 [Google AI Studio](https://aistudio.google.com/prompts/new_chat)，确认账号、网络和[所在地区](https://aistudio.google.com/docs/available-regions)支持使用。应用不会增加额度或改变模型能力。
- 本机只记录启动偏好。登录和对话交给 Google 与系统浏览器处理，无自建中转服务。此应用由个人独立开发，非 Google 官方产品。
- 3.0 版已在 Android 9 模拟器验证安装、模型选择、跳转和返回。iPhone 包做过结构检查和启动流程模拟，未在真机上签名安装。尚未验证实际账号登录与会员对话。
- [核对两份安装包的 SHA-256 校验值](./SHA256SUMS.txt)
