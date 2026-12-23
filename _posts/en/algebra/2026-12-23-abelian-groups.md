---
title: "Abelian Groups"
slug: abelian-groups
topics: [algebra]
order: 55
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

An **abelian group** is a group whose operation is commutative. This article develops the properties of abelian groups and examines what can be said when the group is cyclic or finite. Abelian groups occur throughout number theory and in other areas of mathematics that we will encounter in later articles.

## 2. Definition and additive notation {#abelian-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Abelian group)</p>

Let $$+\colon A\times A\to A$$ be a binary operation. The pair $$(A,+)$$ is an **abelian group** if it satisfies the following four conditions.

$$
\begin{gathered}
\forall x,y,z\in A,\quad (x+y)+z=x+(y+z),\\
\exists 0\in A,\ \forall x\in A,\quad 0+x=x+0=x,\\
\forall x\in A,\ \exists y\in A,\quad x+y=y+x=0,\\
\forall x,y\in A,\quad x+y=y+x.
\end{gathered}
$$

Write $$-x$$ for the additive inverse of $$x$$ and $$x-y=x+(-y)$$. For $$n>0$$, $$nx$$ is the sum of $$n$$ copies of $$x$$. Set $$0x=0$$ and $$(-n)x=-(nx)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Integer multiples)</p>

For all $$m,n\in\mathbb Z$$ and $$x,y\in A$$,

$$
(m+n)x=mx+nx,\qquad m(nx)=(mn)x,\qquad n(x+y)=nx+ny.
$$

In particular, each map $$[n]\colon A\to A$$, $$x\mapsto nx$$, is a homomorphism.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$m,n\ge0$$, the first two identities follow by concatenating the terms and dividing the sum into blocks. If the integers have opposite signs, cancel pairs $$x+(-x)=0$$ to obtain the first identity. Taking the additive inverse of each block extends the second identity to negative integers. For the third identity with $$n>0$$, expand into $$n$$ copies of $$x+y$$ and use commutativity to group all terms $$x$$ and all terms $$y$$. The case $$n=0$$ is immediate. For $$n<0$$, take the additive inverse of the identity for $$-n$$ and use $$-(u+v)=(-u)+(-v)$$.

</details>

**Example 1 (Additive and multiplicative groups)**

In $$(\mathbb Z,+)$$, the identity is $$0$$ and the inverse of $$n$$ is $$-n$$. In $$(\mathbb Q\setminus\{0\},\cdot)$$, the identity is $$1$$ and the inverse of $$q$$ is $$1/q$$, still a nonzero rational. Both operations are commutative. In $$(\mathbb N,+)$$, the element $$1$$ has no additive inverse in $$\mathbb N$$, so this monoid is not a group.

**Example 2 (The group of subsets under symmetric difference)**

For $$A,B\subseteq\Omega$$, put $$A\triangle B=(A\setminus B)\cup(B\setminus A)$$. This operation is closed on $$\mathcal P(\Omega)$$ and commutative. Since $$A\triangle\varnothing=A$$ and $$A\triangle A=\varnothing$$, the identity is $$\varnothing$$ and every subset is its own inverse.

To prove associativity, fix $$x\in\Omega$$ and let $$\mathbf 1_A(x)$$ equal $$1$$ if $$x\in A$$ and $$0$$ otherwise. The condition $$x\in A\triangle B$$ is equivalent to $$\mathbf 1_A(x)+\mathbf 1_B(x)$$ being odd. Thus $$x\in (A\triangle B)\triangle C$$ exactly when $$\mathbf 1_A(x)+\mathbf 1_B(x)+\mathbf 1_C(x)$$ is odd. The same condition gives membership in $$A\triangle(B\triangle C)$$. The two sides have the same elements, so symmetric difference is associative and makes $$\mathcal P(\Omega)$$ an abelian group.

**Example 3 (An isomorphism between additive and multiplicative groups)**

