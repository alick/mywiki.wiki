## 基本情况 ##
* 解释型语言，与 MATLAB 语言兼容，但语法有一些扩展
* 数值计算工具，还有音频、图像等信号处理工具箱
* 自由软件，是 GNU 项目的一部分。主页[在此](http://www.gnu.org/software/octave/)。

* 绘图使用了外部工具 gnuplot，绘图标注支持 LaTeX 数学公式语法

## 与 Matlab 的兼容性 ##

### 缺失特性 ###

### 独有特性 ###
语法：

* Unix 风格的 shebang，可执行脚本
* 更多的 C 风格的运算符，如 `++`, `+=` 等
* 字符串常量的引号除了可以用 `'` 外，还可以用双引号 `"`
* 注释除可以以 `%` 开始外，还可以用 `#` 开始。

函数：

* `print_usage`
* `fflush`
* `localtime`

## Pitfalls

### 换行和续行

    a = [1,
    2]; % a is a column vector!
    a = [1
    2]; % a is a column vector!
    a = [1,...
    2]; % a is a row vector.
    a = [1 ...
    2]; % a is a row vector.
    a = [1...
    2]; % syntax error!
