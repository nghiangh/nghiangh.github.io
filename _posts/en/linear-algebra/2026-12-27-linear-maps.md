---
title: "Linear Maps"
slug: linear-maps
topics: [linear-algebra]
order: 30
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

In a vector space, we can add vectors and multiply them by scalars. A linear map preserves both operations. For example, if $$x=2u-3v$$, we can compute the image of $$x$$ from the images of $$u$$ and $$v$$ using the same coefficients $$2$$ and $$-3$$. When the vectors belong to a basis, this principle lets us determine the image of every vector from the images of the basis vectors.

We start with the definition, then study composition, isomorphisms, images, and kernels. After constructing the vector space of linear maps, we use bases and dimension to compute rank, prove the rank–nullity theorem, and find the dimension of the space of linear maps. All vector spaces in this article are over the same commutative field $$K$$.

## 2. Definition and basic properties {#definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Linear map)</p>

Let $$E,F$$ be vector spaces over $$K$$. A map $$T\colon E\to F$$ is a **linear map**, or a **vector space homomorphism**, if it satisfies both conditions.

1. **Additivity.** For every $$x,y\in E$$, $$T(x+y)=T(x)+T(y)$$.
2. **Scalar homogeneity.** For every $$\lambda\in K$$ and $$x\in E$$, $$T(\lambda x)=\lambda T(x)$$.

The left side of each identity uses the operations in $$E$$, and the right side uses those in $$F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Preservation of linear combinations)</p>

A map $$T\colon E\to F$$ is linear if and only if for every $$x,y\in E$$ and $$a,b\in K$$,

$$
T(ax+by)=aT(x)+bT(y).
$$

It then satisfies $$T(0_E)=0_F$$, $$T(-x)=-T(x)$$ for each $$x\in E$$, and preserves every finite linear combination.

$$
T\left(\sum_{i=1}^m a_i x_i\right)=\sum_{i=1}^m a_i T(x_i).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Take any $$x,y\in E$$ and $$a,b\in K$$. Apply additivity to the vectors $$ax,by$$, then apply scalar homogeneity to each term.

$$
\begin{aligned}
T(ax+by)&=T(ax)+T(by)\\
        &=aT(x)+bT(y).
\end{aligned}
$$

Suppose the formula holds for every $$a,b,x,y$$. Set $$a=b=1_K$$ to check additivity, then set $$b=0_K$$ to check scalar homogeneity.

$$
\begin{aligned}
T(x+y)&=1_K T(x)+1_K T(y)=T(x)+T(y),\\
T(ax)&=T(ax+0_K y)=aT(x)+0_K T(y)=aT(x).
\end{aligned}
$$

Fix $$x\in E$$. Since $$0_E=0_K x$$ and $$-x=(-1_K)x$$, scalar homogeneity gives

$$
\begin{aligned}
T(0_E)&=T(0_K x)=0_K T(x)=0_F,\\
T(-x)&=T((-1_K)x)=(-1_K)T(x)=-T(x).
\end{aligned}
$$

The empty sum is the zero vector. For $$m=0$$ the formula holds since $$T(0_E)=0_F$$. Assume the formula holds for $$m$$ terms. For $$m+1$$ terms, additivity, the induction hypothesis, and homogeneity give

$$
\begin{aligned}
T\left(\sum_{i=1}^{m+1}a_i x_i\right)
&=T\left(\sum_{i=1}^{m}a_i x_i\right)+T(a_{m+1}x_{m+1})\\
&=\sum_{i=1}^{m}a_iT(x_i)+a_{m+1}T(x_{m+1})\\
&=\sum_{i=1}^{m+1}a_iT(x_i).
\end{aligned}
$$

By induction, the formula holds for all $$m\ge 0$$.

</details>

**Example 1 (Coordinate projection and homothety)**

Let $$I$$ be an index set and let $$i\in I$$. On the product space $$K^I$$, the coordinate projection $$\pi_i((x_j)_{j\in I})=x_i$$ is linear because addition and scalar multiplication of families are defined coordinatewise.

For $$\lambda\in K$$, the **homothety** $$h_\lambda\colon E\to E$$ is given by $$h_\lambda(x)=\lambda x$$. For $$a,b\in K$$ and $$x,y\in E$$,

$$
h_\lambda(ax+by)=\lambda(ax+by)=a(\lambda x)+b(\lambda y).
$$

This uses commutativity of multiplication in $$K$$. In particular, $$h_{0_K}$$ is the zero map and $$h_{1_K}$$ is the identity map.

## 3. Composition, restrictions, and isomorphisms {#composition-and-isomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Isomorphism, endomorphism, and automorphism)</p>

