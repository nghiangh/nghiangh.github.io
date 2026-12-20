---
title: Uniform Distribution
slug: uniform-distribution
topics: [statistics]
order: 10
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

Its density with respect to $$\nu$$ is

$$

f(x) = \frac{\mathbf 1_A (x)}{\nu(A)}
$$

</div>

For disjoint measurable sets $$B_1,B_2,\ldots$$, their intersections with $$A$$ are disjoint and satisfy $$A\cap\bigcup_j B_j=\bigcup_j(A\cap B_j)$$. Countable additivity of $$\nu$$ and division by $$\nu(A)$$ therefore give $$\mathbb P_A(\bigcup_j B_j)=\sum_j\mathbb P_A(B_j)$$. The measure is nonnegative and $$\mathbb P_A(S)=\nu(A)/\nu(A)=1$$. For each measurable $$B$$, integrating the density over $$B$$ gives $$\int_B\mathbf 1_A/\nu(A)\,d\nu=\nu(A\cap B)/\nu(A)$$.

For Lebesgue measure this construction gives constant density over a region. For counting measure it gives equal point masses. See [Distribution]({{ '/writing/probability/distribution/' | relative_url }}) for the distinction between a density and a point mass.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditioning and products of uniform laws)</p>

1. If $$X$$ is uniform on $$A$$ and $$C$$ is measurable with $$\nu(A\cap C)>0$$, then the law of $$X$$ given $$X\in C$$ is uniform on $$A\cap C$$ relative to $$\nu$$.
2. Let $$A_1,A_2$$ have finite positive measure under $$\sigma$$-finite reference measures $$\nu_1,\nu_2$$, respectively. A pair is uniform on $$A_1\times A_2$$ relative to $$\nu_1\otimes\nu_2$$ exactly when its coordinates are independent and individually uniform on $$A_1$$ and $$A_2$$ under the respective measures.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The event $$\{X\in C\}$$ has probability $$\nu(A\cap C)/\nu(A)>0$$. For every measurable $$B$$, the intersection of $$\{X\in B\}$$ with this event is $$\{X\in B\cap C\}$$. Thus

$$
\mathbb P(X\in B\mid X\in C)
=\frac{\nu(A\cap B\cap C)/\nu(A)}{\nu(A\cap C)/\nu(A)}
=\frac{\nu((A\cap C)\cap B)}{\nu(A\cap C)}.
$$

Since $$0<\nu(A\cap C)\le\nu(A)<\infty$$, this is exactly the uniform law on $$A\cap C$$.

For the product statement, let $$\rho$$ be the uniform law on $$A_1\times A_2$$. The intersection with a measurable rectangle $$B_1\times B_2$$ is $$(A_1\cap B_1)\times(A_2\cap B_2)$$. The rectangle formula for the product reference measure gives

$$
\rho(B_1\times B_2)
=\frac{\nu_1(A_1\cap B_1)\nu_2(A_2\cap B_2)}{\nu_1(A_1)\nu_2(A_2)}
=\mathbb P_{A_1}(B_1)\mathbb P_{A_2}(B_2).
$$

Taking one coordinate set to be the entire coordinate space gives the marginal in the other coordinate. With both marginals identified, the displayed factorization gives independence. Conversely, independent coordinates with these two uniform marginals have the same joint probabilities as $$\rho$$ on every measurable rectangle. Rectangles form a generating $$\pi$$-system, so uniqueness of finite measures gives equality on the entire product $$\sigma$$-algebra.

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

For the CDF, the intersection $$[a,b]\cap(-\infty,x]$$ is empty when $$x<a$$, has length $$x-a$$ when $$a\le x<b$$, and has length $$b-a$$ when $$x\ge b$$. Dividing these lengths by $$b-a$$ yields the three cases. In particular, for $$a\le c<d\le b$$,

$$
\mathbb P(c<X\le d)=\frac{d-c}{b-a},
\qquad
F_X^{-1}(p)=a+p(b-a)\quad(0<p<1).
$$

The interval probability is $$F_X(d)-F_X(c)$$. For $$0<p<1$$, the CDF is strictly increasing on $$[a,b]$$, and $$a+p(b-a)$$ is the first point at which it reaches $$p$$, so it equals the generalized quantile. An endpoint has probability zero, so open and closed versions of the interval give the same law. For example, if a bus door opens at a time uniformly distributed between $$0$$ and $$12$$ minutes from now, the probability it opens between minute $$3$$ and minute $$6$$ is $$(6-3)/12=1/4$$. Given that it opens between minutes $$2$$ and $$8$$, the conditional probability for minutes $$3$$ through $$6$$ is $$3/6=1/2$$.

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

