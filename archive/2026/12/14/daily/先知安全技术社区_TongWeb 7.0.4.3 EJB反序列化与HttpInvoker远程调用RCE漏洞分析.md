---
title: TongWeb 7.0.4.3 EJB反序列化与HttpInvoker远程调用RCE漏洞分析
url: https://xz.aliyun.com/news/93674
source: 先知安全技术社区
date: 2026-12-14
fetch_date: 2026-12-15T21:02:58.740599
---

# TongWeb 7.0.4.3 EJB反序列化与HttpInvoker远程调用RCE漏洞分析

[先知社区](/)[文章](/news)[视频](/course)[众测](/vuln)[赛事](/agent)[技能](/skills)[墨白](/mobai)[活动](/events)[名人堂](/hof)[积分商城](/points-mall)

[写文章](/write)

点赞

收藏

打赏

复制链接

有用收藏打赏分享

# TongWeb 7.0.4.3 EJB反序列化与HttpInvoker远程调用RCE漏洞分析

[![](https://xzfile.aliyuncs.com/2026/11/13/1708/9915eff2-645.png)idiot9](/users/165579)·2026-12-14 15:20·29 分钟·115·北京·漏洞分析

本文分析TongWeb 7.0.4.3的EJB反序列化与HttpInvoker RCE漏洞，利用修改包名的xbean-naming链绕过黑名单，并通过未鉴权MBean篡改日志配置写入JSP获取Shell。

没有特殊说明的话，默认在7.0.4.3版本下复现。

# 前言

前段时间整理了tomcat的历史漏洞，准备趁热打铁，把其他web中间件也看一遍，比较一下有哪些异同。

关于环境搭建，网上可以找到docker镜像：<https://hub.docker.com/r/xuwenkeke/tongweb>

新一点的版本在其他论坛里也能找到，可以让AI帮忙全网搜索，说不定会有意外惊喜。

搭建和许可证的问题也交给AI就行。

# 端口分析

分析一个应用的攻击面时，先检查它有哪些端口：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152452-745331f7-f78f-1.png)

这里我使用脚本根据PID让系统列出了这个进程及其子进程持有的套接字，可以看到一共有7个端口。

```
Protocol LocalAddress                                   LocalPort       PID  Service
TCP      0.0.0.0                                            47117       184  JDWP
TCP      ::                                                 34969       184  Unknown
TCP      ::                                                  9060       184  HTTP
TCP      ::                                                  7200       184  Unknown
TCP      ::                                                  8088       184  HTTP
TCP      127.0.0.1                                           8005       184  Unknown
TCP      ::                                                  5100       184  HTTP
```

47117是我开的远程调试端口。

34969是JMX over RMI通信端口，由JVM在启动时动态分配。

9060是系统Web应用的端口：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152453-74ab6810-f78f-1.png)

7200是RMI注册表端口：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152453-74ea7816-f78f-1.png)

8088是普通Web应用端口：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152454-7522e4a5-f78f-1.png)

8005是停机控制端口。

5100是EJB端口：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152454-755f33c8-f78f-1.png)

这里有价值的端口是9060，8088，5100，7200。25年的EJB反序列化就在8088和5100，其他历史漏洞基本都在系统Web应用端口。

# 鉴权简析

tongweb自带3个系统应用，两个SpringMVC，一个Servlet。

这里以console为例分析。

鉴权主要有三层：

* RealmBase角色授权：判断你是哪个角色，这是容器层的统一校验
* AuthorityFilter URL鉴权：判断你这个角色有哪些Permissions
* 业务层鉴权，代表类有SecurityController

这里介绍前两层。

先来个极速版的。

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152455-75a3014b-f78f-1.png)

如上图web.xml对web资源进行了安全约束配置，其中/service和/dwr都没有指定auth-constraint，从Servlet容器的安全约束来看，这些资源没有配置角色授权限制，因此不会受到该约束的登录认证要求；[在com.tongweb.tw](http://%E5%9C%A8com.tongweb.tw).AuthorityFilter#doFilter中，也没有对此进行鉴权。/service是后续很多漏洞的入口。

现在开始具体分析。

总体来说，容器层先认证，认证后用户信息存放在Principal，再根据Realm安全域基于RBAC判断用户是否对资源有访问权限；进入应用层后，AuthorityFilter#doFilter再判断principal.role拥有的权限是否包含本次访问所需的权限。

主流程在com.tongweb.catalina.authenticator.AuthenticatorBase#invoke：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152455-75ec8b29-f78f-1.png)

doAuthenticate负责认证，认证结束后将用户身份保存在Principal中。

doAuthenticate实际调用子类，这里是FormAuthenticator，因为web.xml中的login-config告诉容器怎么进行认证：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152456-762db72d-f78f-1.png)

这里的认证方式为FORM表单，对应FormAuthenticator。

认证完毕后进行权限判断。举个例子，认证完的principal中的role为user，访问的资源被user和admin拥有，{user}是{user, admin}的子集，所以有权限访问这个资源。

资源被哪些角色拥有写在web.xml中：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152456-766ed82d-f78f-1.png)

以上就是容器层鉴权介绍。

