---
title: Numerical Quadrature of Degree Zero
slug: Numer_Quad
summary: This is how I start numerical integration in my numerical analysis courses.
author: Dr. Aidin Jalilzadeh
publishedAt: 2026-08-01T00:00:00.000Z
tags:
  - cat-education
  - numerical integration
  - numerical analysis
  - quadrature
  - euler's method
draft: false
---

## Why Numerical Integration?

After taking a comprehensive calculus course, you might think to yourself that *"there is no integration problem I cannot solve"*. In fact, I thought the same until I got into mathematical modelling and realised that not everything is as nice and straightforward as our homework problems back in *Calculus 101*. Sometimes, if not often, we might have to evaluate tricky integrals or compute the area under a curve whose equation has no explicit (closed form) anti-derivative. Hence, we resort to the numerical approximation.

This is not it! There are few cases in which there is explicit anti-derivative and we can compute the area by applying the Fundamental Theorem of Calculus. However, for a different purpose we must use numerical approximation. See the example below:

$$
(0) \qquad \int\_{0}^{1} \frac{4}{1+x^2} dx = \left.4\tan^{-1}(x)\right|\_0^1 = 4\left(\tan^{-1}(1)-\tan^{-1}(0)\right) = \pi
$$

So, as you see, it is an easy integral to work out and the **exact answer** is $\pi$. But $\pi$ is not a rational number, and if you want to estimate it up to a certain number of decimal points, then you must do so numerically. This means you pretend this integral has no closed form answer and hence you apply an approximation scheme.

Hopefully, this gives you an idea of why and when numerical integration (quadrature) is required. In the next section I will lay out the **simplest** and **slowest** numerical quadrature by taking advantage of Riemann sums. Keep in mind the highlighted terms above: *simplest and slowest!* But, first let's review two important results from calculus.

## Exploiting Riemann Sums

Let's lay out the problem. The task in hand is to approximate $\int\_{a}^{b} f(t) dt$. The function $f(t)$ is expected to be continuous and differentiable (at least once) over the interval $\lbrack a,b \rbrack $. In abstract terms this is equivalent to $f \in \mathcal{C}^1$ $\lbrack a,b \rbrack $.

Now, we must replace $f(t)$ with an approximate value/function, which is easily integrable. A common candidate is to replace $f$ with a polynomial via its Taylor expansion. Interpolation methods such as Hermite are also considered since that also generates a polynomial easy to integrate. The art in implementing numerical methods is to find a right balance between accuracy (low error) and the amount of computation required per iteration. The latter becomes quite critical when you use computer programs to run your scheme.

As our first and naive approach we will let $f(t)$ to be replaced by $f(a)$ for all $t \in$ $\lbrack a,b \rbrack $. Now with this we get:
$$
(1) \qquad    \int\_a^b f(t) dt = \int\_a^b f(a) dt + \mathcal{E}=(b-a)f(a)+\mathcal{E},
$$
where $\mathcal{E}$ is the error— see Fig. 1. The equality $\int\_a^b f(t) dt = \int\_a^b f(a) dt$ holds only if $f(t)$ is a constant function over $\lbrack a,b \rbrack $. A constant function can be thought of a polynomial of **degree zero**. Hence the reason this numerical quadrature is of degree zero.

This does not look very promising but we will improve it. What you see in Eqn. $(1)$ is the **single step** calculation. Before proceeding into multistep scheme, we should study the behaviour of $\mathcal{E}$.

## Local Truncation Error (LTE)

The more precise term for $\mathcal{E}$ is Local Truncation Error (LTE). Let's dig deeper. Write out the $n$-th degree Taylor Series for $f$ over $\lbrack a,b \rbrack$:
$$
(2) \qquad f(t) = f(a)+f'(a)(t-a)+\cdots+\frac{1}{n!}f^{(n)}(a) (t-a)^n+\frac{1}{(n+1)!}f^{(n+1)}(\xi(t)) (t-a)^{n+1}, \quad (t \in \lbrack a,b \rbrack)
$$
Now integrate both sides. But before doing this let's compare Eqn. $(1)$ with the Taylor Series above. We see $(1)$ has only two terms, therefore when integrating the Taylor Series we just need to include two terms from the RHS, i.e. we need a Taylor expansion of degree zero:

$$
\begin{aligned}
(3) \qquad f(t) &= f(a)+f'(\xi(t))(t-a) \\
(4) \qquad \int\_a^b f(t) dt &=  \int\_a^b f(a) dt +  \int\_a^b f'(\xi(t))(t-a) dt \\
&= (b-a)f(a) + \int\_a^b f'(\xi(t))(t-a) dt.
\end{aligned}
$$

<figure> 
 <img src="/images/diag1.png"
  alt="Shortest Path"
  style="width: 45%; height: 350px;">
  <figcaption>Figure 1: Single step computation with $f(t)=f(a)$ over $\lbrack a,b \rbrack$</figcaption>
</figure>

Let us now put everything together. First let $h=b-a$, this is sometimes referred to as the \textbf{step size}. So far we have single step and so $h=b-a$. If we want to use say 10 steps to approximate the same integral over $\lbrack a,b \rbrack$ then our step size will be smaller, i.e. $h=(b-a)/10$ and we will need to do $10$ calculations over the sub-intervals of $\lbrack a,b \rbrack$. We will return to this when discussing the composite formula.

Rewrite Eqn. $(4)$

$$

&#x20; (5) \qquad  \int\_a^b f(t) dt = hf(a)+f'(\xi)\frac{h^2}{2}, \qquad \xi \in \lbrack a,b \rbrack

