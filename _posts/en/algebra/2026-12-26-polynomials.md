---
title: "Polynomials"
slug: polynomials
topics: [algebra]
order: 105
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

When working with an expression such as $$2X^3-X+4$$, we rely on each power of $$X$$ having a definite coefficient. We start with those coefficients and use them to construct the polynomial ring in one indeterminate. Degree then gives us division with remainder, greatest common divisors, and Bézout identities. Finally, we prove that each nonzero polynomial factors uniquely into a constant times powers of monic irreducible polynomials.

## 2. The polynomial algebra in one indeterminate {#polynomial-algebra}

Fix a field $$K$$ and write $$\mathbb N=\{0,1,2,\ldots\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Polynomials and operations on coefficient sequences)</p>

A **polynomial in one indeterminate** over $$K$$ is a sequence $$a=(a_n)_{n\in\mathbb N}\in K^{\mathbb N}$$ with **finite support**, meaning that $$\operatorname{supp}(a)=\{n\in\mathbb N:a_n\ne 0\}$$ is finite. Two polynomials are equal if and only if their corresponding coefficients agree.

For two sequences $$a,b$$ of finite support, $$\lambda\in K$$, and $$n\in\mathbb N$$, put

$$
(a+b)_n=a_n+b_n,\qquad
(\lambda a)_n=\lambda a_n,\qquad
(ab)_n=\sum_{i+j=n}a_i b_j.
$$

The last formula defines the **Cauchy product**. All indices in the sum belong to $$\mathbb N$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The polynomial algebra and its power basis)</p>

These operations make the finite-support sequences a commutative unital $$K$$-algebra. Let $$e_n$$ have coefficient $$1$$ in position $$n$$ and $$0$$ elsewhere. The identity is $$e_0$$. Set $$X=e_1$$, called the **indeterminate**, and denote the algebra by $$K[X]$$. Then

$$
e_n=X^n,\qquad
P=\sum_{n\in\mathbb N}a_nX^n.
$$

The representation is unique. The family $$(X^n)_{n\in\mathbb N}$$ is a basis of $$K[X]$$ over $$K$$. The map $$\lambda\mapsto\lambda e_0$$ embeds $$K$$ into $$K[X]$$ as the constant polynomials.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$a_i=0$$ for $$i>m$$ and $$b_j=0$$ for $$j>n$$, every coefficient of the product in position $$k>m+n$$ vanishes. Each pair $$i+j=k$$ has $$i>m$$ or $$j>n$$. Addition and scalar multiplication also preserve finite support, and the vector space axioms hold coordinate by coordinate.

$$
\begin{aligned}
((ab)c)_k
&=\sum_{u+\ell=k}\left(\sum_{i+j=u}a_i b_j\right)c_\ell\\
&=\sum_{i+j+\ell=k}a_i b_j c_\ell\\
&=\sum_{i+v=k}a_i\left(\sum_{j+\ell=v}b_j c_\ell\right)
=(a(bc))_k .
\end{aligned}
$$

This gives associativity. Swapping the two indices gives commutativity. Expanding each term $$a_i(b_j+c_j)$$ gives distributivity. Taking $$\lambda$$ outside the sum gives $$(\lambda a)b=\lambda(ab)=a(\lambda b)$$. In $$e_0a$$, the coefficient in position $$k$$ is $$a_k$$.

The product formula gives $$e_ie_j=e_{i+j}$$. From $$X=e_1$$ and $$X^0=e_0$$, induction yields $$X^n=e_n$$. Every sequence $$a$$ is the finite sum $$\sum_n a_ne_n$$, and its coefficient in position $$n$$ is exactly $$a_n$$. This gives spanning and linear independence. Finally, the coefficient of $$\lambda e_0$$ in position $$0$$ is $$\lambda$$, so the map from $$K$$ is injective.

</details>

**Remark 1 (Polynomials and polynomial functions)**

Substituting $$x\in K$$ for $$X$$ gives the value $$P(x)=\sum_n a_nx^n$$. Over a finite field, distinct polynomials can define the same function on the whole field. For instance, $$X^2-X$$ and $$0$$ both take value $$0$$ at the two elements of $$\mathbb F_2$$. In $$\mathbb F_2[X]$$, their coefficients of $$X^2$$ distinguish them.

### 2.1. Degree, valuation, and leading coefficient {#degree-and-valuation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Degree, valuation, and monic polynomials)</p>

Let $$P=\sum_{n\ge 0}a_nX^n\ne0$$. The **degree** and **valuation** of $$P$$ are the largest and smallest exponents with nonzero coefficients, respectively.