Consider $$f\colon(\mathbb R,+)\to(\mathbb R_{>0},\cdot)$$ given by $$f(x)=\exp(x)$$. The equality $$\exp(x+y)=\exp(x)\exp(y)$$ gives preservation of the operation. The exponential is bijective onto $$\mathbb R_{>0}$$, with inverse $$\log$$. Hence $$f$$ is an isomorphism. It sends $$0$$ to $$1$$ and $$-x$$ to $$1/\exp(x)$$.

## 3. Generators and cyclic groups {#generators-and-cyclic-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Integer combinations and cyclic groups)</p>

For $$S\subseteq A$$, an **integer combination** of members of $$S$$ is a finite sum $$n_1s_1+\cdots+n_rs_r$$ with $$n_i\in\mathbb Z$$ and $$s_i\in S$$. Write $$\langle S\rangle$$ for the smallest subgroup of $$A$$ containing $$S$$. The group $$A$$ is **finitely generated** if $$A=\langle S\rangle$$ for a finite set $$S$$, and **cyclic** if $$A=\langle x\rangle$$ for some $$x\in A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Generated subgroups as integer combinations)</p>

$$
\langle S\rangle=
\left\{\sum_{i=1}^r n_i s_i \ \middle|\ r\in\mathbb Z_{\ge0},\
 (n_i,s_i)\in\mathbb Z\times S\text{ for }1\le i\le r\right\}.
$$

The empty sum equals $$0$$. If $$S=\{s_1,\ldots,s_r\}$$, then $$\langle S\rangle$$ is the image of the homomorphism

$$
\mathbb Z^r\longrightarrow A,\qquad (n_1,\ldots,n_r)\longmapsto\sum_{i=1}^r n_i s_i.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The set of sums contains $$0$$ and is closed under differences because we can negate the coefficients of the second sum and concatenate the two sums. It contains $$S$$, and every subgroup containing $$S$$ contains these sums. Hence it is exactly $$\langle S\rangle$$. For finite $$S$$, commutativity lets us collect all terms corresponding to each $$s_i$$. This describes the image of the map from $$\mathbb Z^r$$. The map preserves addition because $$(n_i+m_i)s_i=n_i s_i+m_i s_i$$ and the terms can be rearranged.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Form of a cyclic group)</p>

If $$x$$ has finite order $$d$$, meaning that $$d$$ is the least positive integer with $$dx=0$$, then $$\langle x\rangle\cong C_d$$, where $$C_d=(\mathbb Z/d\mathbb Z,+)$$. If $$x$$ has infinite order, then $$\langle x\rangle\cong\mathbb Z$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The homomorphism $$\theta_x\colon\mathbb Z\to\langle x\rangle$$, $$k\mapsto kx$$, is surjective. If $$d<\infty$$, write $$k=qd+r$$ with $$0\le r<d$$. Then $$kx=rx$$, so $$kx=0$$ exactly when $$r=0$$ by the minimality of $$d$$. Thus $$\theta_x$$ induces an addition-preserving bijection $$\mathbb Z/d\mathbb Z\to\langle x\rangle$$. If $$x$$ has infinite order, $$kx=0$$ implies $$k=0$$, and hence $$\theta_x$$ is injective.

</details>

**Example 4 (A finitely generated group that needs two generators)**

In $$\mathbb Z^2$$, we have $$(m,n)=m(1,0)+n(0,1)$$. Suppose a single element $$(a,b)$$ generates the whole group. Since $$(1,0)=k(a,b)$$ for some $$k\ne0$$, we get $$b=0$$. Then every multiple of $$(a,b)$$ has second coordinate zero, contradicting the requirement to generate $$(0,1)$$. Thus two generators are necessary.

**Example 5 (Additive and multiplicative subgroups)**

In $$(\mathbb Z,+)$$, the set $$m\mathbb Z=\{mk\mid k\in\mathbb Z\}$$ is a subgroup for every $$m\in\mathbb N$$. It contains $$0$$ and is closed under subtraction because $$mk-m\ell=m(k-\ell)$$. In additive notation, a nonempty set is a subgroup if it is closed under subtraction. The union $$2\mathbb Z\cup 3\mathbb Z$$, however, contains $$2$$ and $$3$$ but misses $$2+3=5$$, so it is not a subgroup.

