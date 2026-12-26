---
title: "Rational Fractions"
slug: rational-fractions
topics: [algebra]
order: 115
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

Dividing two polynomials gives a **rational fraction**. The same fraction may have several representations, such as $$(X^2-1)/(X-1)$$ and $$X+1$$. Its reduced form tells us where it can be evaluated and the multiplicities of its remaining zeros and poles. We construct the field $$K(X)$$ from pairs of polynomials, then study partial fractions, composition, and how the numerator and denominator determine the coefficients of a formal power series.

## 2. The fraction field K(X) {#fraction-field}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Rational fractions and equality of representatives)</p>

Let $$K$$ be a field and $$X$$ an indeterminate. On $$K[X]\times(K[X]\setminus\{0\})$$, put

$$
(A,B)\sim(C,D)\quad\Longleftrightarrow\quad AD=BC.
$$

A rational fraction is the equivalence class of a pair $$(A,B)$$. Write the class as $$A/B$$, with **numerator** $$A$$ and **denominator** $$B$$. Write $$K(X)$$ for the set of these classes. Addition and multiplication are given by

$$
\frac AB+\frac CD=\frac{AD+BC}{BD},
\qquad
\frac AB\frac CD=\frac{AC}{BD}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The field structure of K(X))</p>

These operations make $$K(X)$$ the fraction field of $$K[X]$$. The map $$A\mapsto A/1$$ embeds $$K[X]$$ into $$K(X)$$. For $$A\ne0$$, the inverse of $$A/B$$ is $$B/A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The relation is reflexive and symmetric by definition. If $$AD=BC$$ and $$CF=DE$$, then $$ADF=BCF=BDE$$. Cancel $$D\ne0$$ in the integral domain $$K[X]$$ to get $$AF=BE$$, proving transitivity.

If $$AB'=A'B$$ and $$CD'=C'D$$, then

$$
\begin{aligned}
(AD+BC)B'D'&=(A'D'+B'C')BD,\\
ACB'D'&=A'C'BD.
\end{aligned}
$$

Both operations are therefore independent of representatives. Commutativity, associativity, and distributivity follow from calculations in $$K[X]$$. For instance, adding three fractions with denominators $$B,D,F$$ gives numerator $$ADF+BCF+BDE$$ over the common denominator $$BDF$$ with either grouping. The zero is $$0/1$$, the identity is $$1/1$$, and $$-A/B=(-A)/B$$. We have $$A/B=0$$ exactly when $$A=0$$. If $$A\ne0$$, multiplying by $$B/A$$ gives $$1$$. Finally, $$A/1=C/1$$ exactly when $$A=C$$, so the map into the field is injective.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Reduced form with a monic denominator)</p>

Every $$F\in K(X)$$ has a unique representative $$A_0/B_0$$ with $$\gcd(A_0,B_0)=1$$ and $$B_0$$ monic. Every representative of $$F$$ has the form

$$
\frac{CA_0}{CB_0},\qquad C\in K[X]\setminus\{0\}.
$$

This form is reduced exactly when $$C\in K^\times$$. The monic reduced form of $$0$$ is $$0/1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For a representative $$A/B$$, divide the numerator and denominator by $$D=\gcd(A,B)$$. Then multiply both by the inverse of the new denominator's leading coefficient. This gives coprime numerator $$A_0$$ and monic denominator $$B_0$$.

If $$A/B=A_0/B_0$$, then $$AB_0=A_0B$$. Since $$\gcd(A_0,B_0)=1$$, Gauss's lemma gives $$B_0\mid B$$. Write $$B=CB_0$$ and cancel $$B_0$$ in the cross-product equality to get $$A=CA_0$$. Bézout gives $$UA_0+VB_0=1$$, so $$U(CA_0)+V(CB_0)=C$$. Every common divisor of the new numerator and denominator divides $$C$$, which is itself a common divisor. They are therefore coprime exactly when $$C$$ is a unit. If the new denominator is also monic, then $$C=1$$.

</details>

**Example 1 (Reducing and normalizing a denominator)**

In $$\mathbb Q(X)$$, factor the numerator and denominator

$$
\frac{2X^2-8}{4X^2-12X+8}
=\frac{2(X-2)(X+2)}{4(X-2)(X-1)}
=\frac{(X+2)/2}{X-1}.
$$

The final denominator is monic. The remaining polynomials are coprime because $$X+2$$ takes value $$3$$ at the denominator's root $$1$$.

