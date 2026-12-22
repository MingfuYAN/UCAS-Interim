# 中国科学院大学研究生学位论文中期报告LaTex模板

> 注意，这是本人根据当年的中期报告word模版和 [ucasproposal](https://github.com/mohuangrui/ucasproposal) 修改的LaTeX模板，不保证完全正确，如有错误请提issue。

## 更新
+ 2024.09.23 在封面后一页添加填表说明
+ 2024.09.05 封面将第二导师信息合并到第一导师信息中
+ 2023.10.13 封面添加第二导师相关信息
+ 2023.10.13 分章节撰写时每章另起一页
+ 2023.10.13 页码用阿拉伯数字编写，右页右对齐，左页左对齐
+ 2023.10.13 奇数页页眉为章节标题，偶数页页眉为论文题目
+ 2023.10.14 增加了中英文摘要 `Tex/Frontmatter.tex`
+ 2023.10.14 封面、摘要、目录后面都有一个空页，用于双面打印

## 封面与报告提纲

封面主标题用一号加粗宋体，信息栏和“中国科学院大学制”用小三号加粗宋体。题目和研究所（院系）逐行居中，长内容请在 `Tex/Frontinfo.tex` 中用 `\\` 手动换行。

双导师的姓名和职称请分别用顿号分隔，按相同顺序填写。若任一栏过长且两栏人数相同，封面会按导师分行，姓名与职称一一对齐。单行仍放不下的内容会在栏内等比缩小。

字体随编译环境而异。Windows 默认使用 SimSun，其他平台沿用模板配置的宋体。若有获准使用的 `SimSun.ttf`，可放在 `Thesis.tex` 同级目录，XeLaTeX 会在封面和提纲中使用它，无需修改正文设置。请勿将字体文件提交到仓库。

本次对照的 2026 年秋季学期《研究生学位论文中期报告》Word 附件在填表说明后列出三项“报告提纲”，未提供自动目录的样式。模板保留了仓库原有的填表说明 PDF。各单位的说明和要求可能不同，请以收到的附件为准。

- 默认保留中英文摘要和带页码的自动目录。目录根据正文章节生成，修改标题后需重新编译两次。
- 如需 Word 版提纲，在 `Thesis.tex` 中取消 `\reportoutlinetrue` 前的注释。提纲会替代中英文摘要和自动目录。提纲页脚沿用前置部分的罗马页码（通常为 iii），正文从 1 重新编号。三项文字见 `Tex/Outline.tex`，不会随正文标题变化，也不会改写 `Tex/Mainmatter.tex`。
- 双面模式会按需补空白页，让正文从右页开始。如需单面排版，将 `Thesis.tex` 文档类选项中的 `twoside` 改为 `oneside`。

## 使用

### 方法1
1. 下载本项目：右上角 Code -> Download ZIP。
2. 上传到overleaf：打开[overleaf](https://www.overleaf.com/)上传zip文件。（或者用中国科学院下的中国科技云自己搭建的[overleaf](https://sharelatex.cstcloud.cn/)）
3. 修改overleaf的编译器为XeLaTex：左上角Menu->Settings->Compiler。

### 方法2
1. 打开[链接](https://www.overleaf.com/read/thwmmpbckgfh#33f55f)。
2. 返回overleaf的[项目主页](https://www.overleaf.com/project)，点击copy按钮，复制项目到自己的overleaf账号。

### 目录
+ `Thesis.tex` 编译用的主文件。

+ `Tex/Frontinfo.tex` 中填写封面信息。

+ `Tex/Frontmatter.tex` 中填写中英文摘要信息。

+ `Tex/Mainmatter.tex` 中填写正文信息。

+ `Biblio/ref.bib` 中填写参考文献信息。

### 只删除中英文摘要，保留自动目录

保持默认模式，在 `Tex/Frontmatter.tex` 中删除从“摘要”注释开始到“目录”注释之前的内容，包括两处 `\cleardoublepage[empty]`。保留 `\else` 和 `\fi`。

## 致谢
感谢 [ucasproposal](https://github.com/mohuangrui/ucasproposal) 提供的模板，本模板在其基础上进行了修改，使其尽量符合最新的中国科学院大学的中期报告要求。
