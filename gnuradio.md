GNU Radio 是 [GNU][gnu] 项目下属的一个自由软件项目，它提供了一个开源的[软件无线电][sdr]开发平台。

要在 GNU Radio 上开发，我们需要理解复基带的概念，通信原理课程中有其介绍。

GNU Radio 开发的系统中有流图(flow graph)和模块(block)两个概念：
模块对应一个信号处理功能单元，有其输入数据流和输出数据流。
流图则对应整个系统，它由许多模块相互连接组成。

GNU Radio 上的软件开发一般采用 C++/Python 混合架构。
顶层应用程序一般使用 Python 语言编写，核心算法/功能实现采用 C++ 实现。
GNU Radio 使用 SWIG 来自动化生成 C++ 到 Python 的接口，使 C++ 中实现的功能可以被 Python 程序调用。

[gnu]: http://www.gnu.org/
[sdr]: http://en.wikipedia.org/wiki/Software-defined_radio

GNU Radio 主页[在此](http://gnuradio.org/redmine/projects/gnuradio/wiki)。

## 实用资料

-   [一个安装介绍](http://sdrblog.wordpress.com/gnuradio-installation/)
-   [HowToUse](http://gnuradio.org/redmine/projects/gnuradio/wiki/HowToUse)
-   [TutorialsWritePythonApplications](http://gnuradio.org/redmine/projects/gnuradio/wiki/TutorialsWritePythonApplications)
-   [Code walkthrough for benchmark{RX,TX}](http://trg.fke.utm.my/members/adib/)
-   [ReportingErrors](http://gnuradio.org/redmine/projects/gnuradio/wiki/ReportingErrors)

## 相关项目

在 Fedora/Ubuntu 上安装最新的 GNU Radio （以及其依赖，包括 UHD），可以使用 M. Leech 的
[build-gnuradio 脚本](http://www.sbrac.org/files/build-gnuradio)。

[gr_modtool](https://github.com/mbant/gr-modtool) 工具可以用来快速地创建 GNU Radio 主干外(out of tree)的模块。

注：UHD、GNU Radio、gr_modtool 的代码仓库都使用 [Git](git) 做版本控制。
