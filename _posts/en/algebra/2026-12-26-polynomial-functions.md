---
title: "Polynomial Functions"
slug: polynomial-functions
topics: [algebra]
order: 110
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

Substituting an element $$x$$ for the indeterminate $$X$$ turns a polynomial $$F$$ into a value $$F(x)$$. As $$x$$ ranges over a field, these values define a polynomial function. Substitution lets us express roots through divisibility, build a polynomial from prescribed values, and express root multiplicities through linear factors. We use the same operation to explain how quotient rings encode the relation $$P(x)=0$$ and how to construct a field in which a polynomial splits.

## 2. Substitution and polynomial functions {#substitution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The substitution homomorphism and its uniqueness)</p>

Let $$K$$ be a field, let $$A$$ be a unital associative $$K$$-algebra with identity $$1_A$$, and let $$x\in A$$. There is a unique $$K$$-algebra homomorphism $$\operatorname{ev}_x:K[X]\to A$$ sending $$X$$ to $$x$$. This **substitution homomorphism** is given by

$$
\operatorname{ev}_x(F)=F(x)=\sum_{j=0}^{n}c_j x^j,
\qquad F=\sum_{j=0}^{n}c_jX^j,\qquad x^0=1_A.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

A $$K$$-algebra homomorphism preserves the identity and scalar multiplication. If it sends $$X$$ to $$x$$, it must send $$X^j$$ to $$x^j$$, and linearity forces the stated sum for the image of $$F$$. Conversely, the formula defines a linear map sending $$1$$ to $$1_A$$ and $$X$$ to $$x$$. If $$G=\sum_j d_jX^j$$, then

$$
F(x)G(x)
=\sum_{i,j}c_id_j x^ia^j
=\sum_k\left(\sum_{i+j=k}c_id_j\right)x^k
=(FG)(x).
$$

Scalars commute with every element of $$A$$. Thus the map also preserves multiplication, including when $$A$$ is a matrix algebra.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Polynomial functions and zeros)</p>

For $$F\in K[X]$$, the **polynomial function** defined by $$F$$ on $$A$$ is $$\widehat F_A:A\to A$$, $$x\mapsto F(x)$$. An element $$x\in A$$ is a **zero** of $$F$$ if $$F(x)=0_A$$.

Give the set of functions $$A\to A$$ pointwise operations. The map $$F\mapsto\widehat F_A$$ is then a $$K$$-algebra homomorphism because evaluation $$F\mapsto F(x)$$ is a homomorphism for each $$x$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Minimal polynomials, algebraic elements, and transcendental elements)</p>

The ideal $$I_x=\{F\in K[X]:F(x)=0_A\}=\ker\operatorname{ev}_x$$ consists of the polynomial relations of $$x$$. If $$I_x\ne(0)$$, its unique monic generator $$\mu_{x,K}$$ is the **minimal polynomial** of $$x$$ over $$K$$. Equivalently, it is the monic polynomial of least degree among nonzero polynomials vanishing at $$x$$, and

$$
F(x)=0_A\quad\Longleftrightarrow\quad \mu_{x,K}\mid F.
$$

When $$A=L$$ is a field extension of $$K$$, an element $$x$$ is **algebraic** over $$K$$ if $$I_x\ne(0)$$ and **transcendental** over $$K$$ if $$I_x=(0)$$. The degree of an algebraic element over $$K$$ is $$\deg\mu_{x,K}$$.

</div>

**Example 1 (Substituting a matrix into a polynomial)**

In $$M_2(\mathbb Q)$$, consider

$$
M=\begin{pmatrix}0&2\\1&0\end{pmatrix},
\qquad M^2=\begin{pmatrix}2&0\\0&2\end{pmatrix}=2I_2 .
$$

Thus $$(X^2-2)(M)=0$$. No nonzero constant vanishes at $$M$$ because substitution sends $$c$$ to $$cI_2$$. If $$uX+v$$ with $$u\ne0$$ vanished at $$M$$, then $$M=-(v/u)I_2$$, contrary to its off-diagonal entries. Hence $$\mu_{M,\mathbb Q}=X^2-2$$. For instance, evaluating $$X^3+3X+1$$ at $$M$$ gives $$5M+I_2$$ by substituting $$M^3=2M$$.

**Remark 1 (Substituting one polynomial into another)**

For $$G\in K[X]$$, substitution into $$G$$ gives the **composition** $$(F\circ G)(X)=F(G(X))$$. If both $$F,G$$ are nonconstant, the highest-degree term of $$F(G(X))$$ comes from $$\operatorname{lc}(F)G(X)^{\deg F}$$. Thus $$\deg(F\circ G)=(\deg F)(\deg G)$$. For nonconstant $$G$$, the map $$F\mapsto F\circ G$$ is injective because every $$F\ne0$$ still has nonzero image, including when $$F$$ is constant.

