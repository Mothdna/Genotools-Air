# Changelog

## v2.32.0

修复三项导致输出不可用的问题：

- **TXT 表头误判**：`# 23MoFang SNP Genotype Data` 这类散文注释行被当成表头，产生伪样本、CHR/POS 取错列、等位基因全 -1，最终 0 位点。新增 `gcIsTxtHeader()` 严格判定（Tab/逗号分隔、≥3 列、首列 ID、≥2 个已知列名），`parseTxt` 两遍解析与 `parseTxtStream` 的 `#` 分支同步修正；新增「解析后位点为 0」硬失败提示。
- **多样本等位基因冲突**：旧逻辑在 `gcMergeDatasets` 中遇到同一位点碱基不一致即丢弃该样本基因型（2 样本实测缺失率 27.6%）。改为按位点取碱基并集（≤2 个）并重新编码；并集 >2 的位点整位点丢弃。
- **`.geno` 格式错位**：EIGENSTRAT 输出曾被 TGENO 打包格式顶替。现在 `.geno` 恒为标准 EIGENSTRAT，TGENO 单独输出 `.tgeno`。

## v2.31.0 及更早

- 板块一新增 `.bai` 索引支持与 GSE 流程优化。
- 历史版本见页面右下角版本标记。