## 3. Degree, valuations, zeros, and poles {#degree-and-valuations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Factorization with integer exponents)</p>

Let $$\mathcal I_K$$ be the set of monic irreducible polynomials in $$K[X]$$. For $$F=A/B\ne0$$, put

$$
v_P(F)=v_P(A)-v_P(B)\quad(P\in\mathcal I_K),\qquad
\deg F=\deg A-\deg B.
$$

Here $$v_P(A)$$ is the exponent of $$P$$ in the polynomial factorization of $$A$$. Both definitions are independent of the representative. The fraction $$F$$ has a unique factorization

$$
F=u\prod_{P\in\mathcal I_K}P^{v_P(F)},\qquad
u=\frac{\operatorname{lc}(A)}{\operatorname{lc}(B)}\in K^\times,\qquad
\deg F=\sum_{P\in\mathcal I_K}v_P(F)\deg P.
$$

Only finitely many exponents are nonzero. We set $$v_P(0)=+\infty$$ and $$\deg 0=-\infty$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Replacing the reduced form by another representative multiplies the numerator and denominator by the same nonzero polynomial. This adds the same amount to their valuations and degrees and leaves the leading-coefficient ratio unchanged. Factor the numerator and denominator into monic irreducibles and subtract their exponents to get the product formula. Conversely, in any product expression of the indicated form, put positive powers in the numerator and move negative powers to the denominator. The two polynomials are coprime and the denominator is monic, so this is the unique reduced form. The formula for degree follows from the degree formula for products.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Valuation and degree under field operations)</p>

$$
\begin{aligned}
v_P(FG)&=v_P(F)+v_P(G),&
v_P(F+G)&\ge\min(v_P(F),v_P(G)),\\
\deg(FG)&=\deg F+\deg G,&
\deg(F+G)&\le\max(\deg F,\deg G).
\end{aligned}
$$

Each inequality becomes an equality when the corresponding values for $$F$$ and $$G$$ differ. For $$F\ne0$$, we have $$v_P(F^{-1})=-v_P(F)$$ and $$\deg(F^{-1})=-\deg F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For products and inverses, add or negate the exponents in the factorization. For sums, write $$F=A/B$$ and $$G=C/D$$. The values $$v_P(AD)$$ and $$v_P(BC)$$ equal $$v_P(F)+v_P(BD)$$ and $$v_P(G)+v_P(BD)$$, respectively. Apply the polynomial valuation inequality to the numerator $$AD+BC$$ and subtract $$v_P(BD)$$. Similarly, $$\deg(AD)=\deg F+\deg(BD)$$ and $$\deg(BC)=\deg G+\deg(BD)$$. Apply the polynomial degree inequality and subtract $$\deg(BD)$$. If the valuations or degrees differ, the corresponding polynomial rule gives equality. The infinity conventions handle the case where one fraction is zero.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Zeros, poles, and order at infinity)</p>

Let $$F\ne0$$ and $$x\in K$$. Put $$m=v_{X-x}(F)$$. If $$m>0$$, then $$x$$ is a **zero** of multiplicity $$m$$. If $$m<0$$, then $$x$$ is a **pole** of order $$-m$$. If $$m=0$$, then $$x$$ is a regular point with nonzero value.

If $$F=A_0/B_0$$ is reduced, the finite zeros come from $$A_0$$ and the poles from $$B_0$$, with the corresponding exponents of $$X-x$$. Define the **order at infinity** by

$$
\operatorname{ord}_{\infty}(F)=v_T\bigl(F(1/T)\bigr)=-\deg F.
$$

The last equality follows because both $$T^{\deg A_0}A_0(1/T)$$ and $$T^{\deg B_0}B_0(1/T)$$ have nonzero constant terms.

</div>

**Remark 1 (Poles and the coefficient field)**

We have $$F\in K[X]$$ exactly when $$v_P(F)\ge0$$ for all $$P\in\mathcal I_K$$, since the reduced denominator is then $$1$$. Over an algebraically closed field, this is equivalent to having no finite poles in $$K$$. The coefficient field can affect the location of poles. For example, $$1/(X^2+1)$$ has no real poles and two simple poles at $$i$$ and $$-i$$ over $$\mathbb C$$.

## 4. Partial fraction decomposition {#partial-fractions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Polynomial part and partial fractions)</p>

Let $$F=A/B$$ be in reduced form with monic denominator. Write $$B=\prod_{i=1}^s P_i^{e_i}$$, where the $$P_i$$ are distinct monic irreducibles and $$e_i\ge1$$. There is exactly one polynomial $$E$$ and one family of polynomials $$A_{i,j}$$ such that

