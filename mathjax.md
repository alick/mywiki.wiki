# MathJax

## Introduction

An open source JavaScript engine to produce beautiful math on Web browsers.

Features:

* Support TeX/LaTeX math notation
* No installation needed
* Modern Web tech (Web fonts, HTML+CSS)
* Browser compatibility

Check its [hompage](http://www.mathjax.org/) for more info.

## Demo

### Quadratic equation

There are two solutions to \(ax^2 + bx + c = 0\) and they are
\[ x = {-b \pm \sqrt{b^2-4ac} \over 2a}. \]

### Euler's formula
\[
\newcommand{\upj}{\mathrm{j}}
\newcommand{\upe}{\mathrm{e}}
\]
\[
\begin{equation}
  \upe^{\upj \omega t} = \cos(\omega t) + \upj \sin(\omega t) .
  \label{Euler}
\end{equation}
\]

### Fourier transform

\[
F(\omega) = \int_{-\infty}^{\infty} f(t) \upe^{-\upj\omega t} \mathrm{d}t .
\]

\[ \mathcal{F}(\delta(\omega)) = 1 . \]

## Notes
This document is written with github's markdown format.
To get the html version by pandoc, use the following command:

    $ github2pandoc -i mathjax.md | pandoc -f markdown -o mathjax.html --mathjax -s