Put $$L=b-a>0$$. For $$a\le x<b$$, the inequality $$a+LU\le x$$ is equivalent to $$U\le(x-a)/L$$, where the threshold lies in $$[0,1)$$. Its probability is $$(x-a)/L$$ by the standard uniform CDF. Since $$X\in[a,b]$$ almost surely, the CDF is zero below $$a$$ and one at or above $$b$$. Hence the law of $$X$$ is $$\operatorname{Unif}(a,b)$$.

The density of $$U$$ equals one on $$(0,1)$$, and its endpoints have probability zero. For any real $$r>-1$$, compute the moment by integrating away from zero and then letting the lower limit tend to zero:

$$
\mathbb E[U^r]
=\lim_{\varepsilon\downarrow0}\int_\varepsilon^1 u^r\,du
=\lim_{\varepsilon\downarrow0}\frac{1-\varepsilon^{r+1}}{r+1}
=\frac{1}{r+1}.
$$

The limit follows by monotone convergence for the nonnegative integrand. In particular, $$\mathbb E[U]=1/2$$ and $$\mathbb E[U^2]=1/3$$. Thus $$\mathbb E[X]=a+L/2=m$$ and $$X-m=L(U-1/2)$$. Squaring and taking expectations gives

$$
\operatorname{Var}(X)
=L^2\left(\mathbb E[U^2]-\mathbb E[U]+\tfrac14\right)
=\frac{L^2}{12}.
$$

The second raw moment is $$m^2+L^2/12$$. In terms of the endpoints this equals $$\bigl(3(a+b)^2+(b-a)^2\bigr)/12=(a^2+ab+b^2)/3$$.

Changing variables from $$x$$ to $$u=x-m$$ in the integral for the centered moments gives $$L^{-1}\int_{-L/2}^{L/2}u^j\,du$$ at order $$j$$. For $$j=2k+1$$, the change of sign $$u\mapsto-u$$ changes the integral to its negative, so it is zero. For $$j=2k$$, the two halves contribute equally, giving

$$
\mathbb E[(X-m)^{2k}]
=\frac2L\int_0^{L/2}u^{2k}\,du
=\frac2L\frac{(L/2)^{2k+1}}{2k+1}
=\frac{L^{2k}}{2^{2k}(2k+1)}.
$$

</details>

For $$s\ne0$$, let $$I$$ be the interval with endpoints $$sa+t$$ and $$sb+t$$ in increasing order. For any Borel set $$B$$, substituting $$y=sx+t$$ in the probability integral gives

$$
\mathbb P(sX+t\in B)
=\frac{1}{b-a}\int_a^b \mathbf 1_B(sx+t)\,dx
=\frac{\lambda(B\cap I)}{\lvert s\rvert(b-a)}.
$$

The absolute value accounts for the reversal of the endpoints when $$s<0$$, and $$\lvert s\rvert(b-a)$$ is the length of $$I$$. For $$s=0$$ all the mass is at $$t$$. The CDF gives median $$m$$, and the third centered moment gives skewness zero. Dividing the fourth centered moment $$L^4/80$$ by the squared variance $$(L^2/12)^2$$ gives kurtosis $$9/5$$.

For the [moment generating function]({{ '/writing/probability/expectation/#moment-generating-function' | relative_url }}), direct integration gives

$$
M_X(t)=
\begin{cases}
\dfrac{e^{bt}-e^{at}}{(b-a)t},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

Indeed, $$M_X(t)=(b-a)^{-1}\int_a^b e^{tx}\,dx$$. For $$t\ne0$$ the antiderivative is $$e^{tx}/t$$, so evaluating at both endpoints gives the first case. At $$t=0$$ the expectation is $$\mathbb E[1]=1$$. For any fixed real $$t$$, the bound $$e^{tX}\le e^{\lvert t\rvert\max\{\lvert a\rvert,\lvert b\rvert\}}$$ gives finiteness.

<!-- ### From a uniform variable to other laws

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Inverse-transform sampling)</p>

Let $$F$$ be a CDF and define $$Q(u)=\inf\{x:F(x)\ge u\}$$ for $$0<u<1$$. If $$U\sim\operatorname{Unif}(0,1)$$, then $$Q(U)$$ has CDF $$F$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$0<u<1$$, let $$C_u=\{x:F(x)\ge u\}$$. The limits of a CDF at $$-\infty$$ and $$+\infty$$ imply that $$C_u$$ is nonempty and bounded below, so $$q=\inf C_u$$ is finite. For each positive integer $$j$$, the definition of the infimum gives a point of $$C_u$$ below $$q+1/j$$. Monotonicity then yields $$F(q+1/j)\ge u$$. Right continuity gives $$F(q)\ge u$$, so $$q\in C_u$$.