## 3. Roots and Lagrange interpolation {#roots-and-interpolation}

### 3.1. Roots of a polynomial {#polynomial-roots}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Root of a polynomial)</p>

Let $$F\in K[X]$$ and let $$L$$ be a field extension of $$K$$. An element $$x\in L$$ is a **root** of $$F$$ in $$L$$ if

$$
F(x)=0_L.
$$

The root set of $$F$$ in $$L$$ is $$Z_L(F)=\{x\in L:F(x)=0_L\}$$. For example, for $$F=X^2+1$$, we have $$Z_{\mathbb R}(F)=\varnothing$$ and $$Z_{\mathbb C}(F)=\{i,-i\}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The factor theorem and the root bound)</p>

Let $$F\in K[X]$$ and $$x\in K$$. The remainder on dividing $$F$$ by $$X-x$$ is $$F(x)$$. Thus $$F(x)=0$$ if and only if $$X-x\mid F$$. More generally, for distinct $$x_1,\ldots,x_r$$ in $$K$$,

$$
(\forall i,\ F(x_i)=0)
\quad\Longleftrightarrow\quad
\prod_{i=1}^r(X-x_i)\mid F.
$$

A nonzero polynomial of degree $$n$$ therefore has at most $$n$$ distinct roots in $$K$$ or in any field extension of $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Euclidean division gives $$F=(X-x)Q+c$$ with $$c\in K$$. Substituting $$X=x$$ gives $$c=F(x)$$. For several roots, suppose we have already extracted $$F=\prod_{i=1}^{j-1}(X-x_i)Q_j$$. Evaluate both sides at $$x_j$$. Each $$x_j-x_i\ne0$$, so $$Q_j(x_j)=0$$ and hence $$X-x_j\mid Q_j$$. Induction gives the stated product. If $$F\ne0$$, the degree of a product dividing $$F$$ cannot exceed $$\deg F$$. The argument applies in an extension because the degree of $$F$$ stays the same over that field.

</details>

**Remark 2 (The number of zeros in an algebra)**

The root bound uses cancellation of nonzero factors in a field. For instance, in the algebra $$A=K\times K$$ the polynomial $$X^2-X$$ has four zeros $$(0,0),(0,1),(1,0),(1,1)$$ because multiplication and evaluation are coordinatewise.

### 3.2. Lagrange interpolation {#lagrange-interpolation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Lagrange interpolation)</p>

Let $$r\ge1$$, let the **nodes** $$x_1,\ldots,x_r\in K$$ be distinct, and let $$b_1,\ldots,b_r\in K$$. There is a unique polynomial $$H$$ of degree less than $$r$$ with $$H(x_i)=b_i$$ for every $$i$$. Put

$$
L_i(X)=\prod_{j\ne i}\frac{X-x_j}{x_i-x_j},
\qquad
H(X)=\sum_{i=1}^r b_i L_i(X),
\qquad
P(X)=\prod_{i=1}^r(X-x_i).
$$

All polynomials taking the prescribed values at the nodes have the form $$H+PQ$$ for $$Q\in K[X]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

At $$x_i$$, each factor in the product $$L_i(x_i)$$ equals $$1$$. At $$x_j$$ with $$j\ne i$$, one numerator factor is zero. Thus $$L_i(x_j)=\delta_{ij}$$, where $$\delta_{ij}$$ equals $$1$$ if $$i=j$$ and $$0$$ otherwise. Substitution into the sum gives $$H(x_j)=b_j$$. Each $$L_i$$ has degree $$r-1$$, including $$r=1$$ when the empty product equals $$1$$.

If $$F(x_i)=b_i$$, then $$F-H$$ vanishes at each node, so $$P\mid F-H$$. Conversely, every multiple of $$P$$ vanishes at the nodes, so $$H+PQ$$ takes the prescribed values. If $$F$$ also has degree less than $$r$$, then $$F-H$$ has degree less than $$r$$, so this multiple of $$P$$ must be zero.

</details>

**Example 2 (Constructing a polynomial from three values)**

Over $$\mathbb Q$$, suppose we want $$H(-1)=2$$, $$H(0)=1$$, and $$H(2)=5$$. Each denominator is the product of the differences between its node and the other two nodes.

$$
\begin{aligned}
L_{-1}(X)&=\frac{X(X-2)}{3},\\
L_0(X)&=-\frac{(X+1)(X-2)}{2},\\
L_2(X)&=\frac{X(X+1)}{6}.
\end{aligned}
$$