An **isomorphism** between $$E$$ and $$F$$ is a bijection $$T\colon E\to F$$ such that both $$T$$ and $$T^{-1}$$ are linear. When such an isomorphism exists, we write $$E\cong F$$.

A linear map $$E\to E$$ is an **endomorphism** of $$E$$. An isomorphism $$E\to E$$ is an **automorphism** of $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Composition, restriction, and inverse)</p>

1. If $$T\colon E\to F$$ and $$S\colon F\to G$$ are linear, then $$S\circ T\colon E\to G$$ is linear.
2. If $$U$$ is a subspace of $$E$$, then the inclusion $$\iota_U\colon U\to E$$, $$\iota_U(x)=x$$, is linear. The restriction $$T\vert_U=T\circ\iota_U\colon U\to F$$ is also linear.
3. If $$T\colon E\to F$$ is a linear bijection, then $$T^{-1}$$ is linear. The composition of two isomorphisms is an isomorphism.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Take $$x,y\in E$$ and $$a,b\in K$$. Apply linearity of $$T$$ in $$F$$, then linearity of $$S$$ in $$G$$.

$$
\begin{aligned}
(S\circ T)(ax+by)
&=S(T(ax+by))\\
&=S(aT(x)+bT(y))\\
&=aS(T(x))+bS(T(y))\\
&=a(S\circ T)(x)+b(S\circ T)(y).
\end{aligned}
$$

The two-term criterion shows that $$S\circ T$$ is linear.

For $$x,y\in U$$ and $$a,b\in K$$, the combination $$ax+by$$ belongs to $$U$$. The operations in $$U$$ are inherited from $$E$$, so

$$
\iota_U(ax+by)=ax+by=a\iota_U(x)+b\iota_U(y).
$$

Thus $$\iota_U$$ is linear. For every $$x\in U$$, $$(T\circ\iota_U)(x)=T(x)$$, so $$T\vert_U=T\circ\iota_U$$ is linear by closure under composition.

Since $$T$$ is bijective, each pair $$u,v\in F$$ has unique preimages $$x=T^{-1}(u)$$ and $$y=T^{-1}(v)$$ in $$E$$. For $$a,b\in K$$,

$$
\begin{aligned}
T(ax+by)&=aT(x)+bT(y)=au+bv,\\
T^{-1}(au+bv)&=T^{-1}(T(ax+by))
=ax+by=aT^{-1}(u)+bT^{-1}(v).
\end{aligned}
$$

Hence $$T^{-1}$$ is linear.

If $$T\colon E\to F$$ and $$S\colon F\to G$$ are isomorphisms, then $$S\circ T$$ is linear by closure under composition. The composition is bijective because both maps are bijective, with inverse $$T^{-1}\circ S^{-1}$$. The inverse is also linear. Thus $$S\circ T$$ is an isomorphism.

</details>

Isomorphism is an equivalence relation on any set of vector spaces over $$K$$. The identity map $$\operatorname{id}_E$$ gives $$E\cong E$$, so the relation is reflexive. If $$T$$ gives $$E\cong F$$, then $$T^{-1}$$ gives $$F\cong E$$, so the relation is symmetric. If $$T$$ gives $$E\cong F$$ and $$S$$ gives $$F\cong G$$, then $$S\circ T$$ gives $$E\cong G$$, so the relation is transitive.

## 4. Images, preimages, and kernels {#image-and-kernel}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Images and preimages of subspaces)</p>

Let $$T\colon E\to F$$ be linear. If $$U$$ is a subspace of $$E$$ and $$W$$ is a subspace of $$F$$, then

$$
T(U)=\{T(x):x\in U\}\subseteq F,\qquad
T^{-1}(W)=\{x\in E:T(x)\in W\}\subseteq E
$$

are subspaces of $$F$$ and $$E$$, respectively. The notation $$T^{-1}(W)$$ denotes the **preimage** of $$W$$, which exists for any map $$T$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$0_E\in U$$ and $$T(0_E)=0_F$$, the image contains $$0_F$$. Take any $$u,v\in T(U)$$ and $$a,b\in K$$. By definition of image, choose $$x,y\in U$$ with $$T(x)=u$$ and $$T(y)=v$$. Because $$U$$ is a subspace, $$ax+by\in U$$. Linearity gives

$$
au+bv=aT(x)+bT(y)=T(ax+by)\in T(U).
$$

Thus $$T(U)$$ contains zero and is closed under all two-term linear combinations. The subspace criterion makes $$T(U)\subseteq F$$ a subspace.

