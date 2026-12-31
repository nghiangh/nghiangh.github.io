---
title: "Finite-Dimensional Vector Spaces"
slug: finite-dimensional-vector-spaces
topics: [linear-algebra]
order: 20
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

A vector in the plane can be described by two coordinates. We can change the directions used to measure those coordinates, yet we still need exactly two numbers to specify each vector. This article explains why that number depends only on the space. We start with spanning families and bases, then use dimension to study subspaces, direct sums, hyperplanes, and restriction of scalars.

## 2. Spanning families, bases, and coordinates {#bases-and-coordinates}

**Step 1. Start with a finite spanning set.** Let $$S_0\subseteq E$$ satisfy

$$
\operatorname{span}_K(S_0)=E,\qquad \lvert S_0\rvert=m.
$$

**Step 2. Remove one vector.** Suppose we have $$S_k$$. If $$S_k$$ is linearly independent, stop. If $$S_k$$ is linearly dependent, choose a relation

$$
\sum_{w\in S_k}a_w w=0_E,\qquad a_w\in K,
$$

with at least one nonzero coefficient. Choose $$v_k\in S_k$$ with $$a_{v_k}\ne0_K$$. Solve the relation for $$v_k$$ and set

$$
v_k=-\sum_{w\in S_k\setminus\{v_k\}}\frac{a_w}{a_{v_k}}\,w,
\qquad
S_{k+1}=S_k\setminus\{v_k\}.
$$

Since $$S_{k+1}\subseteq S_k$$, we have $$\operatorname{span}_K(S_{k+1})\subseteq\operatorname{span}_K(S_k)$$. The formula also gives $$v_k\in\operatorname{span}_K(S_{k+1})$$. Thus every vector in $$S_k$$ belongs to $$\operatorname{span}_K(S_{k+1})$$, giving the reverse inclusion. Each removal therefore preserves the span and reduces the size of the set by one.

$$
\operatorname{span}_K(S_{k+1})=\operatorname{span}_K(S_k)=E,
\qquad
\lvert S_{k+1}\rvert=\lvert S_k\rvert-1.
$$

**Step 3. Terminate.** Repeat Step 2. After $$k$$ removals, $$\lvert S_k\rvert=m-k$$, so the process stops at some set $$S_r$$ with $$0\le r\le m$$. At that point every linear relation on $$S_r$$ has all coefficients equal to zero.

$$
\sum_{w\in S_r}c_w w=0_E
\quad\Longrightarrow\quad
\forall w\in S_r,\quad c_w=0_K.
$$

Thus $$S_r$$ is linearly independent and $$\operatorname{span}_K(S_r)=E$$. Together these conditions make $$S_r$$ a **basis** of $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Spanning families and bases)</p>

Let $$E$$ be a vector space over a field $$K$$ and let $$(v_i)_{i\in I}$$ be a family in $$E$$. It is a **spanning family** of $$E$$ if every vector of $$E$$ is a finite linear combination of the $$v_i$$. Equivalently,

$$
\operatorname{span}_K\{v_i:i\in I\}=E.
$$

A **basis** of $$E$$ is a family that spans $$E$$ and is linearly independent over $$K$$. The empty family is a basis of $$\{0_E\}$$ because it is linearly independent and the empty sum represents $$0_E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Bases and unique representation)</p>

The family $$\mathcal B=(e_i)_{i\in I}$$ is a basis of $$E$$ exactly when each $$x\in E$$ has a unique representation

$$
x=\sum_{i\in I}x_i e_i,\qquad
\bigl\lvert\{i\in I:x_i\ne0_K\}\bigr\rvert<\infty.
$$

The $$x_i$$ are the **coordinates** of $$x$$ in the basis $$\mathcal B$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**1. From a basis to a unique representation.**

*Existence.* Suppose $$\mathcal B=(e_i)_{i\in I}$$ is a basis. Take any $$x\in E$$. Since $$\mathcal B$$ spans $$E$$, there is a finite set $$J\subseteq I$$ and there are coefficients $$a_i\in K$$ for $$i\in J$$ such that $$x=\sum_{i\in J}a_i e_i$$. Set $$a_i=0_K$$ for every $$i\in I\setminus J$$. This gives a finitely supported coefficient family $$(a_i)_{i\in I}$$ representing $$x$$ as $$x=\sum_{i\in I}a_i e_i$$.

*Uniqueness.* Suppose the same vector $$x$$ has two representations with finitely supported coefficient families.

$$
x=\sum_{i\in I}a_i e_i=\sum_{i\in I}b_i e_i.
$$

