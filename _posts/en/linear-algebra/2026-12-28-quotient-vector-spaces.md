---
title: "Quotient Spaces"
slug: quotient-vector-spaces
topics: [linear-algebra]
order: 60
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

If we observe only the coordinate difference $$x-y$$ in $$K^2$$, the vectors $$(x,y)$$ and $$(x+t,y+t)$$ give the same result. We can group vectors that differ by a multiple of $$(1,1)$$ into one class. Each class retains exactly the information measured by the coordinate difference. This is the idea of a **quotient space**.

We construct the classes and their two operations, then ask when a linear map can be evaluated from the class of its input. This leads to the quotient formulas for products and direct sums, and to a connection between quotient spaces and forms that vanish on a subspace. All vector spaces are over the same field $$K$$.

## 2. Quotient vector spaces {#quotient-spaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Cosets of a subspace)</p>

Let $$F$$ be a subspace of $$E$$. Define $$x\sim_F y$$ to mean $$x-y\in F$$. This is an equivalence relation because $$0_E\in F$$, $$y-x=-(x-y)$$, and $$x-z=(x-y)+(y-z)$$.

The **coset of** $$x$$ **modulo** $$F$$ is $$[x]_F=x+F=\{x+f:f\in F\}$$. The criterion for equality is

$$
[x]_F=[y]_F\quad\Longleftrightarrow\quad x-y\in F.
$$

Indeed, if $$x-y\in F$$, every $$x+f$$ equals $$y+(x-y+f)$$ with $$x-y+f\in F$$. Exchanging $$x,y$$ gives the other inclusion. Conversely, if the cosets are equal, then $$x\in y+F$$, so $$x-y\in F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Quotient set)</p>

Let $$F$$ be a subspace of $$E$$. The **quotient set** of $$E$$ by the relation $$\sim_F$$ is

$$
E/F=\{[x]_F:x\in E\}=\{x+F:x\in E\}.
$$

Each element of $$E/F$$ is an equivalence class and therefore a subset of $$E$$. For example, the class containing the zero vector is $$[0_E]_F=F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Quotient vector space structure)</p>

On the set $$E/F$$, define

$$
[x]_F+[y]_F=[x+y]_F,\qquad
\lambda[x]_F=[\lambda x]_F\quad(\lambda\in K).
$$

These operations make $$E/F$$ a vector space over $$K$$, called the **quotient vector space** of $$E$$ by $$F$$. Its zero vector is $$[0_E]_F=F$$. The **canonical projection**

$$
\pi_F\colon E\to E/F,\qquad x\longmapsto [x]_F
$$

is linear and surjective with kernel $$F$$. These are the unique operations making $$\pi_F$$ linear.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose we replace representatives $$x,y$$ by $$x',y'$$ with $$x-x'\in F$$ and $$y-y'\in F$$. Closure of $$F$$ gives

$$
(x+y)-(x'+y')=(x-x')+(y-y')\in F,\qquad
\lambda x-\lambda x'=\lambda(x-x')\in F.
$$

Thus the output cosets depend only on the input cosets. The vector space axioms on cosets follow by applying each axiom to representatives in $$E$$. For example, for $$a,b\in K$$,

$$
(a+b)[x]_F=[(a+b)x]_F=[ax+bx]_F=a[x]_F+b[x]_F.
$$

The coset $$[0_E]_F$$ is the additive identity because $$[x+0_E]_F=[x]_F$$, and $$[-x]_F$$ is the additive inverse of $$[x]_F$$. The definitions give $$\pi_F(x+y)=\pi_F(x)+\pi_F(y)$$ and $$\pi_F(\lambda x)=\lambda\pi_F(x)$$. Every coset has a representative, so $$\pi_F$$ is surjective. Finally, $$\pi_F(x)=F$$ holds exactly when $$x-0_E\in F$$, giving $$\ker\pi_F=F$$. Any operations making $$\pi_F$$ linear must satisfy the displayed formulas because every coset has the form $$\pi_F(x)$$.

</details>

## 3. Universal property and factorization of linear maps {#universal-property}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Universal property of the quotient)</p>

Let $$T\colon E\to G$$ be linear and let $$F\subseteq E$$ be a subspace. A linear map $$\overline T\colon E/F\to G$$ satisfying $$\overline T\circ\pi_F=T$$ exists if and only if $$F\subseteq\ker T$$. When it exists, it is unique and