The combination $$2L_{-1}+L_0+5L_2$$ simplifies to $$X^2+1$$. So all polynomials satisfying the three conditions are $$X^2+1+X(X+1)(X-2)Q(X)$$ for $$Q\in\mathbb Q[X]$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Polynomial functions over infinite and finite fields)</p>

If $$K$$ is infinite, the map $$F\mapsto\widehat F_K$$ is injective. If $$K$$ has $$q$$ elements, every function $$K\to K$$ has exactly one polynomial representative of degree less than $$q$$, and two polynomials define the same function if and only if their difference is divisible by

$$
\prod_{x\in K}(X-x)=X^q-X.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Over an infinite field, the difference of two polynomials defining the same function has infinitely many roots and is therefore zero. Over a finite field, interpolation at all $$q$$ elements gives the unique representative and the divisibility condition. By Lagrange's theorem for the finite group $$K^\times$$, each $$x\ne0$$ satisfies $$x^{q-1}=1$$. Hence $$x^q=x$$ for every $$x\in K$$, including zero. The product above divides $$X^q-X$$, and both are monic of degree $$q$$, so they are equal.

</details>

## 4. Root multiplicity and Viète's formulas {#multiplicity-and-taylor}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Root multiplicity)</p>

Let $$F\in K[X]\setminus\{0\}$$ and $$x\in K$$. The **multiplicity of $$x$$ in $$F$$** is

$$
m_x(F)=\max\{m\in\mathbb N:(X-x)^m\mid F\}.
$$

Equivalently, $$F=(X-x)^{m_x(F)}G$$ with $$G(x)\ne0$$. If $$m_x(F)=0$$, then $$x$$ is not a root. If $$m_x(F)=1$$, then $$x$$ is a **simple root**. If $$m_x(F)\ge2$$, then $$x$$ is a **multiple root**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Polynomial factorization)</p>

Let $$F\in K[X]$$ have positive degree. A **factorization** of $$F$$ over $$K$$ is an expression $$F=cQ_1\cdots Q_s$$, where $$c\in K^\times$$, $$s\ge1$$, and each $$Q_j\in K[X]$$ has positive degree. If each $$Q_j$$ is irreducible, this is a **factorization into irreducibles**. Absorbing the leading coefficients into $$c$$ and grouping equal monic factors gives

$$
F=\operatorname{lc}(F)\prod_{j=1}^{r}P_j^{e_j},
\qquad e_j\ge1,
$$

where the $$P_j$$ are distinct monic irreducibles in $$K[X]$$. The polynomial $$F$$ **splits over** $$K$$ if every $$P_j$$ has degree $$1$$. In that case each $$P_j=X-x_j$$ gives a root $$x_j$$ of multiplicity $$e_j$$. For nonzero constant polynomials, we use the empty product.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Extracting the linear factors)</p>

Each $$F\in K[X]\setminus\{0\}$$ has a unique expression

$$
F=\prod_{\substack{x\in K\\F(x)=0}}(X-x)^{m_x(F)}\,G,
\qquad (\forall x\in K)\ G(x)\ne0.
$$

In particular, the sum of root multiplicities in $$K$$ is at most $$\deg F$$. It equals $$\deg F$$ exactly when $$F$$ splits over $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each $$X-x$$ is a monic irreducible polynomial. Its exponent in the unique factorization of $$F$$ is precisely $$m_x(F)$$. Extract all factors of this form. The remaining factor $$G$$ has no linear factor and hence no root in $$K$$ by the factor theorem. The degree formula gives $$\deg F=\sum_x m_x(F)+\deg G$$, with the sum taken over the roots.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Viète's formulas)</p>

For $$x_1,\ldots,x_n\in K$$, put $$e_0=1$$ and define the $$j$$th **elementary symmetric polynomial** in these values by

$$
e_j=\sum_{1\le i_1<\cdots<i_j\le n}x_{i_1}\cdots x_{i_j},
\qquad 1\le j\le n .
$$

If $$F=\sum_{k=0}^n c_kX^k=c_n\prod_{i=1}^n(X-x_i)$$ with $$c_n\ne0$$, then

$$
c_{n-j}=(-1)^jc_n e_j,\qquad 0\le j\le n .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

To obtain a term containing $$X^{n-j}$$ from the product of the $$X-x_i$$, choose $$X$$ from exactly $$n-j$$ factors and $$-x_i$$ from the remaining $$j$$ factors. Each set of $$j$$ indices gives one term $$(-1)^ja_{i_1}\cdots x_{i_j}X^{n-j}$$, and every term of that degree arises this way. Summing the coefficients and multiplying by $$c_n$$ gives the formula.