$$
\deg P=\max\{n:a_n\ne0\},\qquad
\operatorname{val}(P)=\min\{n:a_n\ne0\}.
$$

If $$d=\deg P$$, then $$\operatorname{lc}(P)=a_d$$ is the **leading coefficient**. The polynomial $$P$$ is **monic** if $$\operatorname{lc}(P)=1$$. For the zero polynomial, we set

$$
\deg 0=-\infty,\qquad
\operatorname{val}(0)=+\infty .
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Degree and valuation of sums and products)</p>

$$
\begin{aligned}
\deg(P+Q)&\le\max(\deg P,\deg Q),\\
\operatorname{val}(P+Q)&\ge\min(\operatorname{val}(P),\operatorname{val}(Q)),\\
\deg(PQ)&=\deg P+\deg Q,\\
\operatorname{val}(PQ)&=\operatorname{val}(P)+\operatorname{val}(Q).
\end{aligned}
$$

Equality holds in the first inequality when $$\deg P\ne\deg Q$$ and in the second when $$\operatorname{val}(P)\ne\operatorname{val}(Q)$$. For $$P,Q\ne0$$, we also have $$\operatorname{lc}(PQ)=\operatorname{lc}(P)\operatorname{lc}(Q)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The coefficients of the sum vanish outside the range from the smaller valuation to the larger degree. If the degrees differ, just one nonzero coefficient contributes at the larger degree. If the valuations differ, the same reasoning applies at the smaller valuation.

For $$P,Q\ne0$$, put $$m=\deg P$$ and $$n=\deg Q$$. The only index pair that can contribute to the coefficient of $$X^{m+n}$$ in the product is $$(m,n)$$. The product of the two leading coefficients is nonzero because $$K$$ is a field. Every coefficient above degree $$m+n$$ vanishes. At the other end, if $$u=\operatorname{val}(P)$$ and $$v=\operatorname{val}(Q)$$, the pair $$(u,v)$$ gives a nonzero coefficient at $$X^{u+v}$$, and all lower coefficients vanish. The formulas also hold when a factor is zero under the infinity conventions.

</details>

**Example 1 (Cancellation in addition)**

In $$\mathbb Q[X]$$, take $$P=2X^5-3X^2$$ and $$Q=-2X^5+5X^3+3X^2$$. Both have degree $$5$$ and valuation $$2$$. Since $$P+Q=5X^3$$, the degree drops to $$3$$ and the valuation rises to $$3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The integral domain, its units, and associates)</p>

The ring $$K[X]$$ is an **integral domain**, and its group of **units** is $$K^\times=K\setminus\{0\}$$, viewed as the nonzero constant polynomials. Two polynomials $$P,Q$$ are **associates** if and only if $$Q=cP$$ for some $$c\in K^\times$$. Every associate class other than that of $$0$$ has exactly one monic representative.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The product of two nonzero polynomials has nonzero leading coefficient. If $$PQ=1$$, then $$\deg P+\deg Q=0$$, so both have degree $$0$$. Each constant $$c\ne0$$ has inverse $$c^{-1}$$ in $$K$$. Associates differ by a unit, so $$Q=cP$$ gives the asserted description. For $$P\ne0$$, the monic representative is $$\operatorname{lc}(P)^{-1}P$$. If $$cP$$ is monic, then $$c\operatorname{lc}(P)=1$$ determines $$c$$ uniquely.

</details>

**Remark 2 (Coefficient subrings)**

If $$L\subseteq K$$ is a subring with the same identity, then $$L[X]=\{\sum_n a_nX^n\in K[X]:a_n\in L\ \forall n\}$$ is a subring of $$K[X]$$. The coefficients of differences and products stay in $$L$$ because they use only its ring operations. For example, $$\mathbb Z[X]$$ is a subring of $$\mathbb Q[X]$$.

## 3. Euclidean division and principal ideals {#euclidean-division}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Euclidean division in K[X])</p>

Let $$A,B\in K[X]$$ with $$B\ne0$$. There is exactly one pair of polynomials $$(Q,R)$$ satisfying

$$
A=BQ+R,\qquad \deg R<\deg B.
$$

We call $$Q$$ the **quotient** and $$R$$ the **remainder**. The degree condition includes the case $$R=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

To construct the pair, start with $$Q_0=0$$ and $$R_0=A$$. Suppose $$A=BQ_i+R_i$$ and $$m=\deg R_i\ge n=\deg B$$. The leading term of $$R_i$$ can be canceled by subtracting a suitable multiple of $$B$$. Put

$$
T_i=\frac{\operatorname{lc}(R_i)}{\operatorname{lc}(B)}X^{m-n},
\qquad Q_{i+1}=Q_i+T_i,\qquad R_{i+1}=R_i-BT_i.
$$

