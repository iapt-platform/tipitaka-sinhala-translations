# 僧伽罗语佛典译本与 WikiPali 逐句对齐

本仓库收集现存的僧伽罗语（Sinhala）三藏、义注及复注译本，目标是将各译本逐句对齐到 WikiPali 的巴利文数据库，保留原书版次、页码、来源和授权信息。

目前处于**来源核实与样本整理**阶段，尚未导入 WikiPali 或完成句对齐。网页、PDF、JSON 的分段只用来定位原文。遇到合译、分译或缺文时，保留对应关系和疑点，不用另一译本补写。

## 译本与获取渠道

下表记录 2026-12-29 的核查结果。点击版本名查看各渠道的 README 和样本清单。书目链接可用于重新取得会过期的下载地址。

| 版本 | 已实测的入口 | 获取失败或待核 |
|---|---|---|
| [BJT 巴僧对照本](bjt/README.md) | [JSON](https://github.com/pathnirvana/tipitaka.lk/tree/master/public/static/text) · [离线 ZIP](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/data.zip) · [PDF 目录](https://tipitaka.lk/library/267) | [IA](https://archive.org/details/tipitaka-sri-lanka) 目录可读，PDF 请求 429。正藏《发趣论》JSON 缺僧文 |
| [A. P. de Zoysa 原译](de-zoysa/README.md) | [旧字体 HTML](https://www.dhammatalks.net/tipitaka/) · [注释类 10 册 PDF](https://tipitaka.lk/library/623) | [旧 ZIP](https://www.dhammatalks.net/tipitaka/tipitaka.zip) 返回 404，正藏 38 册扫描未定位 |
| [Pitaka.lk 简明改编本](sarala/README.md) | [text-apz JSON](https://github.com/pathnirvana/tipitaka.lk/tree/master/public/static/text-apz) | [网页阅读器](https://pitaka.lk/main/)的独立整包未核 |
| [Mahamevnawa 经藏](mahamevnawa/README.md) | [阅读站](https://www.tripitaka.online/) · [JSON 样本](https://www.tripitaka.online/api/sutta/17) · [抓取项目](https://github.com/chrishanthacosta/tripitaka-online) | 完整律藏、论藏和数据库分发授权未核 |
| [BCC 僧文义注](bcc-atuwa/README.md) | [JSON 中的 atta- 文件](https://github.com/pathnirvana/tipitaka.lk/tree/master/public/static/text) · [离线版](https://github.com/pathnirvana/tipitaka.lk/releases/tag/v2.0) | [扫描目录 37 件](https://tipitaka.lk/library/717)仅核网页。[BCC 套装](https://online.buddhistcc.com/books/sinhala-attakatha-47-complete-set-of-books.html)为纸本 |
| [Goḍakanda 长部复注](godakanda-tika/README.md) | [《戒蕴品》PDF](https://tipitaka.lk/library/1378) | [复注目录](https://tipitaka.lk/library/1004)其他书目的语言及译者待核 |
| [TipitakaPali 复注译文](tipitakapali-tika/README.md) | [中部复注 HTML](https://tipitakapali.org/translation/si/s0201t.tik)，AI 辅助 | 整套电子下载与授权未核 |
| [BCC 简明经藏](bcc-sutta/README.md) | [出版方自述](https://online.buddhistcc.com/content/about-us.html) | 待辨版，未取得电子本 |
| [ACBC](acbc/README.md) 与 [Śrī Pāda](sri-pada/README.md) | [历史版本书目](https://tipitaka.lk/library/682) | 未取得整套，Śrī Pāda 出版工程未完成 |

## 七种译本在斯里兰卡佛教界的地位与评价

BJT 有明确的国家出版支持，de Zoysa 原译的影响主要见于翻译史，Pitaka.lk 和 Mahamevnawa 则提供了两种不同的大众读经途径。义注和复注用于解释经文，另列评价。下表是根据公开资料的归纳，未发现覆盖这些版本的全国僧团调查。

| 译本 | 地位与使用场景 | 公开评价及证据边界 |
|---|---|---|
| BJT | **国家支持的巴僧对照参照本**。[2018 年内阁决定](https://www.cabinetoffice.gov.lk/cab/index.php?Itemid=49&dID=9178&id=16&lang=en&option=com_content&view=article)批准由佛教事务部负责编辑和重印。 | [专项研究](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART001371061)指出编者参校多种写本和缅甸版，也批评译文古雅、受义注诠释影响，普通读者有阅读门槛。 |
| A. P. de Zoysa | **在家人主持的完整僧译先驱**。降低了公众直接阅读三藏的门槛，全系列在 2015 年重印。 | [Deegalle 的研究](https://journals.sjp.ac.lk/index.php/vjhss/article/download/5937/4414#page=12)肯定其历史贡献。曾有僧人质疑个人主导三藏编辑，研究者无法确定批评是否指向 de Zoysa。 |
| Pitaka.lk 简明本 | **大众数字阅读本**。[Google Play](https://play.google.com/store/apps/details?hl=en&id=lk.pitaka.saralatipitaka)核查时显示超过 10 万次下载，约 1,310 条评论。 | 读者肯定书签和夜间阅读功能，也有人希望记录已读经文。商店数据跨地区、跨版本，不能推算兰卡僧团采用率或译文准确度。 |
| Mahamevnawa | **寺院网络推动的白话读经本**。[田野研究](https://www.cambridge.org/core/books/buddhism-and-comparative-constitutional-law/guardians-of-the-law/CF37CE64BFE7BB9EFE2126936FF3D34E)显示该团体把通俗僧伽罗语用于读经及宗教实践。 | [Deegalle](https://journals.sjp.ac.lk/index.php/vjhss/article/download/5937/4414#page=15)记录了对译者诠释的批评。争议针对译者和诠释方法，不能直接判定在线版某句误译。 |
| BCC 僧文义注 | **传统注释的成套阅读工具**。有[出版社套装](https://online.buddhistcc.com/books/sinhala-attakatha-47-complete-set-of-books.html)，并被 [Tipitaka.lk 采用](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/web/src/views/Welcome.vue#L3-L10)。 | 应用首页提醒可能有误译、排印错误和漏译。[D6 核查](D6-BCC.md)列明数字文本空栏，尚未确认每处的成因。 |
| Goḍakanda《长部复注·戒蕴品》 | **专门研读用的人工译本**。[书目](https://tipitaka.lk/library/1378)列为 BCC 复注系列第 11 号，涉及《戒蕴品》十三经的义注。 | 可用于追查义注的进一步解释。独立书评与课程书单有限，无法判断僧院普及度。 |
| TipitakaPali 复注 | **AI 辅助阅读材料**。[平台](https://tipitakapali.org/info)说明译文源自 Epitaka，重要义理须复核巴利原文。 | 未找到当地僧团或大学审订该僧文复注译文的证据。与人工译本分开标记。 |

[详细评论与资料出处](RECEPTION.md)

## 巴利校勘参照

- [SHB 义注](shb/README.md)使用僧伽罗字母记录巴利文。[扫描目录](https://tipitaka.lk/library/101)编号 01–49 可访问，[PTS 指向的 IA 分藏入口](https://palitextsociety.org/non-pts-editions-of-pali-texts/)受限。Tipitaka.lk 义注采用 CST 巴利底本。
- [SLTP](sltp/README.md) 的 [Access to Insight 经藏](https://accesstoinsight.org/tipitaka/sltp/)可用，[旧发行包](http://jbe.gold.ac.uk/pali/Pali_Tipitaka_html.zip)未取得。

## 核查记录与使用范围

[七种译本的使用与评价](RECEPTION.md) · [原调查报告](REPORT.md) · [D6 专项核查](D6-BCC.md) · [逐文件记录](audit/README.md)

原件按版本和渠道保存在本地 `samples/`，Git 跟踪清单与 SHA-256。共享源码包和离线包只在 BJT 目录保存一次。下载成功不代表获准公开分发。[项目许可](https://github.com/pathnirvana/tipitaka.lk/blob/master/LICENSE.md)仅列 BJT 巴利文、BJT 僧文和指定的现代简明改编本，未包含 BCC 义注。
