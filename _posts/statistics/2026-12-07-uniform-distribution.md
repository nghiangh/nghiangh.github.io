---
title: Uniform Distribution
slug: uniform-distribution
topics: [statistics]
order: 20
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A uniform distribution gives equal probabilities to sets of equal size. The meaning of size depends on the reference measure. On an interval it is length. On a finite set it is the number of outcomes. On a region of the plane it is area. A common construction gives all three versions.

## Uniform laws from a reference measure

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Uniform distribution on a measurable set)</p>

Let $$(S,\mathcal S,\nu)$$ be a measure space and let $$A\in\mathcal S$$ satisfy $$0<\nu(A)<\infty$$. The **uniform law on $$A$$ relative to $$\nu$$** is the probability measure

$$
\mathbb P_A(B)=\frac{\nu(A\cap B)}{\nu(A)},\qquad B\in\mathcal S.
$$

Its density with respect to $$\nu$$ is $$\mathbf 1_A/\nu(A)$$.

</div>

Countable additivity follows from that of $$\nu$$, and $$\mathbb P_A(S)=1$$. For Lebesgue measure this construction gives constant density over a region. For counting measure it gives equal point masses. See [Distribution]({{ '/writing/probability/distribution/' | relative_url }}) for the distinction between a density and a point mass.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditioning and products of uniform laws)</p>

1. If $$X$$ is uniform on $$A$$ and $$C$$ is measurable with $$\nu(A\cap C)>0$$, then the law of $$X$$ given $$X\in C$$ is uniform on $$A\cap C$$ relative to $$\nu$$.
2. Let $$A_1,A_2$$ have finite positive measure under $$\sigma$$-finite reference measures $$\nu_1,\nu_2$$, respectively. A pair is uniform on $$A_1\times A_2$$ relative to $$\nu_1\otimes\nu_2$$ exactly when its coordinates are independent and individually uniform on $$A_1$$ and $$A_2$$ under the respective measures.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Divide $$\mathbb P_A(B\cap C)=\nu(A\cap B\cap C)/\nu(A)$$ by $$\mathbb P_A(C)=\nu(A\cap C)/\nu(A)$$. The result is $$\nu((A\cap C)\cap B)/\nu(A\cap C)$$.
2. Under the product reference measure, the probability of a measurable rectangle $$B_1\times B_2$$ is the product of $$\nu_1(A_1\cap B_1)/\nu_1(A_1)$$ and $$\nu_2(A_2\cap B_2)/\nu_2(A_2)$$. Setting either $$B_j$$ equal to its entire coordinate space gives the other marginal. The product on rectangles is also the defining probability for independent coordinates, and rectangles determine the joint law.

</details>

## Continuous uniform distribution

### Density, cumulative distribution, and quantiles

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Continuous uniform distribution)</p>

For real $$a<b$$, write $$X\sim\operatorname{Unif}(a,b)$$ if $$X$$ is uniform on $$[a,b]$$ relative to Lebesgue measure. The PDF and CDF are

$$
f_X(x)=\frac{\mathbf 1_{[a,b]}(x)}{b-a},
\qquad
F_X(x)=
\begin{cases}
0,&x<a,\\
\dfrac{x-a}{b-a},&a\le x<b,\\
1,&x\ge b.
\end{cases}
$$

The standard continuous uniform distribution has $$a=0$$ and $$b=1$$.

</div>

The density is constant because the probability of a Borel set is the length of its intersection with $$[a,b]$$ divided by $$b-a$$. Intersecting with $$(-\infty,x]$$ gives the CDF. In particular, for $$a\le c<d\le b$$,

$$
\mathbb P(c<X\le d)=\frac{d-c}{b-a},
\qquad
F_X^{-1}(p)=a+p(b-a)\quad(0<p<1).
$$

The quantile formula comes from solving $$F_X(x)=p$$. An endpoint has probability zero, so open and closed versions of the interval give the same law. For example, if a bus door opens at a time uniformly distributed between $$0$$ and $$12$$ minutes from now, the probability it opens between minute $$3$$ and minute $$6$$ is $$(6-3)/12=1/4$$. Given that it opens between minutes $$2$$ and $$8$$, the conditional probability for minutes $$3$$ through $$6$$ is $$3/6=1/2$$.