注意到，web.xml中的三个角色同级，都能进入到控制台，但每个角色拥有的权限不一样，[这里的权限分配在com.tongweb.tw](http://%E8%BF%99%E9%87%8C%E7%9A%84%E6%9D%83%E9%99%90%E5%88%86%E9%85%8D%E5%9C%A8com.tongweb.tw).AuthorityFilter中实现：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152456-76afa52b-f78f-1.png)

具体判断在：[com.tongweb.tw](http://com.tongweb.tw).PermissionController#hasAuthorityUrl

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152457-76f66dfe-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152457-773a7573-f78f-1.png)

举个例子帮助理解。

访问/test，会遍历urlsMap检查有没有哪个键值对的value是/test，有的话，取出键作为options。假设这里的键值对是：testPermission=/test。

存在options时，进入checkRoles。这里取出principal里的role，并获取role对应的权限。只要role的权限里有testPermission，那就返回true。

role拥有的权限通过配置文件设置：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152458-77784edd-f78f-1.png)

permission和path的键值对在applications\console\WEB-INF\classes\security\[twoptions.properties](http://twoptions.properties)：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152458-77b35243-f78f-1.png)

由于/service没有对于的permission，所以options保持null，直接放行。

其他应用的鉴权逻辑也差不多，不展开了。

# EJB反序列化

网上很多文章都分析过这个漏洞，但一般都是直接进行分析，或者从官方通告反推，这里我尝试从挖掘的角度去重新发现一遍这个漏洞。

前面分析过，开放的端口主要有9060（系统Web应用端口），8088（普通Web应用端口）。

9060对应的监听器是system-http-listener：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152459-77fa0d49-f78f-1.png)

这个监听器绑定的HOST虚拟主机名是admin。tongweb的Context Web应用需要指定具体虚拟主机：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152459-783ee9f2-f78f-1.png)

还有一个监听器是tong-http-listener，监听8088端口，默认的虚拟主机是server：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152459-787b864f-f78f-1.png)

server在配置文件中没有默认的Context应用。

一般在这里就觉得8088没法打了，因为是用来部署业务应用的。但实际上，Context应用不一定直接写在配置文件中，也有可能在代码中动态注册，这里的server主机就是这种情况，EJB反序列化由这里发现。

tongweb启动时会调用com.tongweb.catalina.startup.ThanosCatalina#start，里面会调用一个loadRemoteEjbServerApp：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152500-78b77646-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152500-78fe910b-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152501-79390a05-f78f-1.png)

这里先检测有没有虚拟主机名为server，名为ejbserver的Web应用，若没有的话，则向server这个虚拟主机里addChild，即注册一个Context Web应用，跟进看看TomEERemoteWebapp：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152501-797dae81-f78f-1.png)

这里设置context为/ejbserver，并注册了一个servlet，mapping是/ejb，对应的类为ServerServlet。因此，访问/ejbserver/ejb时，会请求到com.tongweb.tongejb.server.httpd.ServerServlet：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152502-79c94ac7-f78f-1.png)

请求体的输入数据保存到inputstream中，跟进service：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152502-7a0dbaef-f78f-1.png)

最终来到com.tongweb.tongejb.server.ejbd.EjbDaemon#service([java.io](http://java.io).InputStream, [java.io](http://java.io).OutputStream)：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152503-7a5b24ef-f78f-1.png)

先调用com.tongweb.tongejb.client.ProtocolMetaData#readExternal：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152503-7a9e5686-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152503-7adbc54a-f78f-1.png)

这里的init会读取输入流的前8个字节，然后做正则匹配，确认输入流是否符合自定义协议。正则模式为：

```
^OEJP/[0-9]\.[0-9]$
```

所以OEJP/0.0这种就行。

然后进入com.tongweb.tongejb.client.ServerMetaData#readExternal：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152504-7b1988e5-f78f-1.png)

这里读一个字节作为version后，就是喜闻乐见的readObject原生反序列化了。

除了上面的这个反序列化点，后续还有反序列化点。

从输入流中读取一个字节作为requestType，然后判断是否进入if：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152504-7b64899b-f78f-1.png)

前两个if都不能进，没有readObject，会直接返回。

下面会再次读取一个字节，我们希望字节对应EJB\_REQUEST的值，也就是0，进入processEjbRequest，最终来到com.tongweb.tongejb.server.ejbd.EjbRequestHandler#processRequest：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152505-7ba707b4-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152505-7be97a6b-f78f-1.png)

这里最终也会到达readObject，是另一个反序列化点。

知道了反序列化点后，接下来就是构造链子。请求体里的输入流经过EjbObjectInputStream包装，因此有黑名单机制：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152506-7c2471e8-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152506-7c5f4293-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152506-7cb08d7b-f78f-1.png)

不过系统属性里默认无黑名单和白名单：

![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152507-7cef27d7-f78f-1.png)![](https://xzfile.aliyuncs.com/media/upload/picture/20261214152507-7d2d316f-f78f-1.png)

所以这里的黑名单只有：

```
org.codehaus.groovy.runtime.,
com.tongweb.commons.collections.functors.,
com.tongweb.xalan,...