$$
\overline T([x]_F)=T(x).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$T=\overline T\circ\pi_F$$ and $$f\in F$$, then $$T(f)=\overline T([0_E]_F)=0_G$$. Thus $$F\subseteq\ker T$$ is necessary.

Suppose $$F\subseteq\ker T$$. If $$[x]_F=[x']_F$$, then $$x-x'\in F$$, so $$T(x)-T(x')=T(x-x')=0_G$$. Hence the formula $$\overline T([x]_F)=T(x)$$ is well defined. For $$a,b\in K$$,

$$
\overline T(a[x]_F+b[y]_F)=T(ax+by)
=a\overline T([x]_F)+b\overline T([y]_F).
$$

Thus $$\overline T$$ is linear and $$\overline T(\pi_F(x))=T(x)$$ for every $$x$$. Every map satisfying the composition identity must take value $$T(x)$$ on $$[x]_F$$. Since $$\pi_F$$ is surjective, this proves uniqueness.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Factorization through the kernel)</p>

For every linear map $$T\colon E\to G$$ there is a unique isomorphism

$$
\widetilde T\colon E/\ker T\longrightarrow\operatorname{im}T,\qquad
[x]_{\ker T}\longmapsto T(x)
$$

such that $$T=\iota\circ\widetilde T\circ\pi_{\ker T}$$, where $$\iota\colon\operatorname{im}T\to G$$ is the inclusion. This is the **canonical factorization** of $$T$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Regard $$T$$ as a surjection $$E\to\operatorname{im}T$$. Applying the universal property with $$F=\ker T$$ gives the unique linear map $$\widetilde T$$ with the stated formula. Every $$y\in\operatorname{im}T$$ is $$T(x)$$ for some $$x\in E$$, so $$\widetilde T$$ is surjective. If $$\widetilde T([x]_{\ker T})=0_G$$, then $$T(x)=0_G$$, so $$x\in\ker T$$ and $$[x]_{\ker T}=[0_E]_{\ker T}$$. The kernel of $$\widetilde T$$ is therefore zero. The factorization identity holds upon evaluating at each $$x\in E$$.

</details>

**Corollary (Maps between quotient spaces)**

If $$T\colon E\to G$$ is linear, $$F\subseteq E$$ and $$H\subseteq G$$ are subspaces, and $$T(F)\subseteq H$$, then there is a unique linear map

$$
\overline T\colon E/F\to G/H,\qquad [x]_F\longmapsto[T(x)]_H
$$

satisfying $$\overline T\circ\pi_F=\pi_H\circ T$$. Indeed, $$T(F)\subseteq H$$ holds exactly when $$F\subseteq\ker(\pi_H\circ T)$$. Apply the universal property to $$\pi_H\circ T$$.

**Example 1 (Retaining the difference of two coordinates)**

Take $$T\colon K^2\to K$$ given by $$T(x,y)=x-y$$. Since $$T(t,0_K)=t$$, the map is surjective. The equality $$T(x,y)=0_K$$ holds exactly when $$x=y$$, so $$\ker T=K(1_K,1_K)$$. Canonical factorization gives

$$
K^2/K(1_K,1_K)\cong K,\qquad [(x,y)]_{K(1_K,1_K)}\longmapsto x-y.
$$

Two vectors lie in the same coset exactly when their coordinate differences agree. Each coset has a unique representative on the first coordinate axis, namely $$(x-y,0_K)$$, because $$(x,y)-(x-y,0_K)=(y,y)$$.

## 4. Subspace correspondence and quotient isomorphisms {#quotient-isomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Subspace correspondence)</p>

Let $$F\subseteq E$$ be a subspace. The map $$V\mapsto\pi_F(V)$$ is a bijection between subspaces $$V$$ of $$E$$ containing $$F$$ and subspaces $$W$$ of $$E/F$$. Its inverse is $$W\mapsto\pi_F^{-1}(W)$$, and both maps preserve inclusion. When $$F\subseteq V$$, the natural inclusion identifies $$\pi_F(V)$$ with $$V/F$$.

More generally, for any subspace $$V\subseteq E$$,

