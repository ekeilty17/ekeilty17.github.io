---
layout:     post
title:      "Where to Aim in Darts"
date:       2026-12-23
categories: blog
permalink:  ":categories/:title/"
standalone: true
tags:       probability, expected value, fast fourier transforms
---

## Introduction

One of the silliest thing about darts (to me) is that the triple 20 scores more points (60) than the bullseye (50). So the top players in darts are not aiming at the bullseye, but instead at the triple 20. I am recreational at best when it comes to darts with far from perfect aim. I wondered, given a certain accuracy where is the optimal spot to aim on a dart board to maximize your expected points? The answer might surprise you.

<br>

## Modeling Dart Throws and Accuracy

<!-- Most things in the real-world follow a . This is  We can model a dart throw as randomly selecting a coordinate in the [2D Cartesian plane](https://en.wikipedia.org/wiki/Cartesian_coordinate_system).  -->

### Modeling A Throw

Suppose you are aiming at the point $(x_0, y_0)$ on the dart board. Because we live in the real-world, your throw will have some error and you will instead hit some other point on the dart board. Let $\mathcal{E}_x$ and $\mathcal{E}_y$ be the random variables corresponding to the error of your throw. Therefore, we can define the random variables $X$ and $Y$ as

$$
\begin{bmatrix}
X \\
Y
\end{bmatrix}
:=
\begin{bmatrix}
x_0 \\
y_0
\end{bmatrix}
+
\begin{bmatrix}
\mathcal{E}_x \\
\mathcal{E}_y
\end{bmatrix}
$$

representing the location your dart throw lands.

### Modeling Accuracy

Due to the [central limit theorem](https://en.wikipedia.org/wiki/Central_limit_theorem), the [Normal / Gaussian Distribution](https://en.wikipedia.org/wiki/Normal_distribution) will be a good approximation for the error of the dart throw. In particular, this error will be modeled as a zero-mean [bivariate Gaussian](https://en.wikipedia.org/wiki/Multivariate_normal_distribution#Bivariate_case).

$$
\begin{bmatrix}
\mathcal{E}_x \\
\mathcal{E}_y
\end{bmatrix}
\sim
\mathcal{N}_2 (\boldsymbol{0}, \Sigma)
$$

where $\Sigma$ is a $2 \times 2$ [covariance matrix](https://en.wikipedia.org/wiki/Covariance_matrix)

$$
\Sigma 
:= \begin{bmatrix}
\sigma_x^2 & \sigma_{xy}\\
\sigma_{xy} & \sigma_y^2
\end{bmatrix}
= \begin{bmatrix}
\sigma_x^2 & \rho_{xy} \sigma_{x} \sigma_{y} \\
\rho_{xy} \sigma_{x} \sigma_{y} & \sigma_y^2
\end{bmatrix}
$$

$\sigma_x^2$ is the variance of your dart in the $x$-direction, $\sigma_y^2$ is the variance of your dart in the $y$-direction, and $\sigma_{xy}$ is the covariance between your $x$ and $y$ directions. This can be refactored as $\sigma_{xy} = \rho_{xy} \sigma_{x} \sigma_{y}$ where $\rho_{xy} \in [-1, 1]$ is the correlation between the $x$ and $y$ directions.

The covariance matrix encodes the **accuracy** of the dart thrower. Different values of $\sigma_x$, $\sigma_y$, and $\rho_{xy}$ produce different accuracy profiles. Here are a few examples.

<center>
<div class="overflow-container">
<div class="overflow-content">
<embed src="/blog-assets/where-to-aim-in-darts/accuracy_profile_1.png" alt="Accuracy Plot 1" height="300px" />
<embed src="/blog-assets/where-to-aim-in-darts/accuracy_profile_2.png" alt="Accuracy Plot 2" height="300px" />
<embed src="/blog-assets/where-to-aim-in-darts/accuracy_profile_3.png" alt="Accuracy Plot 3" height="300px" />
</div>
</div>
</center>

<br>

## Computing the Expected Score

Suppose we fix an aim-point $(x_0, y_0)$ and a covariance matrix $\Sigma$. What is the expected score of your dart throw? 

Assume we have a scoring function $S : \mathbb{R}^2 \rightarrow \mathbb{N}$ which maps a pair of [Cartesian coordinates](https://en.wikipedia.org/wiki/Cartesian_coordinate_system) $(x, y)$ to their corresponding point value on a dart board. For example, $S(0, 0) = 50$ because that is a bullseye. I define this function precisely in the [appendix](/blog/where-to-aim-in-darts-appendix/#dart-board-scoring-function). 

Let $G : \mathbb{R}^2 \rightarrow \mathbb{R}_{\geq 0}$ be the zero-mean bivariate Gaussian probability density function given by

$$
G(u, v) := 
\frac{1}{2\pi\sigma_x\sigma_y\sqrt{1-\rho_{xy}^2}}
\exp\left[
-\frac{1}{2(1-\rho_{xy}^2)}
\left(
\frac{x^2}{\sigma_x^2}
-2\rho_{xy}\frac{xy}{\sigma_x\sigma_y}
+\frac{y^2}{\sigma_y^2}
\right)
\right]
$$

We wish to compute the [expected value](https://en.wikipedia.org/wiki/Expected_value) of this function. Recall that $(X, Y) := (x_0 + \mathcal{E}_x, y_0 + \mathcal{E}_y)$ which ranges over all of $\mathbb{R}^2$. Using the definition of expected value we get

$$
\mathbb{E}[S(X, Y)] := \int\!\!\int_{\mathbb{R}^2} S(x_0 + u, y_0 + v) G(u, v) \; du \; dv
$$

Since $G$ is a zero-mean Gaussian, $G(u, v) = G(-u, -v)$, therefore 

$$
\mathbb{E}[S(X, Y)] = \int\!\!\int_{\mathbb{R}^2} S(x_0 - u, y_0 - v) G(u, v) \; du \; dv
$$

And this is precisely a [convolution](https://en.wikipedia.org/wiki/Convolution). Therefore,

$$
\mathbb{E}[S(X, Y)] = S \ast G
$$

The fact that this is a convolution is not a coincidence. There is nothing special about the functions $S$ and $G$. This is one of the many useful applications of the convolution function.

### The Fourier Transform Trick

We can use the [Convolution Theorem](https://en.wikipedia.org/wiki/Convolution_theorem) which says [Fourier Transform](https://en.wikipedia.org/wiki/Fourier_transform) turn convolution into multiplication. In particular,

$$
\mathcal{F}(S \ast G) = \mathcal{F}(S) \cdot \mathcal{F}(G)
$$

I prove this theorem in the [appendix](/blog/where-to-aim-in-darts-appendix/#the-convolution-theorem). Therefore,

$$
\mathbb{E}[S(X, Y)] = \mathcal{F}^{-1} \left [ \mathcal{F}(S) \cdot \mathcal{F}(G) \right ]
$$

<br>

### Maximizing the Expected Score

Given a covariance matrix $\Sigma$, what is the optimal aim-point $(x_0^{\ast}, y_0^{\ast})$ which maximizes the expected score? In particular, we need to compute

$$
x_0^{\ast}, y_0^{\ast} = \underset{(x_0, y_0) \in \mathbb{R}^2}{\operatorname{argmax}} \ \mathbb{E}[S(x_0 + \mathcal{E}_x, y_0 + \mathcal{E}_y)]
$$

Since the scoring function is heavily piecewise, I did not have the patience to compute this analytically. Instead I made a discrete mesh of points and optimized over that mesh. Below are examples with increasing resolution.

<center>
<div class="overflow-container">
<div class="overflow-content">
<embed src="/blog-assets/where-to-aim-in-darts/mesh_20mm.png" alt="Mesh 20mm" height="300px" />
<embed src="/blog-assets/where-to-aim-in-darts/mesh_10mm.png" alt="Mesh 2mm" height="300px" />
<embed src="/blog-assets/where-to-aim-in-darts/mesh_1mm.png" alt="Mesh 1mm" height="300px" />
</div>
</div>
</center>

Now the expected value calculation also becomes discrete.

$$
\mathbb{E}[S(x_0 + \mathcal{E}_x, y_0 + \mathcal{E}_y)] = \sum_{m} \sum_n S[x_0 - m, y_0 - n] G[m, n]
$$

Finally, I utilize `scipy.fft.rfft2` and `scipy.fft.rfft2` for efficiently computing the discrete Fourier transforms. See the implementation [here](https://github.com/ekeilty17/Darts-Aim-Analysis).

The Fourier Transform trick greatly increases the efficiency of the computation. Firstly, the value of the scoring function across the entire mesh can be cached. Secondly, we can compute the expected value over the entire domain of $(x_0, y_0)$ simultaneously, rather than one at at time.

<br>

## The Optimal Aim-Point for an Isotropic Gaussian

Using the theory outlined above, **I've create an application** that can compute the optimal aim-point given an accuracy profile. The GitHub code is [here](https://github.com/ekeilty17/Darts-Aim-Analysis). Let's use it to see what happens for different scales of **isotropic Gaussian distributions**, i.e. where $\sigma_x = \sigma_y$.

<center>
<div class="overflow-container">
<div style="overflow-content; display: grid; grid-template-columns: repeat(2, 300px); gap: 0; width: max-content;">
    <embed src="/blog-assets/where-to-aim-in-darts/isotropic_accuracy_bad.png" alt="Isotropic Accuracy Bad" height="300px" />
    <embed src="/blog-assets/where-to-aim-in-darts/isotropic_expected_score_bad.png" alt="Isotropic Expected Score Bad" height="300px" />

    <embed src="/blog-assets/where-to-aim-in-darts/isotropic_accuracy_mid.png" alt="Isotropic Accuracy Mid" height="300px" />
    <embed src="/blog-assets/where-to-aim-in-darts/isotropic_expected_score_mid.png" alt="Isotropic Expected Score Mid" height="300px" />

    <embed src="/blog-assets/where-to-aim-in-darts/isotropic_accuracy_good.png" alt="Isotropic Accuracy Good" height="300px" />
    <embed src="/blog-assets/where-to-aim-in-darts/isotropic_expected_score_good.png" alt="Isotropic Expected Score Good" height="300px" />
</div>
</div>
</center>

The graphs above show different degrees of accuracy starting at the least accurate to the most accurate. The left graphs are the accuracy profile, and the right graphs are a heat map of the expected score at each aim-point. The optimal aim-point is drawn in red.

Interestingly, when your accuracy is poor, you should aim in the lower-left of the dart board near the 19 segment. This is because the 19 is surrounded by larger segments on average compared to the 20 segment. Only once you are sufficiently accuracy should you aim at towards the 20 segment. This graph shows a plot of the optimal aim-point as your accuracy improves.

<center>
<div class="overflow-container">
<div class="overflow-content">
<embed src="/blog-assets/where-to-aim-in-darts/isotropic_accuracy_sweep.png" alt="Isotropic Accuracy Sweep" height="300px" />
</div>
</div>
</center>

When your accuracy is really bad, you should essentially aim at the center and hope you hit the dart board. As you get more accurate the optimal aim-point travels towards the triple 19. Eventually, once you are accurate enough to always hit the segment you are aiming at, the plot jumps to the triple 20.

**Side Note**: When the distribution is isotropic, the scaling of the distribution is simple as you can just scale $\sigma_x = \sigma_y$ equally. But for the general case, the standard method is to scale $\sigma_{\text{rms}} := \sqrt{\texttt{tr}(\Sigma)/2}$, and we range over $\Sigma / \sigma_{\text{rms}}$.

<br>

## Computing My Optimal Aim-Point

I wanted to see where I should personally aim when playing darts. I recorded a sample of 50 dart throws. Then, I fitted a Gaussian to that data (math discussed in the [appendix](/blog/where-to-aim-in-darts-appendix/#fitting-throw-data-to-a-bivariate-gaussian), but it's very standard) to determine my accuracy profile, i.e. $\Sigma$, and compute my optimal aim-point.

<center>
<div class="overflow-container">
<div class="overflow-content">
<embed src="/blog-assets/where-to-aim-in-darts/my_accuracy_profile.png" alt="My Accuracy Profile" height="350px" />
&nbsp;&nbsp;
<embed src="/blog-assets/where-to-aim-in-darts/my_expected_score.png" alt="My Expected Score" height="350px" />
</div>
</div>
</center>

As you can see, extremely mediocre accuracy. I am so bad, that apparently it is optimal for me to aim at the 7 segment, as it's likely I will miss and accidentally hit the 16 or 19 segment.

**Note**: Even though I was aiming for the bullseye in every trial, I seem to have a slight bias towards the right. I am not accounting for this in my optimal aim calculation.

<br>

## Conclusion

I just find it hilarious that for a majority of people, aiming at the center of the dart board is not optimal. At the very top level, the pros will be aiming at the triple 20. At the intermediate level, you will either be aiming at the triple 19, or if you are as bad as me you will be aiming at the center of the 7. Only if you struggle to even hit the dart board should you aim at the bullseye. I love you darts, never change.