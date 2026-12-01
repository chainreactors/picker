---
title: 契约锁电子签章系统 HTML 转换任意文件写入与任意用户登录漏洞分析（1.4.12 补丁逆向分析）
url: https://xz.aliyun.com/news/93401
source: 先知安全技术社区
date: 2026-11-30
fetch_date: 2026-12-01T18:15:35.231024
---

# 契约锁电子签章系统 HTML 转换任意文件写入与任意用户登录漏洞分析（1.4.12 补丁逆向分析）

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/ctf)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# 契约锁电子签章系统 HTML 转换任意文件写入与任意用户登录漏洞分析（1.4.12 补丁逆向分析）

[![](/images/default-avatar.png)小\*叔](/users/113029)·2026-11-30 16:34·24 分钟·177·山东·漏洞分析

本文通过逆向契约锁1.4.12安全补丁，分析了QVD-232任意文件写入与QVD-233任意用户登录漏洞的成因及修复逻辑。发现修改上传请求type字段即可绕过旧版补丁校验触发HTML转换，同时揭示了新补丁依赖扩展名判断和分块链路放行等残余风险。

契约锁是一套电子签章及印章管控平台，电子文件具备与纸质文件同等的法律效力，私有化部署在政企内网中极为常见。2026 年 11 月，契约锁发布 1.4.12 安全补丁，同时修复了编号 QVD-232 的“html 转换任意文件写入风险”与编号 QVD-233 的“任意用户登录漏洞”。

本文从 1.4.12 补丁包的逆向分析入手，还原补丁的拦截设计、定位被修复的代码路径，对 QVD-232 的防护做实际绕过验证，并给出 QVD-233 的成因分析与复现路径。

# 一、漏洞简介

契约锁私有化系统在文档上传后会对 HTML 内容做转换（HTML → PDF）。转换环节未对 HTML 中的页面配置属性做约束，攻击者可借由上传的 HTML 控制转换器行为并决定产出文件的落盘位置；同时微信扫码登录链路中，扫码票据接口把客户端可控的 `mobile_imei` 当作账户绑定标识使用，可导致扫码凭证关联到其他账户。

官方通报信息：

| 编号 | 名称 | 影响版本 |
| --- | --- | --- |
| QVD-232 | 【私有云】html 转换任意文件写入风险 | 契约锁电子签章私有化系统 V4.0.x 及以上 |
| QVD-233 | 【私有云】任意用户登录漏洞 | 契约锁电子签章私有化系统 V4.0.x 及以上 |

1.4.12 补丁同时包含历史漏洞拦截逻辑的优化与调整。

# 二、影响版本

契约锁电子签章私有化系统 V4.0.x 及以上版本 && 补丁版本 < 1.4.12

# 三、补丁包分析

## 3.1 补丁包结构

拿到的是私有化补丁包 `private-security-patch.package.tar.gz`，下载地址为<https://www.qiyuesuo.com/more/security/servicepack>，解包后结构如下：

```
./
├── install.bat                         # Windows 安装脚本
├── install.sh                          # Linux 安装脚本
├── INSTALL.pdf                         # 安装说明
├── VERSION.pdf                         # 版本说明
├── private-security-loader-1.0.0.jar   # 35,364 字节，加载器
└── private-security-patch.jar          # 244,768 字节，补丁本体
```

