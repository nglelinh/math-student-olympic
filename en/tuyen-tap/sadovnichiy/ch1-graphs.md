---
layout: page
title: "Chapter I — Graphs of Functions (Problems 1–13)"
lang: en
permalink: /en/tuyen-tap/sadovnichiy/ch1-graphs/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/sadovnichiy/' | relative_url }}">Sadovnichiy (1978)</a> / <strong>Graphs</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих олимпиад по математике</em> (V. A. Sadovnichiy, A. S. Podkolzin, 1978) &middot; Chapter I &middot; Graphs (Графики) &middot; 13 problems (1–13)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The **Graphs** (*Графики*) section opens Chapter I of Sadovnichiy &amp; Podkolzin (1978), with 13 problems (pp. 7–8) covering limiting functions, inverse trigonometric functions, integral-defined functions, and implicit curves.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(MTILP, 1977)*. Sketch the graph of $$y = \displaystyle\lim_{n \to \infty} \sin^{2n} x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(MAI, 1976)*. Sketch the graph of $$f(x) = e^{\log_{\sqrt{e}} (\sin x + \cos x)}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(MAMI, 1977)*. Sketch the graph of

$$f(x) = \begin{cases} \lvert x \rvert^{1/\lvert x \rvert}, & x \ne 0, \\ 1, & x = 0. \end{cases}$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(MIIX, 1977)*. Sketch the graph of $$y = \displaystyle\lim_{\alpha \to +\infty} \frac{x}{1 + x^2 - e^{\alpha x}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(MESI, 1975)*. Sketch the graph of $$y = \displaystyle\lim_{n \to \infty} \sqrt[n]{1 + x^n + (x^2/2)^n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(MIIGAiK, 1977)*. Sketch the graph of $$y = \dfrac{x^2}{\lvert x \rvert + e^{1/x}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(STANKIN, 1977)*. Sketch the graph of $$y = \cos(2\arccos x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(MIIT, 1977)*. Sketch the graph of $$y = \tan(3\arctan x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(MAMI, 1975)*. Sketch the graph of $$y = \displaystyle\lim_{n \to \infty} (x - 1)\arctan(x^n)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(STANKIN, 1977)*. Prove that $$y = \left(1 + \dfrac{1}{x}\right)^x$$ is increasing for $$x > 0$$, and sketch its graph for $$x > 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 11** *(MINKh, 1976)*. Sketch the graph of $$y = x^x$$ ($$x > 0$$).
</div>

<div class="textbook-statement" markdown="1">
**Problem 12** *(MIIGA, 1976)*. Sketch the graph of $$f(x) = \displaystyle\int_1^x \frac{e^t}{t}\,dt$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 13** *(MEIS, 1977)*. Sketch the curve given by $$x^3 + y^3 - 3xy = 0$$ *(folium of Descartes)*.
</div>

## Solutions (odd-numbered problems)

<div class="textbook-solution" markdown="1">
**Problem 1**. $$y = 1$$ for $$x = \dfrac{\pi}{2} + k\pi$$ ($$k \in \mathbb{Z}$$), and $$y = 0$$ everywhere else.
</div>

<div class="textbook-solution" markdown="1">
**Problem 3**. Even function; $$\lim_{x \to 0} \lvert x \rvert^{1/\lvert x \rvert} = 0$$ while $$f(0) = 1$$ (removable discontinuity at $$0$$). For $$x > 0$$, increases on $$(0, e)$$ to a maximum $$e^{1/e}$$ at $$x = e$$, then decreases toward the horizontal asymptote $$y = 1$$. Reflect across the $$y$$-axis for $$x < 0$$.
</div>

<div class="textbook-solution" markdown="1">
**Problem 5**. For $$x \ge 0$$, $$y = \max(1, x, x^2/2)$$, which equals $$1$$ on $$[0, 1]$$, $$x$$ on $$[1, 2]$$, and $$x^2/2$$ on $$[2, +\infty)$$.
</div>

<div class="textbook-solution" markdown="1">
**Problem 7**. Domain $$[-1, 1]$$; setting $$\theta = \arccos x$$ gives $$y = \cos 2\theta = 2x^2 - 1$$ on $$[-1, 1]$$.
</div>

<div class="textbook-solution" markdown="1">
**Problem 9**. $$y = 0$$ for $$\lvert x \rvert < 1$$ and $$x = 1$$; $$y = \dfrac{\pi}{2}(x - 1)$$ for $$x > 1$$; the limit does not exist for $$x \le -1$$ since $$\arctan(x^n)$$ alternates in sign.
</div>

<div class="textbook-solution" markdown="1">
**Problem 11**. For $$x > 0$$, $$y' = x^x(1 + \ln x)$$, decreasing on $$(0, 1/e)$$ from $$\lim_{x \to 0+} x^x = 1$$ to the minimum $$e^{-1/e}$$ at $$x = 1/e$$, then increasing to $$+\infty$$.
</div>

<div class="textbook-solution" markdown="1">
**Problem 13**. The **folium of Descartes**: symmetric about $$y = x$$, node at $$(0, 0)$$ with tangents $$Ox, Oy$$, loop in Quadrant I reaching $$(3/2, 3/2)$$, and oblique asymptote $$x + y + 1 = 0$$. Parametrization: $$x = \dfrac{3t}{1 + t^3}$$, $$y = \dfrac{3t^2}{1 + t^3}$$ ($$t \ne -1$$).
</div>

</article>
