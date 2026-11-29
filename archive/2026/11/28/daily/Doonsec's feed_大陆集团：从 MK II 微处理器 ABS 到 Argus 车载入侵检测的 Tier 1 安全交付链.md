---
title: 大陆集团：从 MK II 微处理器 ABS 到 Argus 车载入侵检测的 Tier 1 安全交付链
url: https://mp.weixin.qq.com/s/-LsPcPo5q-i4dgJVNRcNWQ
source: Doonsec's feed
date: 2026-11-28
fetch_date: 2026-11-29T09:39:01.732142
---

# 大陆集团：从 MK II 微处理器 ABS 到 Argus 车载入侵检测的 Tier 1 安全交付链

# 大陆集团：从 MK II 微处理器 ABS 到 Argus 车载入侵检测的 Tier 1 安全交付链

谈思实验室

![]()

在小说阅读器读本章

去阅读

![]()

在公众号小说中沉浸阅读

点击上方蓝字谈思实验室

获取更多汽车网络安全资讯

[![](https://mmbiz.qpic.cn/mmbiz_png/zQ19N6bPViaB995ym51yuiaz6UL4C02FAq637ia0w2GiaMZ1NeOTbZsFia0oXMWjkiatyNdibc3tWmRVo9GcFVPnLmf3HcbwDyar3YhWkLDt0DZ4SY/640?wx_fmt=png&from=appmsg)](https://mp.weixin.qq.com/s?__biz=MzIzOTc2OTAxMg==&mid=2247582550&idx=1&sn=d7226bc800af241beba7f3da987f9de3&scene=21#wechat_redirect)

一家做轮胎起家的德国公司，用一百年时间把自己改造成整车厂离不开的 Tier 1，又用不到十年，把「网络安全」从一份服务合同写进了量产零件的物料清单。

![](https://mmbiz.qpic.cn/mmbiz_jpg/zQ19N6bPViaDR9XgyoWLawq8O9twLIGc4GicItfPjKKss7FvWbcBvstsa7Et8GpeOib1eic6smVMkHkjNhLO1PraRMicKJibFjIicBcFES5XWU5uRY/640?wx_fmt=jpeg&from=appmsg)

图 1｜Continental 大陆集团品牌标识

**一、1871 到 1995：从橡胶轮胎到汽车事业部**

大陆集团 1871 年在德国汉诺威成立，此后约一百年里主业是橡胶与轮胎。它比 1885 年问世的第一辆汽车还早了十四年，这个时间差后来常被拿来解释它的位置：先有材料与橡胶工艺，才有制动、底盘与整车电子。

真正的转向发生在 1995 年，大陆集团成立汽车事业部，随后启动了一连串并购与重组。1998 年，以 19.3 亿欧元收购美国 ITT 公司的刹车与底盘部门 Teves，把业务推进到 ABS 与 ESC；2001 年收购戴姆勒-克莱斯勒持有的专业电子厂商 TEMIC 60% 股份，产品线扩到传感器、电动马达， ESC 能力进一步强化；2006 年以约 10 亿美元收购摩托罗拉汽车电子部门。到 2016 年，集团营收 405 亿欧元、在 56 个国家约有 22.7 万名员工。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zQ19N6bPViaCMhoiakIwiaVyaic2icrpar8fV1JdOwosAibmibbbTYPVaDcH1wmQUq7OnaUXEe2qsafUFIUy9b7GXZtGgnk0O3LZpI7tvXaKf496ks/640?wx_fmt=jpeg&from=appmsg)

图 2｜德国汉诺威大陆广场集团总部

这一步与整车厂的路径很不一样。整车厂的安全叙事往往围绕「保护乘员」展开，交付物是一台车；Tier 1 交付物是一个零件、一套 ECU、一份验证报告，以及合同里写明的责任边界。ABS 能装上车，靠的不是一句「更安全」，而是台架曲线、失效注入、环境试验与整车厂认可的放行流程。后面所有关于网络安全的讨论，都得回到这个起点：安全必须被做成一个能被验收、能被追溯、能被批量装车的工业件。

**二、MK I 到 MK C1：把安全做成可交付的量产件**

1969 年秋季法兰克福车展，ITT-Teves 展出了第一代防抱死制动系统 MK I。那时的 ABS 还是模拟电子与液压调节的组合，能做演示，但离大规模装车很远。1984 年，Teves 推出 MK II——世界上第一款用于乘用车的微处理器控制 ABS，在北美搭载于林肯大陆，在欧洲成为福特天蝎座的标准配置。当时它仍是选装件、要额外收费，工厂装得并不普遍，但技术方向已经定了。

当年参与推动微处理器方案的工程师 Helmut Fennel 后来解释过关键优势：可编程性让系统能迅速、准确地分辨两种路面上的制动操作——摩擦系数高的粗糙路面，与冬季结冰的湿滑路面；同时也比既有方案更灵活，能快速适配前驱、全驱等不同车型。这句话把 ABS 的本质说得很清楚：它不是一个更硬的机械件，而是一套「根据输入判断该给多少制动力」的嵌入式控制逻辑。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zQ19N6bPViaCmiaR81vx2HpicbGMjibHLYXdogoibUsuHHPD351XvUkjPFnTpfSiciajguVy2WwOpHWWuibBbXD8IJGaFic0MK0Tm2D0xUQvTMnZDCA8/640?wx_fmt=jpeg&from=appmsg)

图 3｜大陆集团 ABS 历史车型与系统演变

再往后，MK C1 把这套逻辑收进一代线控制动系统：基于 ESC（含 ABS 与 TCS），官方给出的功能数约 50 项。从 MK I 的液压调节，到 MK II 的微处理器判断，再到 MK C1 把制动、稳定性与踏板解耦集成，一条线走完，安全能力就从「机械冗余」变成了「软件可配置的功能集」。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zQ19N6bPViaCacr0XNRicE3r13EeiauKzLuqFcLKDNqXLunPrHJ2paIjpIDtIdHfnweeySO97KkaRUEumg6ArGC4LhkcMTgYGQTyvIEpXGemMU/640?wx_fmt=jpeg&from=appmsg)