</details>

**Example 3 (Counting repeated roots in Viète's formulas)**

The polynomial $$F=2(X-1)^2(X+3)$$ has root list $$1,1,-3$$. We compute $$e_1=1+1-3=-1$$, $$e_2=1\cdot1+1\cdot(-3)+1\cdot(-3)=-5$$, and $$e_3=-3$$. The coefficients below the leading coefficient $$2$$ are $$-2e_1=2$$, $$2e_2=-10$$, and $$-2e_3=6$$, giving $$F=2X^3+2X^2-10X+6$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Applying the root bound to multiplicative groups)</p>

Every finite subgroup $$G\subseteq K^\times$$ is **cyclic**. In particular, the multiplicative group $$K^\times$$ of a finite field $$K$$ is cyclic.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$d$$ be the least common multiple of the orders of the elements of $$G$$. Every element satisfies $$x^d=1$$, so the root bound for $$X^d-1$$ gives $$\lvert G\rvert\le d$$. For each maximal prime power $$p^e$$ dividing $$d$$, the definition of the least common multiple gives an element $$g_p$$ of order $$p^es_p$$ with $$p\nmid s_p$$. Then $$h_p=g_p^{s_p}$$ has order $$p^e$$.

Since the group is abelian, $$h=\prod_p h_p$$ satisfies $$h^d=1$$. If $$h^m=1$$, raising this equality to the power $$d/p^e$$ eliminates every factor except $$h_p$$, so $$h_p^{m(d/p^e)}=1$$. As $$p^e$$ is coprime to $$d/p^e$$, we have $$p^e\mid m$$. This holds for every prime power in $$d$$, so $$h$$ has order $$d$$. Its cyclic subgroup has $$d$$ elements, hence $$d=\lvert G\rvert$$ and $$h$$ generates $$G$$. If $$d=1$$, every element was already the identity.

</details>

{% comment %}
### 4.1. Formal derivatives {#formal-derivative}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Formal derivative and iterated derivatives)</p>

Given $$F=\sum_{j=0}^n c_jX^j\in K[X]$$, its **formal derivative** is $$F'=\sum_{j=1}^n j c_j X^{j-1}$$. The integer coefficient $$j$$ is interpreted as $$j\cdot 1_K$$. Define $$F^{(0)}=F$$ and $$F^{(k+1)}=(F^{(k)})'$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Differentiation rules)</p>

Formal differentiation is $$K$$-linear and satisfies the product and chain rules

$$
(FG)'=F'G+FG',
\qquad
(F\circ G)'=(F'\circ G)G' .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Linearity follows from multiplying each coefficient by its exponent. For monomials $$X^i,X^j$$ with $$i,j\ge1$$, the derivative of the product is $$(i+j)X^{i+j-1}$$, the sum of the two terms obtained by differentiating each factor. The constant case holds because constants have derivative zero. Expanding $$F,G$$ into monomials and using linearity gives the general product rule.

The product rule and induction give $$(G^j)'=jG^{j-1}G'$$ for $$j\ge1$$. If the formula holds at $$j$$, then $$(G^{j+1})'=(G^j)'G+G^jG'=(j+1)G^jG'$$. Differentiate term by term in $$F(G)=\sum_j c_jG^j$$ and factor out $$G'$$ to get the chain rule.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Taylor's formula for polynomials)</p>

Suppose $$K$$ has **characteristic zero**, so $$m\cdot1_K\ne0$$ for every integer $$m\ge1$$. For $$F\ne0$$ of degree $$n$$ and $$x\in K$$,

$$
F(X)=\sum_{k=0}^n \frac{F^{(k)}(x)}{k!}(X-x)^k .
$$

In particular, $$m_x(F)$$ is the smallest index $$k$$ with $$F^{(k)}(x)\ne0$$. This is an identity in $$K[X]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Expand $$F(x+T)=\sum_{j=0}^n b_jT^j$$ in a new indeterminate $$T$$. Since the derivative of $$x+T$$ with respect to $$T$$ is $$1$$, applying the chain rule $$k$$ times gives

$$
F^{(k)}(x+T)
=\sum_{j=k}^n b_j\, j(j-1)\cdots(j-k+1)\,T^{j-k}.
$$

At $$T=0$$, the terms with $$j>k$$ vanish. The term with $$j=k$$ gives $$F^{(k)}(x)=k!b_k$$, including $$k=0$$ with $$0!=1$$. Characteristic zero makes $$k!$$ invertible in $$K$$. Substituting $$T=X-x$$ and $$b_k=F^{(k)}(x)/k!$$ gives the formula. The smallest exponent with $$b_k\ne0$$ is exactly the number of times we can extract $$X-x$$, so it equals $$m_x(F)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Multiple roots and the first derivative)</p>