![](https://xzfile.aliyuncs.com/2026/11/19/1414/a3f7f3e5-41b.png)

图1 补丁包解压后的目录结构

补丁版本可以从 `private-security-patch.jar` 里的常量直接读出来，不需要依赖任何说明文档：

```
public interface com.qiyuesuo.security.patch.SecurityPatchVersion {
    public static final String VERSION = "1.4.12";
}
```

![](https://xzfile.aliyuncs.com/2026/11/19/1431/18564790-965.png)

图2 补丁版本常量VERSION=1.4.12

补丁本体的指纹：

```
SHA-256  84F986F7D117F76840598476C21C32588C0A2B287DF96BD58EE8AF6511358C50
大小     244,768 字节
class 数 83
```

## 3.2 补丁的生效机制

补丁不是替换原应用代码，而是以 Spring Boot 组件的形式挂到原应用上。核心是 `com.qiyuesuo.security.patch.qvd` 这一套框架：

* `Qvd12Filter` 继承 `OncePerRequestFilter`，标注 `@QvdFilter`，`getOrder()` 返回 11，属于最早一批过滤器；
* 各类 `*PreventLogic` 实现 `IQvdFilterLogic` 接口，在 `doQvdLogic()` 里先比对请求 URI 是否命中名单、再判断请求方法，命中后才把 `HttpServletRequest` 包一层 `*PreventWrapper` 交给 `filterChain`；
* 拦截点、URL 名单、关键字黑名单全部不硬编码在代码里，而是从加密资源 `security.rsc` 读取。

每个逻辑类初始化时都会打一条注册日志，例如：

```
注册DocumentByChunkHtmlPreventLogic拦截器成功!
注册WechatScanLoginPreventLogic拦截器成功!
```

判断某个补丁是否真正生效，看启动日志里这几行就够了。

## 3.3 security.rsc 的解密

`security.rsc` 是整个补丁的「策略表」，被加密后放在 jar 根目录（72,141 字节，84 行），直接打开是一堆 Base64 密文：

![](https://xzfile.aliyuncs.com/2026/11/19/1433/c8b5fdf0-e85.png)

图3 security.rsc 密文片段

加载逻辑在 `SecurityResourceOperator` 的静态代码块里：用 `JarFile` 读出 entry，逐行 `BufferedReader.readLine()`，每行按 `:` 切一次，`:` 左边是 key，右边按 `,` 切成多个 value，每个分段都送进：

```
com.qiyuesuo.security.encrypt.RSAUtils.decryptByDefaultPrivateKey(String)
```

key 和 value 都被加密，说明只要拿到默认私钥就能完整还原。该私钥**不在补丁包里**，它由服务端原应用的 `com.qiyuesuo.security.encrypt.RSAUtils` 持有；做补丁静态分析时，从本地部署的服务端应用包中取出即可，本节所述分析全部在离线环境中完成。

解密后的明文结构是标准的 `key = v1 , v2 , ...`，其中还带有 `${preUrl}` 占位符，运行期由 `QiyuesuoURIStringUtils` 替换成 `api`（或配置项 `qiyuesuo.preurl.string` 的值）。

密文块是 1024 位 RSA 单块，按 `RSA/ECB/PKCS1Padding` 写个脚本还原：

```
def decrypt(private_key, cipher_b64):
    """单块 RSA 解密：1024 位密钥，密文 128 字节，Base64 后 172 字符"""
    cipher_bytes = base64.b64decode(cipher_b64.strip())
    plain = private_key.decrypt(cipher_bytes, padding.PKCS1v15())
    return plain.decode("utf-8")

for index, line in enumerate(lines, 1):
    key_b64, _, value_part = line.partition(":")
    key = decrypt(private_key, key_b64)

    cipher_parts = [p for p in value_part.split(",") if p.strip()]
    values = " , ".join(decrypt(private_key, p) for p in cipher_parts)

    plain_lines.append("%s = %s" % (key, values))
    print("[%02d] %-58s %d item(s)" % (index, key, len(cipher_parts)))
```

![](https://xzfile.aliyuncs.com/2026/11/19/1515/04ee5f55-bda.png)

图4 解密脚本执行结果

84 行全部解密成功。与会话安全、上传、登录相关的关键项节选如下：

| Key | 值（节选） | 含义 |
| --- | --- | --- |
| `DocumentByHtmlFilePreventLogic.URL_LIST` | `/v2/document/createbyfile`、`/document/createsponsorfile`、`/document/addbyfile`、`/document/addsponsorfile`、`/seal/apply/uploadfile`、`/document/createbyfiles` | HTML 文件上传类接口 |
| `DocumentByChunkHtmlPreventLogic.URL` | `/document/createbychunk` | 分块合并创建文档接口 |
| `DocumentFileCombinedPreventLogic.URL_LIST` | `/document/createbyfile`、`/file/uploader/chunk` | 统一文件创建入口 |
| `DocumentFileCombinedPreventLogic.URL_LOGIN_LIST` | `/document/createbyfile` | 需登录态校验的接口 |
| `DocumentByHtmlFilePreventWrapper.SENSITIVES_SELECTOR` | `data-html-page-style`、`data-html-page-config` | 转换器页面配置属性 |
| `DocumentByHtmlFilePreventWrapper.SAFE_STYLE_PATTERN` | `^--(orientation|margin-top|margin-bottom|margin-left|margin-right|header-center|footer-center|page-number-start)$` | 允许的转换器选项名 |
| `WechatScanLoginPreventLogic.URI1` | `/wechat/qrcode/login` | 微信二维码登录 |
| `WechatScanLoginPreventLogic.URI2` | `/app/scan/getScanTokenId.htm` | 扫码票据获取 |
| `WechatScanLoginPreventLogic.PARAM_NAME` | `mobile_imei` | 扫码票据接口参数 |
| `WechatScanLoginPreventLogic.PARAM_NAME2` | `WEIXINPA` | 微信绑定类型标识 |

# 四、QVD-232 漏洞原理分析

## 4.1 补丁拦在哪

与 HTML 上传相关的拦截一共三处，对应三条不同的上传路径：

| 接口 | 逻辑类 | 包装类 | 判定依据 |
| --- | --- | --- | --- |
| `/document/createbyfile` | `DocumentFileCombinedPreventLogic` | `DocumentFileCombinedPreventWrapper` → `PdfverifierPreventWrapper` → `DocumentByHtmlFilePreventWrapper` | 登录态 + 文件名扩展名 + HTML 内容 |
| `/document/createbychunk` | `DocumentByChunkHtmlPreventLogic` | `DocumentByChunkHtmlPreventWrapper` | `chunkFileId` 查出的文件 filename/type + HTML 内容 |
| `/file/uploader/merge` | `OfdUploaderPreventLogic` | `OfdUploaderPreventWrapper` | JSON 请求体里的 `type` 字段 |

![](https://xzfile.aliyuncs.com/2026/11/29/2314/ed0f0a1c-924.png)![](https://xzfile.aliyuncs.com/2026/11/29/2314/a2640466-a88.png)

图5 拦截逻辑类的注册与调用链

## 4.2 createbyfile 链路

`DocumentFileCombinedPreventLogic` 先做准入判断：只处理 POST，只处理 URL 名单内的请求；对 `/document/createbyfile` 额外要求登录态——要么 `sessionManager.load(request)` 拿到 `AuthenticatedToken`，要么走 Open 平台 `openUserAuthFilter.getToken()` 拿到嵌入式 token 且 `isInvalid()` 为假，两者都不满足直接 403。

过了准入，请求被三层包装：

```
new DocumentFileCombinedPreventWrapper(
    new DocumentByHtmlFilePreventWrapper(
        PdfverifierPreventLogic.supportedVersions()
            ? new PdfverifierPreventWrapper(request, true) : request))
```

最外层的 `getParts()` 遍历原始 `Part`，逐个交给内层 `DocumentByHtmlFilePreventWrapper.isAllowedPart()` 判定，返回 false 的 part 被直接丢弃，业务代码 `getParts()` 拿到的就是空集合——文件根本没进业务。

`isAllowedPart()` 的第一步决定了后面所有校验是否执行：

```
private boolean isHtmlFile(String filename) {
    String extension = FileUtils.getExtName(filename);
    return "html".equalsIgnoreCase(extension)
        || "htm".equalsIgnoreCase(extension)
        || "xhtml".equalsIgnoreCase(extension);
}
```

只有扩展名是 `html` / `htm` / `xhtml` 的文件，才会进入内容校验；其它扩展名直接 `return true` 放行。

![](https://xzfile.aliyuncs.com/2026/11/29/2336/7dd0377c-b62.png)![](https://xzfile.aliyuncs.com/2026/11/29/2343/c8ea8f59-eec.png)

图6 isAllowedPart中的扩展名判断

> 多字节文件名还会先过一遍 MIME 解码（`=?utf-8?B?...?=` 形式走 `MimeUtility.decodeText`），避免用编码后的文件名绕过扩展名判断。

## 4.3 HTML 内容的四道校验

对判定为 HTML 的文件，依次做四项检查：

1. **编码校验** `decodeHtml(byte[])`：按 BOM 识别 UTF-32BE/LE、UTF-16BE/LE，无 BOM 时按 UTF-8 解析，且字节流中只要出现 `0x00` 直接判失败（防 UTF-16 无 BOM 混淆）。
2. **黑名单校验** `findUnsafeFeature(String)`：用 jsoup 解析后遍历全部元素，命中即返回特征名。拦截范围包括 `script`/`iframe`/`frame`/`frameset`/`object`/`embed`/`applet`/`noscript`/`svg`/`math` 等标签，所有 `on*` 事件属性（含带命名空间的 `xlink:on*`），`javascript:` / `vbscript:` / `data:text/html` / `data:image/svg+xml` 等协议与 data 类型，`meta refresh`、`meta charset=utf-7`、`<link rel=import>`，以及 CSS 中的 `expression(`、`-moz-binding:`（先剥 `/* */` 注释、再还原 `\XX` 转义，所以注释拆分与 CSS 转义均绕不过去）。
3. **白名单校验** `WebKitHtmlAllowlistHelper.findViolation(String)`：标签、属性、属性值三层白名单。标签只放行排版类（`div`/`table`/`p`/`span`/`img`/`style` 等约 70 个），属性走全局属性 + `dat...