$$
F=E+\sum_{i=1}^{s}\sum_{j=1}^{e_i}\frac{A_{i,j}}{P_i^j},
\qquad
\deg A_{i,j}<\deg P_i.
$$

We call $$E$$ the **polynomial part** and each $$A_{i,j}/P_i^j$$ a **partial fraction**. When $$B=1$$, the sum is empty and $$E=F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

First divide $$A=EB+R$$ with $$\deg R<\deg B$$. Then $$F=E+R/B$$. If $$B=1$$, we have $$R=0$$. Suppose $$B$$ has positive degree and put $$M_i=P_i^{e_i}$$ and $$C_i=B/M_i$$.

**Separate the coprime powers.** Since $$\gcd(C_i,M_i)=1$$, choose $$U_i,V_i$$ with $$U_iC_i+V_iM_i=1$$. Let $$R_i$$ be the remainder of $$RU_i$$ modulo $$M_i$$. Then $$R_iC_i\equiv R\pmod{M_i}$$, while $$M_i\mid R_jC_j$$ if $$j\ne i$$. Thus $$R-\sum_iR_iC_i$$ is divisible by each $$M_i$$. Since the $$M_i$$ are pairwise coprime, the difference is divisible by $$B$$. Because $$\deg R_i<\deg M_i$$, each product $$R_iC_i$$ has degree below $$\deg B$$. The difference is therefore zero and we get

$$
\frac RB=\sum_{i=1}^s\frac{R_i}{P_i^{e_i}}.
$$

**Expand each power block.** Divide $$R_i$$ by $$P_i$$ to obtain remainder $$S_{i,0}$$. Divide the quotient by $$P_i$$ again to obtain $$S_{i,1}$$, and repeat. Since the initial degree of $$R_i$$ is below $$e_i\deg P_i$$, the quotient is zero after at most $$e_i$$ divisions. Back-substitution gives

$$
R_i=\sum_{k=0}^{e_i-1}S_{i,k}P_i^k,
\qquad
\frac{R_i}{P_i^{e_i}}
=\sum_{j=1}^{e_i}\frac{S_{i,e_i-j}}{P_i^j},
\qquad
\deg S_{i,k}<\deg P_i.
$$

**Uniqueness.** After rewriting each partial fraction over $$B$$, its numerator has degree less than $$\deg B$$. Thus $$E$$ must be the Euclidean quotient of $$A$$ by $$B$$. For the remainder $$R$$, each $$R_i$$ has degree below $$\deg M_i$$ and satisfies $$R_i\equiv RU_i\pmod{M_i}$$, so it is uniquely determined. In the expansion in powers of $$P_i$$, each $$S_{i,k}$$ is also determined uniquely by the successive Euclidean divisions.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (A basis of the fraction field over K)</p>

The following family is a basis of the vector space $$K(X)$$ over $$K$$

$$
\{X^n:n\ge0\}
\ \cup\
\left\{\frac{X^k}{P^j}: P\in\mathcal I_K,\ j\ge1,\ 0\le k<\deg P\right\}.
$$

Expanding the polynomial part and each numerator $$A_{i,j}$$ in powers of $$X$$ expresses every fraction in terms of this family. Uniqueness of the partial fraction decomposition and of polynomial coefficients gives linear independence.

</div>

**Remark 2 (Numerators over the real and complex fields)**

If $$P_i=X-x$$ has degree $$1$$, then each partial fraction for $$P_i$$ has a constant numerator. Over $$\mathbb C$$ all irreducibles have this form. Over $$\mathbb R$$ there are also irreducible quadratics. A quadratic factor $$Q$$ appearing with exponent $$e$$ in the denominator contributes a block of terms $$(a_jX+b_j)/Q^j$$ for $$1\le j\le e$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Principal parts and their coefficients)</p>

Let $$F=A/B$$ be reduced with a pole of order $$m$$ at $$x\in K$$. Write $$B=(X-x)^mD$$ with $$D(x)\ne0$$ and put $$T=X-x$$. Find the polynomial $$C(T)=c_0+\cdots+c_{m-1}T^{m-1}$$ satisfying

$$
D(x+T)C(T)\equiv A(x+T)\pmod{T^m}.
$$

