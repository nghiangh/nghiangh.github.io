---
title: "Algebraic Equations"
slug: algebraic-equations
topics: [algebra]
order: 120
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

A polynomial's coefficients give the sum and product of its roots before we calculate any individual root. To compute the sum of their squares, detect repeated roots, or find a lower-degree equation to solve, it helps to understand expressions that stay fixed when the roots are reordered. We start with multivariate polynomials and develop symmetric polynomials and Newton's identities, then use them to study cubic, quartic, and reciprocal equations.

## 2. Multivariate polynomials and polynomial functions {#multivariate-polynomials}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Monomials, multi-indices, and degree)</p>

Let $$K$$ be a field and $$n\ge1$$. For a **multi-index** $$\alpha=(\alpha_1,\ldots,\alpha_n)\in\mathbb N^n$$, put

$$
X^\alpha=X_1^{\alpha_1}\cdots X_n^{\alpha_n},\qquad
\lvert\alpha\rvert=\alpha_1+\cdots+\alpha_n.
$$

A **multivariate polynomial** is a finite sum $$F=\sum_\alpha c_\alpha X^\alpha$$ with $$c_\alpha\in K$$. The terms $$X^\alpha$$ are the **monomials**. Two polynomials are equal when all corresponding coefficients are equal. We add coefficientwise and multiply using $$X^\alpha X^\beta=X^{\alpha+\beta}$$. These operations define $$K[X_1,\ldots,X_n]$$.

For $$F\ne0$$, the **total degree** and the **degree in** $$X_i$$ are respectively

$$
\deg F=\max_{c_\alpha\ne0}\lvert\alpha\rvert,\qquad
\deg_{X_i}F=\max_{c_\alpha\ne0}\alpha_i.
$$

A nonzero polynomial is **homogeneous of degree** $$d$$ if every monomial with nonzero coefficient satisfies $$\lvert\alpha\rvert=d$$.

</div>

**Example 1 (Total degree and homogeneous parts)**

Take $$F=2X_1^3X_2-X_1X_2^2+4X_2+1$$ over $$\mathbb Q$$. The monomials have total degrees $$4,3,1,0$$. Hence $$\deg F=4$$, while $$\deg_{X_1}F=3$$ and $$\deg_{X_2}F=2$$. Grouping terms by degree gives the unique decomposition of $$F$$ into its homogeneous parts.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Substitution and uniqueness on a grid)</p>

Substituting $$X_i=x_i$$ into each monomial of $$F$$ defines a polynomial function $$\widehat F:K^n\to K$$. Let $$E_i\subseteq K$$ satisfy $$\lvert E_i\rvert>\deg_{X_i} F$$ for all $$i$$ if $$F\ne0$$. If $$F$$ vanishes at every point of $$E_1\times\cdots\times E_n$$, then $$F=0$$. In particular, over an infinite field, two polynomials define the same function on $$K^n$$ exactly when they are equal.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$n=1$$, this is the root bound for a univariate polynomial. Suppose the result holds for $$n-1$$ variables. Write $$F=\sum_{j=0}^d F_j(X_1,\ldots,X_{n-1})X_n^j$$, with $$d=\deg_{X_n}F$$ if $$F\ne0$$. Fix a point of $$E_1\times\cdots\times E_{n-1}$$. The resulting univariate polynomial vanishes at every point of $$E_n$$ and has degree at most $$d$$. Thus every coefficient $$F_j$$ vanishes at the chosen point. This holds on the whole grid in $$n-1$$ dimensions, and each coordinate degree of $$F_j$$ is at most the corresponding degree of $$F$$. Induction gives $$F_j=0$$ for every $$j$$.

</details>

## 3. Symmetric polynomials {#symmetric-polynomials}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Symmetric and elementary symmetric polynomials)</p>

A polynomial $$F\in K[X_1,\ldots,X_n]$$ is **symmetric** if permuting its variables by any $$\sigma\in S_n$$ gives the same polynomial.

$$
F(X_{\sigma(1)},\ldots,X_{\sigma(n)})=F(X_1,\ldots,X_n).
$$

Put $$e_0=1$$. The $$j$$th **elementary symmetric polynomial** is the sum of products of $$j$$ variables with distinct indices.

$$
e_j=\sum_{1\le i_1<\cdots<i_j\le n}X_{i_1}\cdots X_{i_j},
\qquad 1\le j\le n .
$$

