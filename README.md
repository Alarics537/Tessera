# Tessera

**用文件夹管理科研项目，从原始数据做到论文图。**  
**Keep each research project in a folder, from raw data to the published figure.**

[下载 Windows 版 · Download for Windows](https://github.com/Alarics537/Tessera/releases/latest) · [中文](#中文) · [English](#english) · [界面预览 · Screenshots](#screenshots) · [支持研织 · Donate](#support)

打开已有实验文件夹就能开始。查看原图、核对测序峰图、分析数据，再把统计图、显微照片和 Western blot 条带放到同一张图版。调整图框宽度时，文字仍保持设定的字号。

Open an existing experiment folder. Review images and sequence traces, analyze data, and arrange plots, micrographs, and Western blots on one page. Resize a plot while keeping its labels at the point size you chose.

![A Tessera figure combining plots, Western blots and microscopy images](docs/screenshots/figure-layout.png)

## 中文

### 一个项目，一个真实文件夹

已有几年的实验目录，也可以直接用。打开项目文件夹，把现有子目录分别指定为 **实验数据**、**投稿源数据** 和 **文稿与组图**。指定分类只记录对应关系，原文件保留在原处。新建项目时，Tessera 可以直接建好这三类目录。

- 在目录树中浏览文件，给实验加日期、标签和备注，常用项目可在首页置顶。
- 要把项目带到另一台电脑，复制整个文件夹并保留隐藏的 `.researchdesk` 目录。另存到项目外的文件也要单独带上。
- 只想看一张图或处理一份表格时，从首页直接打开工具，无需新建项目。

![Project folders, files and experiment notes in Tessera](docs/screenshots/project-workspace.png)

### 把图从 50 mm 改成 80 mm，字号仍是 6 pt

同一张图要放在单栏和跨栏两个位置时，在**科研绘图**里拖动图框或输入毫米尺寸。Tessera 会按新空间重新安排绘图区、坐标和图例，保留设定的字号和线宽。下图用同一份模拟数据、同一显示比例绘制，两张图的高度相同。

![The same simulated data as 50 mm and 80 mm plots, both with 6 pt text](docs/screenshots/resize-comparison.png)

**先看示例，再换成自己的数据。** 打开「科研绘图 → 示例数据」，可预览 10 张图并添加为新图。柱状图、均值散点图、箱线图和小提琴图可共用一张数据表。按类别比较趋势时选均值折线图，时间点间距不等时选 XY 折线图。保存 `.tplot` 可保留多张图及各自的数据和设置。

### 查看不同图片，排成一张图版

| 文件或图像 | 查看与整理 | 排版与交付 |
| --- | --- | --- |
| 显微图、荧光图、相机照片 | 浏览 PNG、JPEG、BMP，切换 TIFF 页或 GIF 帧。可标定、测面积和长度、做配对测量、计数或查看线扫描。 | 把所选图片或页面送入指定图版。一起缩放显微图和可编辑标注时，文字保持字号，标尺随图改变长度并保持线宽。 |
| Western blot | 从同一张原膜裁出多条条带，标明泳道、抗体和分子量。 | 将条带排进图版，另存带裁剪区域标记的原膜归档 PDF，便于回查。 |
| 数据图与 qPCR 结果 | 从 Excel 或 CSV 导入数据，核对重复、参照组和统计结果。 | 把图表加入图版，微调图例、样本数和比较标记，也可单独导出 PDF 或 SVG。 |

在 **Figure 组图** 里可按毫米设定页面、对齐面板、等距分布并添加面板字母。保存 `.tfig` 便于后续修改。可以保留含编辑数据的 PDF，投稿时另导出精简 PDF。已写进图片像素的文字会跟着像素缩放，保留可编辑标注才能单独控制字号。

### 习惯用 SnapGene 查看质粒和测序结果？

[SnapGene 官方功能对照](https://www.snapgene.com/snapgene-viewer/)列出了免费 Viewer 模式的图谱、峰图查看与特征注释，也区分了完整版提供的序列编辑、比对和克隆模拟。Tessera 适合在同一个项目中**从质粒图谱追到原始峰图，再整理可交付的图片和记录**。

1. **从图谱找位置。** 打开 `.dna`、GenBank 或 FASTA，切换环形图谱与碱基序列，查看特征、引物和酶切位点。
2. **从差异回看原峰。** 多条 AB1 读段可分别展开，各自保留浏览位置。从差异表返回对应读段，点击碱基核对原始编号、参考坐标、质量值和所属特征。
3. **把复核过程留在项目里。** `.tseq` 可保存原始 AB1、注释、引物及比对。调整图谱标签后，可导出 PDF 或 SVG。与 SnapGene 交换 `.dna` 时，主要传递 DNA、特征及引物，专有克隆历史和比对记录不保证往返保留。

### 开始使用

从 [Releases](https://github.com/Alarics537/Tessera/releases/latest) 下载 Windows 压缩包，完整解压后运行 `Tessera.exe`。按 **F1** 打开离线手册。随包的「示例与教程」包含模拟项目和可编辑的绘图示例。以下界面均使用英文和模拟数据。

## English

### One project, one folder

Open the folder you already use for an experiment. Assign existing subfolders to **Experiment data**, **Source data for publication**, or **Manuscripts and figures**. Assigning a category records a mapping and leaves the files in place. Tessera can also create these three folders for a new project.

Browse source files alongside dates, tags, and notes. Pin projects you often revisit. To move a project, copy the whole folder, including the hidden `.researchdesk` directory. Back up files you saved outside the folder separately. For a quick measurement or plot, launch a tool directly from the home screen.

### Resize a plot and keep the type at 6 pt

[Compare the 50 mm and 80 mm plots above](docs/screenshots/resize-comparison.png). Both use the same simulated data, height, and display scale. In the plot editor, drag the frame or enter its dimensions in millimeters. The axes, plot area, and legend adjust to the available space while text and strokes keep their specified sizes.

Start with **Example data** to preview ten charts. Add one as a new chart and edit its table. Switch among bar, mean dot, box, and violin plots. Use mean lines for equally spaced categories or XY lines for irregular sampling times. A `.tplot` file keeps multiple charts together with their data and settings.

### Review images and lay out a figure

| Material | Review | Figure layout |
| --- | --- | --- |
| Micrographs, fluorescence images, and photos | Browse PNG, JPEG, and BMP files, switch TIFF pages or GIF frames, calibrate distances, measure paired regions, count objects, or inspect line scans. | Send the selected image or page to a figure. When you resize a micrograph with its editable labels and scale bar, text keeps its point size and the bar changes length while retaining its stroke weight. |
| Western blots | Crop several bands from one membrane and label lanes, antibodies, and molecular weights. | Arrange bands in a figure and keep an original-membrane PDF with the crop regions marked. |
| Plots and qPCR results | Import Excel or CSV tables and review replicates, controls, and comparisons. | Add charts to a figure, move legends and comparison labels, or export individual plots as PDF or SVG. |

Set the page size in millimeters, align panels, distribute them evenly, and add panel letters. Save a `.tfig` file for revisions. You can keep a PDF with editing data and export a separate clean PDF for submission. Text already embedded in image pixels scales with the pixels. Keep labels editable for independent size control.

### Coming from SnapGene?

[SnapGene’s feature comparison](https://www.snapgene.com/snapgene-viewer/) distinguishes map and trace viewing and feature annotation in free Viewer mode from sequence editing, alignment, and cloning simulation in the full product. Tessera connects map review, trace inspection, and figure preparation within your experiment folder.

1. **Find a position.** Open a `.dna`, GenBank, or FASTA file. Switch between a circular map and base-level sequence view to inspect features, primers, and restriction sites.
2. **Return to the original trace.** Each AB1 read has its own view and scroll position. Jump from the differences table to the matching peak. Select a base to compare the original read number, reference coordinate, quality, and feature.
3. **Keep the evidence with the project.** A `.tseq` file preserves the original AB1 reads, annotations, primers, and alignment. Reposition map labels and export PDF or SVG. Use `.dna` for basic sequence, feature, and primer exchange. Proprietary cloning history and alignments may not round-trip.

### Get started

Download the Windows ZIP from [Releases](https://github.com/Alarics537/Tessera/releases/latest), extract the entire folder, and run `Tessera.exe`. Press **F1** for the offline handbook. The download includes simulated projects and an editable ten-chart workbook. Select **语言 / Language → English** for the main English interface. Some advanced controls remain in Chinese.

## Screenshots

*英文界面，模拟数据。 All previews use simulated data in the English interface.*

### 预览并添加示例 · Preview and add a chart

![Ten examples and the live mean line chart preview](docs/screenshots/example-gallery.png)

### 科研绘图 · Scientific plotting

![Data, chart preview and styling controls side by side](docs/screenshots/scientific-plotting.png)

### 序列与测序 · Sequences and traces

![Circular plasmid map and feature list](docs/screenshots/sequence-workspace.png)

### qPCR 表达分析 · qPCR expression analysis

![Simulated qPCR data and controls](docs/screenshots/qpcr-analysis.png)

## Support

感谢你使用研织。可通过 [Ko-fi](https://ko-fi.com/alarics537) 支持开发，或在软件的「帮助 → 捐助 / Donate」中查看微信支付选项。

Thank you for using Tessera. You can support development on [Ko-fi](https://ko-fi.com/alarics537) or find WeChat Pay under **Help → Donate**.