In $$(\mathbb R\setminus\{0\},\cdot)$$, the set $$\mathbb R_{>0}$$ contains $$1$$, and the ratio $$x/y$$ of two positive numbers is positive. Therefore $$\mathbb R_{>0}$$ is a multiplicative subgroup.

**Example 6 (Generators of two additive groups)**

The group $$\mathbb Z=\langle 1\rangle$$ has infinitely many elements. The Klein group $$V_4=(\mathbb Z/2\mathbb Z)^2$$ with coordinatewise addition is generated by $$(1,0)$$ and $$(0,1)$$. Adding any nonzero element to itself gives $$0$$, so an individual element generates at most two elements. Thus $$V_4$$ is finitely generated and needs at least two generators.

**Example 7 (Subgroups of a cyclic group of order six)**

Let $$g$$ have finite order $$n$$. The homomorphism $$\theta_g\colon\mathbb Z\to\langle g\rangle$$ has kernel $$n\mathbb Z$$ and is surjective, so $$\mathbb Z/n\mathbb Z\cong\langle g\rangle$$ via $$k+n\mathbb Z\mapsto g^k$$. Thus each finite cyclic group of cardinality $$n$$ is isomorphic to the additive group of integer cosets of $$n\mathbb Z$$.

If $$G=\langle g\rangle$$ and $$g$$ has order $$6$$, its two generators are $$g,g^5$$. The divisors $$1,2,3,6$$ give the subgroups $$G$$, $$\{e_G,g^2,g^4\}$$, $$\{e_G,g^3\}$$, and $$\{e_G\}$$, respectively.

## 4. Quotients and direct sums {#quotients-and-direct-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Quotients of abelian groups)</p>

Every subgroup $$B\le A$$ is normal. The quotient $$A/B$$ is abelian under $$(x+B)+(y+B)=(x+y)+B$$. The projection $$x\mapsto x+B$$ is surjective with kernel $$B$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

We have $$x+b-x=b$$ for all $$x\in A$$ and $$b\in B$$. Replacing $$x,y$$ by $$x+b_1,y+b_2$$ with $$b_1,b_2\in B$$ changes the sum by $$b_1+b_2\in B$$, so the coset of the sum is unchanged. The group laws descend from $$A$$, with identity $$B$$ and inverse $$-x+B$$ for $$x+B$$. Every coset has a representative. Finally, $$x+B=B$$ exactly when $$x\in B$$, giving the kernel.

</details>

**Example 8 (Image and kernel of a coordinate projection)**

On $$\mathbb Z\times\mathbb Z$$, use coordinatewise addition. Consider $$p\colon\mathbb Z\times\mathbb Z\to\mathbb Z$$ with $$p(m,n)=m$$. This is a homomorphism because $$p((m,n)+(m',n'))=m+m'=p(m,n)+p(m',n')$$. We have

$$
\operatorname{Im}(p)=\mathbb Z,\qquad \ker p=\{0\}\times\mathbb Z.
$$

Every $$m$$ is the image of $$(m,0)$$, so $$p$$ is surjective. Its kernel contains $$(0,1)$$ as well as the identity, so $$p$$ is not injective. Two pairs have the same image exactly when their difference has first coordinate zero.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (External and internal direct sums)</p>

Let $$(A_i)_{i\in I}$$ be a family of abelian groups. The **external direct sum** is the group of tuples with finitely many nonzero coordinates, under coordinatewise addition.

$$
\bigoplus_{i\in I}A_i
=\left\{(x_i)_{i\in I}\in\prod_{i\in I}A_i
\ \middle|\ \#\{i\in I\mid x_i\ne0\}<\infty\right\}.
$$

If each $$A_i\le A$$, we say that $$A$$ is the **internal direct sum** of the $$A_i$$ if the sum map below is an isomorphism.

$$
\Phi\colon\bigoplus_{i\in I}A_i\longrightarrow A,\qquad (x_i)_{i\in I}\longmapsto\sum_{i\in I}x_i.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Internal direct sum criterion)</p>

The group $$A$$ is the internal direct sum of its subgroups $$A_i$$ if and only if

