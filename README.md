# 京剧 PDF 转换样例结果说明

这个目录是批量转换脚本的试跑结果。当前只转换了前 6 个 PDF，用来验证“PDF 转结构化数据”的效果。原始 PDF 不适合直接分析；这里已经把它拆成了剧目、角色、场次、台词、舞台说明、角色关系等多张表。

## 当前样例规模

| 指标 | 数量 |
| --- | ---: |
| 成功转换 PDF | 6 |
| 转换失败 PDF | 0 |
| 剧目记录 | 6 |
| 角色记录 | 31 |
| 行级文本 | 1400 |

样例剧目包括《空城计》《洪羊洞》《三娘教子》《乌盆计【后本】》《打鼓骂曹》《捉放曹》。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `tables/` | CSV 表，后续分析最推荐使用。 |
| `json/` | CSV 的 JSON 数组版本，适合前端或接口读取。 |
| `jsonl/` | 核心数据的 JSON Lines 版本，适合 NLP、检索、向量化。 |
| `markdown/` | 每个 PDF 转换后的 Markdown，适合人工检查。 |
| `conversion_summary.json` | 本次转换的数量摘要。 |
| `README.md` | 当前说明文档。 |

## 推荐先看哪几个文件

如果只是想快速理解数据，按这个顺序看：

1. `tables/plays_enriched.csv`：每个剧目一行，先看整体规模。
2. `tables/lines.csv`：每句台词/每条舞台说明一行，这是最核心的数据。
3. `tables/role_nodes.csv`：每个角色一行，适合做角色排名和节点图。
4. `tables/role_edges_by_play.csv`：角色之间的关系边，适合直接画网络图。
5. `markdown/01000000/01001001_空城计.md`：看单个剧本的人工可读版。

## 核心表 1：`tables/plays_enriched.csv`

剧目级总表。每个剧目一行，适合做剧目列表、总体统计、排序和筛选。

| 字段 | 含义 | 示例 |
| --- | --- | --- |
| `play_id` | 剧目编号，来自 PDF 文件名前半部分 | `01001001` |
| `play_name` | 剧目名称 | `空城计` |
| `source_zip` | 来源 zip 文件 | `01000000.zip` |
| `pdf_file` | 原始 PDF 文件名 | `01001001_空城计.pdf` |
| `collection` | 来源文献集合 | `《戏考》` |
| `collection_note` | 来源备注 | `《戏考》` |
| `page_count` | PDF 页数 | `5` |
| `role_count` | 识别出的主要角色数量 | `7` |
| `line_count` | 台词行数量 | `114` |
| `stage_direction_count` | 舞台说明数量 | `38` |
| `total_char_count` | 正文总字数 | `2425` |

可以用来做：

- 不同剧目的文本长度对比。
- 剧目角色数量排名。
- 台词和舞台说明比例分析。
- 来源集合之间的规模对比。

## 核心表 2：`tables/lines.csv`

行级文本表。它是最重要的一张表，因为每句台词、每条舞台说明都被拆成了一行。

| 字段 | 含义 | 示例 |
| --- | --- | --- |
| `play_id` | 剧目编号 | `01001001` |
| `play_name` | 剧目名称 | `空城计` |
| `page` | PDF 页码 | `1` |
| `scene` | 场次 | `【第一场】` |
| `row_type` | 行类型，常见值为 `场次`、`台词`、`舞台说明` | `台词` |
| `role` | 说话角色。舞台说明通常为空 | `诸葛亮` |
| `method` | 表演方式，如 `唱`、`念`、`白`、`说明` | `念` |
| `content` | 正文内容 | `兵扎祁山地，要擒司马懿。` |
| `char_count` | 当前行正文字数 | `12` |

可以用来做：

- 搜索某个角色所有台词。
- 统计每场台词量。
- 分析唱、念、白的比例。
- 提取关键词、主题词、情感词。
- 训练或调用 NLP 模型做主题分析、人物性格分析。

示例用途：

```python
import pandas as pd

lines = pd.read_csv("tables/lines.csv")
kongchengji = lines[lines["play_name"] == "空城计"]
zhugeliang = kongchengji[kongchengji["role"] == "诸葛亮"]
print(zhugeliang[["scene", "method", "content"]].head())
```

## 核心表 3：`tables/roles.csv`

角色原始表。来自剧本开头的“主要角色”部分。

| 字段 | 含义 | 示例 |
| --- | --- | --- |
| `play_id` | 剧目编号 | `01001001` |
| `play_name` | 剧目名称 | `空城计` |
| `role` | 角色名 | `诸葛亮` |
| `role_type` | 行当 | `老生` |

可以用来做：

- 行当分布统计。
- 生、旦、净、丑等类型对比。
- 为角色网络节点上色。

## 核心表 4：`tables/role_nodes.csv`

角色节点统计表。每个剧目中的每个角色一行，已经统计好台词量和字数。