If $$F(x)\ge u$$, the definition of the infimum gives $$Q(u)\le x$$. Conversely, if $$Q(u)\le x$$, then monotonicity and $$F(Q(u))\ge u$$ give $$F(x)\ge u$$. Hence

$$
\{u\in(0,1):Q(u)\le x\}=\{u\in(0,1):u\le F(x)\}.
$$

The right-hand side is Borel for every $$x$$, so $$Q$$ is measurable. Define $$Q(U)$$ arbitrarily at the two null endpoints of $$U$$ if needed. Applying the event identity gives $$\mathbb P(Q(U)\le x)=\mathbb P(U\le F(x))=F(x)$$, since the standard uniform CDF is the identity on $$[0,1]$$.

</details>

For an exponential distribution of rate $$\lambda>0$$, the CDF on $$[0,\infty)$$ is $$1-e^{-\lambda x}$$. Solving $$1-e^{-\lambda x}=u$$ gives $$Q(u)=-\log(1-u)/\lambda$$. Since $$1-U$$ is also uniform, $$-\log U/\lambda$$ has the same exponential law. For a standard normal sample, use $$Q(U)=\Phi^{-1}(U)$$, or the Box–Muller construction in [Normal Distribution]({{ '/writing/statistics/normal-distribution/#simulation-by-the-boxmuller-transform' | relative_url }}).

The transformation also works in the other direction when $$F$$ is continuous. For $$0<u<1$$ we already have $$F(Q(u))\ge u$$. Every $$x<Q(u)$$ satisfies $$F(x)<u$$, so letting $$x$$ increase to $$Q(u)$$ gives $$F(Q(u))\le u$$ by continuity. Hence $$F(Q(u))=u$$ even if $$F$$ has flat intervals. If $$X$$ has CDF $$F$$, the theorem gives $$X\stackrel d=Q(U)$$. Applying the same Borel map $$F$$ to variables with the same law gives $$F(X)\stackrel d=F(Q(U))=U$$. This is the **probability integral transform**.

The standard uniform law is $$\operatorname{Beta}(1,1)$$ because the beta density with those parameters is constant on $$(0,1)$$. For independent standard uniforms $$U,V$$, their sum has the two-summand Irwin–Hall distribution. Convolution gives

$$
f_{U+V}(s)=\int_0^1 \mathbf 1_{\{0<s-u<1\}}\,du
=\begin{cases}
s,&0<s\le1,\\
2-s,&1<s<2,\\
0,&\text{otherwise}.
\end{cases}
$$

For $$0<s\le1$$, the intersection $$(0,1)\cap(s-1,s)$$ is $$(0,s)$$ and has length $$s$$. For $$1<s<2$$ it is $$(s-1,1)$$ and has length $$2-s$$. Outside $$0<s<2$$ the intersection has length zero. -->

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

The CDF rises by $$1/n$$ at each support value because the events $$\{X=x_j\}$$ are disjoint and each has probability $$1/n$$. For $$0<p\le1$$, put $$j=\lceil np\rceil$$. Then $$(j-1)/n<p\le j/n$$. At $$x_j$$ the CDF is $$j/n$$, while at every smaller point it is at most $$(j-1)/n$$. This verifies the quantile formula. For every function $$g:D\to\mathbb R$$, expanding the expectation over those same events gives $$\mathbb E[g(X)]=n^{-1}\sum_{j=1}^n g(x_j)$$. Taking $$g(x)=x$$ gives the ordinary arithmetic mean, and taking $$g(x)=(x-\mathbb E[X])^2$$ gives the variance of a draw from the set.

**Example.** For a fair six-sided die, $$\mathbb P(X\ge4)=3/6=1/2$$. Given that the roll is even, the possibilities are $$2,4,6$$ with equal probabilities, so $$\mathbb P(X\ge4\mid X\text{ is even})=2/3$$.

### An evenly spaced grid

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments of a discrete uniform grid)</p>

Let $$n\ge1$$ be an integer, let $$Z$$ be uniform on $$\{0,1,\ldots,n-1\}$$, and let $$X=a+hZ$$ with $$h>0$$. Then $$X$$ is uniform on the grid $$\{a,a+h,\ldots,b\}$$ with $$b=a+h(n-1)$$. Its mean and variance are

$$
\mathbb E[X]=\frac{a+b}{2},
\qquad
\operatorname{Var}(X)=\frac{h^2(n^2-1)}{12}.
$$