$$
A=\sum_{i\in I}A_i,\qquad
\forall i\in I,\quad A_i\cap\sum_{j\ne i}A_j=\{0\}.
$$

The sum of subgroups consists of finite sums whose terms belong to the respective subgroups. For two subgroups $$B,C$$, the criterion reduces to $$A=B+C$$ and $$B\cap C=\{0\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The map $$\Phi$$ is a homomorphism by commutativity. It is surjective exactly when every element of $$A$$ is such a sum. If $$\sum_i x_i=0$$, then for each $$i$$ we have $$x_i=-\sum_{j\ne i}x_j\in A_i\cap\sum_{j\ne i}A_j$$. If all these intersections are $$\{0\}$$, every $$x_i$$ is zero and $$\Phi$$ is injective. Conversely, if $$x\in A_i\cap\sum_{j\ne i}A_j$$, write $$x=\sum_{j\ne i}y_j$$ with finitely many nonzero terms. The tuple with coordinate $$x$$ at $$i$$ and $$-y_j$$ at the other positions belongs to the kernel of $$\Phi$$. Injectivity forces $$x=0$$.

</details>

**Remark 1 (Pairwise intersections in a family of subgroups)**

In $$C_2\times C_2$$, the three subgroups generated by $$(1,0),(0,1),(1,1)$$ have pairwise intersections $$\{0\}$$. However, $$(1,1)=(1,0)+(0,1)$$, so the third subgroup lies in the sum of the first two. This is why the criterion uses the intersection of one subgroup with the sum of all the others.

**Example 9 (An internal direct sum of two subgroups of a cyclic group)**

In $$C_6$$, set $$B=\langle[3]\rangle=\{[0],[3]\}$$ and $$C=\langle[2]\rangle=\{[0],[2],[4]\}$$. The two subgroups intersect in $$\{[0]\}$$, and their sum contains $$[1]=[3]-[2]$$, a generator of $$C_6$$. Hence $$C_6=B\oplus C\cong C_2\times C_3$$. Each class modulo $$6$$ has a unique expression as the sum of an element of $$B$$ and an element of $$C$$.

**Example 10 (Integer sequences with finite support)**

The sequence $$(1,1,\ldots)$$ belongs to $$\prod_{n\ge1}\mathbb Z$$. In $$\bigoplus_{n\ge1}\mathbb Z$$, each element has finitely many nonzero entries and is a finite sum of integer multiples of the sequences $$j_n(1)$$. For example, $$(2,0,-3,0,\ldots)=2j_1(1)-3j_3(1)$$.

**Example 11 (Factoring positive rational numbers)**

Let $$\mathcal P$$ be the set of primes. For any $$r\in\mathbb Q_{>0}$$, factor the numerator and denominator into primes and subtract their exponents at each prime. This gives a unique finitely supported integer family $$(a_p)_{p\in\mathcal P}$$ such that $$r=\prod_{p\in\mathcal P}p^{a_p}$$. For example $$12/5=2^2\cdot 3^1\cdot 5^{-1}$$. Multiplying two rational numbers adds the exponents coordinatewise, so $$(a_p)_{p\in\mathcal P}\mapsto\prod_{p\in\mathcal P}p^{a_p}$$ is an isomorphism from $$\bigoplus_{p\in\mathcal P}\mathbb Z$$ onto $$(\mathbb Q_{>0},\times)$$.

**Example 12 (The additive group of translations)**

Consider the group of affine maps $$f_{a,b}(x)=ax+b$$ on $$\mathbb R$$ with $$a\ne0$$. Because $$f_{a,b}\circ f_{c,d}=f_{ac,ad+b}$$, the map $$f_{a,b}\mapsto a$$ is a homomorphism into $$\mathbb R^\times$$. Its kernel consists exactly of the translations $$f_{1,b}$$, so they form a normal subgroup. Translations commute because $$f_{1,b}\circ f_{1,d}=f_{1,b+d}$$. The map $$b\mapsto f_{1,b}$$ is an isomorphism from $$(\mathbb R,+)$$ onto the translation group.

## 5. Torsion and primary components {#torsion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Torsion subgroup and elements annihilated by an integer)</p>

Let $$A$$ be an abelian group, $$n\ge1$$ an integer, and $$p$$ a prime. Define

$$
\begin{aligned}
A[n]&=\{x\in A\mid nx=0\},\\
T(A)&=\{x\in A\mid \exists n\ge1,\ nx=0\},\\
A_p&=\{x\in A\mid \exists k\ge0,\ p^k x=0\}.
\end{aligned}
$$

We call $$T(A)$$ the **torsion subgroup** and $$A_p$$ the **$$p$$-primary component**. The group $$A$$ is **torsion-free** if $$T(A)=\{0\}$$ and is a **torsion group** if $$T(A)=A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Properties of torsion)</p>