Let $$J=\{i\in I:a_i\ne0_K\}\cup\{i\in I:b_i\ne0_K\}$$. The set $$J$$ is finite, and both coefficients vanish outside $$J$$. Thus we can write both sums over the same index set and subtract.

$$
\begin{aligned}
0_E&=x-x\\
   &=\sum_{i\in J}a_i e_i-\sum_{i\in J}b_i e_i\\
   &=\sum_{i\in J}(a_i-b_i)e_i.
\end{aligned}
$$

Both sums are finite, so we can regroup terms by index and use distributivity to write $$a_i e_i-b_i e_i=(a_i-b_i)e_i$$. The difference family $$(a_i-b_i)_{i\in I}$$ has support contained in $$J$$. Since $$\mathcal B$$ is linearly independent, the displayed relation forces $$a_i-b_i=0_K$$ for every $$i\in J$$. Outside $$J$$, we already have $$a_i=b_i=0_K$$. Thus $$a_i=b_i$$ for every $$i\in I$$, and the coefficient families are equal.

**2. From a unique representation to a basis.**

Suppose every $$x\in E$$ has a unique finitely supported coefficient family. Existence for every $$x$$ means that $$\mathcal B$$ spans $$E$$. To prove independence, take any finitely supported family $$(c_i)_{i\in I}$$ satisfying $$\sum_{i\in I}c_i e_i=0_E$$. This family represents $$0_E$$. The all-zero coefficient family also represents $$0_E$$, so uniqueness gives $$c_i=0_K$$ for every $$i\in I$$. Therefore $$\mathcal B$$ is linearly independent and is a basis.

</details>

**Example 1 (One vector in two bases)**

Consider $$\mathcal B=((1,1),(1,-1))$$ in $$\mathbb R^2$$. To find the coordinates of $$(x,y)$$ in $$\mathcal B$$, solve

$$
a(1,1)+b(1,-1)=(x,y)
\quad\Longleftrightarrow\quad
a+b=x,\qquad a-b=y.
$$

Adding and subtracting gives $$a=(x+y)/2$$ and $$b=(x-y)/2$$. Since every $$(x,y)$$ has a unique representation, $$\mathcal B$$ is a basis. In particular, the vector $$(5,1)$$ has coordinates $$(5,1)$$ in the standard basis and $$(3,2)$$ in $$\mathcal B$$, since $$3(1,1)+2(1,-1)=(5,1)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Bases as minimal spanning and maximal independent sets)</p>

For $$B\subseteq E$$, the following three conditions are equivalent.

1. $$B$$ is a basis of $$E$$.
2. $$B$$ spans $$E$$, and every proper subset of $$B$$ fails to span $$E$$.
3. $$B$$ is linearly independent, and every proper superset of $$B$$ in $$E$$ is linearly dependent.

Here **minimal** and **maximal** refer to inclusion.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**1. (1) implies (2).**

Suppose $$B$$ is a basis of $$E$$. By definition, $$\operatorname{span}_K B=E$$ and $$B$$ is linearly independent. Take any proper subset $$A\subsetneq B$$ and choose $$b_0\in B\setminus A$$.

If $$b_0\in\operatorname{span}_K A$$, there is a finite set $$J\subseteq A$$ and there are coefficients $$a_b\in K$$ such that $$b_0=\sum_{b\in J}a_b b$$. Rearranging gives

$$
1_K b_0+\sum_{b\in J}(-a_b)b=0_E.
$$

Since $$b_0\notin J$$, the coefficient of $$b_0$$ in this relation is $$1_K\ne 0_K$$. This gives a nontrivial relation among vectors of $$B$$, contradicting linear independence. Therefore $$b_0\in E\setminus\operatorname{span}_K A$$, so $$A$$ fails to span $$E$$. This holds for every $$A\subsetneq B$$.

**2. (2) implies (3).**

Suppose $$B$$ is a minimal spanning set of $$E$$. If $$B$$ is linearly dependent, there is a finite set $$J\subseteq B$$ with coefficients $$a_b\in K$$ satisfying

$$
\sum_{b\in J}a_b b=0_E,\qquad
a_{b_0}\ne 0_K\quad\text{for some }b_0\in J.
$$

Isolating the term that contains $$b_0$$ and multiplying both sides by $$a_{b_0}^{-1}$$ gives

$$
a_{b_0}b_0=-\sum_{b\in J\setminus\{b_0\}}a_b b,
\qquad
b_0=\sum_{b\in J\setminus\{b_0\}}\bigl(-a_{b_0}^{-1}a_b\bigr)b.
$$

