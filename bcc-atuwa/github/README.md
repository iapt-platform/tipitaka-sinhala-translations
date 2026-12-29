# BCC 僧伽罗义注 · 结构化义注

[返回版本目录](../README.md)

[文本目录](https://github.com/pathnirvana/tipitaka.lk/tree/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/public/static/text)中 93 个 `atta-*.json`。另存 `anya-vm` 样本供《清净道论》对照，其具体印本另核。完整源码 ZIP 见 [BJT](../../bjt/github/samples/README.md)。详见[条目空栏](../../audit/entry-gaps.csv)。

[本地样本清单与 SHA-256](samples/README.md)

## 直接读取僧文与巴利文

[首页源码](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/web/src/views/Welcome.vue#L3-L10)将义注的僧文译文归于 BCC 印本，巴利底本归于 CST。Tipitaka.lk 将两种语言分别存为 Unicode 文本，均使用僧伽罗字母。按字段识别语言，无需 OCR。

从仓库根目录运行以下 Python 3.10+ 示例，读取本地样本中首个两侧都有正文的段落。若只有 Git 清单，可使用[同名 JSON](https://raw.githubusercontent.com/pathnirvana/tipitaka.lk/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/public/static/text/atta-kn-bv.json)放在示例路径。

```python
import json
from pathlib import Path

path = Path("bcc-atuwa/github/samples/atta-kn-bv.json")
book = json.loads(path.read_text(encoding="utf-8"))
for page in book["pages"]:
    pairs = zip(page["pali"]["entries"], page["sinh"]["entries"], strict=True)
    for index, (pali, sinh) in enumerate(pairs):
        if pali["type"] == "paragraph" and pali["text"].strip() and sinh["text"].strip():
            print(path.name, page["pageNum"], index)
            print(pali["text"])
            print(sinh["text"])
            break
    else:
        continue
    break
```

下标只定位同页条目。对齐 WikiPali 时应保留空栏及原始下标，避免先过滤一侧空值造成错位。

| 义注 | JSON 文件 | 有僧文的页面记录 / 总记录 | 巴利非空条目 | 同位置僧文空栏 |
|---|---:|---:|---:|---:|
| 律藏 | 7 | 1,035 / 1,036 | 6,279 | 229 |
| 经藏 | 77 | 11,103 / 11,127 | 75,257 | 2,607 |
| 论藏 | 9 | 1,104 / 1,104 | 6,604 | 260 |
| **合计** | **93** | **13,242 / 13,267** | **88,140** | **3,096** |

源码快照和 v2.0 离线包分别解析，结果相同。整页正文空白 25 条，已包含在条目空栏统计中。[书目与授权核查](../../D6-BCC.md)说明了哪些印本尚未对应到独立文件。项目的 CC BY-ND 4.0 声明未覆盖这部分译文。