The sets $$A[n]$$, $$T(A)$$, and $$A_p$$ are all subgroups of $$A$$. The quotient $$A/T(A)$$ is torsion-free. For any homomorphism $$f\colon A\to B$$ of abelian groups, we have $$f(T(A))\subseteq T(B)$$ and $$f(A_p)\subseteq B_p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$A[n]=\ker[n]$$, it is a subgroup. If $$mx=0$$ and $$ny=0$$, then $$(mn)(x-y)=0$$, proving closure of $$T(A)$$ under differences. If $$p^r x=0$$ and $$p^s y=0$$, then $$p^{\max(r,s)}(x-y)=0$$, proving the same for $$A_p$$. Both sets contain $$0$$.

Suppose that $$n(x+T(A))=T(A)$$ with $$n\ge1$$. Then $$nx\in T(A)$$, so some $$m\ge1$$ satisfies $$m(nx)=0$$. It follows that $$x\in T(A)$$ and $$x+T(A)=T(A)$$. Thus the identity is the only element of finite order in the quotient. Finally, $$nx=0$$ implies $$nf(x)=f(nx)=0$$. Using arbitrary $$n$$ or taking $$n=p^k$$ gives the two claims about images.

</details>

**Example 13 (Torsion in an infinite group)**

For $$A=\mathbb Z\times C_6$$, if $$n(m,[a])=0$$ with $$n\ge1$$, then $$nm=0$$ in $$\mathbb Z$$, so $$m=0$$. Conversely, multiplying any $$(0,[a])$$ by $$6$$ gives zero. Thus $$T(A)=\{0\}\times C_6$$. The two nontrivial primary components are $$A_2=\{0\}\times\langle[3]\rangle$$ and $$A_3=\{0\}\times\langle[2]\rangle$$. Projection onto the first coordinate identifies the quotient by $$T(A)$$ with $$\mathbb Z$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Primary decomposition)</p>

For every abelian group $$A$$, the torsion subgroup is the internal direct sum of the primary components.

$$
T(A)=\bigoplus_{p\ \mathrm{prime}} A_p.
$$

If $$A$$ is finite, $$A=T(A)$$, and $$\lvert A\rvert=\prod_{i=1}^r p_i^{a_i}$$ with distinct primes $$p_i$$, then

$$
A=\bigoplus_{i=1}^r A_{p_i},\qquad A_{p_i}=A[p_i^{a_i}],\qquad
\lvert A_{p_i}\rvert=p_i^{a_i}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Existence.** Let $$x\ne0$$ be a torsion element of order $$N=p_1^{a_1}\cdots p_r^{a_r}$$. Put $$M_i=N/p_i^{a_i}$$. Every prime dividing $$N$$ is absent from at least one $$M_i$$, so $$\gcd(M_1,\ldots,M_r)=1$$. By Bézout's identity, choose integers $$u_i$$ with $$\sum_i u_iM_i=1$$. Setting $$x_i=u_iM_i x$$ gives

$$
x=\sum_i x_i,\qquad p_i^{a_i}x_i=u_iNx=0.
$$

Thus $$x_i\in A_{p_i}$$. The element $$0$$ is represented by the empty sum.