The coefficient of $$T_i$$ exists because $$\operatorname{lc}(B)\in K^\times$$. The leading terms of $$R_i$$ and $$BT_i$$ agree, so $$\deg R_{i+1}<\deg R_i$$. Also, $$BQ_{i+1}+R_{i+1}=BQ_i+R_i=A$$. The degree strictly decreases at each step, so the process stops with $$\deg R_i<\deg B$$.

If $$(Q',R')$$ also satisfies the conditions, subtract the two expressions to get $$B(Q-Q')=R'-R$$. If $$Q\ne Q'$$, the left side has degree at least $$\deg B$$. The right side has smaller degree. Thus $$Q=Q'$$ and consequently $$R=R'$$.

</details>

**Example 2 (Polynomial division step by step)**

In $$\mathbb Q[X]$$, take $$A=2X^4-X^3+5X^2-4X+3$$ and $$B=X^2+X+1$$. Cancel the terms of degrees $$4,3,2$$ in turn.

$$
\begin{aligned}
R_1&=A-2X^2B=-3X^3+3X^2-4X+3,\\
R_2&=R_1-(-3X)B=6X^2-X+3,\\
R_3&=R_2-6B=-7X-3.
\end{aligned}
$$

Since $$\deg R_3=1<2$$, we obtain $$Q=2X^2-3X+6$$ and $$R=-7X-3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Euclidean function and Euclidean domain)</p>

Let $$R$$ be an integral domain. A **Euclidean function** is a map $$\delta:R\setminus\{0\}\to\mathbb N$$ satisfying two conditions

$$
\begin{aligned}
&a,b\ne0,\ a\mid b \ \Longrightarrow\ \delta(a)\le\delta(b),\\
&\forall a\in R,\ \forall b\in R\setminus\{0\},\
  \exists q,r\in R,\quad a=bq+r,\qquad r=0\ \lor\ \delta(r)<\delta(b).
\end{aligned}
$$

In the second condition, the inequality is considered only when $$r\ne0$$. An integral domain with such a function is a **Euclidean domain**. In $$K[X]$$, one can take $$\delta(P)=\deg P$$ for $$P\ne0$$. Monotonicity under divisibility follows from the degree formula for products.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (A Euclidean domain is a principal ideal domain)</p>

In a Euclidean domain $$R$$, every ideal is **principal**. In $$K[X]$$, each nonzero ideal has exactly one monic polynomial of least degree, and that polynomial generates it.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The zero ideal is generated by $$0$$. If $$I\ne\{0\}$$, choose $$d\in I\setminus\{0\}$$ with least $$\delta(d)$$. For $$a\in I$$, divide to obtain $$a=dq+r$$. Since $$a,dq\in I$$, we have $$r\in I$$. A nonzero $$r$$ would have $$\delta(r)<\delta(d)$$, contradicting the choice of $$d$$. Thus $$r=0$$ and $$a\in(d)$$. Conversely, $$d\in I$$ gives $$(d)\subseteq I$$. Hence $$I=(d)$$.

In $$K[X]$$, multiply $$d$$ by the inverse of its leading coefficient to get a monic polynomial of the same degree. If $$d'$$ is another monic element of least degree in the ideal, then $$d-d'\in I$$ has degree below $$\deg d$$ because the leading coefficients cancel. This forces $$d-d'=0$$.

</details>

**Remark 3 (The role of the coefficient field)**

In dividing $$X$$ by $$2X+1$$ in $$\mathbb Z[X]$$, a constant remainder would force the quotient to be the constant $$1/2$$. This coefficient lies in $$\mathbb Q$$. It is exactly the inverse of the leading coefficient required by the division proof in $$K[X]$$.

## 4. Common divisors, common multiples, and Bézout identities {#divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Divisibility, GCD, and LCM)</p>

For $$A,B\in K[X]$$, write $$A\mid B$$ if there is a $$C\in K[X]$$ with $$B=AC$$. For a finite family $$A_1,\ldots,A_s$$ with $$s\ge1$$, a polynomial $$D$$ is a **greatest common divisor** (GCD) and a polynomial $$M$$ is a **least common multiple** (LCM) if they satisfy the respective conditions below.

$$
\begin{aligned}
D\mid A_i\ \ (\forall i),\qquad&
(\forall C\in K[X])\ \bigl[(C\mid A_i\ \forall i)\Rightarrow C\mid D\bigr],\\
A_i\mid M\ \ (\forall i),\qquad&
(\forall C\in K[X])\ \bigl[(A_i\mid C\ \forall i)\Rightarrow M\mid C\bigr].
\end{aligned}
$$