Set $$B'=B\setminus\{b_0\}$$. The equation gives $$b_0\in\operatorname{span}_K B'$$, and every other vector of $$B$$ belongs to $$B'$$. Hence $$B\subseteq\operatorname{span}_K B'$$. Since $$\operatorname{span}_K B'$$ is a subspace containing $$B$$, it contains $$\operatorname{span}_K B=E$$. Thus $$\operatorname{span}_K B'=E$$, contradicting the hypothesis that every proper subset of $$B$$ fails to span $$E$$. Therefore $$B$$ is linearly independent.

Now take $$C$$ with $$B\subsetneq C\subseteq E$$ and choose $$x\in C\setminus B$$. Since $$B$$ spans $$E$$, write $$x=\sum_{b\in F}c_b b$$ for a finite set $$F\subseteq B$$ and coefficients $$c_b\in K$$. It follows that

$$
1_K x+\sum_{b\in F}(-c_b)b=0_E.
$$

All vectors in the relation belong to $$C$$. Since $$x\notin F$$, its coefficient is $$1_K\ne 0_K$$, so $$C$$ is linearly dependent. This holds for every proper superset of $$B$$ in $$E$$.

**3. (3) implies (1).**

Suppose $$B$$ is a maximal linearly independent subset of $$E$$. Take any $$x\in E$$. If $$x\in B$$, then $$x\in\operatorname{span}_K B$$. If $$x\notin B$$, then $$B\cup\{x\}$$ properly contains $$B$$ and is therefore linearly dependent. Thus there is a finite set $$J\subseteq B$$, a coefficient $$\lambda\in K$$, and coefficients $$d_b\in K$$ such that

$$
\lambda x+\sum_{b\in J}d_b b=0_E,
$$

where at least one of the coefficients is nonzero. If $$\lambda=0_K$$, some $$d_b$$ must be nonzero, and $$\sum_{b\in J}d_b b=0_E$$ gives a nontrivial relation among vectors of $$B$$. Linear independence rules out this case. Therefore $$\lambda\ne 0_K$$ and

$$
x=\sum_{b\in J}(-\lambda^{-1}d_b)b\in\operatorname{span}_K B.
$$

Thus every $$x\in E$$ belongs to $$\operatorname{span}_K B$$. Since $$B$$ spans $$E$$ and is linearly independent, it is a basis of $$E$$.

</details>

## 3. Finite-dimensional spaces and dimension {#finite-dimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Finite-dimensional space)</p>

A vector space $$E$$ over $$K$$ is **finite-dimensional** if it admits a finite spanning family. In detail, there are $$m\in\mathbb N$$ and $$g_1,\ldots,g_m\in E$$ such that

$$
E=\operatorname{span}_K\{g_1,\ldots,g_m\}.
$$

The case $$m=0$$ gives the zero space. The number $$m$$ can depend on the chosen spanning family. We use linear independence to define a number intrinsic to $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (All bases of a finite-dimensional space have the same cardinality)</p>

Every finite-dimensional vector space $$E$$ over $$K$$ has a basis. Any two bases $$B,B'$$ of $$E$$ are finite and satisfy $$\lvert B\rvert=\lvert B'\rvert$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**1. A finite basis exists.**

Choose a finite spanning set $$G\subseteq E$$. Among the subsets of $$G$$ that span $$E$$, choose a set $$B_0$$ of least cardinality. Every proper subset of $$B_0$$ has fewer elements and therefore fails to span $$E$$. By the theorem in Section 2, $$B_0$$ is a basis.

**2. Compare the size of an independent family with that of a finite spanning family.**

Let $$g_1,\ldots,g_m$$ span $$E$$ and let $$u_1,\ldots,u_r$$ be linearly independent. Start with the given spanning family. After $$k$$ replacements, suppose we have a spanning family consisting of $$u_1,\ldots,u_k$$ and $$m-k$$ vectors from the original family, denoted by $$w_1,\ldots,w_{m-k}$$. If $$k<r$$, write $$u_{k+1}$$ in terms of the current spanning family.

$$
u_{k+1}=\sum_{i=1}^k a_i u_i+\sum_{j=1}^{m-k}b_j w_j.
$$

At least one $$b_j\ne0_K$$, since if all the $$b_j$$ vanished, $$u_{k+1}$$ would lie in the span of $$u_1,\ldots,u_k$$, contradicting linear independence. For such an index, solve for $$w_j$$.

$$
w_j=b_j^{-1}\left(u_{k+1}-\sum_{i=1}^ka_i u_i-\sum_{\ell\ne j}b_\ell w_\ell\right).
$$

