# 僧伽罗语佛典译本与 WikiPali 逐句对齐

本仓库收集现存的僧伽罗语（Sinhala）三藏、义注及复注译本，目标是将各译本逐句对齐到 WikiPali 的巴利文数据库，保留原书版次、页码、来源和授权信息。

目前处于**来源核实与样本整理**阶段，尚未导入 WikiPali 或完成句对齐。网页、PDF、JSON 的分段只用来定位原文。遇到合译、分译或缺文时，保留对应关系和疑点，不用另一译本补写。

## 译本、数据格式与覆盖范围

**Buddhist Cultural Centre（佛教文化中心）出版的义注已有可直接读取的僧文 JSON，无需 OCR。** [Tipitaka.lk 源码](https://github.com/pathnirvana/tipitaka.lk/tree/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/public/static/text)和 [v2.0 离线包](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/data.zip)均含 93 个 `atta-*.json`，两处是同一批书目。僧文在 `pages[].sinh.entries[].text`，巴利文在 `pages[].pali.entries[].text`。[读取示例及分藏统计](bcc-atuwa/github/README.md)

下表按 **2026-12-29 实际取得的僧文材料** 分列。根本（Mūla）指律、经、论三藏正文，义注（Aṭṭhakathā）与复注（Ṭīkā）另计。“全部”限于所列版本的文件或册号范围，未逐句校勘。“部分”表示只核到部分内容或已知有空缺。“未核到”不表示该版本不存在。

**两处“简明”如何区分？** [Pitaka.lk 简明改编本](sarala/README.md)有三藏 JSON，项目注明源自 A. P. de Zoysa。[Buddhist Cultural Centre 简明经藏](bcc-sutta/README.md)仅核到经藏五部的纸本书目。两者的经藏译文是否相同尚未证实，暂不合并，也不把纸本线索另算作已取得的译本。

### 可由程序读取的文本

| 版本 | 格式与入口 | 根本（三藏正文） | 义注 | 复注 |
|---|---|---|---|---|
| [BJT 巴僧对照本](bjt/README.md) | [双语 JSON](https://github.com/pathnirvana/tipitaka.lk/tree/master/public/static/text) · [离线 ZIP](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/data.zip) | **部分**。律、经各页有僧文，论藏缺《发趣论》7 个文件的僧文正文，共 1,660 条页面记录 | 同包另收 Buddhist Cultural Centre 僧文义注，见下 | 未核到 |
| [Pitaka.lk 简明改编本](sarala/README.md) | [僧文 JSON](https://github.com/pathnirvana/tipitaka.lk/tree/master/public/static/text-apz)，可按文件名对应 BJT 巴利文 | **全部**。与 BJT 根本 190 个文件逐名对应，律 24、经 128、论 38，含《发趣论》。15,156 条页面记录均有僧文 | 未核到 | 未核到 |
| [A. P. de Zoysa 原译](de-zoysa/README.md) | [旧字体 HTML](https://www.dhammatalks.net/tipitaka/)，须转码。与现代简明改编本分列 | **部分**。实取[长部《梵网经》](https://www.dhammatalks.net/tipitaka/2Sutta-Pitaka/1Digha-Nikaya/Digha1/01-brahmajala-s.html)，[整包 ZIP](https://www.dhammatalks.net/tipitaka/tipitaka.zip) 返回 404 | 未核到可解析原译 | 未核到 |
| [Mahamevnawa](mahamevnawa/README.md) | [双语 JSON API](https://www.tripitaka.online/api/sutta/17) · [抓取项目](https://github.com/chrishanthacosta/tripitaka-online) | **部分**。[经藏五部](https://www.tripitaka.online/)可读，实测两经。律、论未核到 | 未核到 | 未核到 |
| [Buddhist Cultural Centre 僧文义注](bcc-atuwa/README.md) | [双语 JSON 示例](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/public/static/text/atta-kn-bv.json) · [离线版](bcc-atuwa/releases/README.md) | 此系列为义注 | **部分**。律 7、经 77、论 9 个文件，三藏均有译文。25 条页面记录僧文全空，[全套书目对应待核](D6-BCC.md) | 未核到 |
| [TipitakaPali 复注译文](tipitakapali-tika/README.md) | [巴僧对照 HTML](https://tipitakapali.org/translation/si/s0201t.tik)，AI 辅助 | 本次未核 | 本次未核 | **部分**。已取中部复注第一部分的网页样本 |

用于逐句对齐时，应区分页面、条目与句子。BJT 和 Pitaka.lk 简明改编本的覆盖统计见[逐文件记录](audit/texts.csv)。Buddhist Cultural Centre 的 3,096 个[僧文条目空栏](audit/entry-gaps.csv)包含标题和偈颂，不能换算为漏译句数。另有两个 `anya-vm` 文件收录《清净道论》，具体底本待核，未计入 93 个义注文件。

### 扫描 PDF

扫描件供核对版面和页码。提取正文前需确认文字层或做 OCR。首尾检查只确认 PDF 首尾标识和文件长度，整件下载情况见[逐件记录](audit/scans.csv)。

| 版本与入口 | 层级及覆盖范围 | 下载核实结果 |
|---|---|---|
| [BJT 扫描目录](https://tipitaka.lk/library/267) | **根本全部册号**。01–57 无断号，31 分两件，另有导言。未逐页核译文 | 59 件通过首尾检查，整件取得导言和 01、56、57。[IA](https://archive.org/details/tipitaka-sri-lanka) 目录可读，抽测直链返回 429 |
| [de Zoysa 扫描目录](https://tipitaka.lk/library/623) | **根本未取得，注释类全部 10 册**。含长部义注 3、中部义注 4、相应部义注 1、清净道论 2 | [第 39–48 册](audit/de-Zoysa.csv)对应 PDF 均已整件解析，根本 1–38 册扫描未定位 |
| [Buddhist Cultural Centre 扫描目录](https://tipitaka.lk/library/717) | **义注部分书目**。目录列 37 件，[出版社套装](https://online.buddhistcc.com/books/sinhala-attakatha-47-complete-set-of-books.html)列 47 册 | 仅核目录，未下载这批 PDF。与上表 JSON 分开统计 |
| [Goḍakanda 长部复注](godakanda-tika/README.md) | **复注部分**。《戒蕴品》一册 | [799 页 PDF](https://tipitaka.lk/library/1378)已整件解析，未核到可直接读取的僧文文本版 |

### 仅有出版线索，未计入七项正文材料

| 书目 | 出版范围 | 核查状态 |
|---|---|---|
| [Buddhist Cultural Centre 简明经藏](bcc-sutta/README.md) | **根本·经藏五部**。[出版方分册目录](https://online.buddhistcc.com/tripitaka-sinhala-translation.html) | 未取得本系列电子正文或扫描 PDF，与 Pitaka.lk 经藏的关系待核 |
| [ACBC](acbc/README.md) 与 [Śrī Pāda](sri-pada/README.md) | **根本书目线索**。ACBC 有巴僧对照分册，Śrī Pāda 僧译范围待核 | [历史版本目录](https://tipitaka.lk/library/682)可查，未取得整套 |

## 七项已取得正文的材料在斯里兰卡佛教界的地位与评价

本表只评价已取得电子正文或完整扫描样本的七项材料。下文的 Buddhist Cultural Centre 指僧文义注，出版社的简明经藏仅列于上方书目。

BJT 有明确的国家出版支持，de Zoysa 原译的影响主要见于翻译史，Pitaka.lk 和 Mahamevnawa 则提供了两种不同的大众读经途径。义注和复注用于解释经文，另列评价。下表是根据公开资料的归纳，未发现覆盖这些版本的全国僧团调查。

| 译本 | 地位与使用场景 | 公开评价及证据边界 |
|---|---|---|
| BJT | **国家支持的巴僧对照参照本**。[2018 年内阁决定](https://www.cabinetoffice.gov.lk/cab/index.php?Itemid=49&dID=9178&id=16&lang=en&option=com_content&view=article)批准由佛教事务部负责编辑和重印。 | [专项研究](https://www.kci.go.kr/kciportal/landing/article.kci?arti_id=ART001371061)指出编者参校多种写本和缅甸版，也批评译文古雅、受义注诠释影响，普通读者有阅读门槛。 |
| A. P. de Zoysa | **在家人主持的完整僧译先驱**。降低了公众直接阅读三藏的门槛，全系列在 2015 年重印。 | [Deegalle 的研究](https://journals.sjp.ac.lk/index.php/vjhss/article/download/5937/4414#page=12)肯定其历史贡献。曾有僧人质疑个人主导三藏编辑，研究者无法确定批评是否指向 de Zoysa。 |
| Pitaka.lk 简明改编本 | **大众数字阅读本**。[Google Play](https://play.google.com/store/apps/details?hl=en&id=lk.pitaka.saralatipitaka)核查时显示超过 10 万次下载，约 1,310 条评论。 | 读者肯定书签和夜间阅读功能，也有人希望记录已读经文。商店数据跨地区、跨版本，不能推算兰卡僧团采用率或译文准确度。 |
| Mahamevnawa | **寺院网络推动的白话读经本**。[田野研究](https://www.cambridge.org/core/books/buddhism-and-comparative-constitutional-law/guardians-of-the-law/CF37CE64BFE7BB9EFE2126936FF3D34E)显示该团体把通俗僧伽罗语用于读经及宗教实践。 | [Deegalle](https://journals.sjp.ac.lk/index.php/vjhss/article/download/5937/4414#page=15)记录了对译者诠释的批评。争议针对译者和诠释方法，不能直接判定在线版某句误译。 |
| Buddhist Cultural Centre 僧文义注 | **传统注释的成套阅读工具**。有[出版社套装](https://online.buddhistcc.com/books/sinhala-attakatha-47-complete-set-of-books.html)，并被 [Tipitaka.lk 采用](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/web/src/views/Welcome.vue#L3-L10)。 | 应用首页提醒可能有误译、排印错误和漏译。[D6 核查](D6-BCC.md)列明数字文本空栏，尚未确认每处的成因。 |
| Goḍakanda《长部复注·戒蕴品》 | **专门研读用的人工译本**。[书目](https://tipitaka.lk/library/1378)列为 Buddhist Cultural Centre 复注系列第 11 号，涉及《戒蕴品》十三经的义注。 | 可用于追查义注的进一步解释。独立书评与课程书单有限，无法判断僧院普及度。 |
| TipitakaPali 复注 | **AI 辅助阅读材料**。[平台](https://tipitakapali.org/info)说明译文源自 Epitaka，重要义理须复核巴利原文。 | 未找到当地僧团或大学审订该僧文复注译文的证据。与人工译本分开标记。 |

[详细评论与资料出处](RECEPTION.md)

## 巴利校勘参照

- [SHB 义注](shb/README.md)使用僧伽罗字母记录巴利文。[扫描目录](https://tipitaka.lk/library/101)编号 01–49 可访问，[PTS 指向的 IA 分藏入口](https://palitextsociety.org/non-pts-editions-of-pali-texts/)受限。Tipitaka.lk 义注采用 CST 巴利底本。
- [SLTP](sltp/README.md) 的 [Access to Insight 经藏](https://accesstoinsight.org/tipitaka/sltp/)可用，[旧发行包](http://jbe.gold.ac.uk/pali/Pali_Tipitaka_html.zip)未取得。

## 核查记录与使用范围

[七项材料的使用与评价](RECEPTION.md) · [原调查报告](REPORT.md) · [D6 专项核查](D6-BCC.md) · [逐文件记录](audit/README.md)

原件按版本和渠道保存在本地 `samples/`，Git 跟踪清单与 SHA-256。共享源码包和离线包只在 BJT 目录保存一次。下载成功不代表获准公开分发。[项目许可](https://github.com/pathnirvana/tipitaka.lk/blob/master/LICENSE.md)仅列 BJT 巴利文、BJT 僧文和Pitaka.lk 简明改编本，未包含 Buddhist Cultural Centre 义注。