Since $$T(0_E)=0_F\in W$$, we have $$0_E\in T^{-1}(W)$$. Take any $$x,y\in T^{-1}(W)$$ and $$a,b\in K$$. By definition of preimage, $$T(x),T(y)\in W$$. Since $$W$$ is a subspace,

$$
T(ax+by)=aT(x)+bT(y)\in W.
$$

Thus $$ax+by\in T^{-1}(W)$$. The subspace criterion makes $$T^{-1}(W)\subseteq E$$ a subspace.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Image and kernel of a linear map)</p>

For a linear map $$T\colon E\to F$$, its **image** and **kernel** are

$$
\operatorname{im}T=T(E)=\{y\in F:\exists x\in E,\ T(x)=y\},
\qquad
\ker T=T^{-1}(\{0_F\})=\{x\in E:T(x)=0_F\}.
$$

Thus $$\operatorname{im}T$$ is a subspace of $$F$$ and $$\ker T$$ is a subspace of $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Injectivity, surjectivity, and solution sets)</p>

A linear map $$T\colon E\to F$$ is injective if and only if $$\ker T=\{0_E\}$$, and surjective if and only if $$\operatorname{im}T=F$$.

If $$y\in\operatorname{im}T$$ and $$x_0\in E$$ satisfies $$T(x_0)=y$$, then the solution set of $$T(x)=y$$ is

$$
T^{-1}(\{y\})=x_0+\ker T=\{x_0+v:v\in\ker T\}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$T$$ is injective. If $$x\in\ker T$$, then $$T(x)=0_F=T(0_E)$$ and hence $$x=0_E$$. Since $$0_E\in\ker T$$, we get $$\ker T=\{0_E\}$$.

Conversely, suppose $$\ker T=\{0_E\}$$. Take $$x,x'\in E$$ with $$T(x)=T(x')$$. Then

$$
T(x-x')=T(x)-T(x')=0_F \quad\Longrightarrow\quad x-x'\in\ker T.
$$

The hypothesis on the kernel forces $$x-x'=0_E$$, so $$x=x'$$. Therefore $$T$$ is injective.

The image is always a subset of $$F$$. The condition for every element of $$F$$ to lie in the image is

$$
\operatorname{im}T=F
\quad\Longleftrightarrow\quad
(\forall y\in F)(\exists x\in E)\ T(x)=y.
$$

Take $$y\in\operatorname{im}T$$ and choose $$x_0$$ with $$T(x_0)=y$$. For every $$x\in E$$,

$$
\begin{aligned}
x\in T^{-1}(\{y\})
&\Longleftrightarrow T(x)=T(x_0)\\
&\Longleftrightarrow T(x)-T(x_0)=0_F\\
&\Longleftrightarrow T(x-x_0)=0_F\\
&\Longleftrightarrow x-x_0\in\ker T\\
&\Longleftrightarrow x\in x_0+\ker T.
\end{aligned}
$$

If $$y\notin\operatorname{im}T$$, the definition of image gives no solution.

</details>

**Example 2 (Images and kernels of projection and summation)**

For the projection $$\pi_i$$ in Example 1, any $$a\in K$$ is the image of the family whose $$i$$th coordinate is $$a$$ and whose other coordinates are zero. Thus $$\operatorname{im}\pi_i=K$$ and $$\ker\pi_i=\{x\in K^I:x_i=0_K\}$$.

Let $$I\ne\varnothing$$. Write $$K^{(I)}$$ for the space of finitely supported families in $$K$$. The summation map $$s\colon K^{(I)}\to K$$, $$s(x)=\sum_{i\in I}x_i$$, is linear because the sums for two families can be taken over the finite union of their supports. The map $$s$$ is surjective because each $$a\in K$$ is the sum of the family with one coordinate equal to $$a$$ and all others zero. Its kernel consists of the families whose coordinates sum to $$0_K$$.

## 5. The space of linear maps {#hom-and-endomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The vector space of linear maps)</p>

Let $$\operatorname{Hom}_K(E,F)$$ be the set of all linear maps from $$E$$ to $$F$$. The pointwise operations

$$
(T+S)(x)=T(x)+S(x),\qquad
(\lambda T)(x)=\lambda T(x)
$$

give $$\operatorname{Hom}_K(E,F)$$ a vector space structure over $$K$$. Its zero vector is the map sending every $$x\in E$$ to $$0_F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Take $$T,S\in\operatorname{Hom}_K(E,F)$$, $$x,y\in E$$, and $$a,b,\lambda\in K$$. For addition,

$$
\begin{aligned}
(T+S)(ax+by)
&=T(ax+by)+S(ax+by)\\
&=aT(x)+bT(y)+aS(x)+bS(y)\\
&=a\bigl(T(x)+S(x)\bigr)+b\bigl(T(y)+S(y)\bigr)\\
&=a(T+S)(x)+b(T+S)(y).
\end{aligned}
$$