The symbols $$\gcd(A_1,\ldots,A_s)$$ and $$\operatorname{lcm}(A_1,\ldots,A_s)$$ denote the monic representatives when nonzero, and $$0$$ otherwise. The family $$A_1,\ldots,A_s$$ is **coprime** if $$\gcd(A_1,\ldots,A_s)=1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (GCD and LCM through ideals)</p>

For each finite family $$A_1,\ldots,A_s$$, its GCD and LCM exist and are characterized by

$$
(\gcd(A_1,\ldots,A_s))=\sum_{i=1}^s(A_i),\qquad
(\operatorname{lcm}(A_1,\ldots,A_s))=\bigcap_{i=1}^s(A_i).
$$

The GCD is $$0$$ exactly when all $$A_i$$ are zero. The LCM is $$0$$ exactly when at least one $$A_i=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

First, $$A\mid B$$ is equivalent to $$B\in(A)$$ and to $$(B)\subseteq(A)$$. Choose $$D$$ to generate the sum ideal. Each $$A_i$$ lies in that sum, so $$D$$ divides every $$A_i$$. If $$C$$ divides every $$A_i$$, then each $$(A_i)$$ lies in $$(C)$$. Their sum lies in $$(C)$$ as well, so $$D\in(C)$$ and $$C\mid D$$.

Choose $$M$$ to generate the intersection ideal. Since $$M$$ belongs to each $$(A_i)$$, each $$A_i\mid M$$. Any common multiple $$C$$ lies in the intersection, so $$C\in(M)$$ and $$M\mid C$$. Conversely, the divisibility conditions in the definition ensure that any GCD generates the sum and any LCM generates the intersection. Normalizing the leading coefficient gives uniqueness when the generator is nonzero.

The sum ideal is zero exactly when each $$(A_i)=\{0\}$$. If some $$A_i=0$$, an ideal in the intersection is zero, so the intersection is zero. If every $$A_i\ne0$$, the product $$\prod_i A_i$$ is a nonzero member of the intersection.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Bézout's identity)</p>

Let $$D=\gcd(A_1,\ldots,A_s)$$. There exist $$U_1,\ldots,U_s\in K[X]$$ such that

$$
U_1 A_1+\cdots+U_s A_s=D.
$$

Thus $$A_1,\ldots,A_s$$ are coprime if and only if $$1$$ can be written as such a combination.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$D\in\sum_i(A_i)$$, the definition of the sum ideal directly supplies the $$U_i$$. Conversely, if $$1=\sum_i U_i A_i$$, every common divisor of the $$A_i$$ divides $$1$$. Then $$D$$ is a unit, and its monic representative is $$1$$.

</details>

### 4.1. The Euclidean algorithm and back-substitution {#euclidean-algorithm}

For $$B\ne0$$, put $$R_0=A$$ and $$R_1=B$$. Divide successively using

$$
R_{i-1}=Q_iR_i+R_{i+1},\qquad \deg R_{i+1}<\deg R_i.
$$

Consecutive pairs generate the same sum ideal. Indeed, $$R_{i+1}=R_{i-1}-Q_iR_i$$ lies in $$(R_{i-1})+(R_i)$$, and $$R_{i-1}=Q_iR_i+R_{i+1}$$ lies in $$(R_i)+(R_{i+1})$$. Hence

$$
(A)+(B)=(R_1)+(R_2)=\cdots=(R_k)+(0)=(R_k),
$$

where $$R_k$$ is the last nonzero remainder, or $$B$$ if the first division already has zero remainder. Normalize $$R_k$$ to obtain the GCD. To recover the Bézout coefficients, substitute the identities $$R_{i+1}=R_{i-1}-Q_iR_i$$ backward until $$R_k$$ is written in terms of $$A,B$$, then normalize both sides. If $$B=0$$, use $$(A)+(B)=(A)$$ directly.

**Example 3 (Computing a GCD and its Bézout coefficients)**

Take $$A=(X-1)(X^3+X^2+1)$$ and $$B=(X-1)(X^2+1)$$ in $$\mathbb Q[X]$$. Successive divisions give

$$
\begin{aligned}
A&=(X+1)B+R_2,& R_2&=-X(X-1),\\
B&=(-X)R_2+R_3,& R_3&=X-1,\\
R_2&=(-X)R_3.
\end{aligned}
$$

Hence $$D=\gcd(A,B)=X-1$$. The second division gives $$R_3=B+XR_2$$. Substituting $$R_2=A-(X+1)B$$ yields

$$
X-1=B+X\bigl(A-(X+1)B\bigr)=XA+(1-X-X^2)B.
$$

