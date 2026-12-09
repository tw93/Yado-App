# Yado

[English](README.md) · 简体中文 · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Yado** 的官方指南和反馈仓库。Yado 是一款原生 Mac App，既能用 Mac 管好 iPhone，也能让 iPhone 反过来配合 Mac：整理照片、清理重复照片、大视频和不用的 App，整理主屏幕，传文件，在本地留备份，检测数据线功率与 E-Marker 规格、暂缓系统更新，还支持离开时锁定 Mac、用 iPhone 解锁和演示遥控。

Yado 是付费 App，每一份购买都用在后续的开发和更新上，这个仓库放使用指南、问题和反馈，不包含 App 的源代码。

## 获取 Yado

| 系统要求 | 下载 | 使用指南 |
| --- | --- | --- |
| macOS 14 或更新版本，Apple 芯片和 Intel 都可以，手机需要 iPhone | [yado.house](https://yado.house/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) | [帮助](https://yado.house/zh/help?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) |

Yado 由 [Tw93](https://github.com/tw93) 开发和维护，用数据线连，配对过之后在同一个 Wi-Fi 下也能连，不用越狱，也不用登录 Apple 账户。Mac 端核心功能无需在手机上装 App；搭配免费的 [**Yado: iPhone Companion for Mac**](https://apps.apple.com/app/id6835864021) 伴侣 App，还能开启离开时锁定 Mac、用 iPhone 解锁、演示遥控（含 iOS 控制中心按钮和 Siri / 聚焦搜索快捷指令）、传到 iPhone，以及图库内照片清理。

![Yado 在 Mac 上的概览页](https://yado.house/img/shots/overview-zh.webp)

| 页面 | 能做什么 |
| --- | --- |
| 概览 | 电池健康与硬件检测、实时充电瓦数、空间占用分布、数据线速率与 E-Marker 功率（60W/100W/240W 及扩展坞速率）、暂缓系统更新、离开时锁定 Mac（关窗后常驻菜单栏燕子图标）与用 iPhone 解锁；带外框截屏与录屏在菜单栏 **iPhone** 菜单或燕子图标里 |
| 清理 | 重复照片、App 缓存（微信等超过 1 GB 的 App）、大视频、杂视频、拍糊的照片、旧截屏以及收据、停车位这类杂图放在一起看，每一项确认后才从手机上删 |
| 照片 | 按相簿或地点地图浏览、按场景/物体/城市搜索、全屏自动隐藏工具栏沉浸预览、原图或 JPG 导出（默认 `~/Downloads`）与从 Mac 添加照片，相似照片每组留最好的一张 |
| App | 找出几周没打开、商店已下架、一年没更新的 App，勾上就能卸载，主屏幕按分类收进文件夹 |
| 文件 | 通过 USB 或 Wi-Fi 浏览媒体与 App 文档、双向拖拽传文件，并支持「传到 iPhone」直送 iPhone 文件 App 的 Yado 目录 |
| 备份 | 定时备份到 Mac 或外接硬盘，逐条翻看联系人、备忘录和信息，支持带附件导出 HTML / PDF 聊天记录，并可恢复到这台或另一台 iPhone |

### 开始使用

1. 从上面的官网下载 Yado，拖进「应用程序」后打开。
2. 用数据线连上 iPhone，解锁后在手机上点「信任」，之后想用 Wi-Fi 连，在**概览**点开**连接方式**（或菜单栏 **iPhone** 菜单）开启**无线连接**。
3. 每个会改动手机的操作在购买前都能免费用两次，查看、扫描、本地备份、离开时锁定 Mac、用 iPhone 解锁和演示遥控一直免费；买好后可在付款结果页一键点「在 Yado 里激活」，或按 `⇧⌘L`（或在设置 > 通用点「激活 Yado」）粘贴 Dodo Payments 邮件里的授权码。

[博客文章](https://yado.house/zh/blog?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) · [更新日志](https://yado.house/zh/releases?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)

**免费浏览器小工具**：[yado.house/zh/tools](https://yado.house/zh/tools?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)（HEIC 转 JPG、MOV 转 MP4、照片元数据与 EXIF 定位清除、VCF 转 CSV、iCloud 空间计算器）。

**Chrome 扩展**：[Yado 照片透视镜](https://chromewebstore.google.com/detail/yado-photo-lens/ggopopabiabgakhaffjiamjidnkmmidl?hl=zh-CN) 在侧边栏里查看照片 EXIF、去掉 GPS 定位、给 iPhone 截屏套外框，转换 HEIC 和实况照片，[Yado 传到 iPhone](https://chromewebstore.google.com/detail/yado-send-to-iphone/pfejcmeaeencnpjhmchammcggiffnjpn?hl=zh-CN) 把网页、文字或 Wi-Fi 生成本地二维码，iPhone 相机一扫就打开。

### 推荐阅读

- [在 Mac 上管理 iPhone，系统工具和爱思助手怎么选](https://yado.house/zh/blog/manage-iphone-from-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [iMazing 替代品怎么选，Mac 上按要做的事来比](https://yado.house/zh/blog/imazing-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [iPhone 删除重复照片，先用照片 App 合并](https://yado.house/zh/blog/delete-duplicate-photos-iphone?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [在 Mac 上查看 iPhone 备份内容，导出短信和联系人](https://yado.house/zh/blog/view-iphone-backup-on-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [iPhone 照片存到移动硬盘，不占 Mac 空间怎么做](https://yado.house/zh/blog/move-photos-iphone-to-external-drive?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [iPhone 主屏幕怎么整理：按名称排、分文件夹、常用放第一页](https://yado.house/zh/blog/organize-iphone-home-screen?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [带着 iPhone 离开时自动锁定 Mac](https://yado.house/zh/blog/lock-mac-when-walk-away-iphone?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [在 Mac 上检测 USB-C 数据线是不是真 100W/240W，以及为什么扩展坞会拖慢 iPhone](https://yado.house/zh/blog/check-usb-c-cable-wattage-emarker-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [在 Mac 上把 iPhone 的 MOV 视频转成 MP4，无损换壳和转码怎么选](https://yado.house/zh/blog/convert-iphone-mov-to-mp4-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)

## 反馈

- [反馈问题](https://github.com/tw93/Yado-App/issues/new?template=bug.yml)
- [提功能建议](https://github.com/tw93/Yado-App/issues/new?template=feature_request.yml)
- [提问或参与讨论](https://github.com/tw93/Yado-App/discussions)

Issue 和讨论都是公开的，购买、激活和退款的问题发邮件到 [hi@yado.house](mailto:hi@yado.house)，安全问题走[私下反馈渠道](.github/SECURITY.md)。

## 常见问题

### 有公开的 GitHub 仓库，是不是说明 Yado 开源？

不是，这个仓库只放文档和社区反馈，App 的源代码不公开。

### Yado 多少钱？

早鸟 8 折 $15.20 美元（截至 12 月 30 日，原价 $19 买断），支持 2 台 Mac，没有订阅，之后更新都免费；购买 14 天内用付款邮箱写信到 [hi@yado.house](mailto:hi@yado.house) 可以全额退款。

### 删照片会不会删错？

删掉的照片会进 iPhone 的最近删除，30 天内都能在手机上恢复，清理时搬到 Mac 的照片要先核对存下的是完整原图才会从手机上删，重复照片默认每组留下最好的一张。

### 会联网吗，会上传什么？

照片、文件和备份都不离开这台 Mac，联网只用来下载 App 分类表、iOS 版本列表、按需下载可选的本地模型与描述文件清单、当照片地名文字与界面语言不同且离线表未收录时仅凭坐标经 Apple `CLGeocoder` 补全城市名、核对授权和检查更新（无使用统计，也无崩溃报告上传），手机里装了哪些 App 不会上传，详细说明在[隐私说明](https://yado.house/zh/privacy?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)里。

### 授权码在哪，换新 Mac 怎么办？

授权码由 Dodo Payments 发到结账时填的邮箱，可以在收件箱和垃圾邮件里搜 Dodo，还是找不到就用付款邮箱或 Payment ID 写信到 [hi@yado.house](mailto:hi@yado.house)，这些信息不要发到公开 Issue 里。一份授权能用在 2 台 Mac 上，两个名额都占满时，新 Mac 上会列出已激活的两台，解绑其中一台就能在新 Mac 上激活，旧 Mac 不在手边也可以。

### 哪个网站是官方的？

**yado.house** 是 Yado 唯一的官网，官方配套 iOS App 名称为 **Yado: iPhone Companion for Mac**；App Store 上的「Yado: Claude Code & Codex」是另一位开发者的 App，和这里没有关系。
