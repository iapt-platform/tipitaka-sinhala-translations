# 斯里兰卡巴利三藏及义注版本核实报告

核实日期为 2026 年 12 月 29 日。本文为首次调查的仓库存档，链接改为仓库相对路径，逐件统计保存在文末附件。后续的 [D6 专项核查](D6-BCC.md)与[兰卡佛教界的使用及评价](RECEPTION.md)单列。

## 一、叙述性总结

### 1. 佛陀胜利纪念版（BJT）

[项目官方](https://pathnirvana.github.io/tipitaka.lk/)记载 57 册。Deegalle 2022 年论文说明为 40 卷装成 57 册，采用僧伽罗字母书写巴利文，配僧伽罗译文。1991–1994 年 SLTP 完成早期录入，Tipitaka.lk 后来比照扫描本校对。

[项目图书馆](https://tipitaka.lk/library/267)有 59 个普通 PDF，00 为导言，01–57 连续，31 分《长老偈》《长老尼偈》两件。59 件首尾通过，导言及第 1、56、57 册全文解析为 5、690、627、617 页。[Internet Archive](https://archive.org/details/tipitaka-sri-lanka)的普通 PDF 文件名逐项相同，01、57 直链返回 429，未确认两站文件字节相同。

源码和 v2.0 离线数据的正藏《发趣论》7 份 JSON 合计 1,660 条页面记录，其僧译正文栏均为空。现代简明版 text-apz 有对应译文。整体的双语出版说明不能证明各页均有对译。

### 2. BJT 许可

[项目 LICENSE.md](https://github.com/pathnirvana/tipitaka.lk/blob/master/LICENSE.md)明列 BJT 巴利文本、BJT 僧伽罗译文及 Pitaka.lk 中源于 A. P. de Zoysa 的现代改编译文。未列义注、复注、扫描件或字典。

| 来源 | 许可表述 |
|---|---|
| [项目许可](https://github.com/pathnirvana/tipitaka.lk/blob/master/LICENSE.md) | 要求将错误报告给项目方，不要自行修改，并要求同步更正和署名。 |
| [CC BY-ND 4.0 第 2 条](https://creativecommons.org/licenses/by-nd/4.0/legalcode.en) | 允许制作、复制改编材料，未授予分享改编材料的权利。 |
| [Pitaka.lk 仓库](https://github.com/pathnirvana/pitaka.lk) | 标注同一 CC 许可，另要求分发前取得许可。 |

上述表述并列记录。若公开纠错、重分段或对齐语料，应保留原文及独立的对齐记录，并就拟发布的具体形式核实授权。

### 3. A. P. de Zoysa

[Deegalle 2022 表 3，印刷页 36–37](https://journals.sjp.ac.lk/index.php/vjhss/article/download/5937/4414#page=9)将其称作首部完整僧文三藏译本。全系列共 48 册，正藏占 38 册。

| 册号 | 内容 | 册数 |
|---|---|---:|
| 1–3 | 长部 | 3 |
| 4–8 | 中部 | 5 |
| 9–15 | 相应部 | 7 |
| 16–19 | 增支部 | 4 |
| 20–26 | 小部 | 7 |
| 27–30 | 律藏 | 4 |
| 31–38 | 论藏 | 8 |
| 39–40 | 清净道论 | 2 |
| 41–43 | 长部义注 | 3 |
| 44–47 | 中部义注 | 4 |
| 48 | 相应部义注第一册 | 1 |

正文称 1958 年完成正藏，表中部分出版年代至 1959 年乃至 1963 年。第 48 册正文称 1968 年，表中作 1964 年。保留差异，未断定相应版次。

[旧电子库](https://www.dhammatalks.net/tipitaka/)写作 A. P. de Soyza，实测《梵网经》僧文 HTML 含正文，采用旧字体编码，整包 ZIP 为 404。另有基于 de Zoysa 的现代简明版 JSON 190 份、非空页面记录 15,156 条，涉及经律论，尚不能据此推定与原译逐字一致。第 39–48 册对应的注释类 PDF 全部取得，正藏 1–38 的整套扫描来源仍待核。

### 4. Mahamevnawa

[阅读站](https://www.tripitaka.online/)页脚将版权归于 Mahamevnawa Buddhist Monastery，寺院官网亦将阅读经藏的入口指向该站。实跑第三方脚本取得两份 JSON。

| 样本 | HTTP | 巴利正文块 | 僧文正文块 |
|---|---:|---:|---:|
| [梵网经](https://www.tripitaka.online/api/sutta/17) | 200 | 213 | 213 |
| [沙门果经](https://www.tripitaka.online/api/sutta/122) | 200 | 171 | 171 |

未计标题块。站点地图有 4,157 个不同的页面 ID，脚本说明同数，第三方 README 部分位置为 4,154。存在仅有标题的页面，页面数不能等同独立经典数。

[寺院条款](https://mahamevnawa.lk/terms-use/)要求私人使用、限制另行上传，所列主要为官网讲法、文章、图片等，未明确列出独立站的经文数据库及 API。已核实五部经藏入口，未发现完整律、论藏的直接证据，亦不能排除另有纸本。

### 5. Simon Hewavitarne Bequest（SHB）

[律藏义注第一册](https://tipitaka.lk/library/143) PDF 第 6 页的 1985 年重印说明记载 49 册。Deegalle 论文第 30 页记为 1917–1952 年间出版。[PTS](https://palitextsociety.org/non-pts-editions-of-pali-texts/)说明这是僧伽罗字母的巴利义注。

[项目图书馆](https://tipitaka.lk/library/101) 01–49 连续，全部 PDF 通过首尾检查。整件下载的 [01 长部义注](https://tipitaka.lk/library/102) 456 页、[42 律藏义注](https://tipitaka.lk/library/143) 382 页、[49 分别论义注](https://tipitaka.lk/library/150) 391 页。论文记载首刊为《饿鬼事义注》，最后为《中部义注》第四册。图书馆排序与历史出版顺序不同。

### 6. 僧伽罗义注覆盖

[源码](https://github.com/pathnirvana/tipitaka.lk/tree/master/public/static/text)和 [v2.0 离线版](https://github.com/pathnirvana/tipitaka.lk/releases/tag/v2.0)均有 93 个义注文件、13,267 条巴利正文非空记录、13,242 条僧文正文非空记录。25 条记录整页僧文栏空白。

| 部类 | 已确认收录僧译 | JSON 数 |
|---|---|---:|
| 律 | 波罗夷、波逸提、大品、小品、附随 | 7 |
| 长部 | Sumaṅgalavilāsinī | 5 |
| 中部 | Papañcasūdanī | 7 |
| 相应部 | Sāratthappakāsinī | 6 |
| 增支部 | Manorathapūraṇī | 13 |
| 小部 | 小诵、法句、自说、如是语、经集、天宫事、饿鬼事、长老偈、长老尼偈、本生、大义释、小义释、无碍解道、譬喻、佛种姓、所行藏、导论 | 46 |
| 论 | 法集、分别、界论、人施设、论事、双论、发趣 | 9 |

另有《清净道论》anya-vm 两份文件，共 544 条记录均含僧文正文。

| 文件 | 僧文正文为空的 pageNum |
|---|---|
| atta-kn-ap-1-2 | 925、927、931、933、935、937、939、941、943、945、953、965 |
| atta-kn-bv | 37、39、41 |
| atta-kn-ud | 11、17、19、21、45、47、53 |
| atta-kn-vv-4 | 429 |
| atta-sn-5 | 269 |
| atta-vp-mv | 21 |

是否漏译、合译或分割造成空白仍待对勘。SHB 目录中的 Sutta Saṅgaha、Catu Bhāṇavāra、Mātikā 未见同名独立 JSON。SHB 与 CST 编排不同，不能据此断言缺译三册。

### 7. 复注

[《长部复注·戒蕴品》](https://tipitaka.lk/library/1378)原作者 Dhammapāla，僧文译者 Jinadāsa Goḍakanda，整件 238,196,531 字节、799 页，已查内页。[复注目录](https://tipitaka.lk/library/1004)另列不同类型的复注，共 39 件，不能全算作僧译。另见 [TipitakaPali 中部复注](https://tipitakapali.org/translation/si/s0201t.tik)，平台注明 AI 辅助，单列记录。

## 二、逐条核实结果

来源明文和文件实测为直接证据，建议表述含调查者的归纳。

| 编号 | 原说法 | 结论 | 问题 | 建议表述 | 来源链接 |
|---|---|---|---|---|---|
| A1 | 57 册巴僧对照 | 已证实 | 电子版发趣论有例外 | 40 卷 57 册，整体双语 | [项目](https://pathnirvana.github.io/tipitaka.lk/) |
| A2 | 校对及离线应用 | 已证实 | 网站偶有 403 | 持续校对，支持移动和桌面端 | [官网](https://tipitaka.lk/) · [安卓](https://play.google.com/store/apps/details?id=lk.tipitaka.main) |
| A3 | 可取数据及离线包 | 已证实 | 程序未运行 | 源码含 JSON，另有发行包 | [源码](https://github.com/pathnirvana/tipitaka.lk) · [发行](https://github.com/pathnirvana/tipitaka.lk/releases/) |
| A4 | IA 原版 PDF | 部分证实 | 文件请求 429 | 目录无断号，项目图书馆另有扫描本 | [IA](https://archive.org/details/tipitaka-sri-lanka) · [图书馆](https://tipitaka.lk/library/267) |
| A5 | CC BY-ND 4.0 | 已证实 | 有明确范围 | 仅列三类文本 | [项目](https://github.com/pathnirvana/tipitaka.lk/blob/master/LICENSE.md) · [CC](https://creativecommons.org/licenses/by-nd/4.0/legalcode.en) |
| A6 | path.nirvana@gmail.com | 已证实 | 商店文案为 pathnirvana@gmail.com | 许可中有点号，未测试送达 | [发行说明](https://github.com/pathnirvana/tipitaka.lk/releases/tag/v2.0) · [商店](https://github.com/pathnirvana/tipitaka.lk/blob/master/release/play-store/listing.md) |
| B1 | 48 册首部全译 | 部分证实 | 含注释类 | 据 Deegalle 为首部全译，正藏 38 册 | [论文](https://journals.sjp.ac.lk/index.php/vjhss/article/download/5937/4414#page=9) |
| B2 | 仅扫描，无电子文本 | 被推翻 | 旧字体和改编版需区分 | 有 HTML 和现代 JSON | [旧库](https://www.dhammatalks.net/tipitaka/) · [改编](https://github.com/pathnirvana/tipitaka.lk/tree/master/public/static/text-apz) |
| B3 | 寻找整套扫描 | 部分证实 | 1–38 未定位 | 39–48 已下载 | [书目](https://tipitaka.lk/library/623) |
| C1 | 在线阅读 | 已证实 | 动态加载 | 可读五部经藏 | [阅读站](https://www.tripitaka.online/) |
| C2 | 抓取、寺院版权、个人使用 | 部分证实 | 专门许可未核 | 两条抓取成功，公开分发另核 | [仓库](https://github.com/chrishanthacosta/tripitaka-online) |
| C3 | 官方授权及律论覆盖 | 部分证实 | 独立站条款不明 | 只确认经藏 | [条款](https://mahamevnawa.lk/terms-use/) · [书店](https://mahamegha.store/tripitaka-books/) |
| D1 | SHB 49 册 | 已证实 | 排序有别 | 僧伽罗字母巴利文 | [出版说明](https://tipitaka.lk/library/143) |
| D2 | IA 有三藏义注 | 部分证实 | IA 受阻 | PTS 列三组，替代目录可用 | [PTS](https://palitextsociety.org/non-pts-editions-of-pali-texts/) · [三组链接](shb/internet-archive/README.md) |
| D3 | 应用收僧译义注 | 已证实 | 不能按文件数折算册数 | 93 份 JSON | [应用说明](https://github.com/pathnirvana/tipitaka.lk/blob/master/release/play-store/listing.md) |
| D4 | 义注缺译 | 部分证实 | 空栏原因待查 | 记录 25 处整页空栏 | [坐标](audit/gaps.csv) |
| D5 | 义注巴利用 CST | 已证实 | 未逐字校勘 | SHB 扫描另列 | [官方文案](https://github.com/pathnirvana/tipitaka.lk/blob/master/release/play-store/listing.md) |
| E1 | SLTP 等版本 | 已证实 | 电子版与译本须分开 | SLTP 属巴利参照 | [SLTP](https://accesstoinsight.org/tipitaka/sltp/) · [其他版本](https://tipitaka.lk/library/682) |
| E2 | 复注僧译 | 已证实 | 未证实全套 | 至少一部人工译本可取 | [译本](https://tipitaka.lk/library/1378) |

## 三、下载实测

首尾检查指取开头 512 字节和末尾 1024 字节，检查 PDF 标识和 EOF。整件解析另比对文件长度，以 pdfinfo 取得页数，未逐页校勘。[全部 120 件记录](audit/scans.csv)含 18 件全文和 102 件首尾检查。

| 资源 | 实测及限制 |
|---|---|
| BJT | 项目 59/59 首尾，4 件全文。IA 仅目录可读。源码与 v2.0 ZIP 完整性通过。 |
| BJT 程序 | Linux ELF、Windows EXE 两份、macOS DMG 两份，字节数与发行页吻合，未运行。 |
| de Zoysa | 10/10 注释类 PDF 全文。旧 HTML 成功，整包 ZIP 404。现代改编版 190 份可解析。 |
| Mahamevnawa | 2/2 JSON 样本通过，未整站抓取。 |
| SHB | 49/49 首尾，3 件全文。IA 三组均未验证。 |
| SLTP | 经藏 39/39 UTF-8 HTML 链接返回 200。 |
| 复注 | PDF 样本 2/2 首尾，1 件全文。另有 AI 辅助 HTML。 |

### GitHub v2.0 离线版直接下载

| 文件 | 字节 | 链接 |
|---|---:|---|
| data.zip | 187,492,615 | [下载](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/data.zip) |
| tipitaka_lk_linux_intel | 14,826,928 | [下载](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/tipitaka_lk_linux_intel) |
| tipitaka_lk_macos_intel.dmg | 10,444,003 | [下载](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/tipitaka_lk_macos_intel.dmg) |
| tipitaka_lk_macos_m1m2.dmg | 9,525,423 | [下载](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/tipitaka_lk_macos_m1m2.dmg) |
| tipitaka_lk_windows_32bit.exe | 24,959,919 | [下载](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/tipitaka_lk_windows_32bit.exe) |
| tipitaka_lk_windows_intel.exe | 27,997,010 | [下载](https://github.com/pathnirvana/tipitaka.lk/releases/download/v2.0/tipitaka_lk_windows_intel.exe) |

### de Zoysa 注释类扫描本

按题名和分册对应，可能包括重印本。

| 论文册号 | 书名 | 页数 | 入口 |
|---|---|---:|---|
| 39 | Visuddhimagga 1 | 472 | [640](https://tipitaka.lk/library/640) |
| 40 | Visuddhimagga 2 | 393 | [642](https://tipitaka.lk/library/642) |
| 41 | Dīgha Nikāya Aṭṭhakathā 1 | 416 | [629](https://tipitaka.lk/library/629) |
| 42 | Dīgha Nikāya Aṭṭhakathā 2 | 432 | [630](https://tipitaka.lk/library/630) |
| 43 | Dīgha Nikāya Aṭṭhakathā 3 | 416 | [631](https://tipitaka.lk/library/631) |
| 44 | Majjhima Nikāya Aṭṭhakathā 1 | 416 | [632](https://tipitaka.lk/library/632) |
| 45 | Majjhima Nikāya Aṭṭhakathā 2 | 497 | [633](https://tipitaka.lk/library/633) |
| 46 | Majjhima Nikāya Aṭṭhakathā 3 | 377 | [634](https://tipitaka.lk/library/634) |
| 47 | Majjhima Nikāya Aṭṭhakathā 4 | 281 | [635](https://tipitaka.lk/library/635) |
| 48 | Saṃyutta Nikāya Aṭṭhakathā 1 | 409 | [644](https://tipitaka.lk/library/644) |

## 四、补充版本与来源差异

- [SLTP](https://accesstoinsight.org/tipitaka/sltp/) 镜像称其为公有领域电子文本。Tipitaka.lk 校对后的 BJT 数据另标 CC BY-ND 4.0。按具体来源记录。
- [Deegalle 论文](https://journals.sjp.ac.lk/index.php/vjhss/article/download/5937/4414)记载 All Ceylon Buddhist Congress 1939–1967 年的出版活动及 Śrī Pāda 未完成的出版工程。[图书馆](https://tipitaka.lk/library/682)列有相关分册。
- [GRETIL](https://gretil.sub.uni-goettingen.de/gretil.html)由 PTS 列为 BJT 罗马化来源，未验证整套。
- [简明版设计文档](https://github.com/pathnirvana/tipitaka.lk/blob/master/dev-docs/pitaka-flavor.md)列律、论及部分小部待补，实测快照已含这些部类。[维护者答复](https://ask.tipitaka.lk/si/q/46)称简明版已加入完整《发趣论》译文，BJT 栏仍为空。
- 第 48 册年代、正藏完成时间和经文页面数的差异分别见上文第 3、4 节。

## 五、核实记录

[扫描记录](audit/scans.csv) · [IA 清单](audit/IA-BJT.csv) · [48 册对应](audit/de-Zoysa.csv) · [760 条文本文件记录](audit/texts.csv) · [25 处空栏](audit/gaps.csv) · [39 个经藏链接](audit/SLTP.csv) · [发行包](audit/releases.csv) · [方法](audit/说明.txt)

源代码固定为 [dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5](https://github.com/pathnirvana/tipitaka.lk/commit/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5)。BJT、现代简明版、SHB 分别保留来源和许可记录。义注与 Mahamevnawa 的分发授权须单独核查。