**Uniqueness.** Suppose $$\sum_{i=1}^r y_i=0$$ with $$y_i\in A_{p_i}$$ and $$p_i^{b_i}y_i=0$$. Fix $$i$$ and multiply by $$Q_i=\prod_{j\ne i}p_j^{b_j}$$. All terms except the $$i$$th vanish, giving $$Q_i y_i=0$$. Since $$\gcd(Q_i,p_i^{b_i})=1$$, an integer combination of these two numbers is $$1$$. Applying that combination to $$y_i$$ gives $$y_i=0$$. This holds for every $$i$$, so the sum is direct.

**Finite groups.** By Lagrange's theorem, every element order divides $$\lvert A\rvert$$. Hence $$A_p=\{0\}$$ for $$p\nmid\lvert A\rvert$$, and $$A_{p_i}=A[p_i^{a_i}]$$. Choose a finite list of $$r_i$$ generators of $$A_{p_i}$$, for instance all its elements. Summing multiples of the generators gives a surjective homomorphism $$C_{p_i^{a_i}}^{\,r_i}\to A_{p_i}$$ because each generator is annihilated by $$p_i^{a_i}$$. By the cardinality formula for the image and kernel, $$\lvert A_{p_i}\rvert$$ divides $$p_i^{a_i r_i}$$, so it is a power of $$p_i$$. The direct sum also gives $$\lvert A\rvert=\prod_i\lvert A_{p_i}\rvert$$. Comparing prime exponents yields $$\lvert A_{p_i}\rvert=p_i^{a_i}$$.

</details>

## 6. Classification of finite abelian groups {#finite-classification}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Decomposing an abelian group of prime-power order)</p>

If $$P$$ is a finite abelian group of prime-power order for a prime $$p$$, then $$P$$ is isomorphic to a direct sum of cyclic groups whose orders are positive powers of $$p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Induct on $$\lvert P\rvert$$. The case $$P=\{0\}$$ corresponds to an empty direct sum. If $$P\ne\{0\}$$, choose $$x\in P$$ of maximal order $$p^a$$ and put $$B=\langle x\rangle$$. By Lagrange's theorem, every element order is a power of $$p$$. By the choice of $$x$$, these orders all divide $$p^a$$, so $$p^a z=0$$ for every $$z\in P$$.

**Decompose the quotient.** Since $$\lvert P/B\rvert<\lvert P\rvert$$, the induction hypothesis expresses $$P/B$$ as an internal direct sum of cyclic subgroups generated by $$\bar y_j$$, of orders $$p^{b_j}$$ respectively. Each $$b_j\le a$$ because $$p^a$$ annihilates every element in the quotient.

**Choose representatives of the same order.** For each $$j$$, take $$y_j\in P$$ mapping to $$\bar y_j$$. Since $$p^{b_j}\bar y_j=0$$, some $$k_j\in\mathbb Z$$ satisfies $$p^{b_j}y_j=k_jx$$. Multiply both sides by $$p^{a-b_j}$$ to obtain

$$
0=p^a y_j=p^{a-b_j}k_jx.
$$

Since $$x$$ has order $$p^a$$, we have $$p^a\mid p^{a-b_j}k_j$$, hence $$p^{b_j}\mid k_j$$. Write $$k_j=p^{b_j}t_j$$ and set $$z_j=y_j-t_jx$$. Then $$p^{b_j}z_j=0$$ and the image of $$z_j$$ is still $$\bar y_j$$. Since that image has order $$p^{b_j}$$, the order of $$z_j$$ is exactly $$p^{b_j}$$ as well.

**Form an internal direct sum.** The images $$\bar y_j$$ generate $$P/B$$. Thus, from each $$y\in P$$ we can subtract an integer combination of the $$z_j$$ to obtain an element in $$B$$. Hence $$P=B+\sum_j\langle z_j\rangle$$. If

$$
b+\sum_j m_jz_j=0,\qquad b\in B,
$$

projecting to $$P/B$$ gives $$\sum_j m_j\bar y_j=0$$. The sum in the quotient is direct, so each $$m_j\bar y_j=0$$, meaning $$p^{b_j}\mid m_j$$. Thus every $$m_jz_j=0$$ and then $$b=0$$. Addition of the components is therefore injective, and we obtain

$$
P=B\oplus\bigoplus_j\langle z_j\rangle.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Elementary divisors and uniqueness)</p>

