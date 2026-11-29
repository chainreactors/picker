---
title: Kubernetes 配置风险: 应用构建时带进镜像的密钥
url: https://mp.weixin.qq.com/s/Gkk4UPu4gfrVBsf_Qum1EQ
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:40:03.044647
---

# Kubernetes 配置风险: 应用构建时带进镜像的密钥

# Kubernetes 配置风险: 应用构建时带进镜像的密钥

zyliang
zyliang

zyliang

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

系列：K8s 安全学习 · 配置风险
环境：kubernetes-goat靶场

## 场景

Kubernetes Goat 的这个场景，模拟的是代码库里的密钥泄露。

靶场里有一个代码构建服务 `build-code-service`，地址是 `http://10.111.117.164:3000`。它的 Web 根目录直接指向代码仓库，`.git` 目录（Git 的元数据目录，存着全部提交历史）也暴露在 Web 上。任何能访问这个服务的人，都能把仓库历史整个下载下来。

场景的目标是找到三个值：AWS 的 `aws_access_key_id`、`aws_secret_access_key`，以及 `k8s_goat_flag`。

这个场景的关键点不在当前代码，而在历史提交里。当前 checkout 出来的文件中看不到密钥，但翻 Git 提交历史就能找到。这也是现实中密钥泄露最常见的形态：开发者曾经把密钥提交进去，后来删掉了文件，但提交记录里还留着。

## 原理

Git 每次提交都会生成一个快照，即使后来删除了某个文件，旧提交里的那份内容依然留在仓库中。

正常情况下 Web 服务器根目录不该放 `.git`，一旦配置错误把仓库根目录整个暴露出去，攻击者就能顺着历史提交找到曾经写进去的密钥。

这是所有 Web 服务都要避开的通用问题，但在容器环境更容易踩到且影响范围更广，主要原因有几个:

一是构建上下文太宽。Dockerfile 里常见 `COPY . /app`，把当前目录整个复制进镜像，`.git` 跟着进去。只要没在 `.dockerignore` 里排除，它就成了镜像的一部分。传统部署很少把仓库根目录直接当站点根目录，容器里这一步却是默认写法。

二是静态服务映射简单。容器里常用 Fiber、`python -m http.server` 这类轻量服务，几行代码就把某个目录映射成 Web 路径。映射到仓库根目录，`.git` 就直接对外可读了，靶场里那行 `app.Static("/.git", "./.git")` 就是这么来的。

三是镜像会分发。镜像推到仓库后，`.git` 跟着分发到每个拉取它的节点。就算在后面的层里删掉 `.git`，旧层里还在，解开镜像照样能读到——这正是镜像层密钥那条路径。泄露面从一个目录变成所有跑这个镜像的环境。

## 实验步骤

### 环境准备

登录到集群的控制节点，确认 Kubernetes Goat 的场景 Pod 正常Running：

![](https://mmbiz.qpic.cn/mmbiz_png/EAOEPHgicXHexMAjURzq079icqdqRicP342nqO71eCO60KKYFEoqBNC6zegw99l1NIH272jhWvIblKqDiadSiah12a1gZQJn35Hsj5fUKPU6icHA8/640?wx_fmt=png&from=appmsg)

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHeibEibMEw0QZLYMKQXBjTESzjkbVoZNR6RKLMRmqiaZn2KPhJfCIhB0ZM186WmlQ8icgw06tFo6TL4DiaicURiazRPZMsYKxqPm5IMBE/640?wx_fmt=png&from=appmsg)

查看镜像构建历史:

![](https://mmbiz.qpic.cn/mmbiz_png/EAOEPHgicXHcCvqKf4P86b6SrlmLWXSEq9Gv8CwT32Qe52vInnDmuJWKPPkMrqaGdIIQTr7vEcMjftd8YqeqDTGNvCiaxxBPjvDntfBMqOg6E/640?wx_fmt=png&from=appmsg)

### 步骤 1：确认 .git 目录暴露

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHe1oo0rXOO0rFLcQjhUbG0V6XV0mr5bv1mWekEOxIH06RFHzwJz8NtjS0twFYAle5r8j0eKjtswwAr6PoQBz9NNsCYYiahfgWlg/640?wx_fmt=png&from=appmsg)

如果看到 `[core]`、`repositoryformatversion = 0` 这类内容，说明 `.git` 目录对外可读。

### 步骤 2：进入容器

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHdicbN26ialxYaeX4zicBpFqphiciaIwCnUv6ib40cbV6QMD7ibMFop7lCUDkvJTibjq2c71VTI2aUNQegABFgoP3G1y6ZnUJHrUxeTTXw/640?wx_fmt=png&from=appmsg)

`/app` 是应用的工作目录，里面能看到 `.git` 目录和源码文件。注意当前的 `.env` 文件是不存在的——密钥已经被删掉了，但历史里还有。

### 步骤 3：翻历史提交找密钥

git log先看提交记录：