The polynomial $$C$$ exists and is unique. The **principal part** of $$F$$ at $$x$$ is $$\sum_{k=0}^{m-1} c_k/(X-x)^{m-k}$$. The coefficient $$c_{m-1}$$ of $$1/(X-x)$$ is the **residue** at $$x$$. For a simple pole, this residue is $$A(x)/D(x)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$D(x+T)=\sum_{j\ge0}d_jT^j$$ and $$A(x+T)=\sum_{k\ge0}a_kT^k$$, with coefficients beyond each polynomial's degree set to zero. Since $$d_0=D(x)\ne0$$, comparing coefficients in degrees $$0,1,\ldots,m-1$$ successively gives

$$
c_0=\frac{a_0}{d_0},\qquad
c_k=\frac{a_k-\sum_{j=1}^{k}d_jc_{k-j}}{d_0}\quad(1\le k<m).
$$

The congruence condition implies that the numerator of

$$
F(x+T)-\frac{C(T)}{T^m}
=\frac{A(x+T)-D(x+T)C(T)}{T^mD(x+T)}
$$

is divisible by $$T^m$$. After cancellation, the difference has a denominator nonzero at $$T=0$$ and hence has no pole there. Thus $$C(T)/T^m$$ is the entire principal part. When $$m=1$$, the only coefficient is $$c_0=A(x)/D(x)$$.

</details>

**Example 2 (A repeated pole and a quadratic factor in one denominator)**

Consider $$F=1/\bigl((X-1)^2(X^2+1)\bigr)$$ over $$\mathbb R$$. Put $$T=X-1$$. Then $$X^2+1=T^2+2T+2$$. Find the principal part at $$1$$ from

$$
(2+2T)(c_0+c_1T)\equiv1\pmod{T^2},
\qquad
2c_0=1,\qquad 2c_1+2c_0=0.
$$

Thus $$c_0=1/2$$ and $$c_1=-1/2$$. Subtracting the principal part from $$F$$ and putting the difference over a common denominator gives

$$
\begin{aligned}
F-\frac{1}{2(X-1)^2}+\frac{1}{2(X-1)}
&=\frac{2-(X^2+1)+(X-1)(X^2+1)}
        {2(X-1)^2(X^2+1)}\\
&=\frac{X(X-1)^2}{2(X-1)^2(X^2+1)}
=\frac{X}{2(X^2+1)}.
\end{aligned}
$$

Since $$X^2+1$$ is irreducible over $$\mathbb R$$ and the last numerator has degree $$1$$, this gives the complete partial fraction decomposition over $$\mathbb R$$.

## 5. Rational functions and composition {#rational-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (The domain of a rational fraction)</p>

Let $$L/K$$ be a field extension and let $$F=A_0/B_0$$ be in reduced form. The **domain** of $$F$$ in $$L$$ and the **rational function** it defines are given by

$$
D_L(F)=\{x\in L:B_0(x)\ne0\},\qquad
\widehat F_L:D_L(F)\to L,\qquad x\mapsto\frac{A_0(x)}{B_0(x)} .
$$

If $$S\subseteq L$$, a function $$f:S\to L$$ is represented by a fraction $$F\in K(X)$$ if $$S\subseteq D_L(F)$$ and $$f=\widehat F_L\rvert_S$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Domains and equality of fractions)</p>

A point $$x\in L$$ belongs to $$D_L(F)$$ if and only if some representative of $$F$$ has denominator nonzero at $$x$$. All representatives defined there give the same value. If two fractions have the same values on an infinite subset of their common domain, they are equal in $$K(X)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Every denominator of $$F$$ has the form $$CB_0$$. If it is nonzero at $$x$$, both $$C(x)$$ and $$B_0(x)$$ are nonzero. Canceling $$C(x)$$ gives exactly $$A_0(x)/B_0(x)$$. For the converse, use the reduced representative. If two fractions $$A/B$$ and $$C/D$$ agree at every point of the infinite set in question, the polynomial $$AD-BC$$ vanishes on that set. A nonzero polynomial has only finitely many roots, so $$AD-BC=0$$ and the fractions are equal.

</details>

**Example 3 (A point excluded by an unreduced representative)**

In the reduction example in Section 2, the original expression has denominator zero at $$x=2$$, but the reduced fraction has denominator $$X-1$$. Thus $$2\in D_{\mathbb R}(F)$$ and $$F(2)=2$$. At $$x=1$$ the reduced denominator is zero and the reduced numerator is nonzero. The point $$1$$ is a simple pole. If the original expression was assigned the domain $$\mathbb R\setminus\{1,2\}$$, the function defined by that expression is the restriction of $$\widehat F_{\mathbb R}$$ to the assigned domain.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Composition of rational fractions)</p>