Every finite abelian group is isomorphic to a finite direct sum of groups $$C_{p^a}$$ with $$p$$ prime and $$a\ge1$$. The prime powers $$p^a$$ in the decomposition are called **elementary divisors**. Their multiplicities are determined by the group.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Existence follows from primary decomposition and the theorem just proved for each primary component. For uniqueness, fix a prime $$p$$ and suppose that

$$
A_p\cong C_{p^{a_1}}\oplus\cdots\oplus C_{p^{a_s}}.
$$

In $$C_{p^a}$$, a class $$[k]$$ satisfies $$p^j[k]=[0]$$ exactly when $$p^a\mid p^j k$$. If $$j<a$$, then $$k$$ must be divisible by $$p^{a-j}$$, giving precisely $$p^j$$ classes. If $$j\ge a$$, all $$p^a$$ classes satisfy the condition. Hence for every $$j\ge0$$,

$$
\lvert A_p[p^j]\rvert=p^{u_j},\qquad
u_j=\sum_{i=1}^s\min(j,a_i).
$$

Each difference $$\min(j,a_i)-\min(j-1,a_i)$$ equals $$1$$ if $$a_i\ge j$$ and $$0$$ otherwise. Therefore

$$
u_j-u_{j-1}=\#\{i\mid a_i\ge j\}\quad(j\ge1).
$$

Subtract the counts at $$j$$ and $$j+1$$ to obtain the number of exponents equal to $$j$$. The sets $$A_p[p^j]$$ are defined by the group operation, so their sizes are preserved by isomorphism. Thus the factors $$C_{p^a}$$ are unique up to order.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Invariant factors)</p>

Every finite abelian group has the form

$$
A\cong C_{d_1}\oplus\cdots\oplus C_{d_t},
\qquad 1<d_1\mid d_2\mid\cdots\mid d_t.
$$

The sequence $$d_1,\ldots,d_t$$ is unique. These integers are the **invariant factors** of $$A$$. The trivial group has the empty sequence.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

In $$C_m\times C_n$$, the element $$([1],[1])$$ has order equal to the least common multiple of $$m,n$$ because a multiple is zero exactly when its coefficient is divisible by both $$m,n$$. If $$\gcd(m,n)=1$$, that order is $$mn$$, the cardinality of the product group. Thus $$C_m\times C_n\cong C_{mn}$$. Repeat for finitely many factors of pairwise coprime orders.

For each $$p$$, sort the exponents of its primary factors in nondecreasing order. Let $$t$$ be the longest of these sequences. Pad the shorter sequences on the left with zeros to reach length $$t$$. Write $$b_{p,j}$$ for the exponent in position $$j$$, and set

$$
d_j=\prod_p p^{b_{p,j}},\qquad 1\le j\le t.
$$

At each position $$j$$, the distinct prime powers are pairwise coprime, so their cyclic groups combine into $$C_{d_j}$$. Since $$b_{p,j}\le b_{p,j+1}$$ for each $$p$$, we get $$d_j\mid d_{j+1}$$. For uniqueness, split each $$C_{d_j}$$ into its prime-power factors using the same coprime product formula. Divisibility forces the exponents in each row to be nondecreasing. The positive exponents are already uniquely determined, and $$d_1>1$$ ensures at least one row needs no zero padding. Thus both $$t$$ and the $$d_j$$ are determined.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Exponent and cyclicity criterion)</p>

The **exponent** of a finite abelian group $$A$$ is the least positive integer $$m$$ such that $$mx=0$$ for every $$x\in A$$. If $$A\ne\{0\}$$ has invariant factors $$d_1\mid\cdots\mid d_t$$, its exponent is $$d_t$$ and it has an element of order $$d_t$$. The group $$A$$ is cyclic exactly when its exponent equals $$\lvert A\rvert$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since each $$d_i$$ divides $$d_t$$, multiplication by $$d_t$$ annihilates all coordinates of $$\bigoplus_i C_{d_i}$$. The element whose last coordinate is $$[1]$$ and whose other coordinates are zero has order $$d_t$$, so every integer annihilating the whole group must be divisible by $$d_t$$. Thus the exponent is exactly $$d_t$$. If $$d_t=\lvert A\rvert$$, the element of order $$d_t$$ generates the group. Conversely, if $$A$$ is cyclic, its generator has order $$\lvert A\rvert$$ and all elements are annihilated by $$\lvert A\rvert$$. The trivial group has exponent $$1$$, equal to its order.