### Affine transformations, moments, and the MGF

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Scaling and moments of a continuous uniform variable)</p>

Let $$U\sim\operatorname{Unif}(0,1)$$. Then $$X=a+(b-a)U$$ has law $$\operatorname{Unif}(a,b)$$. For $$r>-1$$, $$\mathbb E[U^r]=1/(r+1)$$. If $$m=(a+b)/2$$, then

$$
\mathbb E[X]=m,\qquad
\mathbb E[X^2]=\frac{a^2+ab+b^2}{3},\qquad
\operatorname{Var}(X)=\frac{(b-a)^2}{12}.
$$

For any integer $$k\ge0$$,

$$
\mathbb E[(X-m)^{2k+1}]=0,\qquad
\mathbb E[(X-m)^{2k}]
=\frac{(b-a)^{2k}}{2^{2k}(2k+1)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For $$a\le x\le b$$ we have $$\mathbb P(X\le x)=\mathbb P(U\le(x-a)/(b-a))=(x-a)/(b-a)$$. This is the uniform CDF.
2. Integrating the standard uniform density gives $$\mathbb E[U^r]=\int_0^1u^r\,du=1/(r+1)$$. In particular, $$\mathbb E[U]=1/2$$ and $$\operatorname{Var}(U)=1/3-1/4=1/12$$. Since $$X=a+(b-a)U$$, its mean is $$m$$ and its variance is $$(b-a)^2\operatorname{Var}(U)$$. Adding $$m^2$$ to the variance gives the stated second moment.
3. The centered variable is uniform on $$[-L/2,L/2]$$ with $$L=b-a$$. Integrating an odd power over this symmetric interval gives zero. Integrating an even power gives

   $$
   \mathbb E[(X-m)^{2k}]
   =\frac2L\int_0^{L/2}u^{2k}\,du
   =\frac{L^{2k}}{2^{2k}(2k+1)}.
   $$

</details>

If $$s\ne0$$, the law of $$sX+t$$ is uniform on the interval with endpoints $$sa+t$$ and $$sb+t$$. When $$s<0$$ the endpoints exchange order. For $$s=0$$ all the mass is at $$t$$. Symmetry also gives median $$m$$, skewness zero, and kurtosis $$9/5$$ by dividing the fourth centered moment by the square of the variance.

For the [moment generating function]({{ '/writing/probability/expectation/#moment-generating-function' | relative_url }}), direct integration gives

$$
M_X(t)=
\begin{cases}
\dfrac{e^{bt}-e^{at}}{(b-a)t},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

Indeed, for $$t\ne0$$ integrate $$e^{tx}/(b-a)$$ from $$a$$ to $$b$$. At $$0$$ the integrand in the expectation is $$1$$. The transform is finite for every real $$t$$ because $$X$$ is bounded.

### From a uniform variable to other laws

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Inverse-transform sampling)</p>

Let $$F$$ be a CDF and define $$Q(u)=\inf\{x:F(x)\ge u\}$$ for $$0<u<1$$. If $$U\sim\operatorname{Unif}(0,1)$$, then $$Q(U)$$ has CDF $$F$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Monotonicity and right continuity give $$Q(u)\le x$$ exactly when $$u\le F(x)$$. In particular, the infimum belongs to the set $$\{x:F(x)\ge u\}$$ because a sequence of points in the set can decrease to it. Thus $$\mathbb P(Q(U)\le x)=\mathbb P(U\le F(x))=F(x)$$.

</details>

For an exponential distribution of rate $$\lambda>0$$, the CDF on $$[0,\infty)$$ is $$1-e^{-\lambda x}$$. Solving $$1-e^{-\lambda x}=u$$ gives $$Q(u)=-\log(1-u)/\lambda$$. Since $$1-U$$ is also uniform, $$-\log U/\lambda$$ has the same exponential law. For a standard normal sample, use $$Q(U)=\Phi^{-1}(U)$$, or the Box–Muller construction in [Normal Distribution]({{ '/writing/statistics/normal-distribution/#simulation-by-the-boxmuller-transform' | relative_url }}).