</div>

**Remark 1 (A basis from symmetric monomial sums)**

Permuting coordinates partitions $$\mathbb N^n$$ into orbits. A symmetric polynomial has equal coefficients at monomials in the same orbit. The sum of the distinct monomials in each orbit therefore gives a basis of the symmetric polynomials over $$K$$. These sums span by grouping monomials into orbits, and are linearly independent because different orbits share no monomial.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Fundamental theorem of symmetric polynomials)</p>

Every symmetric polynomial $$F\in K[X_1,\ldots,X_n]$$ can be written uniquely as

$$
F=H(e_1,\ldots,e_n),\qquad H\in K[T_1,\ldots,T_n].
$$

In particular, $$e_1,\ldots,e_n$$ are algebraically independent over $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Order the multi-indices lexicographically, comparing the first coordinate at which they differ. The leading monomial of a nonzero polynomial is the monomial with greatest index in this order. Since the order is preserved by adding the same index, the leading monomial of a product is the product of the leading monomials. If $$\alpha,\beta$$ are the two leading indices, only the pair $$(\alpha,\beta)$$ gives the greatest sum $$\alpha+\beta$$.

Suppose the leading monomial of $$F$$ is $$X^\alpha$$ with coefficient $$c$$. Symmetry forces $$\alpha_1\ge\cdots\ge\alpha_n$$. Indeed, if $$i<j$$ and $$\alpha_i<\alpha_j$$, swapping $$X_i,X_j$$ would produce a larger monomial with the same coefficient $$c$$. The leading monomial of $$e_j$$ is $$X_1\cdots X_j$$, with coefficient $$1$$. Set $$\alpha_{n+1}=0$$. The product

$$
e_1^{\alpha_1-\alpha_2}e_2^{\alpha_2-\alpha_3}\cdots e_n^{\alpha_n}
$$

has leading monomial $$X^\alpha$$ because the exponent at position $$i$$ is $$\sum_{j=i}^n(\alpha_j-\alpha_{j+1})=\alpha_i$$. Subtract $$c$$ times this product from $$F$$ to cancel its leading monomial. The product is homogeneous of degree $$\lvert\alpha\rvert$$, so subtraction does not increase total degree. Only finitely many monomials lie below the original degree bound, and the leading monomial decreases strictly at each step. The process terminates and gives the required expression.

For uniqueness, given $$\gamma\in\mathbb N^n$$, the leading monomial of $$e_1^{\gamma_1}\cdots e_n^{\gamma_n}$$ has exponents $$\alpha_i=\sum_{j=i}^n\gamma_j$$. Different $$\gamma$$ give different $$\alpha$$ because $$\gamma_i=\alpha_i-\alpha_{i+1}$$. In any nonzero linear combination of these products, the largest leading monomial therefore cannot cancel. Thus $$H(e_1,\ldots,e_n)=0$$ only if $$H=0$$.

</details>

## 4. Power sums and Newton's identities {#newton-identities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Newton's identities)</p>

Put $$s_k=\sum_{i=1}^n X_i^k$$ for $$k\ge1$$, called the **power sum** of degree $$k$$. With the elementary symmetric polynomials $$e_j$$, Newton's identities give

$$
\begin{aligned}
s_k+\sum_{j=1}^{k-1}(-1)^je_j s_{k-j}+(-1)^kk e_k &= 0
&& (1\le k\le n),\\
s_k+\sum_{j=1}^{n}(-1)^je_j s_{k-j}&=0
&& (k>n).
\end{aligned}
$$

Thus $$e_1,\ldots,e_n$$ determine all $$s_k$$. Conversely, in characteristic zero, $$s_1,\ldots,s_n$$ successively determine $$e_1,\ldots,e_n$$ because the $$k$$th step requires division only by $$k$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Work coefficientwise in the indeterminate $$t$$. Put $$E(t)=\prod_i(1-X_i t)=\sum_{j=0}^{n}(-1)^j e_j t^j$$. From the geometric series identity $$\sum_{k\ge1}X_i^k t^k=X_i t/(1-X_i t)$$, we get

$$
E(t)\sum_{k\ge1}s_k t^k
=\sum_{i=1}^n X_it\prod_{j\ne i}(1-X_jt).
$$