Over any field, $$x$$ is a multiple root of $$F\ne0$$ if and only if $$F(x)=F'(x)=0$$. If $$K$$ has characteristic zero and $$F=c\prod_x(X-x)^{m_x(F)}$$ splits over $$K$$, then

$$
\gcd(F,F')=\prod_{x:F(x)=0}(X-x)^{m_x(F)-1}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$F(x)=0$$, write $$F=(X-x)^mG$$ with $$m\ge1$$ and $$G(x)\ne0$$. The product rule gives

$$
F'=(X-x)^{m-1}\bigl(mG+(X-x)G'\bigr).
$$

When $$m=1$$, the value of $$F'$$ at $$x$$ is $$G(x)\ne0$$. When $$m\ge2$$, the first factor vanishes at $$x$$, so $$F'(x)=0$$. In characteristic zero the parenthesis has value $$mG(x)\ne0$$, so the multiplicity of $$x$$ in $$F'$$ is exactly $$m-1$$. Taking the smaller exponent for each linear factor gives the GCD formula. If $$F$$ is a nonzero constant, the monic GCD equals $$1$$, the empty product.

</details>

**Example 4 (Finding multiplicity using derivatives)**

Take $$F=X^4-2X^3+2X-1$$ over $$\mathbb Q$$. At $$x=1$$ we compute

$$
\begin{aligned}
F(1)&=1-2+2-1=0,\\
F'(1)&=4-6+2=0,\\
F''(1)&=12-12=0,\\
F^{(3)}(1)&=24-12=12,\\
F^{(4)}(1)&=24.
\end{aligned}
$$

The first nonzero term has index $$3$$. Taylor's formula gives $$F=2(X-1)^3+(X-1)^4=(X-1)^3(X+1)$$. Thus $$1$$ has multiplicity $$3$$ and $$-1$$ is a simple root.

**Remark 3 (What changes in positive characteristic)**

Over $$\mathbb F_p$$ for prime $$p$$, the polynomial $$F=X^p$$ has $$F'=0$$ because $$p\cdot1_K=0$$, even though the root $$0$$ has multiplicity $$p$$. The expansion of $$F(x+T)$$ in powers of $$T$$ still exists. Recovering its coefficients from iterated derivatives by dividing by $$k!$$ requires $$k!$$ to be invertible.
{% endcomment %}

## 5. Algebraically closed fields and real factorization {#real-factorization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Algebraically closed field)</p>

A field $$K$$ is **algebraically closed** if every positive-degree polynomial in $$K[X]$$ has a root in $$K$$. Equivalently, every nonzero polynomial splits over $$K$$, or every irreducible in $$K[X]$$ has degree $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If every positive-degree polynomial has a root, the factor theorem lets us extract a linear factor and lower the degree by one at each step. Thus every nonzero polynomial splits. An irreducible must then have degree $$1$$. Conversely, if all irreducibles have degree $$1$$, factor a positive-degree polynomial into irreducibles. At least one factor occurs, and the root of that linear factor is also a root of the polynomial.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The fundamental theorem of algebra)</p>

The field $$\mathbb C$$ is algebraically closed. Hence for every $$F\in\mathbb C[X]$$ of degree $$n\ge1$$, there are $$x_1,\ldots,x_n\in\mathbb C$$ such that $$F=\operatorname{lc}(F)\prod_{j=1}^n(X-x_j)$$, with roots counted according to multiplicity.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since the leading term dominates at large $$\lvert z\rvert$$, we have $$\lvert F(z)\rvert\to+\infty$$ as $$\lvert z\rvert\to+\infty$$. In detail, if $$c_n\ne0$$ is the leading coefficient, then for $$\lvert z\rvert\ge1$$,

$$
\lvert F(z)\rvert\ge
\lvert c_n\rvert\lvert z\rvert^n-
\left(\sum_{j=0}^{n-1}\lvert c_j\rvert\right)\lvert z\rvert^{n-1}.
$$

Choose a closed disk centered at $$0$$ large enough that outside it $$\lvert F(z)\rvert>\lvert F(0)\rvert$$. The continuous function $$\lvert F\rvert$$ attains its minimum on the disk at some $$z_0$$, which is also a global minimum.

Suppose $$F(z_0)\ne0$$. Expand the polynomial in $$w$$ about $$z_0$$ and divide by $$F(z_0)$$ to obtain

$$
\frac{F(z_0+w)}{F(z_0)}
=1+b_m w^m+\sum_{j=m+1}^n b_jw^j,
\qquad b_m\ne0,\quad m\ge1 .
$$