### 4.2. Gauss's lemma and its consequences {#gauss-and-coprimality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Gauss's lemma)</p>

If $$A\mid BC$$ and $$\gcd(A,B)=1$$, then $$A\mid C$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Choose $$U,V\in K[X]$$ such that $$UA+VB=1$$. Multiplying by $$C$$ gives $$C=UAC+VBC$$. The first term is a multiple of $$A$$, and the second is a multiple of $$A$$ because $$A\mid BC$$. Therefore $$A\mid C$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Coprimality with a product and LCM of pairwise coprime polynomials)</p>

If $$A$$ is coprime to each $$B_i$$, then $$A$$ is coprime to $$\prod_i B_i$$. If nonzero polynomials $$A_1,\ldots,A_s$$ are pairwise coprime, their monic LCM is the monic representative of $$\prod_i A_i$$. In particular, any polynomial divisible by each $$A_i$$ is divisible by their product.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For each $$i$$, choose $$U_i,V_i$$ so that $$U_iA+V_iB_i=1$$. Multiply these identities. Every term in the expansion contains $$A$$ except the one obtained by choosing $$V_iB_i$$ from every factor. Thus $$1=WA+(\prod_i V_i)(\prod_i B_i)$$ for some polynomial $$W$$. Bézout gives the first claim.

Let $$C$$ be a common multiple. Suppose $$C=(A_1\cdots A_j)H$$. The polynomial $$A_{j+1}$$ divides $$C$$ and is coprime to $$A_1\cdots A_j$$ by the first claim. Gauss's lemma gives $$A_{j+1}\mid H$$. Induction from $$A_1\mid C$$ yields $$\prod_i A_i\mid C$$. Since the product is itself a common multiple, its monic representative is the LCM.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Removing a common divisor and relating GCD to LCM)</p>

Suppose $$D\ne0$$ is a common divisor of $$A_i=DF_i$$ for $$1\le i\le s$$. Then $$D$$ is a GCD if and only if $$\gcd(F_1,\ldots,F_s)=1$$. For two nonzero polynomials, put $$D=\gcd(A,B)$$ and $$M=\operatorname{lcm}(A,B)$$. Then

$$
AB=\operatorname{lc}(A)\operatorname{lc}(B)\,DM.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$D$$ is a GCD, Bézout gives $$D=\sum_i U_iA_i=D\sum_i U_iF_i$$. Cancel $$D$$ to get $$\sum_i U_iF_i=1$$. Conversely, multiplying this identity by $$D$$ gives $$D=\sum_i U_iA_i$$, so every common divisor of the $$A_i$$ divides $$D$$.

Write $$A=DF$$ and $$B=DG$$. The polynomials $$F,G$$ are coprime. If $$C$$ is a common multiple of $$A,B$$, then $$C=DH$$ with $$F\mid H$$ and $$G\mid H$$. Therefore $$FG\mid H$$ and $$DFG\mid C$$. Conversely, $$DFG$$ is a common multiple, so its monic representative is $$M$$. Since $$AB=D(DFG)$$ and $$D,M$$ are monic, comparing leading coefficients gives the identity.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The Bézout pair with degree bounds)</p>

Let $$A,B\ne0$$, $$\gcd(A,B)=1$$, and $$\max(\deg A,\deg B)>0$$. There is exactly one pair $$(U,V)\in K[X]^2$$ such that

$$
UA+VB=1,\qquad \deg U<\deg B,\qquad \deg V<\deg A.
$$

If $$A,B$$ are both nonzero constants, the Bézout equation still has solutions, while the two degree bounds together force $$U=V=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Assume $$\max(\deg A,\deg B)>0$$. Choose a solution $$U_0A+V_0B=1$$. Divide $$U_0=BQ+U$$ with $$\deg U<\deg B$$, and put $$V=V_0+QA$$. This gives $$UA+VB=1$$. If $$\deg A>0$$, then $$\deg(UA)<\deg A+\deg B$$ and $$\deg 1=0<\deg A+\deg B$$. Since $$VB=1-UA$$, if $$V\ne0$$ then

$$
\deg V+\deg B=\deg(1-UA)<\deg A+\deg B.
$$

Thus $$\deg V<\deg A$$, including when $$V=0$$. If $$A$$ is a nonzero constant, then $$\deg B>0$$ and the pair $$(A^{-1},0)$$ satisfies both bounds.