图 4｜大陆集团 MK C1 制动系统总成

这一步埋下了后面所有变化的种子。控制逻辑一旦写进软件，零件就不再「装完即定型」：同一套硬件换一版参数集，制动响应可能不同；同一款 ECU 交付给三家整车厂，配置基线各不相同。于是 Tier 1 的验证报告里，除了一份台架曲线，还得多出一列版本号、一列配置标识、一列变更记录。功能安全管住了「随机失效与系统性设计缺陷」，但那时还没人把「有人故意构造输入」当成设计输入。

**三、2017 年收购 Argus：网络安全进入 Tier 1 产品目录**

2017 年 11 月 3 日，大陆集团宣布收购以色列汽车网络安全公司 Argus Cyber Security，交易金额未对外披露。Argus 2013 年由以色列网络安全专家在特拉维夫创立，团队约 70 人，以 38 项已授权与在申请中的专利为基础，向整车厂与 Tier 1 提供网联汽车防护方案，在日本、德国与北美设有办事机构。收购后它被并入大陆集团全资独立软件子公司 Elektrobit（EB），并继续保持与全球汽车供应商的商业关系。

大陆集团执行董事会成员、当时负责内饰事业部的 Helmut Matschi 把这笔交易说得很直白：「只有安全的出行才是智能出行。」EB 总裁兼总经理 Alexander Kocher 提到，EB 与 Argus 自 2016 年起就合作开发 IT 安全与无线软件更新方案；Argus 联合创始人兼 CEO Ofer Ben-Noon 则把时点归结为两件事——汽车网络安全法规正在成形，路上已经有数百万辆网联车。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zQ19N6bPViaC5Vst9oUCgibPGdfMqpXgWrog8CyZuXwRomiceDrWmciayhBL9gA07M3LBMMjK44FzDnESqcY2icJbSeHtzpyib8o7zzuHbHPMaC3w/640?wx_fmt=jpeg&from=appmsg)

