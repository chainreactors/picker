---
title: EasyLPAC：管理可插拔 eUICC 上 eSIM 的图形化 LPA
url: https://blog.upx8.com/EasyLPAC-eUICC-eSIM-LPA
source: 黑海洋 - AI工具与技术教程｜免费资源与开发实战
date: 2026-12-30
fetch_date: 2026-12-31T08:48:33.341188
---

# EasyLPAC：管理可插拔 eUICC 上 eSIM 的图形化 LPA

[![黑海洋](https://blog.upx8.com/logo.webp)
黑海洋
WIKI](https://blog.upx8.com/)

[首页](https://blog.upx8.com/)
[资源](https://blog.upx8.com/Free)
[安全](https://blog.upx8.com/os_security)
[开发](https://blog.upx8.com/code)
[资讯](https://blog.upx8.com/news)
[关于](/about.html)

在线工具

[极

**极简文本**
*txt.upx8.com*](https://txt.upx8.com/)
[I

**IP查询**
*ip.upx8.com*](https://ip.upx8.com/)
[哈

**哈希计算**
*blog.upx8.com*](https://blog.upx8.com/app/bs64/#hash)
[U

**USTD交易查询**
*18u.in*](https://18u.in)
[三

**三角洲辅助站**
*sjz.upx8.com*](https://sjz.upx8.com/)
[开

**开发者工具箱**
*tools.upx8.com*](https://tools.upx8.com/)
[晴

**晴空图床**
*tp.776161.xyz*](https://tp.776161.xyz/)

[首页](https://blog.upx8.com)
/
[资源](https://blog.upx8.com/Free)
/
EasyLPAC：管理可插拔 eUICC 上 eSIM 的图形化 LPA

# EasyLPAC：管理可插拔 eUICC 上 eSIM 的图形化 LPA

[资源](https://blog.upx8.com/Free)
12-30
·
约 10 分钟
·
黑海洋
·

3,150

EasyLPAC 是 creamlike1024 开发的图形化 LPA（Local Profile Assistant），用于管理可插拔 eUICC 上的 eSIM 配置文件。项目以 Go 编写，MIT 许可，仓库创建于 2024 年 1 月，截至 2026-12-30 有 860 star、97 fork，最新版本 v0.9.4 发布于 2026-12-02。

适用边界需要先说明：程序读取的是通过读卡器或调制解调器接入的可插拔 eUICC（实体 eSIM 卡），手机内置 eSIM 与机身 SIM 卡槽不在支持范围内，Android 版本同样如此。自 0.9.0 起，EasyLPAC 将 lpac 的协议库 libeuicc 静态链接进应用，不再依赖或调用外部 `lpac` 可执行文件；旧版采用 lpac CLI 加 Fyne 界面，保留在 `legacy` 分支，已停止维护。

## 一、核心功能

程序围绕卡内配置文件提供四类操作，入口分布在 eSIMs、Notifications、Card 三个页面：

| 操作 | 说明 |
| --- | --- |
| 查看与切换 | 列出卡内全部配置文件，区分"使用中"与"其他"，显示昵称、ICCID 与开关状态，可启用或停用 |
| 添加 eSIM | 支持激活码（`LPA:1$…`）粘贴或二维码图片识别，也可手填 SM-DP+ 地址、Matching ID、确认码与可选 IMEI |
| 重命名与复制 | 昵称写入卡内存储，可复制 ICCID |
| 删除 | 需先停用；提示明确写明配置文件从卡内永久移除，再次使用需运营商重新提供激活码 |

![eSIMs 页面：顶部为使用中的配置文件，下方列出其余 eSIM，每项带开关与菜单](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/30e9275df8dbe38e5f2b357708668e2f.jpg)

添加流程分为激活码与手动参数两种模式。激活码模式接受粘贴文本、拖入二维码图片，手机上可调用扫码或从相册选图；输入内容不符合 `LPA:1$` 格式时直接提示。下载安装前给出预览确认，安装过程中按阶段显示状态：准备卡、联系服务器、校验服务器、识别卡、确认 eSIM、准备下载、下载、安装、通知运营商。安装完成后配置文件默认处于关闭状态，可在完成页直接开启。失败时显示 SM-DP+ 返回的摘要与错误码。

Card 页面展示 eUICC 的硬件与配置信息：EID（附复制按钮，校验位不通过时按 SGP.29 提示）、剩余空间、RSP 版本、EUM 厂商、SAS 生产地、默认 SM-DP+、Root SM-DS、证书列表，以及可展开、折叠、复制为 JSON 的 EUICCInfo2。证书按 Live CI、Test CI、中国大陆 CI 分类；默认 SM-DP+ 用于添加未填写地址的 eSIM，留空即为清除。

![Card 页面：EID、剩余空间、RSP 版本、EUM 与 SAS 生产地，下方为服务器设置与 EUICCInfo2](https://i0.wp.com/cdn.skyimg.net/up/2026/12/30/7985eef1d398b12382e40d039850f3c7.jpg)

## 二、通知机制

GSMA 规范要求，安装、启用、停用、删除配置文件后需向运营商服务器发送通知。EasyLPAC 默认在每次操作后自动发送并移除已发送的通知。

在设置中关闭 Send notifications 后，通知保留在卡上并集中于 Notifications 页面，可单条或批量执行三种处理：发送、发送并保留、不发送直接删除。README 对此给出明确建议：手工处理通知不符合 GSMA 规范，建议保持自动发送开启。通知发送失败时，条目会留在列表中等待重试。

## 三、设备连接与设置

连接后端分两类：

* 读卡器（PC/SC）：通过 `pcscd` 与 `ccid` 驱动访问 USB 智能卡读卡器，Linux 下以动态链接方式使用系统的 `libpcsclite.so.1`，不随应用打包。
* 调制解调器（AT）：指定串口与波特率，APDU 经 `AT+CCHO` / `AT+CGLA` 或 `AT+CSIM` 传输；可配置切换配置文件后通知模块重新加载、连接前按行发送的初始化 AT 命令、ISD-R AID（默认 GSMA 标准值，可填 32 位十六进制自定义值）。

诊断与兼容选项包括：宣告终端能力、向卡申请更高速率（PPS）、隐蔽标识符（仅显示 EID 与 ICCID 开头，日志与导出同样生效）、记录 APDU 与 HTTP 交互、日志复制与导出。界面支持系统、浅色、深色三种主题，内置 English、日本語、繁體中文三种语言。

Android 版本处于实验状态：通过 OTG 连接 USB CCID 读卡器，不经过 PC/SC，由 go-ccid 直接与读卡器通信，需在系统弹窗中允许 USB 访问；模拟器与内置 eSIM 均不在支持范围，`mygo.json` 标注 `minSdk` 为 26。

## 四、安装包与平台支持

GitHub Release 提供以下 v0.9.4 构件（大小为文件体积，下载量为截至 2026-12-30 的统计）：

| 平台 | 文件 | 大小 | 下载量 |
| --- | --- | --- | --- |
| Windows x64 | `easylpac-0.9.4-windows-amd64.exe` | 16.83 MB | 1703 |
| macOS Intel | `easylpac-0.9.4-amd64.dmg` | 6.07 MB | 126 |
| macOS Apple Silicon | `easylpac-0.9.4-arm64.dmg` | 5.21 MB | 318 |
| Linux x64 | `easylpac-0.9.4-linux-amd64.tar.gz` | 6.92 MB | 92 |
| Linux arm64 | `easylpac-0.9.4-linux-arm64.tar.gz` | 6.30 MB | 24 |
| Android arm64 | `easylpac-0.9.4-android-arm64.apk` | 18.56 MB | 261 |
| Debian / Ubuntu | `easylpac_0.9.4_amd64.deb`、`_arm64.deb` | 6.80 / 6.18 MB | 76 / 12 |
| Fedora / RHEL | `easylpac-0.9.4-1.x86_64.rpm`、`.aarch64.rpm` | 6.80 / 6.18 MB | 80 / 65 |

Release 说明附各文件 SHA-256，并提供 `SHA256SUMS`、`LICENSE-*` 第三方许可文本、`EasyLPAC-source.tar.gz` 完整源码，以及 Arch Linux 的 `PKGBUILD-x86_64`、`PKGBUILD-aarch64`。没有 Windows arm64 构件。Linux 的 `.deb` 依赖 `libpcsclite1` 与 `pcscd`，`.rpm` 依赖 `libpcsclite.so.1` 与 `pcsc-lite`，运行前需启用 `pcscd.socket` 并安装读卡器驱动（多数 USB 读卡器为 `ccid`）。

## 五、从源码构建

桌面端依赖 Go 1.27.3 及以上、zig（作为 C 编译器）、CMake，Linux 另需 pcsc-lite 开发文件：

```
git clone --recursive https://github.com/creamlike1024/EasyLPAC.git
cd EasyLPAC
./scripts/build-app.sh          # 输出在 build/<os>-<arch>/
```

`lpac` 位于 `third_party/lpac` 子模块，克隆时未带 `--recursive` 需先执行 `git submodule update --init`。Linux 构建步骤在 README 中标注为尚未测试。zig 不搜索系统库目录，需要显式传入链接参数：

```
export CGO_LDFLAGS="-L$(pkg-config --variable=libdir libpcsclite) -Wl,--allow-shlib-undefined"
./scripts/build-app.sh
```

各发行版构建依赖：Debian / Ubuntu 为 `libpcsclite-dev pkg-config cmake`，Fedora 为 `pcsc-lite-devel pkgconf-pkg-config cmake`，Arch Linux 为 `pcsclite pkgconf cmake`，openSUSE 为 `pcsc-lite-devel pkg-config cmake`。Arch 用户可将对应架构的 PKGBUILD 与 `.tar.gz`、两个图标文件放在同一目录，执行 `makepkg -si -p PKGBUILD-x86_64`。README 提醒打包者保持 pcsc-lite 动态链接，静态链接的客户端可能使用系统 `pcscd` 拒绝的协议版本。

Android 构建另需 Android SDK（Platform 36、Build-Tools 35.0.0、NDK）与 JDK 17（Gradle 8.14 最高支持 Java 24），执行 `./scripts/build-android.sh`，产物位于 `build/android/`，为 arm64 的 APK 与 AAB。

## 六、许可与第三方组件

| 组件 | 许可 | 说明 |
| --- | --- | --- |
| EasyLPAC | MIT | 主程序 |
| libeuicc（来自 lpac） | LGPL-2.1-only | 静态链接；每个版本随附 `EasyLPAC-source.tar.gz`，含完整源码与构建脚本，可供修改后重新链接 |
| go-ccid | MIT | USB CCID 驱动，Android 侧直接通信使用 |
| eUICC 厂商与 CI 数据 | CC BY-NC-SA 4.0 | 取自 eUICC Manual |

## 七、使用注意

* 仅支持可插拔 eUICC，无法管理手机或模组内部的 eSIM。
* 删除操作不可撤销，须先停用；重新安装需要运营商提供新的激活码。
* 默认开启自动通知，操作后会连接运营商 SM-DP+ 服务器；关闭后需自行处理通知，官方说明这不符 GSMA 规范。
* 开启 APDU 或 HTTP 日志后，日志与导出文件会包含 EID、ICCID 等信息，对外分享前应启用"隐蔽标识符"。
* `master` 分支在 v0.9.4 之后仍有提交，最新一条为 2026-12-07（持久化设置），尚未随正式版发布。README 标注 Linux 构建步骤未经测试。

## 参考

GitHub 仓库：`https://github.com/creamlike1024/EasyLPAC`

发布页：`https://github.com/creamlike1024/EasyLPAC/releases`

lpac（libeuicc 来源）：`https://github.com/estkme-group/lpac`

go-ccid：`https://github.com/creamlike1024/go-ccid`

eUICC Manual：`https://euicc-manual.osmocom.org/`

收藏

分享

报告错误

分享这篇文章

微信扫一扫

在手机上继续阅读

复制

扫码后直接打开这一页

[管理工具](https://blog.upx8.com/tag/%E7%AE%A1%E7%90%86%E5%B7%A5%E5%85%B7/)
[eUICC](https://blog.upx8.com/tag/eUICC/)
[eSIM](https://blog.upx8.com/tag/eSIM/)
[EasyLPAC](https://blog.upx8.com/tag/EasyLPAC/)

[上一篇
OpenBee：把 Claude Code、Codex 变成一支 7×24 的班子，在飞书里给 Bee 派活](https://blog.upx8.com/OpenBee-Claude-Code-Codex-7-24-Bee)
[下一篇
TongStock：用确定性引擎复核 AI 投资规律的本地 A 股决策工具](https://blog.upx8.com/TongStock-AI-A)

## 相关文档

* [Altman开源网站管理工具
  2014-06-05](https://blog.upx8.com/altman%E5%BC%80%E6%BA%90%E7%BD%91%E7%AB%99%E7%AE%A1%E7%90%86%E5%B7%A5%E5%85%B7)
* [香港阿里小号增强版：无需实名，微信小程序接码，支持eSIM和漫游上网
  2025-11-28](https://blog.upx8.com/4911)
* [giffgaff转实体esim教程（手机无Esim功能）
  2024-12-17](https://blog.upx8.com/4787)
* [免费eSIM号码全球流量卡 无实名0月租 注册送4.98+美元：Roamless
  2024-11-07](https://blog.upx8.com/4391)

## 评论与补充0

有问题或想补充的，写在下面 · 选中正文文字再点「报告错误」会自动引用

还没有评论。有疑问、补充，或者发现错字，都可以写在下面。

回复
取消

请勿填写此栏

就事论事，别发广告 · 正常评论
发表评论

本文目录

* [一、核心功能](#%E4%B8%80%E3%80%81%E6%A0%B8%E5%BF%83%E5%8A%9F%E8%83%BD)
* [二、通知机制](#%E4%BA%8C%E3%80%81%E9%80%9A%E7%9F%A5%E6%9C%BA%E5%88%B6)
* [三、设备连接与设置](#%E4%B8%89%E3%80%81%E8%AE%BE%E5%A4%87%E8%BF%9E%E6%8E%A5%E4%B8%8E%E8%AE%BE%E7%BD%AE)
* [四、安装包与平台支持](#%E5%9B%9B%E3%80%81%E5%AE%89%E8%A3%85%E5%8C%85%E4%B8%8E%E5%B9%B3%E5%8F%B0%E6%94%AF%E6%8C%81)
* [五、从源码构建](#%E4%BA%94%E3%80%81%E4%BB%8E%E6%BA%90%E7%A0%81%E6%9E%84%E5%BB%BA)
* [六、许可与第三方组件](#%E5%85%AD%E3%80%81%E8%AE%B8%E5%8F%AF%E4%B8%8E%E7%AC%AC%E4%B8%89%E6%96%B9%E7%BB%84%E4%BB%B6)
* [七、使用注意](#%E4%B8%83%E3%80%81%E4%BD%BF%E7%94%A8%E6%B3%A8%E6%84%8F)
* [参考](#%E5%8F%82%E8%80%83)

[![黑海洋](https://blog.upx8.com/logo.webp)
**黑海洋**
WIKI](https://blog.upx8.com/)

黑海洋专注 AI 智能体、程序开发、开源工具与免费资源分享，提供保姆级部署教程、源码下载、云服务器运维与安全资讯。

分类

[资源](https://blog.upx8.com/Free)
[安全](https://blog.upx8.com/os_security)
[开发](https://blog.upx8.com/code)
[资讯](https://blog.upx8.com/news)

常用

[全部文档](https://blog.upx8.com/all.html)
[RSS 订阅](https://blog.upx8.com/feed/)
[RSS 评论](https://blog.upx8.com/feed/comments/)
[Sitemap](/sitemap.xml)

关于

[关于本站](/about.html)
[友情链接](https://blog.upx8.com/links.html)
...