On the right, a product of $$k$$ distinct variables occurs exactly $$k$$ times, once for each choice of the variable contributing the outside factor $$X_it$$. Each occurrence has sign $$(-1)^{k-1}$$. Thus the coefficient of $$t^k$$ on the right is $$(-1)^{k-1}ke_k$$ for $$k\le n$$ and zero for $$k>n$$. On the left, the coefficient is $$\sum_{j=0}^{\min(n,k-1)}(-1)^je_j s_{k-j}$$. Comparing gives the two identities.

</details>

**Remark 2 (Two generating systems in characteristic zero)**

In characteristic zero, the first three cases give $$e_1=s_1$$, $$e_2=(s_1^2-s_2)/2$$, and $$e_3=(s_1^3-3s_1s_2+2s_3)/6$$ when there are at least three variables. In general, Newton's identities give degree-by-degree conversions between $$e_1,\ldots,e_n$$ and $$s_1,\ldots,s_n$$. Thus a symmetric polynomial has a unique expression in $$s_1,\ldots,s_n$$. The identities before division by $$k$$ also hold in positive characteristic.

**Example 2 (Computing a higher power sum by recurrence)**

For three values with $$e_1=4$$, $$e_2=1$$, and $$e_3=-6$$, we obtain

$$
\begin{aligned}
s_1&=4,\\
s_2&=e_1s_1-2e_2=16-2=14,\\
s_3&=e_1s_2-e_2s_1+3e_3=56-4-18=34,\\
s_4&=e_1s_3-e_2s_2+e_3s_1=136-14-24=98.
\end{aligned}
$$

From degree $$4$$ onward, each power sum requires only the three immediately preceding sums.

## 5. Algebraic equations and cubic equations {#algebraic-equations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Algebraic equations and roots)</p>

Let $$P(T)\in K[T]$$ have degree $$n\ge1$$. An **algebraic equation** is an equation $$P(x)=0$$. For a specified extension field $$L/K$$, we seek the roots $$x\in L$$ of the equation. Over $$\mathbb C$$, the polynomial has exactly $$n$$ roots counted with multiplicity. Dividing by the leading coefficient makes the equation monic.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Viète's formulas and symmetric expressions in the roots)</p>

If $$P(T)=T^n+a_1T^{n-1}+\cdots+a_n=\prod_{i=1}^n(T-x_i)$$ in an extension field of $$K$$, then

$$
e_j(x_1,\ldots,x_n)=(-1)^ja_j,\qquad 1\le j\le n.
$$

Thus every symmetric polynomial expression $$F=H(e_1,\ldots,e_n)$$ over $$K$$ takes the value $$H(-a_1,a_2,\ldots,(-1)^na_n)$$ on the root list. The formula comes from matching the coefficient of $$T^{n-j}$$ in the product, where each term selects $$-x_i$$ from exactly $$j$$ factors.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Discriminant of a monic polynomial)</p>

Given the roots $$x_1,\ldots,x_n$$ counted with multiplicity, the **discriminant** of monic $$P$$ is

$$
\operatorname{disc}(P)=\prod_{1\le i<j\le n}(x_i-x_j)^2 .
$$

This is the square of the Vandermonde product. It is symmetric because a permutation only reorders pairs and may change the signs of differences before squaring. The discriminant is therefore a polynomial in the coefficients of $$P$$. The product is zero exactly when two positions in the root list carry the same value, meaning that $$P$$ has a repeated root.

</div>

### 5.1. Cardano's formulas {#cardano}

From here we solve equations over $$\mathbb C$$. An equation is **solvable by radicals** if its roots can be expressed from its coefficients and rational numbers by finitely many additions, subtractions, multiplications, divisions, and root extractions. To apply Cardano's formulas, first eliminate the quadratic term from the cubic.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Reducing a cubic to depressed form)</p>

For the monic equation $$x^3+ax^2+bx+c=0$$, the substitution $$x=y-a/3$$ gives $$y^3+py+q=0$$, where

$$
p=b-\frac{a^2}{3},\qquad
q=\frac{2a^3}{27}-\frac{ab}{3}+c .
$$

Expanding gives quadratic coefficient $$-a+a=0$$, linear coefficient $$a^2/3-2a^2/3+b$$, and constant coefficient $$-a^3/27+a^3/9-ab/3+c$$. After finding $$y$$, recover $$x=y-a/3$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Cardano's formulas and compatible cube roots)</p>

For $$y^3+py+q=0$$, put