Choose a complex number $$u$$ with $$\lvert u\rvert=1$$ and $$b_m u^m=-\lvert b_m\rvert$$. For example, if $$b_m=\lvert b_m\rvert e^{i\theta}$$, take $$u=e^{i(\pi-\theta)/m}$$. For $$w=tu$$ with $$0<t\le1$$, the higher-order terms have absolute value at most $$Ct^{m+1}$$, where $$C=\sum_{j=m+1}^n\lvert b_j\rvert$$. Choose $$t$$ small enough that $$\lvert b_m\rvert t^m<1$$ and $$Ct<\lvert b_m\rvert$$. Then

$$
\left\lvert\frac{F(z_0+tu)}{F(z_0)}\right\rvert
\le 1-\lvert b_m\rvert t^m+Ct^{m+1}<1.
$$

This contradicts the choice of $$z_0$$. Thus $$F(z_0)=0$$, and extracting linear factors gives the stated factorization.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conjugate roots and factorization in the real polynomial ring)</p>

For $$F\in\mathbb R[X]\setminus\{0\}$$ and $$z\in\mathbb C$$, we have $$m_z(F)=m_{\overline z}(F)$$ when multiplicities are computed in $$\mathbb C[X]$$. Thus every nonzero real polynomial factors as a nonzero real constant times powers of

$$
X-r\quad(r\in\mathbb R),
\qquad
X^2-2aX+a^2+b^2\quad(a,b\in\mathbb R,\ b>0).
$$

These are precisely the monic irreducibles in $$\mathbb R[X]$$. The quadratic factors above have discriminant $$-4b^2<0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$F=(X-z)^mG$$ with $$G(z)\ne0$$, conjugating the coefficients gives $$F=(X-\overline z)^m\overline G$$ and $$\overline G(\overline z)=\overline{G(z)}\ne0$$. The conjugate roots therefore have equal multiplicity. In the complex factorization of $$F$$, keep each factor corresponding to a real root. Each pair $$z=a+ib$$ and $$\overline z=a-ib$$ with $$b>0$$ gives

$$
(X-z)(X-\overline z)=(X-a)^2+b^2=X^2-2aX+a^2+b^2.
$$

This quadratic is positive at every real number, so it has no real root. If it factored into two positive-degree factors, both would be linear, yielding a real root. Thus it is irreducible. Linear polynomials are also irreducible, and the factorization just constructed shows that these exhaust the monic irreducibles.

</details>

**Example 4 (Factoring the same polynomial over two fields)**

Take $$F=X^4+4$$. Over $$\mathbb R$$, adding and subtracting $$4X^2$$ gives

$$
\begin{aligned}
X^4+4
&=(X^2+2)^2-(2X)^2\\
&=(X^2-2X+2)(X^2+2X+2)\\
&=\bigl((X-1)^2+1\bigr)\bigl((X+1)^2+1\bigr).
\end{aligned}
$$

Both quadratic factors are irreducible over $$\mathbb R$$. Over $$\mathbb C$$, the first has roots $$1+i,1-i$$ and the second has roots $$-1+i,-1-i$$. Replacing each quadratic by the corresponding pair of linear factors gives the factorization over $$\mathbb C$$.

## 6. Congruence, quotient rings, and field extensions {#congruence-and-quotients}

### 6.1. Polynomial congruences {#polynomial-congruence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Congruence modulo a polynomial)</p>

Let $$P\in K[X]$$ be nonzero and let $$F,G\in K[X]$$. **Congruence modulo** $$P$$ is the relation defined by

$$
F\equiv G\pmod P
\quad\Longleftrightarrow\quad P\mid(F-G)
\quad\Longleftrightarrow\quad
\exists Q\in K[X],\ F=G+PQ.
$$

</div>

Two polynomials are congruent modulo $$P$$ if and only if they have the same remainder upon division by $$P$$. Write $$F=PQ_F+R_F$$ and $$G=PQ_G+R_G$$ with $$\deg R_F,\deg R_G<\deg P$$. Then $$F-G=P(Q_F-Q_G)+(R_F-R_G)$$. If $$P\mid(F-G)$$, then $$P\mid(R_F-R_G)$$, and the degree bound forces $$R_F-R_G=0$$. Conversely, if $$R_F=R_G$$, then $$F-G=P(Q_F-Q_G)$$.

**Example 5 (Computing a congruence by division)**

In $$\mathbb Q[X]$$, take $$P=X^2-X-1$$. Dividing gives

$$
X^3=(X+1)(X^2-X-1)+(2X+1).
$$