$$
\pi_F^{-1}\bigl(\pi_F(V)\bigr)=V+F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Because $$\pi_F$$ is linear, images and preimages of subspaces are subspaces. For $$W\subseteq E/F$$, the preimage $$\pi_F^{-1}(W)$$ contains $$F$$ because $$0_{E/F}\in W$$ and $$\ker\pi_F=F$$. Surjectivity of $$\pi_F$$ gives $$\pi_F(\pi_F^{-1}(W))=W$$.

For $$V\subseteq E$$, a vector $$x$$ lies in $$\pi_F^{-1}(\pi_F(V))$$ exactly when there is a $$v\in V$$ with $$[x]_F=[v]_F$$, or $$x-v\in F$$. This is equivalent to $$x\in V+F$$. If $$F\subseteq V$$, then $$V+F=V$$, so the two maps are inverse. They preserve inclusion by the definitions of image and preimage.

When $$F\subseteq V$$, the coset $$v+F$$ computed in $$V$$ is the same coset computed in $$E$$. Sending a coset of $$V/F$$ to that coset of $$E/F$$ is linear and injective with image $$\pi_F(V)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Quotient of a quotient)</p>

Let $$G\subseteq F\subseteq E$$ be subspaces. Regarding $$F/G$$ as a subspace of $$E/G$$, there is a canonical isomorphism

$$
\Theta\colon (E/G)/(F/G)\longrightarrow E/F,\qquad
[[x]_G]_{F/G}\longmapsto[x]_F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$G\subseteq F$$, the projection $$\pi_F$$ vanishes on $$G$$. It therefore induces a linear map $$L\colon E/G\to E/F$$ with $$L([x]_G)=[x]_F$$. Every coset $$[x]_F$$ is the image of $$[x]_G$$, so $$L$$ is surjective.

The coset $$[x]_G$$ belongs to $$\ker L$$ exactly when $$x\in F$$. By the subspace correspondence these cosets form $$F/G$$. Canonical factorization applied to $$L$$ gives an isomorphism from $$(E/G)/(F/G)$$ onto $$E/F$$ with the stated formula for $$\Theta$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Quotient of a sum and quotient by the intersection)</p>

Let $$F,G$$ be subspaces of $$E$$. There is a canonical isomorphism

$$
\Psi\colon F/(F\cap G)\longrightarrow(F+G)/G,\qquad
[f]_{F\cap G}\longmapsto[f]_G.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Restricting the canonical projection gives a linear map $$L\colon F\to(F+G)/G$$. For $$f\in F$$ we have $$L(f)=[f]_G$$, so $$L(f)=0$$ holds exactly when $$f\in F\cap G$$. Thus $$\ker L=F\cap G$$.

An arbitrary coset in $$(F+G)/G$$ has the form $$[f+g]_G$$ with $$f\in F$$ and $$g\in G$$. Since $$[f+g]_G=[f]_G=L(f)$$, the map $$L$$ is surjective. Applying canonical factorization to $$L$$ gives $$\Psi$$.

</details>

## 5. Complements and codimension {#complements-and-codimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Complements and coset representatives)</p>

If $$E=F\oplus G$$, the restriction $$\pi_F\vert_G\colon G\to E/F$$ is an isomorphism. Conversely, if $$E/F$$ has a finite basis $$(q_1,\ldots,q_p)$$, choose $$v_i\in E$$ with $$\pi_F(v_i)=q_i$$. Then $$(v_i)$$ is a basis of $$G=\operatorname{span}_K\{v_1,\ldots,v_p\}$$ and $$E=F\oplus G$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$E=F\oplus G$$, a vector $$g\in G$$ is in the kernel of $$\pi_F\vert_G$$ exactly when $$g\in G\cap F=\{0_E\}$$. For every $$x=f+g$$ we have $$[x]_F=[g]_F$$. Thus $$\pi_F\vert_G$$ is both injective and surjective.

Now let the $$v_i$$ be representatives of a quotient basis. If $$\sum_i a_i v_i=0_E$$, applying $$\pi_F$$ gives $$\sum_i a_i q_i=0$$, so every $$a_i=0_K$$. Thus $$(v_i)$$ is a basis of $$G$$. For $$x\in E$$, write $$\pi_F(x)=\sum_i a_i q_i$$. Then