In particular, for consecutive integers $$a,\ldots,b$$, there are $$n=b-a+1$$ possible values and the variance is $$((b-a+1)^2-1)/12$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Since $$h>0$$, the map $$j\mapsto a+hj$$ is one-to-one on $$\{0,\ldots,n-1\}$$. The event $$\{X=a+hj\}$$ is therefore exactly $$\{Z=j\}$$, with probability $$1/n$$. The grid accounts for all these masses.

To compute the moments of $$Z$$, sum the identities $$(j+1)^2-j^2=2j+1$$ and $$(j+1)^3-j^3=3j^2+3j+1$$ over $$j=0,\ldots,n-1$$. The left sides telescope:

$$
n^2=2\sum_{j=0}^{n-1}j+n,
\qquad
n^3=3\sum_{j=0}^{n-1}j^2+3\sum_{j=0}^{n-1}j+n.
$$

The first equality gives $$\sum_j j=n(n-1)/2$$. Substituting this into the second gives $$\sum_j j^2=n(n-1)(2n-1)/6$$, with both sums over the same range. Multiplying by the common point mass $$1/n$$ gives the first and second moments. In particular,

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

Since $$X-\mathbb E[X]=h(Z-\mathbb E[Z])$$, the variance scales by $$h^2$$. Its mean is $$a+h(n-1)/2=(a+b)/2$$. When $$n=1$$, the formula gives variance zero, as the grid contains only $$a$$.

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

For $$z\ne1$$, multiplying the finite sum by $$1-z$$ cancels all terms except $$1-z^n$$. At $$z=1$$ the sum has $$n$$ terms equal to one. Since $$e^{tX}=e^{at}(e^{ht})^Z$$, taking expectations gives $$M_X(t)=e^{at}G_Z(e^{ht})$$. This yields the MGF

$$
M_X(t)=
\begin{cases}
e^{at}\dfrac{e^{nht}-1}{n(e^{ht}-1)},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

A uniform variable $$U$$ on $$(0,1)$$ also simulates the standard grid through $$Z_n=\lfloor nU\rfloor$$. For $$0\le j<n$$, the event $$\{Z_n=j\}$$ is $$\{j/n\le U<(j+1)/n\}$$ and has probability $$1/n$$. On the single probability-one event $$\{0<U<1\}$$, the floor inequality gives $$0\le U-Z_n/n<1/n$$ for every $$n$$. Thus $$Z_n/n\to U$$ almost surely, and almost-sure convergence implies convergence in distribution to the continuous uniform law.

## Uniform distributions on regions

A uniform point on a rectangle has independent uniform coordinates by the product theorem. For a Borel region $$R$$ of finite positive area $$\lambda_2(R)$$, Tonelli's theorem gives the first coordinate's marginal density as $$\lambda(R_x)/\lambda_2(R)$$, where $$R_x=\{y:(x,y)\in R\}$$. Indeed, integrating the joint density $$\mathbf 1_R(x,y)/\lambda_2(R)$$ over $$y$$ gives the cross-section length divided by the total area. Integrating over $$x$$ instead gives the second marginal.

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

Each trial accepts with probability $$p=\nu(C)/\nu(A)>0$$. The event $$\{T>k\}$$ is that each of the first $$k$$ draws lies outside $$C$$. Independence gives $$\mathbb P(T>k)=(1-p)^k$$ for $$k\ge1$$, and continuity from above yields $$\mathbb P(T=\infty)=0$$. The accepted value can be assigned any fixed value on this null event.

For any measurable $$B$$, the event $$\{T=k,\ X_T\in B\}$$ occurs when the first $$k-1$$ draws lie outside $$C$$ and the $$k$$th lies in $$B\cap C$$. Thus

$$
\mathbb P(T=k,\ X_T\in B)
=(1-p)^{k-1}\frac{\nu(B\cap C)}{\nu(A)}.
$$

For $$k=1$$ there are no earlier draws and the factor for them is one. Summing over the disjoint possible acceptance times gives

$$
\mathbb P(X_T\in B)
=\frac{\nu(B\cap C)}{\nu(A)}\sum_{k=1}^\infty(1-p)^{k-1}
=\frac{\nu(B\cap C)}{\nu(C)}.
$$

This is the uniform law on $$C$$. Finally, for an integer-valued waiting time, $$T=\sum_{k=0}^\infty\mathbf 1_{\{T>k\}}$$ because exactly $$T$$ indices contribute when $$T$$ is finite. Monotone convergence allows the expectation to pass through this nonnegative sum, yielding $$\mathbb E[T]=\sum_{k=0}^\infty(1-p)^k=1/p$$.

</details>

For the triangle above, draw two independent standard uniforms and retain the pair when $$0<Y<X<1$$. Its area is half the area of the unit square, so the expected number of pairs drawn per accepted point is two.

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