Replace $$w_j$$ by $$u_{k+1}$$. The formula shows that the span of the new family also contains $$w_j$$, so it contains the entire previous family and equals $$E$$. This process can continue until all $$r$$ vectors have been inserted. Indeed, if $$k=m<r$$, the sum over $$j$$ is empty and the representation would give $$u_{m+1}\in\operatorname{span}_K\{u_1,\ldots,u_m\}$$, contradicting linear independence. Therefore $$r\le m$$.

**3. Compare two bases.**

Set $$n=\lvert B_0\rvert$$. A basis $$B$$ is linearly independent and cannot contain $$n+1$$ distinct vectors, because using $$B_0$$ as the spanning family in step 2 would give $$n+1\le n$$. Hence every basis is finite.

Take two bases $$B,B'$$ with $$\lvert B\rvert=p$$ and $$\lvert B'\rvert=q$$. Applying step 2 with $$B$$ as the independent family and $$B'$$ as the spanning family gives $$p\le q$$. Reversing their roles gives $$q\le p$$, so $$p=q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Dimension)</p>

The **dimension** of a finite-dimensional vector space $$E$$ over $$K$$ is the common cardinality of its bases. For any basis $$B$$,

$$
\dim_K(E)=\lvert B\rvert.
$$

The basis of the zero space is the empty set, so $$\dim_K(\{0_E\})=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Extending an independent family using a spanning set)</p>

Let $$E$$ be finite-dimensional, let $$L\subseteq E$$ be linearly independent, and let $$S\subseteq E$$ span $$E$$. There is a basis $$B$$ of $$E$$ such that $$L\subseteq B\subseteq L\cup S$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$n=\dim_K(E)$$. By the bound in step 2 of the preceding proof, every linearly independent subset of $$E$$ has at most $$n$$ elements. Thus $$L$$ is finite. Set $$L_0=L$$ and $$r=\lvert L_0\rvert$$.

If $$L_k$$ spans $$E$$, stop. If $$\operatorname{span}_K L_k\ne E$$, there is some $$s_{k+1}\in S\setminus\operatorname{span}_K L_k$$. Indeed, if $$\operatorname{span}_K L_k$$ contained $$S$$, it would also contain $$\operatorname{span}_K S=E$$. Set $$L_{k+1}=L_k\cup\{s_{k+1}\}$$.

Suppose a linear combination of vectors in $$L_{k+1}$$ equals zero. If the coefficient of $$s_{k+1}$$ is nonzero, solving for $$s_{k+1}$$ gives $$s_{k+1}\in\operatorname{span}_K L_k$$, contradicting its choice. Hence that coefficient is zero. Independence of $$L_k$$ forces the remaining coefficients to vanish. Thus $$L_{k+1}$$ is still independent and has exactly one more element.

The process stops after at most $$n-r$$ additions, because a further addition would give an independent set with $$n+1$$ elements. The final set $$B$$ is independent and spans $$E$$, so it is a basis. Each vector added comes from $$S$$, giving $$L\subseteq B\subseteq L\cup S$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Extracting a basis from any spanning set)</p>

Every spanning set $$S$$ of a finite-dimensional space $$E$$ contains a basis of $$E$$. This basis is a finite spanning subset of $$S$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Apply the extension theorem with $$L=\varnothing$$ to obtain a basis $$B\subseteq S$$. By the theorem on the cardinality of bases, $$B$$ has exactly $$\dim_K(E)$$ elements.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Exchange lemma and the bound on independent vectors)</p>

Suppose $$E$$ is spanned by $$g_1,\ldots,g_m$$. If $$u_1,\ldots,u_r$$ are linearly independent in $$E$$, then $$r\le m$$. Moreover, $$r$$ entries of the given spanning family can be replaced by $$u_1,\ldots,u_r$$ while preserving its span.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Step 2 in the proof of the theorem on the cardinality of bases gives the required replacements. At step $$k+1$$, replacing one remaining vector of the original family with $$u_{k+1}$$ preserves the span. After $$r$$ replacements, the new spanning family consists of $$u_1,\ldots,u_r$$ and the $$m-r$$ unreplaced vectors of the original family.

</details>

**Remark 1 (Recognizing a basis once the dimension is known)**

If $$\dim_K(E)=n$$, the exchange lemma gives at most $$n$$ entries for an independent family and at least $$n$$ for a finite spanning family. An independent family of exactly $$n$$ vectors is a basis because it can be extended to a basis, and the final basis also has $$n$$ vectors. A spanning family of exactly $$n$$ vectors is a basis because it contains a basis of size $$n$$.

**Example 2 (Dimension of a bounded-degree polynomial space)**

