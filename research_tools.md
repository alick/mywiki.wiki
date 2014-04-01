% 科研工具与资源
% Alick Zhao
% 2014-03-25

本文将总结科研各阶段中的常用工具与信息资源。作者的电子学科背景和对 LaTeX 的偏好会使得内容有所侧重，还请读者注意。

## 文献调研

文献调研阶段，我们通常使用以下搜索引擎/数据库寻找某一主题下的大量论文：

- [IEEE Xplore Digital Library](http://ieeexplore.ieee.org/Xplore/home.jsp)：IEEE 是世界上最大的电子电气领域的学术组织，其期刊/杂志/会议论文都收录在 Xplore 数据库中。有强大的高级搜索功能。
- [ACM Digital Library](http://dl.acm.org/)：诸如 MobiCom, SIGCOMM 等会议由 ACM 主办，一些期刊由 ACM 和 IEEE 合办。ACM 的出版物都可以在 ACM DL 里找到。
- [arXiv](https://arxiv.org/)：arXiv 提供电子论文的快速分发服务。因为传统出版商印刷出版论文周期较长，不少作者会把已经提交或者已被接受但尚未出版的论文提交到 arXiv，方便同行了解其工作。arXiv 同样接收未发表或者已发表的论文。arXiv 上的论文是可以开放获取（Open Access，下文将详述）的。通过 arXiv 可以了解到较新的研究进展，但论文质量需要甄别。另外，电子领域在 arXiv 上没有单独的分类，一般放在 cs （计算机）类中。
- [Google Scholar](http://scholar.google.com/)：Google 的学术搜索引擎，对以上提到的数据库内容都有抓取。
- [清华图书馆](http://lib.tsinghua.edu.cn/dra/)：清华图书馆有大量资源，既有分数据库/期刊的检索接口，又有整合检索入口如[学术信息资源门户](http://metalib.lib.tsinghua.edu.cn:8080)、[水木搜索](http://discovery.lib.tsinghua.edu.cn/)等。

其他一些次常用的工具：

- [微软学术搜索](http://academic.research.microsoft.com)
- 中国知网

## 原文获取

直到今天，学术论文全文的获取都是比较困难的。大型数据库一般都需要收取订阅费以提供全文下载权限。高校（例如清华）会支付订阅费供学校师生获取论文全文。

近来，开放获取开始获得关注，越来越多的作者开始使自己的论文可以公开获取。传统的方式是将自己的论文挂在实验室网站或者 arXiv 上。最近，IEEE 等机构开始允许作者在版权移交时选择开放获取。

## 文献管理

文献管理我使用 [JabRef](http://jabref.sourceforge.net/)，一个开源跨平台的 BibTeX 文献管理工具，用 Java 语言编写。它提供与本地 PDF 文档的集成，有自动生成 BibTeX 键值功能等。

其他流行的文献管理工具有：

- [Mendenly](http://en.wikipedia.org/wiki/Mendeley)：其实它不只是一个文献管理工具，还是一个面向科研人员的社交网络。
- [Zotero](https://www.zotero.org/)：一个开源的文献管理工具，与浏览器集成，方便易用。

更多文献管理工具及其对比可见于[维基百科](http://en.wikipedia.org/wiki/Comparison_of_reference_management_software)。

## 文献引用

文献引用使用 BibTeX，这是 LaTeX 标准的参考文献工具。向 IEEE 投稿时，使用 IEEEtran 文档类模板，IEEEtran BibTeX 样式文件即可。IEEE 提供了详细的[模板使用说明](http://www.ctan.org/tex-archive/macros/latex/contrib/IEEEtran/)。

新近的 biblatex 宏包，提供了更多特性如灵活的多参考文献列表、脚注参考文献等，有望成为未来的标准。其新特性需要配合 biber 使用。

## 公式编写

LaTeX 对数学公式有原生支持，可以用清晰的语法描述复杂的公式。

相比起来，使用 Word 撰写论文时编写公式就比较麻烦。Office 2013 带来了内建的公式支持，但可能还不适用于期刊投稿。传统做法是使用 MathType 编写公式。