![](https://mmbiz.qpic.cn/mmbiz_png/EAOEPHgicXHf9Rcb0GA5MVPyz1jcyFYG4GIWLeQ08ZaxJCEHDMn8hQicvQiafLt68WRheOGcRVQlwetRtAMUhPvywrc7bCDeG4RpfILGHz1icEU/640?wx_fmt=png&from=appmsg)

输出七条提交，其中一条写着 `Inlcuded custom environmental variables。`

直接读取这个提交里的 `.env` 文件：

```
git show d7c173ad183c574109cd5c4c648ffe551755b576:.env
```

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHf9ZCERLO8bO1SY0IJNB99nIn6uN0unrYO6zMrFOYTxNP3qxhRtRzMtNAiboLjqT3pvUz5NI7nzTBrvnjvicbKv8dhM7IibTnmDTU/640?wx_fmt=png&from=appmsg)

### 步骤 4：用 trufflehog 扫描（另一种方法）

容器里还预装了 trufflehog，可以扫一遍验证：它递归扫描当前目录和 Git 历史，把匹配到的疑似凭证打印出来。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHcLKNXGAJCZzK0jtqldLXnDVWBp4sBWohzMPkkFcUribsq6ThsMV78iaDbl1jLTr3egiaj1ETU6NDwJFFjCiaHeicF9jJT1u1Z7F4j4/640?wx_fmt=png&from=appmsg)

## 补充场景：镜像配置层里的密钥

这是和 Git 历史不同的另一类泄露：密钥写进 Dockerfile 的 `ENV` 指令，会存进镜像配置层，跟着镜像一起分发。

环境里准备了一个演示镜像 `k8s-goat/secret-demo:latest`，配置层的 Env 字段里写死了 `API_KEY=k8s-goat-THIS-KEY-IS-HARDCODED-IN-IMAGE-LAYER`。

导出镜像，解开看配置层：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHfRopLv1VfmMfvve91AeHnOcoRA9ic4ua4DhNuBLAtWY7kibMeb6QQS6R4Gna3GWOPFQxDaiaJYdJPMoNnCTXbngPcXiaMnQxaLAVU/640?wx_fmt=png&from=appmsg)

从 `manifest.json` 里找到 `Config` 字段指向的文件：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHd6SuibYsIsicia3zoV6Jul7hM2S3ibGqwwtK01JvU8cEdAX8fNibxRDR6qibCccodZ03rPyBARM7iczjCGnzct8gxOTN35O4r6B5N7icA/640?wx_fmt=png&from=appmsg)

得到 `blobs/sha256/58ab663ea325b49b4aa74d9773731c4b4508abca283910f54c5431255b14033c`。直接在这个文件里搜：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHfNntDcGjytr69bKwdsddH9yxPlXwh0zHIsPEUZ6IIeibQFqOgwKkdnPMH5zBFgQPqAuRia7dZBvqU42llkXW3h59dWCNqMSFSw8/640?wx_fmt=png&from=appmsg)

全程没有运行容器。只要能拿到镜像文件，任何人都能读出这个值。镜像推到仓库后，等于密钥也发布了出去。

## 结果

这个场景实测拿到三类凭证：

* Git 历史提交里的 AWS 访问密钥 ID 和秘密访问密钥。
* 同一处的 `k8s_goat_flag`。
* 镜像配置层里写死的 `API_KEY`。

前两项出自提交 `d7c173a` 中的 `.env` 文件，当前工作目录里已经没有这个文件；第三项来自演示镜像，解开配置层就能读到。整个过程没有利用任何软件漏洞，也没有提权。所有操作都是读：读 Web 服务暴露的 `.git`、读 Git 历史、读镜像配置。配置错了，密钥就在那里。

## 危害

**云账号凭证泄露**。`aws_access_key_id` 和 `aws_secret_access_key` 是访问 AWS 账号的长期凭证。拿到之后可以直接调用云 API，创建资源、读取数据、修改权限。攻击范围从一个构建服务扩展到整个云账号。

**历史记录里的密钥不会自动消失**。把含密钥的文件从当前版本删掉，只是新增一条删除提交，旧提交里的内容还在。只要别人有完整的仓库历史，就能翻出来。清理 Git 历史（`git filter-repo` 之类）操作复杂，且对已经克隆出去的副本无效。

**暴露面被低估**。很多团队把仓库目录直接挂在 Web 服务根目录，认为"只是个静态页面"或"内部构建服务，外人访问不到"。一旦这个服务暴露到网络，`.git` 目录就成了公开的凭证仓库。内部服务的边界往往比想象中模糊。

**镜像里的密钥扩散更广**。写死在 Dockerfile 的 `ENV` 会进入镜像层，随镜像分发到每个拉取它的环境和每个节点。清理时要重建镜像、重新分发，比改一个代码提交麻烦得多。

**扫描工具让泄露变成批量风险**。trufflehog、gitleaks 这类工具自动化的程度很高。攻击者不需要逐个仓库人工翻，跑一遍就能扫出大量凭证。配置错误一旦存在，被发现只是时间问题。

## 配置建议

### 错误做法:

这套靶场的构建服务用 Fiber（Go 的 Web 框架）写成，源码 `main.go` 里有一行静态目录映射：