图 5｜Argus 针对 CAN 总线的入侵检测与防御示意

交易本身不稀奇，稀奇的是它把「网络安全」从服务合同挪进了产品目录。合并后的方案被写成多层端到端结构，覆盖从车辆开发到服役期结束的全过程。

这里有个容易被读者忽略的角色变化。整车厂要对整车型式认证负责，UN R155 要求的是网络安全管理体系与车型层面的证据；但这些证据里很大一部分——某个 ECU 的 SBOM、IDPS 规则集、事件上报接口、密钥注入记录、升级包签名链——物理上产自 Tier 1。收购 Argus 等于把「帮整车厂凑齐证据包」这件事，变成了自己的一条产品线。

大陆集团当时介绍这套体系的思路，是从电子部件本身的安全、部件之间的通信安全、车辆与外部众多接口的安全逐层展开，再配上网关与车载服务器这类集中节点。用工程语言翻译，就是：先保证每个零件不被打穿，再保证报文在车内不被冒名，最后保证外部进来的每一条指令都能被集中判决。这与前面半个世纪的制动件逻辑一脉相承，只是判决对象从「轮速与滑移率」换成了「身份与权限」。

**四、IDPS 的三个量产落点：TCU、交换机固件与 HPC**

收购之后的几年里，这套能力被拆成三种可装车的形态，各自解决不同位置的问题。

第一个落点是远程信息处理控制单元 TCU。2023 年 6 月，大陆集团宣布把 Argus 的主机 IDPS 软件集成进远程信息处理产品线，作为现有安全功能的内置增强选项，用来防止攻击者借联网 TCU 破坏车内网络。企业当时表示，其网络增强型 ECU 已被多家整车厂采用，预计未来几年会装到数千万辆车上。TCU 之所以被优先选中，是因为它同时握着 4.5G / 5G 蜂窝、C-V2X 与车外云端链路，是外部流量进入车内最固定的那道门。