For scalar multiplication,

$$
\begin{aligned}
(\lambda T)(ax+by)
&=\lambda T(ax+by)\\
&=\lambda\bigl(aT(x)+bT(y)\bigr)\\
&=(\lambda a)T(x)+(\lambda b)T(y)\\
&=a\bigl(\lambda T(x)\bigr)+b\bigl(\lambda T(y)\bigr)\\
&=a(\lambda T)(x)+b(\lambda T)(y).
\end{aligned}
$$

The penultimate line uses commutativity $$\lambda a=a\lambda$$ and $$\lambda b=b\lambda$$ in $$K$$. Thus both $$T+S$$ and $$\lambda T$$ are linear.

Let $$O\colon E\to F$$ be the zero map. For every $$a,b,x,y$$, $$O(ax+by)=0_F=aO(x)+bO(y)$$, so $$O\in\operatorname{Hom}_K(E,F)$$. Define $$-T=(-1_K)T$$, which is linear by closure under scalar multiplication. For $$R,S,T\in\operatorname{Hom}_K(E,F)$$ and $$x\in E$$, the addition laws in $$F$$ give

$$
\begin{aligned}
((T+S)+R)(x)&=(T(x)+S(x))+R(x)
=T(x)+(S(x)+R(x))=(T+(S+R))(x),\\
(T+S)(x)&=T(x)+S(x)=S(x)+T(x)=(S+T)(x),\\
(T+O)(x)&=T(x)+0_F=T(x),\\
(T+(-T))(x)&=T(x)-T(x)=0_F=O(x).
\end{aligned}
$$

Since these identities hold at every $$x$$, they give associativity, commutativity, the additive identity $$O$$, and additive inverses $$-T$$.

For $$\lambda,\mu\in K$$, apply the axioms in $$F$$ at each $$x\in E$$.

$$
\begin{aligned}
(\lambda(T+S))(x)&=\lambda\bigl(T(x)+S(x)\bigr)
=\lambda T(x)+\lambda S(x)=(\lambda T+\lambda S)(x),\\
((\lambda+\mu)T)(x)&=(\lambda+\mu)T(x)
=\lambda T(x)+\mu T(x)=(\lambda T+\mu T)(x),\\
((\lambda\mu)T)(x)&=(\lambda\mu)T(x)
=\lambda(\mu T(x))=(\lambda(\mu T))(x),\\
(1_K T)(x)&=1_K T(x)=T(x).
\end{aligned}
$$

These pointwise identities give all four scalar multiplication axioms. Thus $$\operatorname{Hom}_K(E,F)$$ is a vector space over $$K$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The endomorphism ring)</p>

Write $$\operatorname{End}_K(E)=\operatorname{Hom}_K(E,E)$$. Pointwise addition and multiplication $$ST=S\circ T$$ make $$\operatorname{End}_K(E)$$ an **endomorphism ring** with identity $$\operatorname{id}_E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Applying the preceding theorem with $$F=E$$ gives a vector space structure on $$\operatorname{End}_K(E)$$. In particular, pointwise addition makes it an abelian group.

Composing two endomorphisms gives another endomorphism by the composition proposition. Write $$ST=S\circ T$$. For $$R,S,T\in\operatorname{End}_K(E)$$ and $$x\in E$$,

$$
((RS)T)(x)=R(S(T(x)))=(R(ST))(x),\qquad
(\operatorname{id}_E T)(x)=T(x)=(T\operatorname{id}_E)(x).
$$

Therefore $$(RS)T=R(ST)$$ and $$\operatorname{id}_E$$ is a two-sided identity.

Additivity of $$R$$ and the definition of pointwise addition give

$$
\begin{aligned}
(R(S+T))(x)
&=R((S+T)(x))=R(S(x)+T(x))\\
&=R(S(x))+R(T(x))=(RS+RT)(x),\\
((S+T)R)(x)
&=(S+T)(R(x))=S(R(x))+T(R(x))\\
&=(SR+TR)(x).
\end{aligned}
$$

These identities hold at every $$x\in E$$, so $$R(S+T)=RS+RT$$ and $$(S+T)R=SR+TR$$. This verifies the ring axioms.

If $$E=\{0_E\}$$, the only endomorphism sends $$0_E$$ to $$0_E$$. The identity is then the zero map, and the endomorphism ring is the zero ring.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (General linear group)</p>