If $$(U',V')$$ is another pair satisfying the conditions, then $$(U-U')A=(V'-V)B$$. Since $$\gcd(A,B)=1$$, Gauss's lemma yields $$A\mid(V'-V)$$. The bound $$\deg(V'-V)<\deg A$$ forces $$V'=V$$. Consequently $$(U-U')A=0$$ and $$U'=U$$.

</details>

## 5. Irreducible polynomials and unique factorization {#unique-factorization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Irreducible polynomials)</p>

A polynomial $$P\in K[X]$$ is **irreducible** over $$K$$ if $$\deg P\ge1$$ and

$$
\forall A,B\in K[X],\qquad P=AB\ \Longrightarrow\ A\in K^\times\ \lor\ B\in K^\times .
$$

Equivalently, every divisor of $$P$$ is a unit or an associate of $$P$$. Write $$\mathcal I_K$$ for the set of monic irreducible polynomials in $$K[X]$$. Each irreducible polynomial has exactly one representative in $$\mathcal I_K$$ because multiplying by a unit preserves irreducibility.

</div>

**Example 4 (Factors depend on the coefficient field)**

Every polynomial of degree $$1$$ is irreducible because in any factorization the degrees add to $$1$$, so one factor has degree $$0$$. Consider $$X^2+4$$ over $$\mathbb R$$. If it had two factors of positive degree, both would be linear. A factor $$aX+b$$ with $$a\ne0$$ would force $$X^2+4$$ to vanish at $$-b/a$$. This is impossible since $$x^2+4>0$$ for every $$x\in\mathbb R$$. Over $$\mathbb C$$, we have $$X^2+4=(X-2i)(X+2i)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Irreducible polynomials are prime)</p>

If $$P$$ is irreducible, then for each $$F\in K[X]$$, either $$P\mid F$$ or $$\gcd(P,F)=1$$. Consequently,

$$
P\mid FG\ \Longrightarrow\ P\mid F\ \lor\ P\mid G .
$$

Distinct elements of $$\mathcal I_K$$ are coprime. Moreover, for a polynomial $$P$$ of positive degree, irreducibility of $$P$$ is equivalent to $$(P)$$ being a maximal ideal, and to $$K[X]/(P)$$ being a field.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

A common divisor of $$P,F$$ that is not a unit must be an associate of $$P$$. Its existence would give $$P\mid F$$. Thus if $$P\mid FG$$ and $$P\nmid F$$, then $$\gcd(P,F)=1$$ and Gauss's lemma gives $$P\mid G$$. Two distinct monic irreducibles with a nonunit common divisor would be associates and hence equal because both are monic.

Every ideal $$I$$ containing $$(P)$$ has the form $$(D)$$ with $$D\mid P$$. If $$P$$ is irreducible, then $$D$$ is a unit or an associate of $$P$$, so $$I=K[X]$$ or $$I=(P)$$. If $$P=AB$$ with $$\deg A,\deg B>0$$, then $$(P)\subsetneq(A)\subsetneq K[X]$$, so $$(P)$$ is not maximal.

If $$P$$ is irreducible and $$\overline F\ne0$$ in $$K[X]/(P)$$, then $$P\nmid F$$. Choose $$U,V$$ with $$UF+VP=1$$. Taking residue classes modulo $$(P)$$ gives $$\overline U\overline F=\overline 1$$, so the quotient is a field. If $$P=AB$$ with both degrees positive, the classes of $$A,B$$ are nonzero because both have degree below that of $$P$$. Their product is zero, so the quotient cannot be a field.

</details>

### 5.1. Valuation at an irreducible polynomial {#irreducible-valuations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (P-adic valuation and irreducible support)</p>

For $$P\in\mathcal I_K$$ and $$F\ne0$$, the **valuation at** $$P$$ of $$F$$ is

$$
v_P(F)=\max\{e\in\mathbb N:P^e\mid F\},\qquad v_P(0)=+\infty .
$$

The set of exponents contains $$0$$, and each exponent in it satisfies $$e\deg P\le\deg F$$, so the maximum exists. We have $$v_P(F)=a$$ if and only if $$F=P^aF_0$$ with $$P\nmid F_0$$. The **irreducible support** of $$F\ne0$$ is $$\{P\in\mathcal I_K:v_P(F)>0\}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Valuations of sums and products)</p>

$$
v_P(F+G)\ge\min(v_P(F),v_P(G)),\qquad
v_P(FG)=v_P(F)+v_P(G).
$$

The inequality becomes equality if $$v_P(F)\ne v_P(G)$$. For $$P=X$$, we have $$v_X(F)=\operatorname{val}(F)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$F,G$$ are both nonzero, write $$F=P^aF_0$$ and $$G=P^bG_0$$ where $$P$$ divides neither $$F_0$$ nor $$G_0$$. The prime property of $$P$$ gives $$P\nmid F_0G_0$$. Since $$FG=P^{a+b}F_0G_0$$, the product has valuation $$a+b$$.