$$
\pi_F\left(x-\sum_{i=1}^p a_i v_i\right)=0,
\qquad
x-\sum_{i=1}^p a_i v_i\in F.
$$

Hence $$E=F+G$$. If $$g=\sum_i b_i v_i\in F\cap G$$, then $$\pi_F(g)=\sum_i b_i q_i=0$$, so every $$b_i=0_K$$ and $$g=0_E$$. Thus $$E=F\oplus G$$. For $$p=0$$ the quotient basis is empty, $$F=E$$, and $$G=\{0_E\}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Codimension)</p>

The **codimension** of $$F$$ in $$E$$ is the dimension of the quotient, written $$\operatorname{codim}_E F=\dim_K(E/F)$$. If $$E/F$$ is infinite-dimensional, we say that $$F$$ has infinite codimension. If $$E$$ is finite-dimensional, then

$$
\operatorname{codim}_E F=\dim_K(E)-\dim_K(F).
$$

Indeed, extend a basis of $$F$$ to a basis of $$E$$. The added vectors span a complement $$G$$ of dimension $$\dim_K(E)-\dim_K(F)$$. Since $$G\cong E/F$$, the formula follows.

</div>

**Corollary (Hyperplanes via quotient spaces)**

For $$E\ne\{0_E\}$$, a subspace $$F$$ is a hyperplane if and only if $$\dim_K(E/F)=1$$. By the correspondence theorem, if $$F$$ is a hyperplane, then $$E/F\ne\{0\}$$ and its only subspaces are zero and the entire quotient. Choose a nonzero vector in the quotient. Its one-dimensional span must be the entire quotient. Conversely, if $$E/F$$ is one-dimensional, its only two subspaces correspond to $$F$$ and $$E$$. Thus $$F$$ is a maximal proper subspace.

## 6. Quotients of products and direct sums {#products-and-direct-sums}

Let $$I$$ be a nonempty index set and let $$F_i\subseteq E_i$$ be a subspace for each $$i\in I$$. The product $$\prod_{i\in I}E_i$$ contains every family $$x=(x_i)_{i\in I}$$ with $$x_i\in E_i$$. The external direct sum $$\bigoplus_{i\in I}E_i$$ consists of the families with **finite support**, meaning that $$\operatorname{supp}(x)=\{i\in I:x_i\ne0_{E_i}\}$$ is finite. Both have coordinatewise operations. When $$I$$ is finite, every family has finite support, so the two constructions coincide in this representation.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Componentwise quotients of products and direct sums)</p>

The canonical projections $$E_i\to E_i/F_i$$ induce two canonical isomorphisms.

$$
\frac{\displaystyle\prod_{i\in I}E_i}{\displaystyle\prod_{i\in I}F_i}
\ \cong\
\prod_{i\in I}(E_i/F_i),
\qquad
\frac{\displaystyle\bigoplus_{i\in I}E_i}{\displaystyle\bigoplus_{i\in I}F_i}
\ \cong\
\bigoplus_{i\in I}(E_i/F_i).
$$

In each formula, the class of the family $$(x_i)_{i\in I}$$ goes to the family of cosets $$([x_i]_{F_i})_{i\in I}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

On the product, consider the map

$$
Q\colon\prod_{i\in I}E_i\longrightarrow\prod_{i\in I}(E_i/F_i),
\qquad Q((x_i)_{i\in I})=([x_i]_{F_i})_{i\in I}.
$$

Each coordinate of $$Q$$ is a linear projection, so $$Q$$ is linear. A family $$(x_i)$$ belongs to $$\ker Q$$ precisely when $$[x_i]_{F_i}=0_{E_i/F_i}$$ for every $$i$$, or $$x_i\in F_i$$ for every $$i$$. Thus $$\ker Q=\prod_i F_i$$.

For surjectivity, take a family of cosets $$(q_i)_{i\in I}$$. Choose a representative $$x_i\in E_i$$ of each $$q_i$$. Then $$(x_i)$$ belongs to the product and maps to $$(q_i)$$. For an arbitrary infinite index set, choosing all representatives at once uses the axiom of choice. Canonical factorization of $$Q$$ gives the first isomorphism.

