# 中国科学院大学研究生学位论文中期报告 LaTeX 模板

本模板基于中国科学院大学研究生学位论文中期报告 Word 模板和 [ucasproposal](https://github.com/mohuangrui/ucasproposal) 修改而来，支持中英文摘要、自动目录、双导师信息、报告提纲及双面打印，方便使用 LaTeX 的同学撰写中期报告。

📄 [样本预览](https://github.com/MingfuYAN/UCAS-Interim/blob/main/中期报告样本.pdf)　·　📝 [Overleaf 在线编辑](https://www.overleaf.com/read/thwmmpbckgfh#33f55f)　·　📦 [下载模板](https://github.com/MingfuYAN/UCAS-Interim/archive/refs/heads/main.zip)

> [!NOTE]
> 本模板为非官方模板，不同年份及培养单位的格式要求可能有所不同，请以所在单位发布的最新文件为准。

## 快速开始

### 方法一：上传至 Overleaf（推荐）

1. [下载最新版本](https://github.com/MingfuYAN/UCAS-Interim/archive/refs/heads/main.zip)，或点击本页面右上角的 **Code → Download ZIP**。
2. 打开 [Overleaf](https://www.overleaf.com/) 或[中国科技云在线 LaTeX 编辑平台](https://sharelatex.cstcloud.cn/)，新建项目并上传 ZIP 文件。
3. 将编译器设置为 **XeLaTeX**，主文件设置为 `Thesis.tex`。
4. 编译并查看生成的 PDF。

### 方法二：复制 Overleaf 项目

1. 打开 [Overleaf 在线模板](https://www.overleaf.com/read/thwmmpbckgfh#33f55f)。
2. 将项目复制到自己的 Overleaf 账号下。
3. 修改相关内容并重新编译。

> Overleaf 在线模板可能未及时同步，建议优先使用 GitHub 仓库中的最新版本。

### 方法三：本地编译

安装 [TeX Live](https://tug.org/texlive/) 或 [MacTeX](https://tug.org/mactex/) 后，在项目根目录执行：

```bash
latexmk -xelatex Thesis.tex
```

也可以手动依次执行：

```bash
xelatex Thesis.tex
bibtex Thesis
xelatex Thesis.tex
xelatex Thesis.tex
```

编译完成后生成 `Thesis.pdf`。

## 使用说明

### 文件结构

| 文件或目录 | 说明 |
|---|---|
| `Thesis.tex` | 主文件，设置编译选项及文档结构 |
| `Tex/Frontinfo.tex` | 封面信息 |
| `Tex/Frontmatter.tex` | 中英文摘要及自动目录 |
| `Tex/Outline.tex` | 报告提纲 |
| `Tex/Mainmatter.tex` | 中期报告正文 |
| `Biblio/ref.bib` | 参考文献数据库 |
| `Img/` | 图片及校徽 |
| `Style/` | 模板样式、配置文件及填表说明 |
| `中期报告样本.pdf` | 编译生成的示例文档 |

通常只需修改 `Tex/` 目录下的相关文件及 `Biblio/ref.bib`。

### 1. 封面信息

在 `Tex/Frontinfo.tex` 中修改个人信息。

```latex
\newcommand{\mytitle}{中国科学院大学研究生学位论文中期报告题目}

\title{中国科学院大学研究生学位论文中期报告题目}
\author{闫明富}
\authorid{2022***}

\advisor{陈世峰、董超}
\advisortitle{副研究员、研究员}

\degree{硕士}
\degreetype{电子信息}
\major{计算机技术}
\field{计算机视觉}
\institute{中国科学院深圳先进技术研究院}
\chinesedate{2024~年~9~月}
```

- `\mytitle` 用于正文偶数页的页眉，请勿手动换行。
- `\title` 用于封面，题目较长时可使用 `\\` 手动换行，每行自动居中。
- `\institute` 同样支持使用 `\\` 手动换行。
- 学位类别、学科专业等信息请参照填表说明填写。

### 2. 单导师与双导师设置

**单导师**

```latex
\advisor{张三}
\advisortitle{研究员}
```

**双导师**

```latex
\advisor{张三、李四}
\advisortitle{研究员、副研究员}
```

双导师的姓名和职称请分别使用中文顿号 `、` 分隔，并保持顺序一致。

当姓名或职称较长时，模板会自动将两位导师的信息分行显示，确保姓名与职称一一对应。单行仍放不下时，文字会在对应栏内等比缩小。

### 3. 摘要、目录与报告提纲

模板提供两种排版方式，可根据所在单位的要求进行选择。

| 内容 | 默认模式 | 报告提纲模式 |
|---|:---:|:---:|
| 中文封面 | ✅ | ✅ |
| 填表说明 | ✅ | ✅ |
| 中文摘要 | ✅ | — |
| 英文摘要 | ✅ | — |
| 自动目录 | ✅ | — |
| 报告提纲 | — | ✅ |
| 正文及参考文献 | ✅ | ✅ |

#### 默认模式

保留中英文摘要和自动目录，无需额外设置。

在 `Tex/Frontmatter.tex` 中修改中英文摘要及关键词，目录会根据正文章节自动生成。

#### 报告提纲模式

2026 年秋季学期的《研究生学位论文中期报告》Word 附件在填表说明后列出了以下三项报告提纲，未提供独立的自动目录样式。

> 一、学位论文进展情况，存在的问题，已取得阶段性成果
>
> 二、下一步工作计划和内容，预计答辩时间
>
> 三、已取得科研成果列表（已发表、待发表学术论文、专利等）

如需使用该版式，在 `Thesis.tex` 中找到：

```latex
% \reportoutlinetrue
```

取消注释即可。

```latex
\reportoutlinetrue
```

启用后，报告提纲将替代中英文摘要和自动目录。提纲内容在 `Tex/Outline.tex` 中修改，不会随正文章节标题变化。

#### 只删除中英文摘要，保留自动目录

保持默认模式，在 `Tex/Frontmatter.tex` 中删除从“摘要”注释开始到“目录”注释之前的内容，包括其中的两处 `\cleardoublepage[empty]`。

注意保留外层的 `\else` 和 `\fi`。

### 4. 单面与双面打印

模板默认采用双面排版。

```latex
\documentclass[twoside]{Style/ucasproposal}
```

双面模式下，模板会按需插入空白页，确保正文从右页开始。同时设置以下页眉和页脚格式：

- 奇数页页眉显示当前章节标题，页码右对齐。
- 偶数页页眉显示论文题目，页码左对齐。
- 正文从第 1 页开始，使用阿拉伯数字编号。

如需单面排版，将 `Thesis.tex` 中的文档类选项修改为：

```latex
\documentclass[oneside]{Style/ucasproposal}
```

### 5. 正文撰写

在 `Tex/Mainmatter.tex` 中撰写正文，使用标准 LaTeX 命令组织章节。

```latex
\section{引言}

\subsection{研究背景和意义}

\subsection{研究基础}

\subsection{研究范围和目标}

\clearpage
\section{研究内容}

\clearpage
\section{结论}

\clearpage
\section{已取得的成果列表}
```

使用 `\clearpage` 可以让下一章从新的一页开始。

上述章节仅供参考，请根据实际研究内容和所在单位的要求进行调整。

### 6. 参考文献

模板默认使用 BibTeX 管理参考文献，采用 GB/T 7714—2015 顺序编码制。

将 BibTeX 格式的文献条目添加到 `Biblio/ref.bib` 中，在正文中使用 `\cite{}` 引用。

例如：

```latex
陈浩元\cite{chen2005zhulu}介绍了文后参考文献的著录规则和注意事项。
```

编译后将自动生成引用编号及文末参考文献列表。

> [!TIP]
> 模板中已提供一条正文引用示例，正式撰写时请替换为自己的参考文献。如果删除了所有引用，手动编译时请跳过 BibTeX 步骤，避免出现 `I found no \citation commands` 报错。

### 7. 字体设置

封面主标题采用一号加粗宋体，信息栏和“中国科学院大学制”采用小三号加粗宋体。

不同编译环境下的中文字体可能略有差异。Windows 默认使用 SimSun，其他平台沿用模板配置的中文衬线字体。

如需指定宋体，可将获准使用的 `SimSun.ttf` 文件放在与 `Thesis.tex` 相同的目录下。

```text
UCAS-Interim/
├── Biblio/
├── Img/
├── Style/
├── Tex/
├── SimSun.ttf
└── Thesis.tex
```

使用 XeLaTeX 编译时，模板会自动在封面和报告提纲中使用该字体，不影响正文的字体设置。

请勿将字体文件提交到公开仓库。

## 常见问题

### 为什么编译后有空白页？

模板默认采用双面打印模式，为保证正文从右页开始，会按需插入空白页。如果只需要电子版或单面打印，可将 `twoside` 修改为 `oneside`。

### 为什么目录没有显示或页码不正确？

修改章节标题或文档结构后，需要重新编译以更新目录和交叉引用。建议使用 `latexmk` 自动完成多次编译。

### 为什么中文字体与 Word 模板略有差异？

不同操作系统和在线编译平台提供的字体不同。如需统一封面字体，请参考上方的[字体设置](#7-字体设置)。

### 如何修改填表说明？

填表说明位于 `Style/研究生学位论文中期报告-填表说明.pdf`，如所在单位提供了新版填表说明，可将其替换为同名 PDF 文件。模板默认插入该文件的第一页。

## 更新记录

### 2026.12.22

- 调整封面排版，优化双导师信息、跨页目录及单双面打印，新增可选的报告提纲。by [@liu-ming-hua](https://github.com/liu-ming-hua) in [#2](https://github.com/MingfuYAN/UCAS-Interim/pull/2)
- 新增参考文献引用示例，解决默认模板的 BibTeX 编译报错。
- 更新中期报告样本 PDF。

### 2024.09.23

- 在封面后添加填表说明。

### 2024.09.05

- 调整双导师信息的填写方式，将两位导师的信息合并至同一栏。

### 2023.10.14

- 新增中英文摘要。
- 优化双面打印的空白页设置。

### 2023.10.13

- 新增第二导师信息。
- 支持各章独立起页。
- 正文页码采用阿拉伯数字，奇数页右对齐，偶数页左对齐。
- 奇数页页眉显示章节标题，偶数页页眉显示论文题目。

## 贡献与反馈

如果在使用过程中遇到问题，欢迎提交 [Issue](https://github.com/MingfuYAN/UCAS-Interim/issues)。

如果你对模板进行了改进，或者发现学校的格式要求有所更新，也欢迎提交 [Pull Request](https://github.com/MingfuYAN/UCAS-Interim/pulls)，一起完善这个模板。

如果这个模板对你有帮助，欢迎点个 Star ⭐

## 致谢

- 感谢 [@mohuangrui](https://github.com/mohuangrui) 开源的 [ucasproposal](https://github.com/mohuangrui/ucasproposal) 模板，本项目在其基础上修改而来。
- 感谢 [@liu-ming-hua](https://github.com/liu-ming-hua) 对封面排版、报告提纲及目录格式的改进。
- 感谢所有使用本模板并提出建议的同学。
