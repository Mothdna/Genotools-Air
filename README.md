# Genotools Air · 基因数据转码器

单文件 Web 应用（HTML + 内嵌 Web Worker），在浏览器本地把 BAM / 商业芯片 TXT / GSE 芯片数据转成 PLINK、EIGENSTRAT、AADR 格式。所有解析与写盘都在本机 Worker 里完成，**数据不上传、不联网**，双击打开即可用。

当前版本：**v2.32.0**

## 功能模块

| 板块 | 输入 | 输出 |
| --- | --- | --- |
| BAM→PLINK/EIGENSTRAT | BAM (+BAI) + 参考位点集（1240K / 2M 面板） | `.bed/.bim/.fam`、`.snp/.ind/.geno`、`.tgeno/.anno`、`.vcf` |
| GENOTYPE→GENOTYPE | 芯片基因型 TXT（含 GenomeStudio 6 列一组格式） | 重编码后的基因型 TXT / PLINK |
| GENOTYPE→TXT | PLINK / EIGENSTRAT | 基因型 TXT |
| GSE→PLINK/TXT | GEO 系列矩阵 + 平台注释 + rs 模板 | PLINK / TXT |
| TXT→HO PLINK/EIGENSTRAT | 23魔方等商业芯片 TXT（多文件 = 多样本） | `.bed/.bim/.fam`、`.snp/.ind/.geno`、`.tgeno/.anno`、`.sample.txt` |

## 快速开始

1. 下载仓库，双击 `index.html`（或部署到 GitHub Pages，见下）。
2. 选「TXT→HO PLINK/EIGENSTRAT」，填群体名（建议用 ASCII，如 `NANTAIHU`）。
3. 拖入若干 txt，每个文件按一个样本处理；设输出前缀、勾选需要的格式，点「开始转码」。
4. 结果区给出统计（位点 / 样本 / 缺失率 / 杂合率 / 过滤计数 / 用时）与下载链接，`.HO.zip` 内含全套文件。

想先试跑：拖入 `examples/mini_23mofang.txt`，群体名填 `DEMO`，应得到 **59 位点 / 1 样本 / 无效 16 位点 / 用时 0.01 s**。

## 输出编码约定

- `.bim`：第 5 列 A1、第 6 列 A2，取该位点观测到的两个碱基（先出现的记为 A1）；单样本位点两个碱基相同即为同型。
- `.bed`：`00` = A1/A1，`01` = 缺失，`10` = 杂合，`11` = A2/A2。
- `.snp`：`ID CHR CM POS REF ALT`，其中 REF = A2、ALT = A1。
- `.geno`：**标准 EIGENSTRAT**，每基因型 1 字节、行末换行；`0` = REF/REF，`1` = REF/ALT，`2` = ALT/ALT，`9` = 缺失。ADMIXTURE / convertf / smartpca 可直接读。
- `.tgeno`：勾选「AADR 二进制 .geno」时额外产出，48 字节头 + 2-bit 打包的 TGENO 格式。
- 位点按染色体序号 + 位置排序，直接满足 plink 的 `split chromosome` 约束。

## v2.32.0 修复（重要）

1. **TXT 表头误判**：23魔方 txt 前 51 行是散文注释，原先第 1 行 `# 23MoFang SNP Genotype Data` 中的独立单词 `SNP` 会被当成表头，导致 3 个伪样本、CHR 取错列、POS = -1、等位基因全 -1，最终输出 0 位点（bim/snp 1 字节、bed 3 字节）。现要求表头含 Tab/逗号、≥3 列、第一列为 rsid/snp/id，且至少 2 个已知列名；流式解析路径（>80 MB）同步修正，并新增「解析后 0 位点」硬失败提示。
2. **多文件等位基因冲突**：旧合并逻辑中，某样本位点碱基与已有样本不同即被判缺失。实测 2 个样本时第 2 个样本缺失率 27.6%，23 个样本会更高。现按 chr:pos 取各文件观测碱基并集（≤2 个），各文件按自身 A1/A2 重新编码到合并后的 A1/A2；并集超过 2 个才整位点丢弃（计入 `merged.conflicts`）。
3. **`.geno` 格式错位**：勾选 TGENO 时 `.geno` 被写成打包格式，却仍与 `.snp/.ind` 一起当 EIGENSTRAT 交付。现在 `.geno` 恒为标准 EIGENSTRAT，TGENO 单独输出 `.tgeno`。

## 验证数据

南太湖 23 例（23魔方 txt，每文件约 822,200 行，合计 48.2 MB）：

| 指标 | 数值 |
| --- | --- |
| 输出位点 | 787,828（丢弃 indel / 多等位 / 全缺失 36,062） |
| 样本数 | 23 |
| 全矩阵缺失率 | 1.05% |
| 多态位点杂合率 | 18.22% |
| 单样本缺失率 | 0.66% – 2.14%（中位 0.89%，按 .bed 逐格统计） |
| plink 校验 | `23 samples / 787,828 variants loaded`，`--freq` `--missing` 无报错；注意 plink2 的 `--missing` 会排除单等位位点、给出的缺失率偏低，权威值以 `tests/check_plink.py` 逐格统计为准 |
| 逐格比对 | 10 位点 × 23 样本 = 230/230 与原始 txt 一致（含 X / Y / MT） |
| 用时 | 49.6 s（Chrome，2 线程） |

## 目录结构

```
index.html                 应用本体（自包含，无外部依赖）
docs/encoding.md           输出格式与编码细节
examples/mini_23mofang.txt 迷你测试数据（51 行注释 + 表头 + 80 行，可直接拖入）
tests/check_plink.py       bfile 校验脚本（计数 / 缺失率 / 与 txt 逐格比对）
.github/workflows/pages.yml  GitHub Pages 自动发布
```

## 部署到 GitHub Pages

推送到 GitHub 后在仓库 Settings → Pages 选择 "GitHub Actions"，workflow 会把 `index.html` 发布为站点根页面。之后直接访问 `https://<user>.github.io/<repo>/`。

## 已知限制

- 每个文件按一个样本处理，样本名默认取文件名。
- 群体名用中文时，zip 内文件名会被 ASCII 清洗（`HO_南太湖` → `HO__.bed`），建议群体名用英文。
- 单次转码的基因型矩阵上限 4 亿个（位点 × 样本），超出会提示分批。
- 浏览器侧解析依赖内存，上百个 20 MB 文件建议分批。

## 许可证

MIT，见 `LICENSE`。
