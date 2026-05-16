# 京剧剧本 PDF 可视化预处理结果

本目录由 `build_opera_visualization_dataset.py` 生成，面向后续可视化分析使用。

## 处理思路

1. 逐个读取 `京剧剧本` 目录中的 zip 包，不改变原始数据。
2. 从 PDF 中抽取正文，去掉页眉、页脚、页码等噪声。
3. 按剧目、主要角色、场次、台词、舞台说明拆分结构。
4. 生成适合可视化的扁平表：文档索引、行级文本、角色节点、角色共现边、场次/页/来源统计。
5. 对解析失败的文件单独记录在 `tables/conversion_errors.csv`，便于后续人工检查。

## 目录说明

- `markdown/`：每个 PDF 对应一个 Markdown，适合人工核查和全文预览。
- `tables/`：CSV 表，适合 ECharts、D3、Observable、Tableau、Power BI 或 Python/R 直接读取。
- `jsonl/`：部分核心表的 JSON Lines 版本，适合前端流式加载或检索。

## 关键表

- `tables/pdf_catalog.csv`：所有 PDF 的目录、来源、解析状态。
- `tables/plays_enriched.csv`：剧目级统计，含页数、角色数、台词数、舞台说明数、总字数和来源集合。
- `tables/lines.csv`：最细粒度的行级数据，可做关键词、台词长度、唱白方式分析。
- `tables/roles.csv`：剧目原始主要角色表。
- `tables/role_nodes.csv`：角色节点，可用于角色网络、排名、角色类型分布。
- `tables/role_edges_by_play.csv`：同一场次内共同出现的角色边，适合做单剧角色关系图。
- `tables/role_edges_global.csv`：跨剧目聚合后的角色共现边。
- `tables/scene_stats.csv`：场次级统计，适合做剧情结构、场次节奏图。
- `tables/page_stats.csv`：页级统计，适合做文本密度走势。
- `tables/method_totals.csv` / `tables/method_stats.csv`：唱、念、白等方式统计。
- `tables/collection_stats.csv`：按来源文献集合聚合的统计。

## 本次结果

- 成功转换 PDF：6
- 解析错误 PDF：0
- 剧目记录：6
- 角色记录：31
- 行级文本记录：1400