Let $$E\ne\{0_E\}$$. The **general linear group** of $$E$$, denoted by $$\operatorname{GL}_K(E)$$, is the group of invertible elements of the ring $$\operatorname{End}_K(E)$$. Explicitly,

$$
\operatorname{GL}_K(E)
=\{T\in\operatorname{End}_K(E):\exists S\in\operatorname{End}_K(E),\
S\circ T=T\circ S=\operatorname{id}_E\}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$T\in\operatorname{GL}_K(E)$$. By definition there is an endomorphism $$S$$ with $$ST=TS=\operatorname{id}_E$$. If $$T(x)=T(y)$$, then

$$
x=(S\circ T)(x)=(S\circ T)(y)=y.
$$

Thus $$T$$ is injective. For any $$z\in E$$, take $$x=S(z)$$. Then $$T(x)=(T\circ S)(z)=z$$, so $$T$$ is surjective. As a linear bijection, $$T$$ is an automorphism.

If $$T$$ is an automorphism, then $$T^{-1}$$ is linear and $$TT^{-1}=T^{-1}T=\operatorname{id}_E$$. Taking $$S=T^{-1}$$ in the definition gives $$T\in\operatorname{GL}_K(E)$$.

The composition of two automorphisms $$S,T$$ is an automorphism with $$(ST)^{-1}=T^{-1}S^{-1}$$. Composition is associative, $$\operatorname{id}_E$$ is the identity, and the inverse of an automorphism is an automorphism. Hence this set is a group under composition.

</details>

**Example 3 (Homotheties in the endomorphism ring and linear group)**

For $$E\ne\{0_E\}$$, the map $$\lambda\mapsto h_\lambda$$ from $$K$$ to $$\operatorname{End}_K(E)$$ preserves addition, multiplication, and the identity because

$$
h_{\lambda+\mu}=h_\lambda+h_\mu,\qquad
h_{\lambda\mu}=h_\lambda\circ h_\mu,\qquad
h_{1_K}=\operatorname{id}_E.
$$

It is injective because if $$h_\lambda=h_\mu$$, choosing $$x\ne 0_E$$ gives $$(\lambda-\mu)x=0_E$$ and hence $$\lambda=\mu$$. For $$\lambda\ne 0_K$$, the inverse of $$h_\lambda$$ is $$h_{\lambda^{-1}}$$. Thus the homotheties with nonzero factors form a subgroup of $$\operatorname{GL}_K(E)$$ isomorphic to the multiplicative group $$K^\times$$. When $$E=K$$, every endomorphism $$T$$ has the form $$T(x)=xT(1_K)$$, so $$\operatorname{End}_K(K)\cong K$$ and $$\operatorname{GL}_K(K)\cong K^\times$$.

## 6. Specifying a linear map on a basis {#maps-on-bases}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Specifying a linear map on a basis)</p>

Let $$E$$ have basis $$\mathcal B=(e_1,\ldots,e_n)$$, and let $$F$$ be a vector space over the same field $$K$$. Given arbitrary vectors $$f_1,\ldots,f_n\in F$$, there is a unique linear map $$T\colon E\to F$$ with $$T(e_i)=f_i$$ for every $$i$$. It is given by

$$
T\left(\sum_{i=1}^n x_i e_i\right)=\sum_{i=1}^n x_i f_i.
$$

The map $$T$$ is injective exactly when $$(f_i)$$ is independent, surjective exactly when $$(f_i)$$ spans $$F$$, and an isomorphism exactly when $$(f_i)$$ is a basis of $$F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For each $$x\in E$$, the basis $$\mathcal B$$ gives a unique coordinate tuple $$(x_1,\ldots,x_n)\in K^n$$. Define

$$
T(x)=\sum_{i=1}^n x_i f_i,\qquad x=\sum_{i=1}^n x_i e_i.
$$

The coordinates are unique, so the formula specifies one vector in $$F$$. For $$x=e_j$$, coordinate $$j$$ is $$1_K$$ and the other coordinates are $$0_K$$, giving $$T(e_j)=f_j$$.

Take $$x=\sum_i x_i e_i$$, $$y=\sum_i y_i e_i$$, and $$a,b\in K$$. The operations in $$E$$ give $$ax_i+by_i$$ as the $$i$$th coordinate of $$ax+by$$. Substitute this into the definition and distribute in $$F$$.

$$
\begin{aligned}
T(ax+by)
&=T\left(\sum_{i=1}^n (ax_i+by_i)e_i\right)\\
&=\sum_{i=1}^n(ax_i+by_i)f_i\\
&=a\sum_{i=1}^n x_i f_i+b\sum_{i=1}^n y_i f_i\\
&=aT(x)+bT(y).
\end{aligned}
$$