![](https://mmbiz.qpic.cn/mmbiz_jpg/zQ19N6bPViaDcqQ6n3ZfkhL4cRFqSB6plY3o1nBwaxO2PmMnxED9uVUrEFjI4GI3rSEX5Luib37Z4SoiciaWc6CjupPFSOp4Hh7qTkiawMbAaW5M/640?wx_fmt=jpeg&from=appmsg)

图 6｜大陆集团车身高性能计算单元

第二个落点是以太网交换机固件。2022 年 9 月 14 日，Elektrobit 与 Argus 发布 EB zoneo SwitchCore Shield，把 Argus Ethernet IDPS 作为嵌入式模块预集成进汽车级交换机固件。这个设计的巧妙之处在于卸载：把报文过滤与异常检测放到交换机固件里执行，既减少了主 MCU 的算力占用，也让「检测点」直接坐在网络拓扑的枢纽上。发布材料把它定位为面向 UN R155 与中国相关 GB/T 要求、并能与 Classic AUTOSAR 系统协同的预集成方案。

![](https://mmbiz.qpic.cn/mmbiz_jpg/zQ19N6bPViaD8aib4RjXV82dySnicUibPbIjD6wJ8ozJMib2DqZDBal1QTxR2OVLQhiaLEEQ8wibiccLkDHFjTN5UfS6skzjE2lc1DaYIeqibwFkZWXI/640?wx_fmt=jpeg&from=appmsg)

图 7｜分布式车载入侵检测系统架构图片：

第三个落点是高性能计算单元。中央 HPC 把多个应用收进同一块板子之后，一次攻击的潜在影响面比过去分布在几十个 ECU 上时更宽。Aumovio 的网络安全产品页给出的做法，是在 HPC 上提供嵌入式的多层 Argus 防护，覆盖从投产到车辆寿命结束的整个周期。CES 2026 上，独立后的 Aumovio 展示了基于恩智浦 S32N79 的新一代中央车载计算机。

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/zQ19N6bPViaAAUfFiaeEFNcpNBSOHVsDyWmr0bjB0UEgiaNrGibxmP3uBlXGIXLHlfI0ZnOI1EXQDh51fQcx5YpYSSw1TuKmI2NWQW9dCqcXZcg/640?wx_fmt=jpeg&from=appmsg)

图 8｜AUTOSAR 车载入侵检测系统组件示意

三处放在一起看，能读出一条很清楚的 Tier 1 逻辑：网络安全不是加在整车外面的一层盒子，而是跟着零件一起出厂、一起过产线、一起进版本台账。TCU 里的规则集、交换机固件里的检测模块、HPC 上的运行时防护，各自都要有版本号、配置基线与回归用例；整车厂做车型级 CSMS 举证时，这些就是能直接引用的工作产物。

**五、2022 年企业 IT 被入侵：从「已抵御」到承认数据外泄**

2022 年 8 月初，大陆集团发现自身 IT 系统有部分区域被侵入。8 月 24 日的新闻稿写的是：攻击被发现后立即采取必要防御措施以恢复 IT 系统的完整性与安全性，公司业务运营在任何时候都没有受到影响，仍保留对 IT 系统的完全控制，第三方 IT 系统未受影响；同时已引入外部网络安全专家展开调查。

9 月中旬，LockBit 3.0 联系公司，声称对 8 月那次入侵负责并提出赎金要求。11 月初，该团伙在数据泄露站点列出大陆集团条目与公开倒计时，随后把约 40TB 量级的数据挂出，开价 5000 万美元出售或删除，月底降到 4000 万美元，并放出一份自称的数据清单。德国《商报》报道，被带走的资料可能包含预算、投资与战略计划、客户相关信息，以及监事会会议纪要、决议草案与董事会演示材料。11 月 7 日，公司公开确认攻击者已从受影响的 IT 系统中带走一部分数据，规模被估算在约 40TB 量级，同时说明没有数据被加密、业务得以继续。

![](https://mmbiz.qpic.cn/mmbiz_jpg/zQ19N6bPViaCAMkV2hicBia8gLlfceYeVnhzIfVjDMftYxzfkfZqmXsYQLqXXuuGquzvCS7S8rJia082hEBsAmL5icA9AJEozeOgkrfr4n5GPMhM/640?wx_fmt=jpeg&from=appmsg)

图 9｜大陆集团汽车电子生产车间

12 月的公司声明补了更关键的两条：尽管已有安全措施，攻击者仍窃取了受影响系统中的一部分数据；初步调查显示，最初的入口是一名员工通过浏览器下载并执行的伪装恶意软件。入侵的初始访问发生在 7 月初，到 8 月 4 日被发现、8 月 5 日后不再观察到攻击者活动，中间有约四周的窗口。公司还确认 9 月中旬接到对方接触后中断了往来。德国联邦刑事警察局与美国 FBI 先后加入调查。

把边界放平很重要。这是企业 IT 系统被入侵、内部资料被外泄，不是车端漏洞，不是量产车被攻破，也不是客户车辆数据泄露；被带走的资料里具体涉及哪些整车厂项目、哪些客户字段，以及后续整改是否完成验收，始终没有一份可对外核对的结论。公司 8 月的说明与 11 月的承认之间那三个月，也不该被读成简单的「说错了」——它更接近一个工程现实：检测到攻击者，与确认攻击者已经拿走了什么，是两件完全不同的事。阻断发生在 8 月，举证完成在 11 月，中间隔着一整套资产清册、出口流量与日志回溯。

![](https://mmbiz.qpic.cn/mmbiz_jpg/zQ19N6bPViaDQFQCzHia8tib758R1XgJaV3834F8t7vwialsYEt1qQ5gKHano64qpxNwkK6EVcmblOq5bAxa14t4iaHXaMeJKBQDoOnibCiclN0wOQ/640?wx_fmt=jpeg&from=appmsg)

图 10｜大陆集团展台

对一家卖 IDPS、卖安全网关、卖 OTA 防护的公司来说，这件事最刺眼的地方不在损失金额，而在它把同一道题翻到了背面：车内的检测点可以布得越来越密，企业自己的研发网、办公终端与文件服务，同样是一条需要被检测、被分级、被留痕的链路。产品安全与组织安全不是同一套系统，前者做扎实了，不会自动补上后者。

**六、卖安全件的公司，为什么要单独管好研发网**

把 2017 年那条产品线与 2022 年这次事件并排放，会看到一个很具体的对照。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/zQ19N6bPViaAcGib8XUzutrW9hK6mORibbJxYlIppY2V6boVKtHriadxDtiapJKb4TYFwIvzx03zG9tGfvDsc19V8JGWGibYos1iaDy7tPWjRjBZZk/640?wx_fmt=png&from=appmsg)

难点在交叉地带。研发样本里可能含真实 VIN 与路采数据，试验车日志可能带车主账号，客户项目资料会贴进缺陷系统，第三方协作方需要临时访问设计文档；一旦跨域，原先「只有项目组能看」的假设就不成立。而一次浏览器下载能走到 40TB 量级，说明终端权限、横向移动、出口流量与批量导出这几处，任何一格缺了留痕，事后都只能靠对方放出的清单反推自己丢了什么。

具体到工程侧，最该补的不是再买一套检测产品，而是四件慢功夫：研发资产按密级与项目分级并明确所有者；账号权限矩阵与批量导出流水可查询；外部协作与离职账号有明确失效时限；研发数据仓库、量产车数据与客户个人信息不共用同一套身份与通道。这四件不需要新平台，也不能靠一次车型改款自动补齐。

产品架构可以一代一代换，组织内部的数据访问边界不会跟着自动收拢。这句话在下一节会再出现一次，只是换了个方向：当组织边界本身被重划，原本清晰的权限与证据链，也要重新清点一遍。

**七、2025 年 Aumovio 拆分：组织边界重划后的证据链**

2025 年 3 月 12 日，大陆集团监事会批准拆分汽车事业群；4 月 23 日在上海车展公布新公司名字 Aumovio；4 月 25 日年度股东大会通过决议；9 月 17 日在商业登记册完成登记、拆分生效，9 月 18 日 AUMOVIO SE 在法兰克福证券交易所开始交易。原汽车事业群约 9.2 万人，2024 财年销售额约 194 亿欧元，独立公司总部设在法兰克福。

拆分后的 Aumovio 承接传感器、显示、制动与舒适系统，以及面向软件定义汽车的软件、架构平台与辅助驾驶能力。大陆集团则把重心收回轮胎与 ContiTech 相关业务。从安全工程视角看，这不只是股权与报表的变化，而是一次大规模的权限与证据链重划。

组织边界一变，很多原本「默认可信」的东西会失去依据：某个服务账号还能不能访问另一套系统，一张由旧主体签发的证书还被不被信任，一份三年前的验证报告由谁继续保管，一次安全事件该向哪家公司的监管接口通报。这些都不是架构图上的线，而是要在拆分清单里逐条签字确认的工程项。

从 1871 年的橡胶厂，到 1998 年买下 Teves 拿到制动控制权，到 2017 年把网络安全写进产品目录，再到 2025 年把电子与软件业务独立出去，这家公司每次改变的都是同一件事——**谁来交付、谁来举证、边界画在哪里**。安全能力本身可以跨组织沿用，证据链不能。

**八、三轮迁移：Tier 1 的保护...