$$
D_C=\left(\frac q2\right)^2+\left(\frac p3\right)^3,\qquad
U=-\frac q2+\sqrt{D_C},\qquad V=-\frac q2-\sqrt{D_C}.
$$

Choose $$u,v\in\mathbb C$$ with $$u^3=U$$, $$v^3=V$$, and $$uv=-p/3$$. With $$\omega=e^{2\pi i/3}$$, the three roots counted with multiplicity are

$$
y_j=\omega^j u+\omega^{-j}v,\qquad j=0,1,2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$y=u+v$$. Then

$$
(u+v)^3+p(u+v)+q=u^3+v^3+q+(3uv+p)(u+v).
$$

To make the right-hand side vanish, require $$u^3+v^3=-q$$ and $$uv=-p/3$$. Thus $$u^3,v^3$$ are the two roots of $$Z^2+qZ+(-p/3)^3=0$$. The quadratic formula gives the stated $$U,V$$.

If $$U\ne0$$, choose a cube root $$u$$ of $$U$$ and set $$v=-p/(3u)$$. Since $$UV=(-p/3)^3$$, this gives $$v^3=V$$. If $$U=0$$ and $$V\ne0$$, exchange the roles of $$U,V$$. If both vanish, then $$p=q=0$$, so take $$u=v=0$$. Multiplying $$u$$ by $$\omega^j$$ and $$v$$ by $$\omega^{-j}$$ preserves the cubes and the product.

To verify multiplicities, use $$1+\omega+\omega^2=0$$. The sum of the $$y_j$$ is zero, and their sum of squares is $$6uv$$, so the sum of pairwise products is $$-3uv=p$$. The product of the three values is $$u^3+v^3=-q$$ because $$(u+\omega v)(u+\omega^2v)=u^2-uv+v^2$$. Therefore $$\prod_{j=0}^2(Y-y_j)=Y^3+pY+q$$, even if some values coincide.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The discriminant and the number of real roots of a cubic)</p>

For $$P(Y)=Y^3+pY+q$$, we have $$\operatorname{disc}(P)=-4p^3-27q^2=-108D_C$$. If $$p,q\in\mathbb R$$, the sign of $$D_C$$ classifies the roots as follows.

- $$D_C>0$$ gives one real root and two nonreal conjugate roots.
- $$D_C=0$$ gives a repeated root. If $$p=q=0$$, the root $$0$$ has multiplicity three. Otherwise, $$-3q/(2p)$$ has multiplicity two and $$3q/p$$ has multiplicity one.
- $$D_C<0$$ gives three distinct real roots.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Take two of the three roots, $$y_1,y_2$$, and put $$r=y_1+y_2$$ and $$s=y_1y_2$$. The remaining root is $$-r$$. Viète's formulas give $$p=s-r^2$$ and $$q=rs$$. Hence

$$
\begin{aligned}
\operatorname{disc}(P)
&=(y_1-y_2)^2(y_1+r)^2(y_2+r)^2\\
&=(r^2-4s)(2r^2+s)^2\\
&=4(r^2-s)^3-27r^2s^2=-4p^3-27q^2.
\end{aligned}
$$

With real coefficients, nonreal roots come in conjugate pairs. If all three roots are real and distinct, the product of squared differences is positive. If there is one real root $$z$$ and a nonreal pair $$w,\overline w$$, the product $$(z-w)^2(z-\overline w)^2=\lvert z-w\rvert^4$$ is positive while $$(w-\overline w)^2<0$$. Thus the discriminant is negative. A zero discriminant gives a repeated root. If $$p\ne0$$, put $$t=-3q/(2p)$$. The equation $$4p^3+27q^2=0$$ gives $$p=-3t^2$$ and $$q=2t^3$$. Therefore $$P(Y)=(Y-t)^2(Y+2t)$$, with simple root $$-2t$$.

</details>

**Example 3 (Solving a cubic from its general form)**

Take $$x^3-3x^2-3x-4=0$$. Substituting $$x=y+1$$ gives $$y^3-6y-9=0$$. Cardano's quantities are

$$
D_C=\frac{81}{4}-8=\frac{49}{4},\qquad
U=8,\qquad V=1.
$$

Choose $$u=2$$ and $$v=1$$ so that $$uv=2=-p/3$$. The roots in $$y$$ are $$3,2\omega+\omega^2,2\omega^2+\omega$$. Adding $$1$$ and using $$1+\omega+\omega^2=0$$ gives $$x=4,\omega,\omega^2$$. Indeed, the original polynomial is $$(X-4)(X^2+X+1)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (A trigonometric formula for three real roots)</p>