The set $$K[X]_{\le d}$$ consists of the zero polynomial and polynomials of degree at most $$d$$. The family $$(1,X,\ldots,X^d)$$ spans it because each polynomial is a sum of monomials of those degrees. It is independent because the zero polynomial has every coefficient zero. Thus $$\dim_K(K[X]_{\le d})=d+1$$. The full space $$K[X]$$ has independent families $$(1,X,\ldots,X^d)$$ of arbitrary length, so it cannot have a finite spanning family.

## 4. Dimension of subspaces and direct sums {#subspaces-and-direct-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Dimension of a subspace)</p>

Let $$F\subseteq E$$ be a subspace with $$\dim_K(E)=n<\infty$$. Then $$F$$ is finite-dimensional and

$$
\dim_K(F)\le\dim_K(E),\qquad
\dim_K(F)=\dim_K(E)\quad\Longleftrightarrow\quad F=E.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Every independent family in $$F$$ is independent in $$E$$ because the operations on $$F$$ are inherited from $$E$$. Its length is therefore bounded by $$n$$. Choose an independent family of greatest length in $$F$$ and call it $$B_F$$. The empty family supplies a length to consider even if $$F=\{0_E\}$$.

If some $$x\in F$$ lay outside the span of $$B_F$$, adjoining $$x$$ would still give an independent family, contradicting maximal length. Thus $$B_F$$ spans $$F$$ and is a basis, so $$\dim_K(F)\le n$$. If $$\dim_K(F)=n$$, the family $$B_F$$ is independent with $$n$$ entries in $$E$$, so it is also a basis of $$E$$. Then $$F=\operatorname{span}_K B_F=E$$. The converse follows from $$F=E$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Basis extension and complementary subspaces)</p>

If $$\dim_K(E)=n$$, every independent family $$u_1,\ldots,u_r$$ can be extended to a basis by adjoining exactly $$n-r$$ vectors. In particular, each subspace $$F\subseteq E$$ has a complement $$G\subseteq E$$ such that

$$
E=F\oplus G,\qquad \dim_K(G)=n-\dim_K(F).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The extension theorem gives a basis containing $$u_1,\ldots,u_r$$. It has $$n$$ entries, so exactly $$n-r$$ vectors were added. Apply this to a basis $$(u_1,\ldots,u_r)$$ of $$F$$ and call the added vectors $$w_1,\ldots,w_{n-r}$$.

Set $$G=\operatorname{span}_K\{w_1,\ldots,w_{n-r}\}$$. The combined family is a basis, so $$F+G=E$$. If $$x\in F\cap G$$, express $$x$$ in the two families and subtract the expressions. Independence of the combined basis forces all the coefficients to vanish, so $$x=0_E$$. Thus $$E=F\oplus G$$ and $$w_1,\ldots,w_{n-r}$$ is a basis of $$G$$.

</details>

**Example 3 (Extending a basis of a plane)**

In $$\mathbb R^3$$, take $$F=\{(a,b,c):a+2b-c=0\}$$. The vectors $$u_1=(1,0,1)$$ and $$u_2=(0,1,2)$$ span $$F$$ because every element of $$F$$ has the form $$a u_1+b u_2$$. They are independent because the first two coordinates determine the two coefficients.

The vector $$w=(0,0,1)$$ lies outside $$F$$, so adjoining it gives three independent vectors in $$\mathbb R^3$$. They form a basis. The line $$G=\mathbb Rw$$ complements the plane $$F$$, and we can compute the decomposition directly.

$$
(a,b,c)=(a,b,a+2b)+(0,0,c-a-2b).
$$

The first component belongs to $$F$$ and the second to $$G$$. The bases give $$\dim_{\mathbb R}(F)=2$$ and $$\dim_{\mathbb R}(G)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Dimension of finite products and direct sums)</p>

If $$E_1,\ldots,E_k$$ are finite-dimensional over the same field $$K$$, then

$$
\dim_K(E_1\times\cdots\times E_k)=\sum_{i=1}^k\dim_K(E_i).
$$

If $$E=E_1\oplus\cdots\oplus E_k$$ is an internal direct sum, then $$\dim_K(E)=\sum_i\dim_K(E_i)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Choose a basis for each $$E_i$$. For each basis vector $$v\in E_i$$, form a vector in the product with $$v$$ in coordinate $$i$$ and zeros elsewhere. The combined family spans the product because each coordinate has an expression in its factor's basis. If a combination of the combined family vanishes, inspect each coordinate. Independence in each $$E_i$$ forces all the coefficients to vanish. Thus the combined family is a basis, and its size is the sum of the dimensions.