The transformation also works in the other direction when $$F$$ is continuous. For $$0<u<1$$, continuity gives $$F(Q(u))=u$$, since $$F$$ reaches level $$u$$ at its generalized inverse. By the theorem, $$X$$ with CDF $$F$$ has the same law as $$Q(U)$$. Applying $$F$$ to both sides in distribution shows that $$F(X)$$ has the same law as $$F(Q(U))=U$$. This is the **probability integral transform**.

The standard uniform law is $$\operatorname{Beta}(1,1)$$ because the beta density with those parameters is constant on $$(0,1)$$. For independent standard uniforms $$U,V$$, their sum has the two-summand Irwin–Hall distribution. Convolution gives

$$
f_{U+V}(s)=\int_0^1 \mathbf 1_{\{0<s-u<1\}}\,du
=\begin{cases}
s,&0<s\le1,\\
2-s,&1<s<2,\\
0,&\text{otherwise}.
\end{cases}
$$

The integral measures the length of $$(0,1)\cap(s-1,s)$$. The length grows until $$s=1$$, then shrinks to zero at $$s=2$$.

## Discrete uniform distribution

### A finite set of outcomes

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Discrete uniform distribution)</p>

If $$D$$ is a finite set with $$n=\#D\ge1$$, a variable $$X$$ is **uniform on $$D$$** if

$$
p_X(x)=\frac{\mathbf 1_D(x)}{n},
\qquad
\mathbb P(X\in B)=\frac{\#(B\cap D)}{n}.
$$

</div>

This is the general uniform law with counting measure. For a nonempty subset $$C\subseteq D$$, conditioning on $$X\in C$$ gives the uniform law on $$C$$. A uniform law on an infinite countable set cannot give every point the same mass: a positive common mass would sum to infinity, and a zero common mass would sum to zero.

If $$D=\{x_1,\ldots,x_n\}\subset\mathbb R$$ with $$x_1<\cdots<x_n$$, then

$$
F_X(t)=\frac{1}{n}\sum_{j=1}^n\mathbf 1_{\{x_j\le t\}},
\qquad
Q_X(p)=x_{\lceil np\rceil}\quad(0<p\le1).
$$

The CDF rises by $$1/n$$ at each support value. The quantile picks the first index $$j$$ for which $$j/n\ge p$$. For every function $$g:D\to\mathbb R$$, $$\mathbb E[g(X)]=n^{-1}\sum_{j=1}^n g(x_j)$$. Taking $$g(x)=x$$ gives the ordinary arithmetic mean, and taking $$g(x)=(x-\mathbb E[X])^2$$ gives the variance of a draw from the set.

**Example.** For a fair six-sided die, $$\mathbb P(X\ge4)=3/6=1/2$$. Given that the roll is even, the possibilities are $$2,4,6$$ with equal probabilities, so $$\mathbb P(X\ge4\mid X\text{ is even})=2/3$$.

### An evenly spaced grid

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments of a discrete uniform grid)</p>

Let $$Z$$ be uniform on $$\{0,1,\ldots,n-1\}$$ and let $$X=a+hZ$$ with $$h>0$$. Then $$X$$ is uniform on the grid $$\{a,a+h,\ldots,b\}$$ with $$b=a+h(n-1)$$. Its mean and variance are

$$
\mathbb E[X]=\frac{a+b}{2},
\qquad
\operatorname{Var}(X)=\frac{h^2(n^2-1)}{12}.
$$

In particular, for consecutive integers $$a,\ldots,b$$, there are $$n=b-a+1$$ possible values and the variance is $$((b-a+1)^2-1)/12$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The map $$j\mapsto a+hj$$ sends each of the $$n$$ equally likely integer values to a distinct grid point. The sums of the integers and their squares give

$$
\begin{aligned}
\mathbb E[Z]
&=\frac1n\sum_{j=0}^{n-1}j=\frac{n-1}{2},\\
\mathbb E[Z^2]
&=\frac1n\sum_{j=0}^{n-1}j^2=\frac{(n-1)(2n-1)}{6},\\
\operatorname{Var}(Z)
&=\frac{(n-1)(2n-1)}{6}-\frac{(n-1)^2}{4}
=\frac{n^2-1}{12}.
\end{aligned}
$$