Suppose $$p,q\in\mathbb R$$ and $$D_C<0$$. Then $$p<0$$. Set $$d=\sqrt{-p/3}>0$$ and $$\theta=\tfrac13\arccos(-q/(2d^3))$$. The three roots are

$$
y_j=2d\cos\left(\theta+\frac{2j\pi}{3}\right),\qquad j=0,1,2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The condition $$D_C<0$$ gives $$\lvert q\rvert<2d^3$$, so $$0<\theta<\pi/3$$. Put $$y=2d\cos t$$ and use $$p=-3d^2$$. Then

$$
y^3+py+q=2d^3(4\cos^3t-3\cos t)+q=2d^3\cos(3t)+q.
$$

For $$t=\theta+2j\pi/3$$, the right-hand side is zero. The corresponding cosine values lie respectively in $$(1/2,1)$$, $$(-1,-1/2)$$, and $$(-1/2,1/2)$$, giving three distinct roots.

</details>

## 6. Quartic equations {#quartic-equations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Depressed form of a quartic)</p>

Set $$x=y-a/4$$ in the monic equation $$x^4+ax^3+bx^2+cx+d=0$$. Expanding and collecting powers of $$y$$ gives $$y^4+py^2+qy+r=0$$, where

$$
p=b-\frac{3a^2}{8},\qquad
q=c-\frac{ab}{2}+\frac{a^3}{8},\qquad
r=d-\frac{ac}{4}+\frac{a^2b}{16}-\frac{3a^4}{256}.
$$

The coefficient of $$y^3$$ is $$-a+a=0$$. If $$q=0$$, we have a **biquadratic equation**. Set $$z=y^2$$ to solve $$z^2+pz+r=0$$. Each root $$z$$ then gives the roots of $$y^2=z$$. If $$r=0$$, factoring out $$y$$ lowers the degree directly.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Ferrari's method)</p>

Suppose $$q\ne0$$ in $$y^4+py^2+qy+r=0$$. Choose a root $$m$$ of the **resolvent cubic**

$$
R(M)=M^3+2pM^2+(p^2-4r)M-q^2=0.
$$

Since $$R(0)=-q^2\ne0$$, choose $$s$$ with $$s^2=m$$ and $$s\ne0$$. Put $$t=-q/(2s)$$. The quartic then factors into the two quadratic equations

$$
y^2-sy+\frac{p+m}{2}-t=0,\qquad
y^2+sy+\frac{p+m}{2}+t=0.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The idea is to add a quadratic term and a constant to both sides to obtain a square. In detail, the given equation is equivalent to

$$
\left(y^2+\frac{p+m}{2}\right)^2=my^2-qy+\frac{(p+m)^2}{4}-r.
$$

Require the right-hand side to equal $$(sy+t)^2$$. Matching the coefficients of $$y^2$$ and $$y$$ gives $$s^2=m$$ and $$2st=-q$$. The constant coefficient of this square is then $$t^2=q^2/(4m)$$. Matching it to the right-hand side requires $$q^2=m\bigl((p+m)^2-4r\bigr)$$, which is exactly $$R(m)=0$$. Factoring the difference of squares and setting each factor to zero gives the stated quadratics.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Euler's interpretation of the same resolvent)</p>

Let $$y_1,y_2,y_3,y_4$$ be the root list of $$Y^4+pY^2+qY+r$$. Put $$u=y_1+y_2$$, $$v=y_1+y_3$$, and $$w=y_1+y_4$$. Then $$u^2,v^2,w^2$$ are the three roots of $$R$$. Conversely, choose square roots $$u,v,w$$ of the three roots of $$R$$ with $$uvw=-q$$. The four roots of the quartic are

$$
\frac{u+v+w}{2},\qquad
\frac{u-v-w}{2},\qquad
\frac{-u+v-w}{2},\qquad
\frac{-u-v+w}{2}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$\sum_i y_i=0$$, adding the definitions of $$u,v,w$$ gives $$u+v+w=2y_1$$, yielding the other three expressions as well. Put $$S_1=u^2+v^2+w^2$$ and $$S_2=u^2v^2+u^2w^2+v^2w^2$$. Pairing the first two and the last two roots gives the product