Thus $$T$$ is linear.

Suppose $$S\colon E\to F$$ is also linear and $$S(e_i)=f_i$$ for every $$i$$. For every $$x=\sum_i x_i e_i$$, preservation of linear combinations gives

$$
S(x)=S\left(\sum_{i=1}^n x_i e_i\right)
=\sum_{i=1}^n x_iS(e_i)=\sum_{i=1}^n x_i f_i=T(x).
$$

Since the two maps agree at every $$x\in E$$, we have $$S=T$$.

The equality $$T(x)=0_F$$ holds exactly when $$\sum_i x_i f_i=0_F$$, and $$x=0_E$$ holds exactly when every $$x_i=0_K$$. Since every tuple of $$n$$ coefficients determines a vector $$x=\sum_i x_i e_i$$, the condition $$\ker T=\{0_E\}$$ is equivalent to every zero relation among the $$f_i$$ having all coefficients zero. This is linear independence of the family $$(f_i)$$.

Every $$T(x)$$ is a combination of the $$f_i$$. Conversely, any combination $$\sum_i c_i f_i$$ is the image of $$\sum_i c_i e_i$$. Thus $$\operatorname{im}T=\operatorname{span}_K\{f_1,\ldots,f_n\}$$, and $$T$$ is surjective exactly when $$(f_i)$$ spans $$F$$. The map $$T$$ is an isomorphism exactly when it is both injective and surjective, which is equivalent to $$(f_i)$$ being a basis of $$F$$. For $$n=0$$ the sums are empty and the criteria apply to the empty family.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Finite-dimensional spaces of equal dimension)</p>

Two finite-dimensional vector spaces over the same field $$K$$ are isomorphic exactly when they have equal dimension. In particular, each $$n$$-dimensional vector space over $$K$$ is isomorphic to $$K^n$$ after a basis is chosen.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$T\colon E\to F$$ is an isomorphism. Choose a basis $$(e_1,\ldots,e_n)$$ of $$E$$. By the theorem on specifying a map on a basis, injectivity of $$T$$ makes $$(T(e_i))_{i=1}^n$$ independent, and surjectivity makes it span $$F$$. This is therefore a basis of $$F$$ with $$n$$ elements, giving $$\dim_K(F)=n=\dim_K(E)$$.

Suppose $$\dim_K(E)=\dim_K(F)=n$$. Choose bases $$(e_1,\ldots,e_n)$$ of $$E$$ and $$(f_1,\ldots,f_n)$$ of $$F$$. There is a unique linear map $$T\colon E\to F$$ satisfying $$T(e_i)=f_i$$ for every $$i$$. Since $$(f_i)$$ is a basis of $$F$$, the criterion in the preceding theorem makes $$T$$ an isomorphism.

Take $$F=K^n$$ and let $$(f_i)$$ be its standard basis. The resulting map takes $$x=\sum_{i=1}^n x_i e_i$$ to $$(x_1,\ldots,x_n)$$. This is the isomorphism $$E\cong K^n$$ associated with the chosen basis. For $$n=0$$ both spaces contain only their zero vectors, and the unique map between them is an isomorphism.

</details>

## 7. Rank and nullity {#linear-maps-and-rank}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Rank–nullity theorem)</p>

Let $$T\colon E\to F$$ be linear with $$E$$ finite-dimensional. The **rank** of $$T$$ is $$\operatorname{rank}T=\dim_K(\operatorname{im}T)$$. Both its kernel and image are finite-dimensional. The **nullity** of $$T$$ is $$\dim_K(\ker T)$$. Then

$$
\dim_K(E)=\dim_K(\ker T)+\operatorname{rank}T.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$n=\dim_K(E)$$. The kernel is finite-dimensional because it is a subspace of $$E$$. Choose a basis $$(u_1,\ldots,u_r)$$ of $$\ker T$$. By the basis extension theorem, there are vectors $$w_1,\ldots,w_s$$ such that $$(u_1,\ldots,u_r,w_1,\ldots,w_s)$$ is a basis of $$E$$. Hence $$r+s=n$$.

Take $$y\in\operatorname{im}T$$. Choose $$x\in E$$ with $$T(x)=y$$ and write $$x=\sum_i a_i u_i+\sum_j b_j w_j$$ in the extended basis. Since each $$u_i\in\ker T$$, each $$T(u_i)=0_F$$. Therefore

$$
\begin{aligned}
y=T(x)
&=T\left(\sum_{i=1}^r a_i u_i+\sum_{j=1}^s b_j w_j\right)\\
&=\sum_{i=1}^r a_i T(u_i)+\sum_{j=1}^s b_j T(w_j)\\
&=\sum_{j=1}^s b_j T(w_j).
\end{aligned}
$$