Let $$G\in K(X)$$ be nonconstant. For every $$F=A/B\in K(X)$$, the composition

$$
(F\circ G)(X)=\frac{A(G(X))}{B(G(X))}
$$

is an element of $$K(X)$$ independent of the representative $$A/B$$. At each $$x\in D_L(G)$$ such that $$G(x)\in D_L(F)$$, we have $$(F\circ G)(x)=F(G(x))$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$G=U/V$$ in reduced form. We show that $$H(G)\ne0$$ for every nonzero polynomial $$H$$. This follows directly from substitution if $$H$$ is constant. If $$H=\sum_{k=0}^{n}h_kX^k$$ has degree $$n\ge1$$ and $$H(G)=0$$, multiplying by $$V^n$$ gives

$$
h_nU^n+\sum_{k=0}^{n-1}h_kU^kV^{n-k}=0 .
$$

Then $$V\mid h_nU^n$$. Since $$h_n\ne0$$ and $$U,V$$ are coprime, $$V$$ must be constant. Since $$G$$ is nonconstant, $$U$$ must have positive degree. The term $$h_nU^n$$ has degree larger than every other term, so the sum cannot be zero. This contradiction shows that $$B(G)\ne0$$, and substituting into the cross-product equality of two representatives gives the same fraction. Finally, take reduced forms of $$F$$ and $$G$$. At a point $$x$$ satisfying both domain conditions, the denominator of $$G$$ is nonzero and $$B(G(x))\ne0$$. Thus the composition can be evaluated at $$x$$ and gives $$F(G(x))$$.

</details>

## 6. Formal power series expansions {#formal-power-series}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Formal power series and Cauchy multiplication)</p>

A **formal power series** is a sequence of coefficients $$(s_n)_{n\ge0}$$ in $$K$$, written $$S=\sum_{n\ge0}s_nX^n$$. Two series are equal when all corresponding coefficients are equal. Addition is coefficientwise. For $$T=\sum_{n\ge0}t_nX^n$$, the coefficient of degree $$n$$ of the product is

$$
[X^n](ST)=\sum_{j=0}^{n}s_jt_{n-j}.
$$

The sum is finite at each $$n$$. These operations give the ring $$K[[X]]$$. A polynomial is a series with finitely many nonzero coefficients. The notation $$\operatorname{ord}_X(S)$$ denotes the least index with nonzero coefficient, with $$\operatorname{ord}_X(0)=+\infty$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Order and inversion of a formal power series)</p>

For $$S,T\in K[[X]]$$, we have

$$
\operatorname{ord}_X(ST)=\operatorname{ord}_X(S)+\operatorname{ord}_X(T),\qquad
\operatorname{ord}_X(S+T)\ge
\min\bigl(\operatorname{ord}_X(S),\operatorname{ord}_X(T)\bigr).
$$

A series $$Q=\sum_{n\ge0}q_nX^n$$ is invertible in $$K[[X]]$$ exactly when $$q_0\ne0$$. When $$q_0\ne0$$, the equation $$QS=A=\sum_{n\ge0}a_nX^n$$ has a unique solution $$S=\sum_{n\ge0}s_nX^n$$ given by

$$
s_0=\frac{a_0}{q_0},\qquad
s_n=\frac{a_n-\sum_{j=1}^{n}q_j s_{n-j}}{q_0}\quad(n\ge1).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$S,T$$ are nonzero with first indices $$r,s$$, every coefficient of their product before index $$r+s$$ vanishes. The coefficient at $$r+s$$ contains exactly one nonzero product, of the two first coefficients. This gives the product formula and shows that $$K[[X]]$$ is an integral domain. The sum inequality follows because both series have zero coefficients before the smaller index.

If $$Q$$ has an inverse, the constant coefficient of the product equals $$1$$, so $$q_0\ne0$$. When $$q_0\ne0$$, matching coefficients in $$QS=A$$ gives $$q_0s_0=a_0$$ and $$q_0s_n+\sum_{j=1}^{n}q_js_{n-j}=a_n$$ in each degree $$n\ge1$$. Each step determines one new coefficient from those already known. The recurrence ensures that every coefficient of $$QS$$ matches that of $$A$$. Setting $$A=1$$ gives the inverse of $$Q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Fractions regular at zero and rational power series)</p>

Every fraction $$F=A/B$$ regular at $$0$$ has a representative with $$B(0)\ne0$$. The map