$$
\left(Y^2-uY+\frac{u^2-(v+w)^2}{4}\right)
\left(Y^2+uY+\frac{u^2-(v-w)^2}{4}\right).
$$

The quadratic coefficient is $$-S_1/2$$, the linear coefficient is $$-uvw$$, and the constant is $$(S_1^2-4S_2)/16$$. Indeed, if the factor constants are $$A,B$$, these coefficients are $$A+B-u^2$$, $$u(A-B)$$, and $$AB$$, respectively. Substituting $$A,B$$ gives the stated formulas. Matching with $$p,q,r$$ gives

$$
S_1=-2p,\qquad S_2=p^2-4r,\qquad u^2v^2w^2=q^2.
$$

These are Viète's formulas for $$R$$. Conversely, Viète's formulas give product $$q^2$$ for the three roots of $$R$$, so the signs of the square roots can be chosen to make $$uvw=-q$$. When $$q=0$$, at least one square root is zero and the product condition already holds. Substituting back gives the original quartic, so the formulas also preserve multiplicities.

</details>

**Remark 3 (The discriminant of the resolvent)**

With Euler's choice of variables, the three differences between the roots of $$R$$ are

$$
\begin{aligned}
u^2-v^2&=(y_2-y_3)(y_1-y_4),\\
u^2-w^2&=(y_2-y_4)(y_1-y_3),\\
v^2-w^2&=(y_3-y_4)(y_1-y_2).
\end{aligned}
$$

Each identity follows by factoring a difference of squares and using $$\sum_i y_i=0$$. Multiplying the squares of these three differences gives precisely the six squared differences of the quartic roots. Thus $$\operatorname{disc}(R)=\operatorname{disc}(P)$$ for $$P(Y)=Y^4+pY^2+qY+r$$.

**Example 4 (Solving a quartic by Ferrari's method)**

Consider $$y^4-15y^2+10y+24=0$$. Here $$p=-15$$, $$q=10$$, and $$r=24$$, so

$$
R(M)=M^3-30M^2+129M-100=(M-1)(M-4)(M-25).
$$

Choose $$m=25$$, $$s=5$$, and $$t=-1$$. The equation becomes $$(y^2+5)^2=(5y-1)^2$$. Factoring the difference of squares gives

$$
(y^2-5y+6)(y^2+5y+4)
=(y-2)(y-3)(y+1)(y+4)=0.
$$

The four roots are $$2,3,-1,-4$$. The Euler formulas can also be checked with $$u=-5,v=-2,w=-1$$ from the roots of $$R$$, since $$uvw=-10=-q$$.

## 7. Reciprocal equations and transformations of roots {#special-equations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Reciprocal and anti-reciprocal polynomials)</p>

Let $$P(X)=a_0X^n+a_1X^{n-1}+\cdots+a_n$$ have degree $$n\ge1$$. It is **reciprocal** if $$a_j=a_{n-j}$$ for all $$j$$, and **anti-reciprocal** if $$a_j=-a_{n-j}$$ for all $$j$$. These conditions are equivalent to the respective identities

$$
X^nP(1/X)=P(X),\qquad X^nP(1/X)=-P(X).
$$

If $$P$$ has either form, then $$a_n=\pm a_0\ne0$$, so every root is nonzero. The identity implies that if $$x$$ is a root, then so is $$1/x$$. For anti-reciprocal $$P$$, we have $$P(1)=0$$, and division by $$X-1$$ gives a reciprocal polynomial. For reciprocal $$P$$ of odd degree, we have $$P(-1)=0$$, and division by $$X+1$$ gives a reciprocal polynomial of even degree.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Substituting $$1$$ into the anti-reciprocal identity gives $$P(1)=-P(1)$$. Write $$P=(X-1)Q$$ and substitute it into the identity to get $$(1-X)X^{n-1}Q(1/X)=-(X-1)Q(X)$$. Canceling $$X-1$$ gives reciprocity of $$Q$$. For reciprocal $$P$$ of odd degree, substituting $$-1$$ gives $$-P(-1)=P(-1)$$. Extract $$X+1$$ and use $$X(1/X+1)=X+1$$ to cancel that factor and obtain reciprocity of the quotient.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Reducing the degree of a reciprocal equation by substitution)</p>

Let $$P$$ be reciprocal of degree $$2m$$, written $$P(X)=\sum_{j=0}^{2m}a_jX^{2m-j}$$. Set $$U=X+X^{-1}$$. Then