Thus $$X^3\equiv 2X+1\pmod P$$. If $$x$$ is a root of $$P$$, substituting $$X=x$$ into the displayed identity gives $$x^3=2x+1$$.

### 6.2. Quotient rings and field extensions {#quotient-rings-and-extensions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Congruence modulo an ideal and quotient rings)</p>

Let $$R$$ be a commutative unital ring and let $$I$$ be an ideal of $$R$$. Write $$a\equiv b\pmod I$$ if $$a-b\in I$$. This is an equivalence relation, with classes $$[a]=a+I$$. On the set of classes put

$$
[a]+[b]=[a+b],\qquad [a][b]=[ab].
$$

The resulting ring is the **quotient ring** $$R/I$$. For $$R=K[X]$$ and $$I=(P)$$, two polynomials belong to the same class exactly when they are congruent modulo $$P$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Reflexivity, symmetry, and transitivity follow because $$I$$ contains zero and is closed under additive inverses and addition. If we replace $$a,b$$ with $$a',b'$$ in the same classes, the difference of the sums belongs to $$I$$. For products,

$$
ab-a'b'=(a-a')b+a'(b-b')\in I .
$$

Thus both operations are independent of representatives. The ring axioms follow from those of $$R$$, with zero and identity given by $$[0]$$ and $$[1]$$. The quotient map $$\pi:R\to R/I$$, $$a\mapsto[a]$$, is a surjective homomorphism with kernel $$I$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The first isomorphism theorem for rings)</p>

Let $$f:R\to S$$ be a homomorphism of commutative unital rings. Then $$[a]\mapsto f(a)$$ is an isomorphism

$$
R/\ker f\ \simeq\ \operatorname{im}f .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$f(a)=f(b)$$ exactly when $$a-b\in\ker f$$, the map is well-defined and injective. It is surjective onto $$\operatorname{im}f$$ by definition of the image. The formulas for operations on classes show that it preserves sums, products, and the identity, so it is an isomorphism.

</details>

**Remark 3 (Characteristic and the image of the integers)**

For the homomorphism $$\mathbb Z\to R$$, $$n\mapsto n\cdot1_R$$, the kernel is $$m\mathbb Z$$ for a unique $$m\ge0$$. This number is the **characteristic** of $$R$$, and the image is isomorphic to $$\mathbb Z/m\mathbb Z$$, with $$m=0$$ giving a copy of $$\mathbb Z$$. If $$R$$ is a field and $$m>0$$, then $$m$$ is prime. Indeed, if $$m=uv$$ with $$1<u,v<m$$, the nonzero elements $$u\cdot1_R$$ and $$v\cdot1_R$$ would have product zero, a contradiction.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Canonical representatives and a basis of the quotient)</p>

Let $$P\in K[X]$$ have degree $$d\ge1$$. Each class in $$K[X]/(P)$$ has a unique representative of degree less than $$d$$. Put $$\alpha=[X]$$ and identify each $$c\in K$$ with $$[c]$$ in the quotient. Then

$$
1,\alpha,\ldots,\alpha^{d-1}
$$

is a basis of the quotient over $$K$$, so $$\dim_K K[X]/(P)=d$$. We have $$P(\alpha)=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Dividing $$F=PQ+R$$ with $$\deg R<d$$ gives $$[F]=[R]$$. If $$R,S$$ both have degree less than $$d$$ and represent the same class, then $$P\mid R-S$$. A nonzero multiple of $$P$$ has degree at least $$d$$, so $$R=S$$. This also means that nonzero constants have nonzero classes, so $$K$$ embeds in the quotient.

Writing the canonical representative as $$\sum_{j=0}^{d-1}c_jX^j$$ gives a linear combination of $$1,\alpha,\ldots,\alpha^{d-1}$$. If such a combination is zero, uniqueness forces the representative polynomial to be zero, so all its coefficients vanish. Finally, evaluating at $$\alpha=[X]$$ gives $$P(\alpha)=[P]=[0]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (When the quotient is a field)</p>

For $$P\in K[X]$$ of positive degree, the following conditions are equivalent

1. $$P$$ is irreducible in $$K[X]$$.
2. $$K[X]/(P)$$ is a field.
3. $$K[X]/(P)$$ is an integral domain.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$P$$ is irreducible. For a class $$[F]\ne[0]$$, we have $$P\nmid F$$. Since $$P$$ is irreducible, the monic GCD of $$P,F$$ is $$1$$. Choose $$U,V$$ with $$UF+VP=1$$. Passing to classes gives $$[U][F]=[1]$$, so every nonzero element is invertible. Condition 2 implies condition 3 because every field is an integral domain.