$$

This looks promising since the LTE is directly proportional to $h^2$ and you might think that *"if I half the length of $h$ then the error will be divided by 4 and if divided by 10 the error will be divided by 100 and ..."*. This argument is valid for the calculation at each step. In other words when $h=(b-a)/10$ to cover the whole area you need to do 10 separate calculations like Eqn. $(5)$. In each step the LTE has shrunk but for the total answer the errors are added up and so the **Global Error (GE)** loses one order and becomes proportional to $h$.

## Composite Formula and Global Error

The geometry of composite formula is illustrated in Figure $(2)$. There are $n \in \mathbb{N}$ equally spaced rectangles with area $A\_i=hf(x\_i), 0\leq i\leq n-1$ and $h=(b-a)/n$. Notice that some rectangles **over-estimate** the area and some **under-estimate**. So each subdivision has its own LTE denoted by $\mathcal{E}\_i$. Therefore the total error (GE) is the sum of LTE's: $e\_n=\left|\sum\_1^n \mathcal{E}\_{i-1}\right|$. The hope is that as $n$ gets very large then the GE approaches zero.

Here is the composite formula:

$$

&#x20;(6) \qquad   \int\_a^b f(t) dt \approx \sum\_{i=1}^{n} h f(x\_{i-1}).

$$

**The derivation of composite formula is left as an exercise!**

<figure> 
 <img src="/images/diag2.png"
  alt="Shortest Path"
  style="width: 45%; height: 350px;">
  <figcaption>Figure 2: The interval $\lbrack a,b \rbrack$ is divided into $n$ sub-intervals used for deriving the composite formula.</figcaption>
</figure>

Now let us derive an expression for the total/global error of this quadrature scheme over $\lbrack a,b \rbrack$ with $n$ sub-intervals. We have:
$$
\lbrack a,b \rbrack = \bigcup\_{i=1}^n \lbrack x\_{i-1},x\_i \rbrack
$$
We then apply Eqn. $(5)$ to each sub-interval:
$$
(6) \qquad    \int\_{x\_i-1}^{x\_i} f(t) dt = hf(x\_{i-1}) + f'(\xi\_i)\frac{h^2}{2}, \quad \xi\_i \in \lbrack x\_{i-1},x\_i \rbrack
$$
Let us denote the GE with $e\_n$ and so the error for the composite scheme of $n$ subdivisions will be:
$$
(7) \qquad   e\_n = \sum\_{i=1}^n f'(\xi\_i)\frac{h^2}{2}
$$

By the virtue of Intermediate Value Theorem and the assumption that each $f'(\xi\_i)$ is bounded on $\lbrack a,b \rbrack$, one can be show (**Exercise!**) there is a $\xi \in (a,b)$ such that\
$$
n\cdot f'(\xi)=\sum\_{i=1}^n f'(\xi\_i)
$$
We can now rewrite Eqn. (6) as follows:
$$
e\_n = n \frac{h^2}{2} f'(\xi) = \frac{b-a}{h}\frac{h^2}{2} f'(\xi) = \frac{b-a}{2} h f'(\xi).
$$
So this scheme is of order 1 since the error declines linearly in $h$ ($e\_n \propto h$) and it is  considered very slow in terms of the order of convergence.

## Time for an Example

Let us try a very basic integral whose exact value is known: $\int\_0^2 3x^2 dx = 8$. Take a good look at the table below and find a relation between the computational cost ($n$) and the accuracy. This kind of comparison, in general, should give you a good idea about the efficiency of a numerical method.

<figure> 
 <img src="/images/Table1_euler.png"
  alt="Tab1"
  style="width: 65%; height: 250px;">
</figure>

The example of estimating $\pi$ should demonstrate the differences in the speed of convergence when a plain order $h$ rate of convergence becomes order $h^2$. Take a look at Eqn. $(0)$ just to recall the underlying integral. The comparisong is shown in the following table.

<figure> 
 <img src="/images/Table2_compare.png"
  alt="Tab2"
  style="width: 95%; height: 250px;">
</figure>

Hopefully by comparing these two schemes- linear vs quadratic - you get a sense for the speed of convergence. With only 10 sub-intervals the quadratic scheme produces an answer that is correct to 2 d.p. whereas the linear is barely 1 d.p. correct. Each time that we scale up the number of sub-intervals the quadratic method's accuracy goes up by 2 digits. Whereas for the same number of calculations, our scheme has 3 d.p. agreement.

## I Wonder ...

1. What if in the evaluation of $\int\_a^b f(t) dt$ we approximate $f(t)$ with $f(b)$ over the interval $\lbrack a,b \rbrack$? Does it have any effect on the order of convergence?
2. What if we replace $f(t)$ with $f(c)$ where $c=\frac{a+b}{2}$, is the midpoint of the interval? Derive the composite formula and expressions for the LTE and GE. Also, will $f \in \mathcal{C}^1 \lbrack a,b \rbrack$ suffice or need further conditions?
3. What if we replace $f(t)$ with $\frac{1}{2}\big(f(a)+f(b)\big)$, i.e. the average value of $f(a)$ and $f(b)$? does this action change the area of the rectangular sub-intervals? Derive the composite formula and expressions for the LTE and GE. Will $f \in \mathcal{C}^1 \lbrack a,b \rbrack$ suffice or need further conditions?    

*Questions for you to investigate further...*

<div style="text-align: right;">$\blacksquare$</div>