For the internal direct sum, combine the bases of $$E_1,\ldots,E_k$$ into one family in $$E$$. It spans $$E$$ because each vector is the sum of its components in the $$E_i$$ and each component has an expression in the corresponding basis. If a linear combination of the combined family equals $$0_E$$, group the terms belonging to each $$E_i$$. Uniqueness of the direct sum decomposition forces each component to equal $$0_E$$. Linear independence in each $$E_i$$ forces every coefficient to vanish. Hence the combined family is a basis of $$E$$.

</details>

## 5. Hyperplanes {#hyperplanes}

Adjoining a single direction to a hyperplane generates the entire space. We can recognize this property through a direct sum, the dimension of the subspace, or a homogeneous linear equation.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Hyperplane)</p>

Let $$E$$ be a nonzero vector space over $$K$$. A subspace $$H$$ of $$E$$ is a **hyperplane** if $$H\subsetneq E$$ and for every subspace $$W$$ of $$E$$,

$$
H\subseteq W\subseteq E
\quad\Longrightarrow\quad
W=H\ \text{or}\ W=E.
$$

Thus $$H$$ is maximal among the proper subspaces of $$E$$, ordered by inclusion.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Hyperplanes and one-dimensional complements)</p>

A proper subspace $$H$$ of $$E$$ is a hyperplane if and only if it has a one-dimensional complement. In that case, for every $$a\in E\setminus H$$,

$$
E=H\oplus Ka,\qquad Ka=\{\lambda a:\lambda\in K\}.
$$

Every complement of $$H$$ has the form $$Ka$$ for some $$a\notin H$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$H$$ is a hyperplane. Take $$a\in E\setminus H$$. If $$\lambda a\in H$$ and $$\lambda\ne0_K$$, then $$a=\lambda^{-1}(\lambda a)\in H$$, contradicting the choice of $$a$$. Hence $$H\cap Ka=\{0_E\}$$. The subspace $$H+Ka$$ contains $$H$$ and contains $$a\notin H$$, so it strictly contains $$H$$. By maximality, $$H+Ka=E$$ and thus $$E=H\oplus Ka$$.

Conversely, suppose $$E=H\oplus Ka$$ with $$a\notin H$$. Let $$W$$ be a subspace strictly containing $$H$$ and choose $$b\in W\setminus H$$. The direct sum gives $$b=h+\lambda a$$ for some $$h\in H$$ and $$\lambda\in K$$. Since $$b\notin H$$, we have $$\lambda\ne0_K$$. Both $$b$$ and $$h$$ belong to $$W$$, so

$$
a=\lambda^{-1}(b-h)\in W.
$$

Hence $$H+Ka\subseteq W$$, which gives $$W=E$$. Therefore $$H$$ is a hyperplane.

If $$D$$ is any complement of the hyperplane $$H$$, choose $$a\in D\setminus\{0_E\}$$. Then $$a\notin H$$ because $$D\cap H=\{0_E\}$$. For any $$d\in D$$, write $$d=h+\lambda a$$ using $$E=H\oplus Ka$$. Both $$d$$ and $$\lambda a$$ lie in $$D$$, so $$h=d-\lambda a\in H\cap D=\{0_E\}$$. Thus every $$d\in D$$ belongs to $$Ka$$. The reverse inclusion follows from $$a\in D$$, so $$D=Ka$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Hyperplanes in finite-dimensional spaces)</p>

Suppose $$\dim_K(E)=n\ge1$$. A subspace $$H$$ of $$E$$ is a hyperplane if and only if

$$
\dim_K(H)=n-1.
$$

In finite dimensions, $$\dim_K(E)-\dim_K(H)$$ is the **codimension** of $$H$$ in $$E$$. Thus hyperplanes are the subspaces of codimension $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$H$$ is a hyperplane, choose $$a\notin H$$. By the preceding theorem, $$E=H\oplus Ka$$. Since $$a\ne0_E$$, the single vector $$a$$ is a basis of $$Ka$$. The dimension formula for direct sums gives $$n=\dim_K(H)+1$$.

If $$\dim_K(H)=n-1$$, choose a basis $$(h_1,\ldots,h_{n-1})$$ of $$H$$. The basis extension theorem lets us adjoin exactly one vector $$a$$ to obtain a basis $$(h_1,\ldots,h_{n-1},a)$$ of $$E$$. The vector $$a$$ lies outside $$H$$, since $$a\in H$$ would make the extended family linearly dependent. Every vector in $$E$$ is the sum of a vector in $$H$$ and a multiple of $$a$$. Independence of the basis gives $$H\cap Ka=\{0_E\}$$. Hence $$E=H\oplus Ka$$ and $$H$$ is a hyperplane.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Subspaces as intersections of hyperplanes)</p>