| 字段 | 含义 |
| --- | --- |
| `node_id` | 角色节点 ID，格式为 `play_id|role` |
| `play_id` | 剧目编号 |
| `play_name` | 剧目名称 |
| `role` | 角色名 |
| `role_type` | 行当 |
| `speech_rows` | 该角色台词行数 |
| `speech_char_count` | 该角色台词总字数 |
| `method_count` | 该角色使用过的表演方式数量 |
| `methods` | 表演方式统计，如 `白:35;唱:12` |

可以用来做：

- 角色重要性排序。
- 网络图节点大小。
- 行当颜色映射。
- 某角色唱、念、白方式分析。

## 核心表 5：`tables/role_edges_by_play.csv`

角色关系边表。规则是：如果两个角色在同一场次都出现过台词，就认为他们在该场存在互动或共现关系。

| 字段 | 含义 |
| --- | --- |
| `play_id` | 剧目编号 |
| `play_name` | 剧目名称 |
| `source` | 关系起点角色 |
| `target` | 关系终点角色 |
| `weight` | 共现强度。同场共现次数越多，数值越大 |
| `scene_count` | 共同出现过的场次数 |
| `scenes` | 共同出现的场次列表 |

可以用来做：

- 单个剧目的角色关系网络。
- 节点为角色，边为关系，`weight` 控制边粗细。
- 比较不同剧目的网络密度、中心角色、角色团簇。

注意：这里的关系是“同场共现关系”，不是人工标注的亲属、敌对、君臣等语义关系。后续可以结合台词内容继续细分关系类型。

## 核心表 6：`tables/scene_stats.csv`

场次级统计表。每个剧目的每个场次一行。

| 字段 | 含义 |
| --- | --- |
| `play_id` | 剧目编号 |
| `play_name` | 剧目名称 |
| `scene` | 场次 |
| `line_rows` | 当前场总行数 |
| `speech_rows` | 当前场台词行数 |
| `stage_rows` | 当前场舞台说明行数 |
| `char_count` | 当前场正文总字数 |
| `role_count` | 当前场出场角色数 |

可以用来做：

- 剧情节奏图。
- 每场文本密度变化。
- 台词与舞台说明比例变化。
- 出场角色数量随场次变化。

## 其他表说明

| 文件 | 说明 |
| --- | --- |
| `tables/pdf_catalog.csv` | PDF 文件目录和转换状态。用于检查哪些 PDF 已处理、是否出错。 |
| `tables/plays.csv` | 原始剧目统计表，比 `plays_enriched.csv` 少一些来源和总字数字段。 |
| `tables/page_stats.csv` | 页级统计，可看每页文本密度。 |
| `tables/method_stats.csv` | 按剧目统计每种表演方式的台词数量。 |
| `tables/method_totals.csv` | 所有样例剧目中唱、念、白等方式的总体统计。 |
| `tables/role_edges_global.csv` | 跨剧目聚合后的角色共现关系。样例较小时仅供参考。 |
| `tables/collection_stats.csv` | 按来源集合统计剧目数量、台词量、字数等。 |
| `tables/collections.csv` | zip 文件与来源集合的映射关系，来自 `数据说明.xlsx`。 |
| `tables/conversion_errors.csv` | 解析失败文件列表。当前样例为空。 |

## JSON 和 JSONL 怎么用

`json/` 目录中每个文件都对应 `tables/` 中的一张 CSV。例如：

- `json/lines.json` 对应 `tables/lines.csv`
- `json/role_nodes.json` 对应 `tables/role_nodes.csv`
- `json/role_edges_by_play.json` 对应 `tables/role_edges_by_play.csv`

如果做前端可视化，直接读取 JSON 会更方便。如果做大规模文本处理，建议用 `jsonl/`，因为它是一行一个 JSON 对象，适合流式处理。

## Markdown 文件怎么看

`markdown/` 中每个 PDF 会生成一个 `.md` 文件。Markdown 文件一般包含：

1. 剧目信息表。
2. 主要角色表。
3. 台词正文表。

它不是给程序批量分析的主格式，而是用来人工核查：比如确认某个角色、某一场、某句台词有没有被正确识别。

## 这批数据下一步可以怎么做

结合赛题要求，可以从这些表继续做：

| 赛题方向 | 推荐使用的表 |
| --- | --- |
| 角色行当归属、角色特征分析 | `roles.csv`、`role_nodes.csv`、`lines.csv` |
| 主要角色关系网络 | `role_nodes.csv`、`role_edges_by_play.csv` |
| 主题表达和关键词分析 | `lines.csv`、`jsonl/plays_enriched.jsonl` |
| 叙事结构和剧情节奏 | `scene_stats.csv`、`page_stats.csv`、`lines.csv` |
| 角色关系、主题、叙事联动分析 | `role_edges_by_play.csv`、`scene_stats.csv`、`lines.csv` |

## 全量处理提醒

当前目录只是前 6 个 PDF 的试跑结果。全量处理时请运行脚本目录中的 `batch_convert_opera_pdfs.py`，并将参数 `--limit 0`。

