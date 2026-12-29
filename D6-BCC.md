# D6 · 佛教文化中心印本与 Tipitaka.lk 义注译文

2026-12-29 · [版本目录](bcc-atuwa/README.md) · [原报告 D1–D5](REPORT.md) · [核查附件](audit/README.md)

**已证实来源。** [应用首页源码第 3–10 行](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/web/src/views/Welcome.vue#L3-L10)和[帮助文件](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/web/src/help/si.md)直接说明，巴利义注取自第六次结集，僧伽罗语译文取自佛教文化中心（Buddhist Cultural Centre，BCC）印本。已在本地 v2.0 离线包的 dist/js/app.e30b715c.js 中找到同一说明。未确认每个文件对应的印次或后期改动。

## 版权与授权

| 核查项 | 结论 | 依据与限度 |
|---|---|---|
| 出版者是 BCC | 已证实 | [套装商品页](https://online.buddhistcc.com/books/sinhala-attakatha-47-complete-set-of-books.html)的 Publisher 和 Author 均登记 Buddhist Cultural Center。 |
| BCC 独占全部译文、数字文本和扫描件的版权 | 无法核实 | 书店页脚标有 © 2023 Buddhist Cultural Centre。出版信息及网站版权标记不足以确定各译者、出版方与数字化项目间的权利分配。未见覆盖全套的版权页、权利转让文件或再许可协议。 |
| Tipitaka.lk 的 CC BY-ND 4.0 涵盖 BCC 义注 | 被推翻 | [固定版本 LICENSE.md 第 1 项](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/LICENSE.md)限定为 BJT 巴利、BJT 僧译和指定的 de Zoysa 现代改编本，没有 BCC 义注。不能把[标准 CC 条款](https://creativecommons.org/licenses/by-nd/4.0/legalcode.en)直接套用于这些文件。 |
| 已有许可允许公开发布逐句对齐的译文 | 无法核实 | 未找到 BCC 授予第三方复制、重分段、纠错、公开对齐语料或商业再利用的明确条款。图书馆公开提供阅读和下载入口，不能据此确定后续授权。 |

仓库把译文、扫描影像、数字录入和对齐数据分别记录。当前仅保留本地样本及公开书目、空栏位置。若申请授权，应列明拟公开的原文范围、逐句分段和修订方式、WikiPali 对照形式、是否允许再分发和商业使用、署名要求，并请 BCC 与 Path Nirvana 分别确认其可授权的范围。尚未发信。

## 印本与电子书目对照

**出版方自身有两种记录。** [47 册套装](https://online.buddhistcc.com/books/sinhala-attakatha-47-complete-set-of-books.html)标为经 37、律 6、论 4，逐项列出 47 件。[《佛种姓义注》单册页](https://online.buddhistcc.com/books/buddhavansa-attakatha.html)则写 28 种 49 册，即经 22 种、律 2 种、论 3 种及《清净道论》。未查明差异是否源自合订或版次。不可用 SHB 的 49 册替代 BCC 版本记录。

下表按题名重新分组，数字是各目录内的件数。印本来自套装商品清单，扫描来自 [Tipitaka.lk 的 BCC 专目录](https://tipitaka.lk/library/717)。JSON 按[源码](https://github.com/pathnirvana/tipitaka.lk/tree/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/public/static/text)文件名前缀统计。跨栏对应是书目推断，未做逐页版本鉴定。

| 书目 | 套装列项 | 扫描目录 | 电子文本 |
|---|---:|---:|---|
| 长、中、相应、增支部义注 | 2、4、3、2 | 2、4、3、0 | atta-dn、mn、sn、an 各 5、7、6、13 个文件 |
| 小诵、法句、自说、如是语、经集 | 1、2、1、1、1 | 1、1（仅第二册）、1、1、1 | khp、dhp、ud、iti、snp |
| 天宫事、饿鬼事、长老偈、长老尼偈、本生 | 1、1、2、1、7 | 0、1、2、0、7 | vv、pv、thag、thig、jat |
| 义释、无碍解道、譬喻、佛种姓、所行藏、导论 | 1、1、1（标 1–2）、1、1、1 | 2（大、小义释分列）、1、1、1、1、1 | mn、nc、ps、ap、bv、cp、nett，以上三行均带 atta-kn- |
| Sutta Saṅgaha、Catu Bhāṇavāra | 1、1 | 1、1 | 未见同名独立 JSON |
| Samantapāsādikā、Kaṅkhāvitaraṇī | 3、1 | 0、0 | atta-vp- 下有波罗夷、波逸提、大品、小品、附随，未见后者同名独立文件 |
| 法集论、分别论、五论义注 | 1、1、2 | 1、1、2 | atta-ap- 下有法集、分别、界论、人施设、论事、双论、发趣七组 |
| 清净道论 | 2 | 0 | anya-vm 两个文件另列，具体底本待核 |
| 合计 | 47 | 37 | 93 个 atta- 文件，另有 2 个 anya-vm |

专目录中未见的题名或分册不等于漏译。按套装题名比对有 11 件未单列，同时《义释》在扫描目录拆为两件，因此件数净差为 10。其他[僧文义注目录](https://tipitaka.lk/library/623)含 RASSL 和 de Zoysa 等不同版本，未直接补入。另有页数差异，BCC 现售《佛种姓义注》ISBN 9789551604455 标 308 页，[图书馆 2011 年记录](https://tipitaka.lk/library/734)标 332 页。尚不能按相同页码直接对齐。

## 漏译与空栏

**部分证实。** 首页明确提示可能有误译、排印错误和漏译。核对已有源码快照与 [v2.0 数据包](https://github.com/pathnirvana/tipitaka.lk/releases/tag/v2.0)，两个版本在以下位置一致。

- 93 个义注文件，13,267 个 pages 记录，每页两侧 entries 数组长度相同。共 88,140 个巴利正文非空的条目，其中 3,096 个同下标僧文正文为空，涉及 85 个文件的 1,982 条页面记录。[逐条坐标](audit/entry-gaps.csv)
- 空栏分为 1,732 个 centered、922 个 gatha、276 个 paragraph、166 个 unindented。居中条目可能包括标题，偈颂可能另行合译。条目数不可换算成漏译句数。
- 其中 128 个空栏位于[僧文正文整页为空的 25 条记录](audit/gaps.csv)，其余 2,968 个位于仍有其他译文的页面。优先核对[《佛种姓义注》](https://tipitaka.lk/library/734) pageNum 37、39、41 和[《譬喻义注》](https://tipitaka.lk/library/722) 925–965 区间。pageNum 是数据字段，未确认对应纸本页码。

这些数据能证明数字文本缺少同位置的译文。确认印本漏译须比对同版纸本、前后译段和对应巴利段落，区分原译省略、CST 异文、录入缺失与段落合并。本轮仅查网页及已有样本，未追加下载。

## 官方联系与电子版入口

- [BCC 官网及书店](https://online.buddhistcc.com/) · [机构介绍](https://online.buddhistcc.com/content/about-us.html) · [联系方式](https://online.buddhistcc.com/?controller=contact) · [义注分类](https://online.buddhistcc.com/sinhala-attakatha.html)。裸域及 www 主站本次未打开。书店套装为精装纸本，未确认 BCC 自营的整套 PDF、EPUB 或 JSON。
- 邮箱 [info@buddhistcc.com](mailto:info@buddhistcc.com)，电话 +94 11 273 4256、+94 11 272 6234。地址 125, Anderson Road, Nedimala, Dehiwala, Sri Lanka。来自[书店页脚](https://online.buddhistcc.com/books/sinhala-attakatha-47-complete-set-of-books.html)，未验证送达。
- 电子版由 [Tipitaka.lk](https://tipitaka.lk/) 提供。[扫描目录](https://tipitaka.lk/library/717)仅核网页。[源码](bcc-atuwa/github/README.md)和[离线版](bcc-atuwa/releases/README.md)已核到正文。首页纠错邮箱为 [pathnirvana@gmail.com](mailto:pathnirvana@gmail.com)，许可证写作 [path.nirvana@gmail.com](mailto:path.nirvana@gmail.com)。