Restrict the same formula to the external direct sum. If $$x=(x_i)$$ has finite support, then $$[x_i]_{F_i}$$ is zero outside the support of $$x$$. Therefore $$Q(x)$$ also has finite support. The restricted map $$Q_\oplus$$ has kernel

$$
\ker Q_\oplus
=\left(\prod_{i\in I}F_i\right)\cap\left(\bigoplus_{i\in I}E_i\right)
=\bigoplus_{i\in I}F_i.
$$

For a family of cosets with finite support, choose representatives at the finitely many coordinates whose cosets are nonzero, and set $$x_i=0_{E_i}$$ elsewhere. The resulting family is finitely supported, so $$Q_\oplus$$ is surjective. Canonical factorization of $$Q_\oplus$$ gives the second isomorphism.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Quotient of an internal direct sum)</p>

Suppose $$E=\bigoplus_{i\in I}E_i$$ is an internal direct sum and $$F_i$$ is a subspace of $$E_i$$ for each $$i$$. Set $$F=\sum_{i\in I} F_i$$. The sum of the $$F_i$$ is also direct, and there is a canonical isomorphism

$$
E/F\longrightarrow\bigoplus_{i\in I}(E_i/F_i),\qquad
\left[\sum_{i\in I}x_i\right]_F\longmapsto([x_i]_{F_i})_{i\in I}.
$$

If $$I=\{1,\ldots,r\}$$, the codomain can also be written $$E_1/F_1\times\cdots\times E_r/F_r$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Every $$x\in E$$ has a unique decomposition $$x=\sum_i x_i$$ with $$x_i\in E_i$$ and finitely many nonzero components. If $$x$$ is also expressed as a sum of vectors from $$F_i$$, those vectors belong to the $$E_i$$. Uniqueness of the decomposition in $$E$$ forces them to be the same components $$x_i$$, so the sum of the $$F_i$$ is direct.

The component map $$x\mapsto(x_i)_{i\in I}$$ is an isomorphism from $$E$$ onto the external direct sum of the $$E_i$$. It sends $$F$$ onto the external direct sum of the $$F_i$$. In particular, two vectors differing by an element of $$F$$ have corresponding components differing by elements of $$F_i$$, so they determine the same family of cosets. The external direct sum isomorphism above gives the stated formula. For finitely many indices, both the external direct sum and the product contain all coordinate families.

</details>

**Example 2 (Taking a quotient in each component)**

Let $$E_i=K^2$$ and $$F_i=\{(0_K,b):b\in K\}$$ for every $$i$$. In each quotient $$E_i/F_i$$, the class of $$(a_i,b_i)$$ is uniquely determined by $$a_i$$. Hence

$$
\frac{\prod_i K^2}{\prod_i F_i}\cong K^I,\qquad
\frac{\bigoplus_i K^2}{\bigoplus_i F_i}\cong K^{(I)}.
$$

Both isomorphisms send the class of the family $$((a_i,b_i))_{i\in I}$$ to $$(a_i)_{i\in I}$$. In the first formula, $$(a_i)$$ can have arbitrary support. In the second it has finite support. For example, if $$I=\mathbb N$$, the family $$(1_K,1_K,\ldots)$$ occurs in the quotient of the product. Each class in the quotient of the direct sum gives a sequence with finitely many nonzero coordinates.

## 7. Dual of a quotient space {#dual-of-a-quotient}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The dual of a quotient and the annihilator)</p>

Let $$F$$ be a subspace of $$E$$. Write $$F^\circ=\{\varphi\in E^*:\forall f\in F,\ \varphi(f)=0\}$$ for the annihilator of $$F$$. Pullback along the canonical projection $$\pi_F$$ gives an isomorphism

$$
\pi_F^*\colon(E/F)^*\longrightarrow F^\circ,\qquad
\psi\longmapsto\psi\circ\pi_F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Take $$\psi\in(E/F)^*$$. For every $$f\in F$$, we have $$(\psi\circ\pi_F)(f)=\psi(0_{E/F})=0$$, so $$\pi_F^*(\psi)\in F^\circ$$. If $$a,b\in K$$ and $$\psi,\eta\in(E/F)^*$$, then for every $$x\in E$$,

$$
\begin{aligned}
\pi_F^*(a\psi+b\eta)(x)
&=(a\psi+b\eta)(x+F)\\
&=a\psi(x+F)+b\eta(x+F)\\
&=\bigl(a\pi_F^*(\psi)+b\pi_F^*(\eta)\bigr)(x).
\end{aligned}
$$

