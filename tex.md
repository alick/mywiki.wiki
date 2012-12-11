# TeX/LaTeX 相关

## 安装

选择 TeX 发行版：

* [MikTeX](http://miktex.org/): Windows
* [TeX Live](http://tug.org/texlive/): 跨平台，Linux 下首选
* [MacTeX](http://tug.org/mactex/): Mac OS X

CTAN 镜像：[清华][tuna]、[厦大][xmu]、[中科院][ctex] [等][more]

[tuna]: http://mirrors.tuna.tsinghua.edu.cn/
[xmu]: http://mirrors.xmu.edu.cn/
[ctex]: http://ftp.ctex.org/mirrors/CTAN/
[more]: http://dante.ctan.org/mirmon/#cn

## 数学

文档 Mathmode.pdf (TeX Live 用户可以用 `texdoc mathmode` 查看)

## 插图

必读：[《LaTeX2e插图指南》](http://www.ctex.org/documents/latex/graphics/)

宽图形的处理可以用其中提到的 [narrow 环境](http://www.ctex.org/documents/latex/graphics/node90.html)，
单行的宽图形还可以用 `\makebox` 的方式，参考[这里](http://tex.stackexchange.com/questions/16582/center-figure-that-is-wider-than-textwidth)。

## 代码

- 简单的可以直接用 verbatim 环境
- 需要语法高亮、自动折行可以用 listings 宏包
- 算法伪代码的排版，可以用 algorithmicx 宏包，示例参见其文档。
  还有其他选择，参见 [WikiBook](en.wikibooks.org/wiki/LaTeX/Algorithms_and_Pseudocode)。

## 参考文献

### bibtex

经典方式：`bibtex thesis.tex`

### biblatex

biblatex 是一个宏包，为参考文献提供了更高级的功能，
支持多处参考文献、分部分参考文献、脚注中参考文献等。
biblatex 的参考文献样式编写不使用 bibtex 语言，而是使用
纯 TeX 宏。

biblatex 支持配合 bibtex 后端使用，但配合 biber 后端有更多的特性。

脚注参考文献定制格式可以参考[这里](http://tex.stackexchange.com/questions/20787/biblatex-cite-with-footnote-only-once-with-use-of-brackets)。

biblatex-caspervector 宏包提供了一个 biblatex 下中文参考文献格式，
参考[这里](http://www.newsmth.net/nForum/article/TeX/315886?s=315887)。

### bib 文件

author 项中用 `and` 连接多个作者名。

网站链接资源的引用可以用 `@misc`，其中在 note 域写上 `\url{链接}`。

## 其他

### TeX 公式和 PPT

一个在 PPT 中插入 LaTeX 公式的工具：[IguanaTex](http://www.technion.ac.il/~zvikabh/software/iguanatex/)。开源，支持 PowerPoint 2000–2010，32/64位 Windows 系统。
