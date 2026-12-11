# 基因数据转码器 · v2.33.3

单文件、纯前端的基因数据格式互转工具。所有计算在浏览器本地完成，文件不上传服务器。

- 入口文件：`index.html`（自包含，无 CDN、无外部依赖，可直接放 GitHub Pages）
- 支持：BAM/CRAM → PLINK / EIGENSTRAT / VCF，VCF / PLINK / EIGENSTRAT / HapMap / CSV / TXT 互转，TXT → Human Origins，GEO 矩阵处理，FASTQ 报告
- 语言：中/英自动跟随浏览器

## 部署到 GitHub Pages

1. 把 `index.html` 复制进你的 Pages 仓库（根目录，或 `/你的工具目录/`）
2. 若站点入口文件名不是 `index.html`，直接改成你原来的文件名覆盖
3. `git add . && git commit -m "update converter to v2.33.3" && git push`
4. 等 Actions 部署完成（约 1 分钟），强刷页面（Ctrl/Cmd+Shift+R）确认右上角版本号显示 `2.33.3`

不要用 GitHub 网页编辑器直接粘 1 MB 的 HTML，容易截断；请用 git 推送或网页上传文件。

## v2.33.3 更新

- 最后一个板块更名：TXT→HO PLINK/EIGENSTRAT → **TXT→PLINK/EIGENSTRAT**

## v2.33.2 更新

- GSE 板块更名为 **GSE→GENOTYPE**，并前移为第二个板块（顺序：BAM→PLINK/EIGENSTRAT · GSE→GENOTYPE · GENOTYPE→GENOTYPE · GENOTYPE→TXT · TXT→HO）
- GSE 板块移除 TXT / TXT（按样本拆分）两个出口，仅保留 PLINK 二进制、PLINK 文本、EIGENSTRAT、VCF、CSV
- 页面顶部不再展示版本更新徽标，只保留功能说明标签

## v2.33.1 更新

- **修复**：下载区「下载全部（ZIP）」按钮被内联 SVG 图标撑成 222 px 高的巨型色块（图标未设尺寸，按默认 300×150 渲染）；现固定 16 px 图标、40 px 行高
- **修复**：大文件场景下「单个文件最大 xx MB」提示挤进网格单格，把相邻的 `.fam` 下载链接拉高到 99 px；现提示独占整行，所有下载按钮等高
- 版本徽标更新

## v2.33.0 更新

- **ZIP 全量导出恢复**：任何大小的输出都提供「下载全部（ZIP）」，不再因体积跳过打包
- **ZIP 改用 deflate 压缩**：>1 MB 的成员用 `CompressionStream('deflate-raw')` 压缩（method 8），不支持时自动回退 STORE；44.6 MB 样例包压到 19.7 MB
- **CRC32 改查表法**：由逐位运算（每字节 8 次内循环）改为 256 项查表，打包阶段约快 8 倍
- **VCF 解析快路径**：`FORMAT` 为 `GT` 时跳过 split/indexOf
- **修复**：（自查中发现）压缩 ZIP 的中央目录字段偏移写错，会导致部分解压器 CRC 校验失败

## v2.32.2–2.32.3 更新

- 清除历史版本误写入源文件的 23 个假文件卡、假结果面板、9 条失效 blob 链接与假抓包记录；增加启动自检，避免 DOM 被回写污染
- 修复窄屏文件卡布局
- 把 VCF 误拖进 TXT 面板时的提示改为「这是 VCF 文件，请切到 GENOTYPE → GENOTYPE」

## 实测（v2.33.1）

| 项目 | 结果 |
|---|---|
| tyc.recode.vcf.gz（248 样本 × 517,744 记录）→ PLINK | 15.9–16.5 s，输出 517,743 位点（跳过 1 个 2 bp MNP） |
| 同上 ZIP 下载 | 19.7 MB，解压 CRC 全通过 |
| 与官方 PLINK 1.9 结果对拍 | 517,743/517,743 位点频率与等位基因完全一致 |
| 首屏审计 | 0 个假文件卡，无超尺寸 SVG，无 JS 报错 |
| HO 链路（mini_23mofang.txt） | 59 位点 / 10 个下载 / 0 报错 |

## 已知限制

- 手机端内存有限：30 MB 级 BED 输出需要 ~500 MB JS 堆；8 GB 内存手机可完成，但建议关闭其他标签页
- 单文件直下仍走 Blob：若浏览器（尤其 Via/部分 WebView）不支持大 Blob 下载，优先下 ZIP
- 只处理常染色体 + X/Y/MT 的 SNP/ indel 简单表示；多等位、2 bp 以上 MNP 会被跳过并计数