Finally, $$\mathbb E[X]=a+h\mathbb E[Z]$$ and $$\operatorname{Var}(X)=h^2\operatorname{Var}(Z)$$.

</details>

On the interval $$a\le x<b$$, the number of grid points at or below $$x$$ is $$\lfloor(x-a)/h\rfloor+1$$, so the CDF there is $$\bigl(\lfloor(x-a)/h\rfloor+1\bigr)/n$$. It equals zero below $$a$$ and one at or above $$b$$. The quantile is $$a+h(\lceil np\rceil-1)$$ for $$0<p\le1$$.

For the standard count $$Z$$ the PGF is a finite geometric sum:

$$
G_Z(z)=\frac1n\sum_{j=0}^{n-1}z^j
=\begin{cases}
\dfrac{1-z^n}{n(1-z)},&z\ne1,\\[6pt]
1,&z=1.
\end{cases}
$$

Substituting $$z=e^{ht}$$ and multiplying by $$e^{at}$$ gives the MGF of $$X=a+hZ$$:

$$
M_X(t)=
\begin{cases}
e^{at}\dfrac{e^{nht}-1}{n(e^{ht}-1)},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

A uniform variable $$U$$ on $$(0,1)$$ also simulates the standard grid through $$Z_n=\lfloor nU\rfloor$$, since each event $$\{j\le nU<j+1\}$$ corresponds to an interval of length $$1/n$$. Using the same $$U$$ for every $$n$$ gives $$0\le U-Z_n/n<1/n$$. Thus $$Z_n/n\to U$$ almost surely, and the laws of these rescaled grids converge to the continuous uniform law.

## Uniform distributions on regions

A uniform point on a rectangle has independent uniform coordinates by the product theorem. For a general planar region, a coordinate's marginal density is proportional to the length of the region's cross-section at that coordinate.

For example, let $$(X,Y)$$ be uniform on the triangle $$T=\{(x,y):0<y<x<1\}$$. Its area is $$\int_0^1 x\,dx=1/2$$, so its joint PDF is $$2\mathbf 1_T(x,y)$$. Integrating over the slice $$0<y<x$$ or over $$y<x<1$$ gives

$$
f_X(x)=2x\mathbf 1_{(0,1)}(x),
\qquad
f_Y(y)=2(1-y)\mathbf 1_{(0,1)}(y).
$$

At a fixed $$x\in(0,1)$$, the conditional density of $$Y$$ is $$1/x$$ on $$(0,x)$$, so $$Y\mid X=x\sim\operatorname{Unif}(0,x)$$. The joint density is constant on the triangle, while the marginal densities vary because the slice lengths vary.

### Rejection sampling

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sampling a uniform law by rejection)</p>

Suppose $$C\subseteq A$$ with $$0<\nu(C)\le\nu(A)<\infty$$. Draw IID samples from the uniform law on $$A$$ and let $$T$$ be the first index with $$X_T\in C$$. Then $$X_T$$ is uniform on $$C$$. The acceptance probability per draw is $$p=\nu(C)/\nu(A)$$ and $$\mathbb E[T]=1/p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Since $$\mathbb P(T>k)=(1-p)^k\to0$$, acceptance occurs almost surely. For measurable $$B\subseteq C$$, independence gives

$$
\mathbb P(T=k,\ X_T\in B)
=(1-p)^{k-1}\frac{\nu(B)}{\nu(A)}.
$$

Summing the geometric series over $$k\ge1$$ gives $$\mathbb P(X_T\in B)=\nu(B)/\nu(C)$$. The tail sum for the expected number of draws is $$\mathbb E[T]=\sum_{k\ge0}\mathbb P(T>k)=1/p$$.

</details>

For the triangle above, draw two independent standard uniforms and retain the pair when $$0<Y<X<1$$. Its area is half the area of the unit square, so the expected number of pairs drawn per accepted point is two.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