$$
\begin{aligned}
X^{-m}P(X)&=Q(U),&
Q(U)&=a_m+\sum_{k=1}^m a_{m-k}S_k(U),\\
S_0(U)&=2,&S_1(U)&=U,&
S_k(U)&=US_{k-1}(U)-S_{k-2}(U)\qquad(k\ge2).
\end{aligned}
$$

The polynomial $$Q$$ has degree $$m$$. Each root $$u$$ of $$Q$$ gives roots of $$P$$ via $$x^2-ux+1=0$$. If $$Q(U)=a_0\prod_{j=1}^m(U-u_j)$$ with roots counted by multiplicity, then $$P(X)=a_0\prod_{j=1}^m(X^2-u_jX+1)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Divide $$P(X)$$ by $$X^m$$ and pair the terms of powers $$k$$ and $$-k$$. Since their coefficients agree, the $$k$$th pair gives $$a_{m-k}(X^k+X^{-k})$$. For $$k\ge2$$,

$$
(X+X^{-1})(X^{k-1}+X^{-(k-1)})
=(X^k+X^{-k})+(X^{k-2}+X^{-(k-2)}).
$$

The recurrence thus gives $$X^k+X^{-k}=S_k(U)$$. Starting with $$S_1(U)=U$$, the recurrence shows that each $$S_k$$ for $$k\ge1$$ has degree $$k$$ and leading coefficient $$1$$. Therefore $$Q$$ has degree $$m$$ and leading coefficient $$a_0$$. Finally, substituting $$U=X+X^{-1}$$ into the factorization of $$Q$$ and multiplying by $$X^m$$ gives the stated product of quadratics.

</details>

**Example 5 (Reducing a reciprocal quartic)**

Let $$P(X)=X^4-3X^3+2X^2-3X+1$$. Divide the equation by $$x^2$$ because $$x=0$$ is not a root. Set $$u=x+1/x$$ and use $$x^2+1/x^2=u^2-2$$. The equation becomes

$$
u^2-2-3u+2=u(u-3)=0.
$$

When $$u=0$$, we get $$x^2+1=0$$ with roots $$\pm i$$. When $$u=3$$, we get $$x^2-3x+1=0$$ with roots $$(3\pm\sqrt5)/2$$. Each pair has product $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Transforming an equation by a polynomial in its roots)</p>

Let monic $$P\in K[X]$$ have roots $$x_1,\ldots,x_n$$ listed in a splitting field, and let $$G\in K[X]$$. Then the polynomial

$$
Q(Y)=\prod_{i=1}^n\bigl(Y-G(x_i)\bigr)
$$

has coefficients in $$K$$. After finding a root $$u$$ of $$Q$$, the corresponding roots of $$P$$ satisfy $$P(x)=0$$ and $$G(x)=u$$. Over a field containing $$u$$, they are exactly the roots of $$\gcd(P(X),G(X)-u)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each coefficient of $$Q$$ is a symmetric polynomial in $$x_1,\ldots,x_n$$ because a permutation only reorders the factors. The fundamental theorem of symmetric polynomials expresses it in terms of $$e_1(x),\ldots,e_n(x)$$. These values belong to $$K$$ by Viète's formulas, so $$Q\in K[Y]$$. The GCD statement follows because the common roots of the two polynomials are exactly the roots of their GCD, by divisibility in one direction and Bézout's identity in the other.

</details>

**Example 6 (Constructing the equation whose roots are the squares of the original roots)**

Let $$P(X)=X^3-4X^2+X+6$$ and set $$G(X)=X^2$$. Viète's formulas give $$e_1=4$$, $$e_2=1$$, and $$e_3=-6$$. The power sums from Section 4 give $$s_2=14$$ and $$s_4=98$$. Thus the new roots $$x_i^2$$ have elementary symmetric values

$$
e_1(x_1^2,x_2^2,x_3^2)=14,\qquad
e_2(x_1^2,x_2^2,x_3^2)=\frac{14^2-98}{2}=49,\qquad
e_3(x_1^2,x_2^2,x_3^2)=(-6)^2=36 .
$$

Hence $$Q(Y)=Y^3-14Y^2+49Y-36=(Y-1)(Y-4)(Y-9)$$. Squaring loses the sign information. Substituting the corresponding square roots into $$P$$ gives the roots $$-1,2,3$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter X, pp. 405–452.