If $$P=AB$$ with both factors of positive degree, both have degree below that of $$P$$. Thus $$[A],[B]$$ are nonzero while $$[A][B]=[P]=[0]$$. An integral domain cannot have such elements, so condition 3 implies condition 1.

</details>

**Remark 4 (The principal ideal domain version)**

If $$R$$ is a principal ideal domain and $$p$$ is a nonzero nonunit, then $$R/(p)$$ is an integral domain exactly when it is a field, and exactly when $$p$$ is irreducible. Indeed, if $$p$$ is irreducible and $$p\nmid a$$, the ideal $$(p)+(a)$$ must have a unit generator, so there are $$u,v$$ with $$up+va=1$$. This supplies the inverse of $$[a]$$. If $$p=ab$$ with two nonunit factors, cancellation in $$R$$ shows that $$p$$ divides neither $$a$$ nor $$b$$, so their nonzero classes have product $$[0]$$.

**Example 6 (Computing in a field built from a new root)**

Take $$P=X^2-2\in\mathbb Q[X]$$. It is irreducible because a rational root $$m/n$$ in lowest terms would give $$m^2=2n^2$$, forcing first $$m$$ and then $$n$$ to be even, a contradiction. In $$L=\mathbb Q[X]/(X^2-2)$$, put $$\alpha=[X]$$. Then $$\alpha^2=2$$, and each element of $$L$$ has a unique form $$a+b\alpha$$ with $$a,b\in\mathbb Q$$.

$$
(1+\alpha)(\alpha-1)=\alpha^2-1=1,\qquad
(1+\alpha)^{-1}=\alpha-1 .
$$

Substitution $$X\mapsto\sqrt2$$ gives an isomorphism from $$L$$ onto $$\mathbb Q[\sqrt2]$$ by the first isomorphism theorem.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Minimal polynomials and fields generated by one element)</p>

Let $$x$$ be algebraic over $$K$$ in a field extension $$L$$. Then $$\mu_{x,K}$$ is irreducible, and the field $$K(x)$$ generated by $$K$$ and $$x$$ equals $$K[x]=\{F(x):F\in K[X]\}$$. Moreover,

$$
K(x)\simeq K[X]/(\mu_{x,K}),
\qquad
[K(x):K]=\deg\mu_{x,K}.
$$

Here $$[K(x):K]$$ is the dimension of $$K(x)$$ as a vector space over $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$\mu_{x,K}=UV$$ with both factors of positive degree, evaluating at $$x$$ gives $$U(x)V(x)=0$$. Since $$L$$ is a field, one factor vanishes at $$x$$, contrary to minimality because that factor has smaller degree. Thus $$\mu_{x,K}$$ is irreducible. The map $$F\mapsto F(x)$$ has image $$K[x]$$ and kernel $$(\mu_{x,K})$$. The isomorphism theorem makes the image a field because the quotient is a field. Every subfield containing $$K$$ and $$x$$ must contain all of $$K[x]$$, so $$K[x]=K(x)$$. The dimension formula follows from the quotient basis.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence of a splitting field)</p>

For every positive-degree polynomial $$F\in K[X]$$, there is an extension $$L$$ of $$K$$ in which $$F$$ splits. If $$L$$ is generated by $$K$$ and the roots of $$F$$, it is a **splitting field** of $$F$$ over $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

We induct on degree over arbitrary coefficient fields. A linear polynomial already splits over the starting field. For larger degree, choose an irreducible factor $$P$$ of $$F$$. In the field $$K_1=K[X]/(P)$$, the element $$\alpha=[X]$$ satisfies $$P(\alpha)=0$$, so $$F(\alpha)=0$$. Write $$F$$ in the indeterminate $$T$$ over $$K_1$$ and apply the factor theorem to obtain $$F(T)=(T-\alpha)G(T)$$ with $$\deg G=\deg F-1$$.

The induction hypothesis gives an extension of $$K_1$$ in which $$G$$ splits. That field also contains $$\alpha$$, so $$F$$ splits there. Take the subfield generated by $$K$$ and all the roots of $$F$$ in the resulting extension. The factorization still has its coefficients in this subfield, making it a splitting field of $$F$$.

</details>

**Remark 5 (Congruence encodes a relation of a root)**

If $$F\equiv G\pmod P$$ and $$x$$ is a root of $$P$$ in an extension field, then $$F(x)=G(x)$$ because $$F-G=PQ$$. If $$P=\mu_{x,K}$$, the converse also holds because every polynomial vanishing at $$x$$ is divisible by $$\mu_{x,K}$$. This is why we can replace $$F$$ by its remainder modulo $$P$$ when evaluating $$F(x)$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter VII, §§ VII.4–VII.7, pp. 278–314.