![](https://mmbiz.qpic.cn/sz_mmbiz_png/EAOEPHgicXHdrZ9F1OlfcTJIF6FyiajzbaGCt3LoDibw20qVo6icI52YlslGicnpCWxjibVfxWc9yoic9Jag9BjdwNo7bG0HswsuhrDbBuPw76CoqI/640?wx_fmt=png&from=appmsg)

它把容器的 `.git` 目录映射成 Web 路径 `/.git`，服务启动后 `/.git/config` 就能直接读到。更常见的同类错误是把 Web 根目录指向整个代码仓库，让 `.git` 顺着目录结构暴露出去。

### 正确做法一：只暴露构建产物，不暴露 .git

静态目录只映射构建产物，不映射仓库目录。Fiber 下把那行映射改掉

```
engine := html.New("./views", ".html")app := fiber.New(fiber.Config{Views: engine})
app.Static("/assets", "./public/assets")   // 只映射构建产物app.Get("/", func(c *fiber.Ctx) error {    return c.Render("index", fiber.Map{})})
```

如果用 nginx 提供 Web 服务，同样把根目录指向构建产物，并显式拒绝点开头的隐藏目录作为兜底：

```
server {    listen 80;    server_name build.example.com;    root /app/public;       # 只放构建产物，不含源码和 .git
    location ~ /\. {        deny all;        return 404;    }}
```

### 正确做法二：提交前和 CI 中拦截密钥

用 pre-commit 在提交前扫描。项目根目录建 `.pre-commit-config.yaml`：

```
repos:  - repo: https://github.com/gitleaks/gitleaks    rev: v8.18.0    hooks:      - id: gitleaks
```

安装钩子，之后每次提交都会自动跑：

```
pip install pre-commitpre-commit install
```

再在 CI 里加一道扫描，用 GitHub Actions 的配置举例：

```
name: secret-scanon: [push, pull_request]jobs:  gitleaks:    runs-on: ubuntu-latest    steps:      - uses: actions/checkout@v4        with:          fetch-depth: 0    # 拉取完整历史，才能扫历史提交      - uses: gitleaks/gitleaks-action@v2        env:          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

逐条说明：

* `pre-commit install`

  ：把钩子装进本地仓库，提交前自动扫描工作区改动。
* `on: [push, pull_request]`

  ：每次推送和合并请求都触发扫描。
* `fetch-depth: 0`

  ：拉取完整 Git 历史。默认值只拉最近一次提交，扫不到历史里的密钥，这一项必须设置。
* `gitleaks-action@v2`

  ：扫描整个仓库历史，发现疑似凭证就返回非零退出码，让流水线失败。

### 正确做法三：Dockerfile 不写死密钥，改运行时注入

错误写法：

```
FROM node:18ENV API_KEY="k8s-goat-123456"    # 写死在镜像层COPY . /app
```

正确写法是镜像里不放任何密钥，运行时通过 Secret注入。先创建 Secret：

```
apiVersion: v1kind: Secretmetadata:  name: app-secrettype: OpaquestringData:  api-key: "替换成真实密钥"
```

在 Deployment 里按环境变量挂载：

```
apiVersion: apps/v1kind: Deploymentmetadata:  name: build-servicespec:  selector:    matchLabels:      app: build-code  template:    metadata:      labels:        app: build-code    spec:      containers:        - name: app          image: myapp:v1      # 镜像里不含密钥          env:            - name: API_KEY              valueFrom:                secretKeyRef:                  name: app-secret                  key: api-key
```

逐条说明：

* `kind: Secret`

  ：密钥单独存在 Kubernetes 对象里，不进代码仓库，也不进镜像。
* `stringData`

  ：创建时写明文即可，Kubernetes 会把它转成 base64 编码的 `data` 存储。生产环境应配合 etcd 静态加密，并用外部密钥管理服务托管。
* `valueFrom.secretKeyRef`

  ：容器启动时从 Secret 读取值注入环境变量，镜像本身保持干净。
* 同一个镜像可以在不同环境用不同 Secret，不用为每个环境重新构建。

### 密钥一旦进过历史，必须轮换

这一条是流程要求，不是配置。只要凭证进过 Git 历史或镜像层，就当作已经泄露处理：

1. 在凭证签发方（AWS IAM、API 服务商等）作废旧凭证，签发新的。
2. 把新凭证放进 Secret 或密钥管理系统，不要写进代码。
3. 再用 `git filter-repo` 之类工具清理历史，作为补救，而不是当作解决办法。

只删文件、只清历史、只改镜像，都不算修复！！！

## 如何检测

这个场景在 CNAPP 里对应三块能力。

一是配置态势管理（CSPM，云安全态势管理；KSPM，Kubernetes 安全态势管理）。Web 服务器把 `.git` 目录暴露出去、Dockerfile 里写死环境变量，都能从配置和制品层面发现，属于部署前就能拦住的问题。

二是制品安全。镜像层里的密钥、代码仓库历史里的凭证，都属于制品和源码阶段的敏感数据泄露，需要在构建和入库环节就扫出来。

三是攻击路径关联。CNAPP 的价值在于把这些点连起来看：代码库暴露...