</details>

**Example 14 (Lagrange in the group of invertible residue classes)**

For $$n\ge2$$, the residue classes $$[a]$$ with $$a$$ coprime to $$n$$ form the multiplicative group $$(\mathbb Z/n\mathbb Z)^\times$$. Indeed, $$[a]$$ is invertible exactly when some $$b$$ satisfies $$ab\equiv1\pmod n$$, equivalent by Bézout's identity to $$\gcd(a,n)=1$$. The group has $$\varphi(n)$$ elements, so Lagrange's theorem gives $$a^{\varphi(n)}\equiv1\pmod n$$. If $$n=p$$ is prime, then $$\varphi(p)=p-1$$ and we obtain Fermat's little theorem $$a^{p-1}\equiv1\pmod p$$ when $$p\nmid a$$. For example, when $$n=10$$, the four invertible classes have representatives $$1,3,7,9$$ and $$3^4=81\equiv1\pmod{10}$$.

**Example 15 (Exponent and order of the Klein group)**

In $$V_4$$, the identity has order $$1$$ and the other three elements have order $$2$$. The group has exponent $$2$$ and cardinality $$4$$. For $$d=2$$, all four elements satisfy $$x+x=0$$.

**Example 16 (Recovering elementary divisors from kernel sizes)**

Suppose $$P$$ is an abelian group of order $$64$$ with $$\lvert P[2]\rvert=8$$, $$\lvert P[4]\rvert=32$$, and $$\lvert P[8]\rvert=64$$. Taking the exponents of $$2$$ in these counts gives $$u_1=3,u_2=5,u_3=6$$. Since $$u_0=0$$ and $$u_4=u_3$$, the consecutive differences are $$3,2,1,0$$. Thus three factors have exponent at least $$1$$, two have exponent at least $$2$$, and one has exponent at least $$3$$. It follows that $$P\cong C_2\oplus C_4\oplus C_8$$.

**Example 17 (Classifying the abelian groups of order twelve)**

For $$12=2^2\cdot3$$, the primary component for $$3$$ has order $$3$$ and is therefore $$C_3$$. The component for $$2$$ has order $$4$$. The two ways to write its exponent total as a sum are $$2$$ and $$1+1$$, giving $$C_4$$ and $$C_2\oplus C_2$$. Thus there are exactly two isomorphism types.

$$
\begin{aligned}
C_4\oplus C_3&\cong C_{12},\\
C_2\oplus C_2\oplus C_3&\cong C_2\oplus C_6.
\end{aligned}
$$

The group $$C_{12}$$ contains an element of order $$12$$. In $$C_2\oplus C_6$$, multiplication by $$6$$ annihilates every element. This distinguishes the two groups up to isomorphism.

**Remark 2 (Square-free orders)**

If $$\lvert A\rvert$$ is divisible by no square of a prime, every primary component has prime order and is cyclic. These orders are pairwise coprime, so combining the components gives $$A\cong C_{\lvert A\rvert}$$.

## 7. Counting colorings with a cyclic group {#cyclic-rotation-action}

**Example 18 (Counting colorings of three vertices up to rotation)**

Color each vertex of an equilateral triangle with one of two colors. Rotation by $$120^\circ$$ generates a cyclic group of three rotations. It acts on the $$2^3=8$$ colorings by moving the colors with the vertices. The identity fixes all eight. Each remaining rotation cycles through the three vertices, so it fixes only the two monochromatic colorings. By Burnside's lemma, the number of orbits is the average number of colorings fixed by a rotation, which is $$(8+2+2)/3=4$$, one for each possible count $$0,1,2,3$$ of vertices bearing the first color.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter II, § II.4. Chapter III, §§ III.3 and III.6. Chapter V, §§ V.1–V.3 and V.5–V.7.