Every $$T(w_j)$$ belongs to the image, and the displayed expression applies to every vector in the image. Thus this family spans the image.

Suppose $$b_1,\ldots,b_s\in K$$ satisfy $$\sum_j b_jT(w_j)=0_F$$. Linearity gives

$$
T\left(\sum_{j=1}^s b_jw_j\right)=\sum_{j=1}^s b_jT(w_j)=0_F.
$$

Thus $$\sum_j b_jw_j\in\ker T$$. Since $$(u_i)$$ spans the kernel, there exist $$c_1,\ldots,c_r\in K$$ with $$\sum_j b_jw_j=\sum_i c_i u_i$$. Rearranging gives

$$
\sum_{i=1}^r(-c_i)u_i+\sum_{j=1}^s b_jw_j=0_E.
$$

The family $$(u_1,\ldots,u_r,w_1,\ldots,w_s)$$ is independent, so every coefficient in this relation vanishes, in particular $$b_j=0_K$$ for every $$j$$. Thus $$(T(w_j))_{j=1}^s$$ is a basis of the image.

The bases give

$$
\dim_K(\ker T)=r,\qquad \operatorname{rank}T=s,\qquad \dim_K(E)=r+s.
$$

Substituting into $$n=r+s$$ gives the rank–nullity formula. When either basis family is empty, the corresponding sums are zero and the argument still applies.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Injectivity and surjectivity in equal dimensions)</p>

If $$\dim_K(E)=\dim_K(F)=n<\infty$$, then for a linear map $$T\colon E\to F$$,

$$
\ker T=\{0_E\}\quad\Longleftrightarrow\quad
\operatorname{rank}T=n
\quad\Longleftrightarrow\quad\operatorname{im}T=F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$\dim_K(E)=n$$, rank–nullity gives

$$
\operatorname{rank}T=n-\dim_K(\ker T).
$$

Thus $$\operatorname{rank}T=n$$ holds exactly when $$\dim_K(\ker T)=0$$. A vector space has dimension zero exactly when its basis is empty, in which case the space contains only its zero vector. Therefore $$\dim_K(\ker T)=0$$ is equivalent to $$\ker T=\{0_E\}$$.

We have $$\operatorname{rank}T=\dim_K(\operatorname{im}T)$$, with $$\operatorname{im}T$$ a subspace of $$F$$. If $$\operatorname{rank}T=n=\dim_K(F)$$, the subspace dimension theorem gives $$\operatorname{im}T=F$$. Conversely, if $$\operatorname{im}T=F$$, then $$\operatorname{rank}T=\dim_K(F)=n$$.

The condition $$\ker T=\{0_E\}$$ is equivalent to injectivity, and $$\operatorname{im}T=F$$ is equivalent to surjectivity. For spaces of the same finite dimension, these properties are equivalent and either one makes $$T$$ an isomorphism.

</details>

**Example 4 (Computing rank and a basis of the kernel)**

Let $$T\colon\mathbb R^3\to\mathbb R^2$$ be given by $$T(a,b,c)=(a+b,b+c)$$. The condition $$T(a,b,c)=0$$ gives $$a=-b$$ and $$c=-b$$. Setting $$b=t$$, we obtain

$$
\ker T=\{t(-1,1,-1):t\in\mathbb R\}.
$$

The kernel has dimension $$1$$, so the rank is $$3-1=2$$. We can also check this directly using $$T(1,0,0)=(1,0)$$ and $$T(0,0,1)=(0,1)$$. These vectors are a basis of the codomain, so $$T$$ is surjective.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Dimension formula for the sum of two subspaces)</p>

If $$U,V$$ are finite-dimensional subspaces of a space $$E$$, then $$U+V$$ is finite-dimensional and

$$
\dim_K(U+V)=\dim_K(U)+\dim_K(V)-\dim_K(U\cap V).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Define $$s\colon U\times V\to E$$ by $$s(u,v)=u+v$$. For $$u_1,u_2\in U$$, $$v_1,v_2\in V$$, and $$a,b\in K$$, the coordinatewise operations on $$U\times V$$ give

$$
\begin{aligned}
s\bigl(a(u_1,v_1)+b(u_2,v_2)\bigr)
&=(au_1+bu_2)+(av_1+bv_2)\\
&=a(u_1+v_1)+b(u_2+v_2)\\
&=a\,s(u_1,v_1)+b\,s(u_2,v_2).
\end{aligned}
$$

Thus $$s$$ is linear. By definition, $$\operatorname{im}s=\{u+v:u\in U,\ v\in V\}=U+V$$.