Let $$E$$ be finite-dimensional and let $$F\subsetneq E$$ be a subspace. For every $$x\in E\setminus F$$, there is a hyperplane $$H$$ such that $$F\subseteq H$$ and $$x\notin H$$. In particular, some hyperplane contains $$F$$. If $$\mathcal H_F$$ is the set of hyperplanes containing $$F$$, then

$$
F=\bigcap_{H\in\mathcal H_F}H.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$r=\dim_K(F)$$ and $$n=\dim_K(E)$$. Choose a basis $$(f_1,\ldots,f_r)$$ of $$F$$ and take $$x\in E\setminus F$$. In a relation

$$
\lambda x+\sum_{i=1}^r b_i f_i=0_E,
$$

if $$\lambda\ne0_K$$, then $$x=-\lambda^{-1}\sum_i b_i f_i\in F$$, a contradiction. Thus $$\lambda=0_K$$, and independence of $$(f_i)$$ forces every $$b_i=0_K$$. The family $$(f_1,\ldots,f_r,x)$$ is independent, so we can extend and reorder it to obtain a basis $$(f_1,\ldots,f_r,v_{r+1},\ldots,v_{n-1},x)$$ of $$E$$.

Let $$H$$ be the span of the $$n-1$$ basis vectors preceding $$x$$. These vectors are independent, so $$\dim_K(H)=n-1$$ and $$H$$ is a hyperplane. Since $$H$$ contains the $$f_i$$, it contains $$F$$. Independence of the entire basis gives $$x\notin H$$.

Every hyperplane in $$\mathcal H_F$$ contains $$F$$. Conversely, each $$x\notin F$$ lies outside the intersection because the constructed hyperplane belongs to $$\mathcal H_F$$ and excludes $$x$$. Therefore the intersection equals $$F$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Hyperplanes as kernels of linear maps into the scalar field)</p>

Let $$E\ne\{0_E\}$$. A subspace $$H$$ of $$E$$ is a hyperplane if and only if there is a nonzero linear map $$\varphi\colon E\to K$$ such that

$$
H=\ker\varphi=\{x\in E:\varphi(x)=0_K\}.
$$

If $$\ker\varphi=H$$ and $$\psi\colon E\to K$$ is linear, then $$H\subseteq\ker\psi$$ if and only if $$\psi=c\varphi$$ for some unique $$c\in K$$. In particular, two nonzero linear maps have the same kernel if and only if they are nonzero scalar multiples of each other.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$\varphi\colon E\to K$$ be nonzero and linear, and set $$H=\ker\varphi$$. Choose $$a\in E$$ with $$\varphi(a)\ne0_K$$. For each $$x\in E$$, set

$$
\lambda=\frac{\varphi(x)}{\varphi(a)},\qquad h=x-\lambda a.
$$

Then $$\varphi(h)=\varphi(x)-\lambda\varphi(a)=0_K$$, so $$h\in H$$ and $$x=h+\lambda a$$. If $$\mu a\in H\cap Ka$$, then $$\mu\varphi(a)=0_K$$ and hence $$\mu=0_K$$. Thus $$E=H\oplus Ka$$, and $$H$$ is a hyperplane.

Conversely, let $$H$$ be a hyperplane and choose $$a\notin H$$. Every $$x\in E$$ has a unique decomposition $$x=h+\lambda a$$ with $$h\in H$$ and $$\lambda\in K$$. Define $$\varphi(x)=\lambda$$. If $$y=h'+\mu a$$ and $$s,t\in K$$, then $$sx+ty=(sh+th')+(s\lambda+t\mu)a$$ with $$sh+th'\in H$$. Uniqueness of the decomposition gives

$$
\varphi(sx+ty)=s\lambda+t\mu=s\varphi(x)+t\varphi(y).
$$

Since $$\varphi(a)=1_K$$ and $$\varphi(x)=0_K$$ holds exactly when $$x\in H$$, the map $$\varphi$$ is nonzero and linear with kernel $$H$$.

Finally, fix any $$\varphi$$ with kernel $$H$$ and choose $$a\notin H$$. If $$H\subseteq\ker\psi$$, then for $$x=h+\lambda a$$ we have $$\psi(x)=\lambda\psi(a)$$ and $$\varphi(x)=\lambda\varphi(a)$$. Since $$\varphi(a)\ne0_K$$,

$$
\psi(x)=\frac{\psi(a)}{\varphi(a)}\,\varphi(x)
\qquad\text{for every }x\in E.
$$

