---
layout:     post
title:      "Where to Aim in Darts - Appendix"
date:       2026-12-23
categories: blog
permalink:  ":categories/:title/"
series:     appendix
tags:       probability, expected value, fast fourier transforms
---

## Dart Board Scoring Function

The goal is to define a function $S: \mathbb{R}^2 \rightarrow \mathbb{N}$ which takes in a coordinate on the dart board and assigns the correct point value. Effectively, $S$ is encoding the dart board. I'm sure there are many ways to accomplish this, here is how I did it.

The input to the function $S$ is a pair of [Cartesian coordinates](https://en.wikipedia.org/wiki/Cartesian_coordinate_system) $(x, y)$ representing a point on the dart board. We need to convert this into [polar coordinates](https://en.wikipedia.org/wiki/Polar_coordinate_system) as this plays nicer with geometry of the dart board.

$$
r := \sqrt{x^2 + y^2}
\qquad\qquad
\theta := \arctan(y / x)
$$

On the dart board, there are 20 wedge segments indicating different point values. Furthermore, there are 6 radii of interest, which denote different scoring zones such as the bullseye, double score, and triple score. Each of these segments and radii are defined in the following diagram. 

<center>
<div class="overflow-container">
<div class="overflow-content">
<embed src="/blog-assets/where-to-aim-in-darts/dart_board.png" alt="Dart Board" height="500px" />
</div>
</div>
</center>

Now, let's assign an index to each wedge segment around the board. We can do this with a list, starting at $6$ and going around counter-clockwise. I chose this to match standard polar coordinate conventions. 

$$
\texttt{SEGMENTS} = [6, 13, 4, 18, 1, 20, 5, 12, 9, 14, 11, 8, 16, 7, 19, 3, 17, 2, 15, 10]
$$

Let $N := \texttt{len(SEGMENTS)}$. Now, given a segment index, we can compute the range of $\theta$ corresponding to that wedge.

$$
\theta(k) \in \left [ \frac{2 \pi k}{N} - \frac{\pi}{N}, \frac{2 \pi (k+1)}{N} - \frac{\pi}{N} \right ] = \frac{2 \pi}{N} \cdot [k, k+1] - \frac{\pi}{N} 
$$

We can invert this interval formula to obtain the segment index from the angle.

$$
k(\theta) := \left \lfloor \frac{N}{2 \pi} \cdot \theta - 0.5 \right \rfloor
$$

Now, I will define three functions. The first is a function defining the value of the wedge given the angle of the coordinate.

$$
V(\theta) := \texttt{SEGMENTS}[k(\theta)]
$$

Next, we can define a function which applies a multiplier if the coordinate is in either the double or triple multiplier strips.

$$
M(r) := \begin{cases}
    0       &\quad\text{if } r \in [0, r_2) \cup [r_6, \infty) \\[10pt]
    1       &\quad\text{if } r \in [r_2, r_3) \cup [r_4, r_5) \\[10pt]
    2       &\quad\text{if } r \in [r_5, r_6) \\[10pt]
    3       &\quad\text{if } r \in [r_3, r_4)
\end{cases}
$$

Note we are assigning a multiplier of $0$ for anything within the two bullseyes. We define the value of the bullseye with the last function.

$$
B(r) := \begin{cases}
    50       &\quad\text{if } r \in [0, r_1) \\[10pt]
    25       &\quad\text{if } r \in [r_1, r_2) \\[10pt]
    0        &\quad\text{if } r \in [r_2, \infty)
\end{cases}
$$

This let's use define the scoring function in terms of $r$ and $\theta$.

$$
\tilde{S}(r, \theta) := M(r) \cdot V(\theta) + B(r)
$$

Finally we define the desired scoring function.

$$
S(x, y) := \tilde{S} \left ( \sqrt{x^2+y^2}, \ \arctan(y/x) \right )
$$

<br>

## The Convolution Theorem

The definition of [convolution](https://en.wikipedia.org/wiki/Convolution) between two functions is

$$
(f \ast g)(t) := \int_{-\infty}^{\infty} f(\tau) g(t - \tau) \; d\tau
\qquad
\forall t \in \mathbb{R}
$$

The definition of a [Fourier Transform](https://en.wikipedia.org/wiki/Fourier_transform) of a function is

$$
\hat{f}(\xi)
:=
\int_{-\infty}^{\infty} f(x) \; e^{-2 \pi i \xi x} \; dx
\qquad
\forall \xi \in \mathbb{R}
$$

This is often expressed as an operator

$$
f(x) \;\stackrel{\mathcal{F}}{\longleftrightarrow}\; \hat{f}(\xi)
$$

**Proposition**: 

$$
\mathcal{F}(f \ast g) = \mathcal{F}(f) \cdot \mathcal{F}(g)
$$

**Proof**: 

Let $\hat{f} := \mathcal{F}(f)$, $\hat{g} := \mathcal{F}(g)$, and $\hat{h} := \mathcal{F}(f \ast g)$.

$$
\begin{align}
    \hat{f}(\xi) \cdot \hat{g}(\xi)

    &= \left ( \int_{-\infty}^{\infty} f(u) \; e^{-2 \pi i \xi u} \; du \right ) \left ( \int_{-\infty}^{\infty} g(v) \; e^{-2 \pi i \xi v} \; dv \right ) \\[10pt]

    &= \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(u) g(v) \; e^{-2 \pi i \xi (u+v)} \; du \; dv 
    \qquad\qquad \text{let } x := u + v
    \\[10pt]

    &= \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} f(u) g(u - x) \; e^{-2 \pi i \xi x} \; du \; dx \\[10pt]

    &= \int_{-\infty}^{\infty} \left ( \int_{-\infty}^{\infty} f(u) g(x - u) \; du \right ) \; e^{-2 \pi i \xi x} \; dx \\[10pt]

    &= \int_{-\infty}^{\infty} (f \ast g)(x) \; e^{-2 \pi i \xi x} \; dx \\[10pt]

    &= \hat{h}(\xi) 

\end{align}
$$

**Corollary**: 

$$
f \ast g = \mathcal{F}^{-1} \left [ \mathcal{F}(f) \cdot \mathcal{F}(g) \right ]
$$

<br>

## Fitting Throw Data to a Bivariate Gaussian

Suppose $\boldsymbol{x}, \boldsymbol{y} \in \mathbb{R}^n$ are the $x$ and $y$ coordinates of the throw data. The mean of this distribution is

$$
\hat{x} = \frac{1}{n} \sum_{i=1}^n x_i
\qquad
\hat{y} = \frac{1}{n} \sum_{i=1}^n y_i
$$

The variances are calculated as follows

$$
\hat{\sigma}_x^2 = \frac{1}{n-1} \sum_{i=1}^n (x_i - \bar{x})^2
\qquad
\hat{\sigma}_y^2 = \frac{1}{n-1} \sum_{i=1}^n (y_i - \bar{y})^2
$$

Finally, the covariance between $\boldsymbol{x}$ and $\boldsymbol{y}$ is

$$
\hat{\sigma}_{xy} = \frac{1}{n-1} \sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})
$$

Therefore,

$$
\begin{bmatrix}
X \\
Y
\end{bmatrix}
\sim \mathcal{N}_2(\hat{\boldsymbol{\mu}}, \hat{\Sigma})
$$

where

$$
\hat{\boldsymbol{\mu}} = \begin{bmatrix}
\hat{x} \\
\hat{y}
\end{bmatrix}
\qquad
\text{and}
\qquad
\hat{\Sigma} = 
\begin{bmatrix}
\hat{\sigma}_x^2 & \hat{\sigma}_{xy}\\
\hat{\sigma}_{xy} & \hat{\sigma}_y^2
\end{bmatrix}
$$