If $$\pi_F^*(\psi)=0$$, then $$\psi(x+F)=0$$ for every $$x\in E$$. Every element of $$E/F$$ has the form $$x+F$$, so $$\psi=0$$.

If $$\varphi\in F^\circ$$, then $$F\subseteq\ker\varphi$$. By the universal property of the quotient, there is a unique $$\psi\in(E/F)^*$$ satisfying $$\varphi=\psi\circ\pi_F$$. Hence $$\pi_F^*$$ is surjective onto $$F^\circ$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Codimension of the common kernel of linear forms)</p>

Let $$H$$ be a finite-dimensional subspace of $$E^*$$. Set

$$
F={}^{\circ}H=\{x\in E:\forall\varphi\in H,\ \varphi(x)=0\}.
$$

Then $$\operatorname{codim}_E F=\dim_K(H)$$ and $$F^\circ=H$$. In particular, if a linear form $$\psi$$ vanishes at every common solution of $$\varphi_1(x)=\cdots=\varphi_m(x)=0$$, then $$\psi\in\operatorname{span}\{\varphi_1,\ldots,\varphi_m\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$p=\dim_K(H)$$ and choose a basis $$(\eta_1,\ldots,\eta_p)$$ of $$H$$. Consider the linear map

$$
T\colon E\longrightarrow K^p,\qquad x\longmapsto(\eta_1(x),\ldots,\eta_p(x)).
$$

Since every element of $$H$$ is a linear combination of the $$\eta_i$$, we have $$T(x)=0$$ exactly when every element of $$H$$ vanishes at $$x$$. Thus $$\ker T=F$$.

If $$\operatorname{im}T\subsetneq K^p$$, extend a basis of $$\operatorname{im}T$$ to a basis of $$K^p$$. Assign the value $$1_K$$ to one of the added vectors and $$0_K$$ to the other basis vectors. Extending linearly gives a nonzero form $$\ell\colon K^p\to K$$ that vanishes on $$\operatorname{im}T$$. In the standard basis of $$K^p$$, write $$\ell(y)=\sum_{i=1}^p a_i y_i$$ with at least one $$a_i\ne 0$$. Since $$\ell(T(x))=0$$ for every $$x\in E$$, we have $$\sum_{i=1}^p a_i\eta_i=0$$, contradicting linear independence. Hence $$T$$ is surjective.

Factorization through the kernel gives $$E/F\simeq K^p$$, so $$\operatorname{codim}_E F=p$$. By the theorem on the dual of a quotient, $$F^\circ\simeq(E/F)^*$$. Since $$E/F$$ is finite-dimensional, $$\dim_K(F^\circ)=p$$. The definition of $$F$$ gives $$H\subseteq F^\circ$$. Both spaces have the same finite dimension, so $$H=F^\circ$$.

For the system of equations at the end of the statement, take $$H=\operatorname{span}\{\varphi_1,\ldots,\varphi_m\}$$. Its common solution set is precisely $$F$$, so $$\psi\vert_F=0$$ implies $$\psi\in F^\circ=H$$.

</details>

**Example 3 (Two vanishing conditions on polynomials).** Let $$E=K[X]$$ and $$F=\{P\in K[X]:P(0)=P(1)=0\}$$. Write $$\operatorname{ev}_a(P)=P(a)$$. The map $$P\mapsto(P(0),P(1))$$ is surjective onto $$K^2$$, because for every $$(u,v)\in K^2$$, the polynomial $$u+(v-u)X$$ takes the value $$u$$ at $$0$$ and $$v$$ at $$1$$. The map has kernel $$F$$, so

$$
K[X]/F\simeq K^2,\qquad
F^\circ=\operatorname{span}\{\operatorname{ev}_0,\operatorname{ev}_1\}.
$$

Each coset modulo $$F$$ has a unique representative in $$\operatorname{span}\{1,X\}$$, namely $$P(0)+(P(1)-P(0))X$$. Consequently, every linear form on $$K[X]$$ vanishing on $$F$$ has the form $$P\mapsto aP(0)+bP(1)$$ for unique coefficients $$a,b$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