The condition $$s(u,v)=0_E$$ is equivalent to $$v=-u$$. If $$u\in U$$ and $$-u=v\in V$$, then $$u\in U\cap V$$. Conversely, each $$x\in U\cap V$$ gives a pair $$(x,-x)\in U\times V$$ with sum zero. Hence

$$
\ker s=\{(x,-x):x\in U\cap V\}.
$$

The map $$x\mapsto(x,-x)$$ from $$U\cap V$$ to $$\ker s$$ is linear because both coordinate maps $x\mapsto x$ and $x\mapsto -x$ are linear. It is injective because the first coordinate is $$x$$, and surjective by the kernel formula. It is therefore an isomorphism, so $$\dim_K(\ker s)=\dim_K(U\cap V)$$.

The product $$U\times V$$ is finite-dimensional and its dimension is the sum of the two dimensions. By rank–nullity, the image $$U+V$$ is finite-dimensional and

$$
\begin{aligned}
\dim_K(U)+\dim_K(V)
&=\dim_K(U\times V)\\
&=\dim_K(\ker s)+\dim_K(\operatorname{im}s)\\
&=\dim_K(U\cap V)+\dim_K(U+V).
\end{aligned}
$$

Rearranging gives the required formula.

</details>

**Example 5 (The sum of two planes sharing a line)**

In $$\mathbb R^3$$, put $$U=\{(a,b,0):a,b\in\mathbb R\}$$ and $$V=\{(a,0,c):a,c\in\mathbb R\}$$. Each space has dimension $$2$$. Their intersection $$U\cap V=\{(a,0,0):a\in\mathbb R\}$$ has dimension $$1$$. Hence $$\dim_{\mathbb R}(U+V)=2+2-1=3$$ and $$U+V=\mathbb R^3$$.

## 8. Dimension of the space of linear maps {#hom-dimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Dimension of the space of linear maps)</p>

Let $$\operatorname{Hom}_K(E,F)$$ be the set of linear maps $$E\to F$$, with pointwise addition and scalar multiplication. If $$\dim_K(E)=n$$ and $$\dim_K(F)=m$$, then

$$
\dim_K(\operatorname{Hom}_K(E,F))=mn.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$E=\{0_E\}$$, a linear map must send $$0_E$$ to $$0_F$$. If $$F=\{0_F\}$$, every vector of $$E$$ must map to $$0_F$$. In either case, $$\operatorname{Hom}_K(E,F)$$ contains only the zero map, so its dimension is $$0=mn$$.

Suppose $$m,n>0$$. Choose bases $$(e_1,\ldots,e_n)$$ of $$E$$ and $$(f_1,\ldots,f_m)$$ of $$F$$. For every pair $$(i,j)$$ with $$1\le i\le m$$ and $$1\le j\le n$$, the theorem on specifying a map on a basis gives a unique linear map $$T_{ij}$$ satisfying

$$
T_{ij}(e_k)=
\begin{cases}
f_i,& k=j,\\
0_F,& k\ne j.
\end{cases}
$$

Take $$T\in\operatorname{Hom}_K(E,F)$$. For each $$j$$, write $$T(e_j)=\sum_{i=1}^m a_{ij}f_i$$ in the basis of $$F$$. Set $$S=\sum_{j=1}^n\sum_{i=1}^m a_{ij}T_{ij}$$. When evaluating $$S(e_k)$$, only the terms with $$j=k$$ can contribute, so

$$
\begin{aligned}
S(e_k)
&=\sum_{j=1}^n\sum_{i=1}^m a_{ij}T_{ij}(e_k)\\
&=\sum_{i=1}^m a_{ik} f_i\\
&=T(e_k).
\end{aligned}
$$

Since the linear maps $$S$$ and $$T$$ agree on every basis vector of $$E$$, we have $$S=T$$. Thus the family $$(T_{ij})$$ spans the entire space.

Suppose $$\sum_{j=1}^n\sum_{i=1}^m b_{ij}T_{ij}$$ is the zero map. Evaluating it at $$e_k$$ for each $$k$$ gives

$$
0_F=\sum_{j=1}^n\sum_{i=1}^m b_{ij}T_{ij}(e_k)
=\sum_{i=1}^m b_{ik}f_i.
$$

Independence of $$(f_1,\ldots,f_m)$$ implies $$b_{ik}=0_K$$ for every $$i$$. This holds for each $$k$$, so all coefficients $$b_{ij}$$ vanish. Thus $$(T_{ij})$$ is a basis with exactly $$mn$$ elements, one for each of the $$m$$ choices of $$i$$ and the $$n$$ choices of $$j$$.

</details>

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