Thus $$\psi=c\varphi$$ with $$c=\psi(a)/\varphi(a)$$. Evaluation at $$a$$ determines $$c$$ uniquely. Conversely, every multiple $$c\varphi$$ vanishes on $$H$$. If $$c\ne0_K$$, then $$(c\varphi)(x)=0_K$$ is equivalent to $$\varphi(x)=0_K$$, so the kernels are equal.

</details>

**Example 4 (A coordinate equation for a hyperplane)**

On $$K^n$$ with $$n\ge1$$, a linear map $$\varphi\colon K^n\to K$$ has the form $$\varphi(x)=\sum_{i=1}^n c_i x_i$$, where $$c_i=\varphi(e_i)$$ and $$e_i$$ is the $$i$$th standard basis vector. Thus every hyperplane in $$K^n$$ has an equation

$$
c_1x_1+\cdots+c_n x_n=0_K,\qquad
(c_1,\ldots,c_n)\ne(0_K,\ldots,0_K).
$$

Two nonzero coefficient tuples define the same hyperplane exactly when they differ by a nonzero scalar factor. For example, in $$\mathbb R^3$$ set $$\varphi(x,y,z)=x+2y-z$$ and $$a=(0,0,-1)$$. Then $$\varphi(a)=1$$ and

$$
(x,y,z)=(x,y,x+2y)+(x+2y-z)(0,0,-1).
$$

The first summand lies in the hyperplane $$x+2y-z=0$$. The second lies on the complementary line $$\mathbb R a$$. This is the unique direct sum decomposition.

## 6. Dimension under restriction of scalars {#restriction-of-scalars}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Dimension formula for restriction of scalars)</p>

Let $$K\subseteq L$$ be fields and let $$E$$ be a vector space over $$L$$. Write $$E_K$$ for the space obtained by keeping addition on $$E$$ and restricting scalars to $$K$$. If $$E$$ is finite-dimensional over $$L$$ and $$L$$ is finite-dimensional over $$K$$, then

$$
\dim_K(E_K)=\dim_L(E)\cdot\dim_K(L).
$$

If $$E\ne\{0_E\}$$ and $$E_K$$ is finite-dimensional, then both $$E$$ over $$L$$ and $$L$$ over $$K$$ are finite-dimensional.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Choose a basis $$(a_1,\ldots,a_m)$$ of $$L$$ over $$K$$ and a basis $$(v_1,\ldots,v_n)$$ of $$E$$ over $$L$$. Write $$x=\sum_j\lambda_jv_j$$ with $$\lambda_j\in L$$. Expand each coefficient as $$\lambda_j=\sum_i c_{ij}a_i$$ with $$c_{ij}\in K$$. Substituting gives

$$
x=\sum_{j=1}^n\sum_{i=1}^m c_{ij}(a_i v_j).
$$

Thus $$(a_i v_j)_{i,j}$$ spans $$E_K$$. If the expression equals $$0_E$$, independence of the $$v_j$$ over $$L$$ gives $$\sum_i c_{ij}a_i=0_L$$ for every $$j$$. Independence of the $$a_i$$ over $$K$$ then forces all $$c_{ij}=0_K$$. Hence $$(a_i v_j)_{i,j}$$ is a basis of $$mn$$ vectors.

Conversely, a finite spanning family of $$E_K$$ over $$K$$ also spans $$E$$ over $$L$$ because $$K\subseteq L$$. Choose $$v\ne0_E$$. The set $$Lv=\{av:a\in L\}$$ is a subspace of $$E_K$$ because $$K\subseteq L$$. It therefore has a finite basis $$(a_1v,\ldots,a_mv)$$ with $$a_i\in L$$. For each $$a\in L$$, expand $$av=\sum_i c_i a_iv$$ with $$c_i\in K$$. This gives $$(a-\sum_i c_i a_i)v=0_E$$. Since $$v\ne0_E$$, we get $$a=\sum_i c_i a_i$$. Thus $$a_1,\ldots,a_m$$ span $$L$$ over $$K$$.

</details>

**Example 5 (Viewing a complex vector space as a real one)**

The space $$\mathbb C^2$$ has complex basis $$((1,0),(0,1))$$. Since $$(1,i)$$ is a basis of $$\mathbb C$$ over $$\mathbb R$$, a real basis of $$\mathbb C^2$$ is

$$
\bigl((1,0),(i,0),(0,1),(0,i)\bigr).
$$

For example, $$(3+2i,1-i)=3(1,0)+2(i,0)+(0,1)-(0,i)$$. The two complex coefficients give four real coefficients, and $$\dim_{\mathbb R}(\mathbb C^2)=4$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