Suppose $$a\le b$$. Then $$F+G=P^a(F_0+P^{b-a}G_0)$$, so $$v_P(F+G)\ge a$$. If $$a<b$$, the term $$P^{b-a}G_0$$ is divisible by $$P$$. If the whole parenthesis were also divisible by $$P$$, subtraction would give $$P\mid F_0$$, a contradiction. Thus for $$a<b$$ the sum has valuation $$a$$. If either polynomial is zero, the result follows from the $$+\infty$$ convention.

Finally, $$X^e\mid F$$ if and only if the coefficients of degrees $$0,\ldots,e-1$$ vanish, since multiplication by $$X^e$$ shifts every exponent up by $$e$$. Thus $$v_X(F)$$ is the least exponent with nonzero coefficient when $$F\ne0$$.

</details>

### 5.2. The unique factorization theorem {#factorization-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Factorization into monic irreducibles)</p>

Every $$F\in K[X]\setminus\{0\}$$ has a unique representation

$$
F=\operatorname{lc}(F)\prod_{P\in\mathcal I_K}P^{v_P(F)}.
$$

Only finitely many exponents are nonzero. The empty product equals $$1$$ and occurs exactly when $$F$$ is a nonzero constant. Taking degrees gives $$\deg F=\sum_{P\in\mathcal I_K}v_P(F)\deg P$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Existence.** Use strong induction on $$d=\deg F$$. If $$d=0$$, then $$F=\operatorname{lc}(F)$$. If $$F$$ is irreducible, extract its leading coefficient to obtain a monic irreducible. If $$d>0$$ and $$F$$ is reducible, write $$F=AB$$ with $$\deg A,\deg B>0$$. Since $$\deg A+\deg B=d$$, both degrees are below $$d$$. Apply the induction hypothesis to each factor and multiply. This gives a form $$F=c\prod_{P\in\mathcal I_K}P^{e_P}$$ with finitely many nonzero exponents.

**Uniqueness.** A product of monic polynomials is monic, so $$c=\operatorname{lc}(F)$$. Fix $$P\in\mathcal I_K$$. We have $$v_P(c)=0$$, $$v_P(P)=1$$, and $$v_P(Q)=0$$ for all $$Q\in\mathcal I_K$$ distinct from $$P$$. Applying the valuation at $$P$$ to the factorization and using additivity on products gives

$$
v_P(F)=v_P(c)+\sum_{Q\in\mathcal I_K}e_Q\,v_P(Q)=e_P.
$$

This determines every exponent. It also shows that the irreducible support of $$F$$ is the finite set of $$P$$ that appear with positive exponent.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Divisibility, GCD, and LCM from exponents)</p>

For $$F,G\ne0$$,

$$
F\mid G\quad\Longleftrightarrow\quad
v_P(F)\le v_P(G)\quad\forall P\in\mathcal I_K.
$$

If $$F_1,\ldots,F_s$$ are all nonzero, then

$$
\begin{aligned}
\gcd(F_1,\ldots,F_s)&=\prod_{P\in\mathcal I_K}P^{\min_{1\le i\le s}v_P(F_i)},\\
\operatorname{lcm}(F_1,\ldots,F_s)&=\prod_{P\in\mathcal I_K}P^{\max_{1\le i\le s}v_P(F_i)}.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$G=FH$$, then $$v_P(G)=v_P(F)+v_P(H)\ge v_P(F)$$. Conversely, if every exponent inequality holds, put

$$
H=\frac{\operatorname{lc}(G)}{\operatorname{lc}(F)}
   \prod_{P\in\mathcal I_K}P^{v_P(G)-v_P(F)} .
$$

The exponents are all nonnegative and only finitely many are nonzero. Multiplying by $$F$$ and using the factorization formula gives $$G=FH$$.

The polynomial formed from the minimum exponents divides every $$F_i$$. If $$C$$ is any common divisor, each of its exponents is at most the corresponding exponent of every $$F_i$$, so it divides that polynomial. Likewise, the polynomial formed from the maximum exponents is a common multiple and divides every nonzero common multiple. It also divides $$0$$. Both products are monic, so they are the GCD and LCM, respectively.

</details>

**Example 5 (Reading the GCD and LCM from factors)**

In $$\mathbb Q[X]$$, take $$F=3(X-1)^2(X+2)$$ and $$G=-2(X-1)(X+2)^3$$. The polynomials $$X-1$$ and $$X+2$$ are distinct monic irreducibles. The minimum exponents give $$\gcd(F,G)=(X-1)(X+2)$$, and the maximum exponents give $$\operatorname{lcm}(F,G)=(X-1)^2(X+2)^3$$. Their product is $$FG/(-6)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (There are infinitely many monic irreducible polynomials)</p>