$$
\Phi:\{A/B\in K(X):B(0)\ne0\}\longrightarrow K[[X]],
\qquad
\Phi(A/B)=AB^{-1},
$$

is an injective $$K$$-algebra homomorphism. In its domain description, $$A/B$$ ranges over representatives with the stated denominator condition. The image of $$F$$ is its **formal power series expansion** at $$0$$. A series $$S=\sum_{n\ge0}s_nX^n$$ is such an expansion exactly when its coefficients satisfy a constant-coefficient linear recurrence for all sufficiently large indices, meaning that there are $$d\ge1$$, $$N\ge d$$, and $$\lambda_1,\ldots,\lambda_d\in K$$ with

$$
s_n=\lambda_1s_{n-1}+\cdots+\lambda_d s_{n-d}\qquad(n\ge N).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Embedding.** If $$A/B=C/D$$ with $$B(0),D(0)\ne0$$, then $$AD=BC$$ and both $$B,D$$ are invertible in $$K[[X]]$$. Multiplying by $$B^{-1}D^{-1}$$ gives $$AB^{-1}=CD^{-1}$$. The fraction addition and multiplication rules agree with using common denominators in $$K[[X]]$$. If $$AB^{-1}=0$$, multiplying by $$B$$ gives $$A=0$$. Thus $$\Phi$$ is injective.

**From a fraction to a recurrence.** If $$S=AB^{-1}$$ with $$B=\sum_{j=0}^{d}b_jX^j$$ and $$b_0\ne0$$, then $$BS=A$$. When $$n\ge d$$ and $$n>\deg A$$, the coefficient of degree $$n$$ on the right is zero, so

$$
b_0s_n+b_1s_{n-1}+\cdots+b_ds_{n-d}=0.
$$

Dividing by $$b_0$$ gives the recurrence coefficients $$\lambda_j=-b_j/b_0$$. If $$B$$ is constant, $$S$$ is a polynomial and its sufficiently high coefficients are zero, corresponding to a recurrence with all $$\lambda_j=0$$.

**From a recurrence to a fraction.** Put $$B=1-\sum_{j=1}^d\lambda_j X^j$$. By assumption, every coefficient of $$BS$$ of degree $$n\ge N$$ is zero. Hence $$A=BS$$ is a polynomial and $$B(0)=1$$. Multiplying by the inverse of $$B$$ in $$K[[X]]$$ gives $$S=\Phi(A/B)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Expanding powers of a linear denominator)</p>

For $$c\in K$$ and an integer $$m\ge1$$, in $$K[[X]]$$ we have

$$
\Phi\left(\frac{1}{(1-cX)^m}\right)
=\sum_{n\ge0}\binom{n+m-1}{m-1}c^n X^n .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$m=1$$, multiply the series $$\sum_{n\ge0}c^nX^n$$ by $$1-cX$$. Its constant coefficient is $$1$$ and every positive-degree coefficient is zero. For $$m\ge1$$, take the $$m$$th power of that series. The coefficient of $$X^n$$ receives one product $$c^{k_1}\cdots c^{k_m}=c^n$$ from each tuple of nonnegative integers $$(k_1,\ldots,k_m)$$ summing to $$n$$. Choosing the positions of $$m-1$$ separators among $$n+m-1$$ positions counts exactly $$\binom{n+m-1}{m-1}$$ such tuples. This integer coefficient is interpreted as its image in $$K$$.

</details>

**Example 4 (Two ways to find the expansion coefficients)**

In $$\mathbb Q(X)$$, take $$F=1/(1-3X+2X^2)$$ and $$\Phi(F)=\sum_{n\ge0}s_nX^n$$. Multiplying by the denominator and matching coefficients gives

$$
s_0=1,\qquad s_1=3,\qquad s_n=3s_{n-1}-2s_{n-2}\quad(n\ge2).
$$

The second approach is to factor the denominator as $$(1-X)(1-2X)$$ and write

$$
\frac{1}{(1-X)(1-2X)}
=\frac{2}{1-2X}-\frac{1}{1-X}.
$$

Expanding the two geometric series gives coefficient $$2\cdot2^n-1=2^{n+1}-1$$ at $$X^n$$. This formula gives $$s_0=1$$ and $$s_1=3$$ and satisfies the recurrence above. Both calculations are valid coefficientwise in $$\mathbb Q[[X]]$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter VIII, §§ VIII.1–VIII.5, pp. 315–364.