For every field $$K$$, the set $$\mathcal I_K$$ is infinite.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$X$$ is irreducible, $$\mathcal I_K$$ is nonempty. Suppose $$\mathcal I_K=\{P_1,\ldots,P_r\}$$ is finite. Put $$H=P_1\cdots P_r+1$$. The product has positive degree, so $$H$$ does as well. The factorization theorem supplies a monic irreducible divisor of $$H$$. But if some $$P_i$$ divides $$H$$, it also divides $$H-P_1\cdots P_r=1$$, contradicting $$\deg P_i\ge1$$. Thus no finite list contains all elements of $$\mathcal I_K$$.

</details>

### 5.3. Unique factorization domains {#unique-factorization-domains}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Unique factorization domain)</p>

An integral domain $$R$$ is a **unique factorization domain** if each $$a\in R\setminus(\{0\}\cup R^\times)$$ is a finite product of irreducibles, and the factorization is unique up to order and multiplication by units. Explicitly, if

$$
a=p_1\cdots p_r=q_1\cdots q_s
$$

with all $$p_i,q_j$$ irreducible, then $$r=s$$ and there is a permutation $$\sigma$$ of $$\{1,\ldots,r\}$$ such that each $$p_i$$ is an associate of $$q_{\sigma(i)}$$. The factorization theorem above shows that $$K[X]$$ satisfies this definition.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (A principal ideal domain is a unique factorization domain)</p>

Every principal ideal domain is a unique factorization domain.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Termination.** In a principal ideal domain, every ascending chain of ideals $$I_0\subseteq I_1\subseteq\cdots$$ stabilizes. Its union $$I=\bigcup_n I_n$$ is an ideal because any two elements of the union belong to a common $$I_n$$. Write $$I=(g)$$. Since $$g\in I_N$$ for some $$N$$, we have $$I\subseteq I_N$$, hence $$I_n=I$$ for all $$n\ge N$$.

**Existence.** Suppose a nonzero nonunit $$a_0$$ has no factorization into finitely many irreducibles. It must be reducible. In a factorization into two nonunits, at least one factor $$a_1$$ also has no irreducible factorization. Then $$(a_0)\subsetneq(a_1)$$ because $$a_1\mid a_0$$ and the quotient is a nonunit. Repeating would give an infinite strictly increasing chain of ideals, contradicting termination.

**Uniqueness.** Let $$p$$ be irreducible and $$p\mid ab$$. If $$p\nmid a$$, the sum ideal $$(p)+(a)=(d)$$ has a unit generator. Indeed, $$d$$ divides both $$p$$ and $$a$$, so if it were associated with $$p$$ we would have $$p\mid a$$. Thus there are $$u,v$$ with $$up+va=1$$. Multiplying by $$b$$ gives $$p\mid b$$. Now if $$p_1\cdots p_r=q_1\cdots q_s$$ are two irreducible factorizations, the prime property of $$p_1$$ gives $$p_1\mid q_j$$ for some $$j$$, so $$q_j$$ is an associate of $$p_1$$. Move $$q_j$$ to the front, write $$q_j=up_1$$ with $$u$$ a unit, and cancel $$p_1$$. Repeat the matching and cancellation, absorbing the unit into the remaining factorization at each step. If one side ran out of factors first, the other would express a unit as a product of nonunits, which is impossible. Thus the two factorizations have the same number of factors, and each matched pair consists of associates.

</details>

**Remark 4 (Strict descent via a Euclidean function)**

If the Euclidean function $$\delta$$ also satisfies $$\delta(d)<\delta(a)$$ whenever $$d\mid a$$ and the two nonzero elements are not associates, the construction of a factorization can be tracked directly using natural numbers. Among the nonunit divisors of $$a$$, choose a divisor $$p$$ of least $$\delta(p)$$. If $$p=bc$$ with both $$b,c$$ nonunits, then $$b\mid p$$, $$b\mid a$$, and $$b$$ is not associated with $$p$$. The resulting inequality $$\delta(b)<\delta(p)$$ contradicts the choice of $$p$$. Thus $$p$$ is irreducible. Passing from $$a$$ to $$a/p$$ strictly decreases $$\delta$$, so extracting factors terminates after finitely many steps. In $$K[X]$$, this is the formula $$\deg(a/p)=\deg a-\deg p<\deg a$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter VII, §§ VII.1–VII.3, pp. 256–277.
