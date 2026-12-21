---
title: "Group Structure"
slug: group-structure
topics: [algebra]
order: 50
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

A binary operation tells us how to combine two elements of a set. Associativity lets us combine several factors, an identity leaves the result unchanged, and an inverse lets us undo a step. These properties give rise to groups. We then use them to recognize subgroups and to study the image and kernel of a map that preserves the operation.

## 1. Binary operations and monoids {#binary-operations-and-monoids}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Internal binary operation)</p>

Let $$M$$ be a set. An **internal binary operation** on $$M$$ is a function

$$
\star\colon M\times M\longrightarrow M,\qquad (x,y)\longmapsto x\star y.
$$

If the operation is specified by a graph $$\Gamma_\star\subseteq (M\times M)\times M$$, that graph defines an internal binary operation exactly when

$$
\forall (x,y)\in M\times M,\quad \exists!z\in M,\quad ((x,y),z)\in\Gamma_\star.
$$

Each ordered pair has exactly one result, and that result belongs to $$M$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Associativity, commutativity, and identity)</p>

Let $$\star\colon M\times M\to M$$. **Associativity** and **commutativity** are defined, respectively, by

$$
\begin{aligned}
\forall x,y,z\in M,\qquad (x\star y)\star z&=x\star(y\star z),\\
\forall x,y\in M,\qquad x\star y&=y\star x.
\end{aligned}
$$

An element $$e\in M$$ is an **identity** if and only if it is both a left and a right identity.

$$
\forall x\in M,\quad (e\star x=x)\land(x\star e=x).
$$

If both $$e$$ and $$e'$$ are identities, then $$e\star e'=e'$$ by the left identity property of $$e$$ and $$e\star e'=e$$ by the right identity property of $$e'$$. Thus the identity is unique if it exists.

</div>

**Example 1 (Parentheses and the order of operands)**

Subtraction on $$\mathbb Z$$ is internal because $$x-y\in\mathbb Z$$ for all integers $$x,y$$. However, $$(8-3)-2=3$$ while $$8-(3-2)=7$$, so subtraction is not associative. Function composition is associative because either parenthesization sends $$x$$ to $$h(g(f(x)))$$. Composition can fail commutativity. For example, with $$f(x)=x+1$$ and $$g(x)=2x$$ on $$\mathbb Z$$, we have $$(f\circ g)(x)=2x+1$$ and $$(g\circ f)(x)=2x+2$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Monoid and commutative monoid)</p>

Let $$\star\colon M\times M\to M$$. The pair $$(M,\star)$$ is a **monoid** if and only if

$$
\begin{gathered}
\forall x,y,z\in M,\quad (x\star y)\star z=x\star(y\star z),\\
\exists e\in M,\ \forall x\in M,\quad e\star x=x\star e=x.
\end{gathered}
$$

The existence of $$e$$ implies $$M\ne\varnothing$$. The monoid $$(M,\star)$$ is **commutative** if $$\forall x,y\in M,\ x\star y=y\star x$$.

</div>

**Remark 1 (Product and sum notation)**

In multiplicative notation, we often write $$xy$$ for $$x\star y$$ and use $$e$$ for the identity. Associativity lets us write $$xyz$$ for both $$(xy)z$$ and $$x(yz)$$ with the factors in their original order. For a commutative operation written additively, we use $$x+y$$ and $$0$$ for the identity.

**Example 2 (Monoids of natural numbers and subsets)**

The pair $$(\mathbb N,+)$$ is a commutative monoid with identity $$0$$. The pair $$(\mathbb N_{>0},\cdot)$$ is a commutative monoid with identity $$1$$ because the product of two positive integers is positive. Union and intersection each make $$\mathcal P(\Omega)$$ a commutative monoid. Their identities are $$\varnothing$$ and $$\Omega$$, respectively.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Left and right cancellation)</p>

Fix $$a\in M$$. Define $$L_a,R_a\colon M\to M$$ by $$L_a(x)=a\star x$$ and $$R_a(x)=x\star a$$.

- The element $$a$$ is **left-cancellative** if and only if $$L_a$$ is injective, meaning $$\forall x,y\in M,\ a\star x=a\star y\Rightarrow x=y$$.
- The element $$a$$ is **right-cancellative** if and only if $$R_a$$ is injective, meaning $$\forall x,y\in M,\ x\star a=y\star a\Rightarrow x=y$$.

</div>

**Example 3 (An operation where cancellation fails)**

In $$(\mathbb N,+)$$, the equality $$a+x=a+y$$ gives $$x=y$$. In $$(\mathcal P(\Omega),\cup)$$ with $$\Omega\ne\varnothing$$, we have $$\Omega\cup\varnothing=\Omega\cup\Omega$$ even though $$\varnothing\ne\Omega$$. Thus $$\Omega$$ is not cancellative under union.

## 2. Inverses and group structure {#inverses-and-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Left inverses, right inverses, and invertible elements)</p>

Let $$(M,\cdot)$$ be a monoid with identity $$e$$ and fix $$x\in M$$.

- An element $$u\in M$$ is a **left inverse** of $$x$$ if and only if $$ux=e$$.
- An element $$v\in M$$ is a **right inverse** of $$x$$ if and only if $$xv=e$$.
- The element $$x$$ is **invertible** if and only if $$\exists y\in M,\ (yx=e)\land(xy=e)$$. Such a $$y$$ is a two-sided inverse of $$x$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Left and right inverses agree)</p>

If $$x$$ has a left inverse $$u$$ and a right inverse $$v$$, then $$u=v$$. Their common value is the unique inverse of $$x$$, denoted $$x^{-1}$$. Every invertible element is cancellative on both sides.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

By the identity law and associativity,

$$
u=ue=u(xv)=(ux)v=ev=v.
$$

Every left inverse equals the right inverse $$v$$, and every right inverse equals the left inverse $$u$$. Hence the inverse is unique. If $$xa=xb$$, multiplying on the left by $$x^{-1}$$ gives

$$
a=(x^{-1}x)a=x^{-1}(xa)=x^{-1}(xb)=(x^{-1}x)b=b.
$$

From $$ax=bx$$, multiplication on the right by $$x^{-1}$$ gives $$a(xx^{-1})=b(xx^{-1})$$, hence $$a=b$$.

</details>

**Example 4 (An inverse can exist on just one side)**

Consider the monoid of functions $$\mathbb N\to\mathbb N$$ under composition. Set $$s(n)=n+1$$, and define $$p(0)=0$$ and $$p(n+1)=n$$ for every $$n\in\mathbb N$$. Then $$p\circ s=\operatorname{id}_{\mathbb N}$$, while $$(s\circ p)(0)=1$$. Since $$s$$ misses $$0$$, every map of the form $$s\circ q$$ misses $$0$$ as well. Thus $$s$$ has a left inverse $$p$$ and has no right inverse.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Group and abelian group)</p>

Let $$\cdot\colon G\times G\to G$$ be an internal operation. The pair $$(G,\cdot)$$ is a **group** if and only if the operation is associative,

$$
\forall x,y,z\in G,\quad (xy)z=x(yz),
$$

and there exists an element $$e\in G$$ satisfying both of the following conditions.

$$
\begin{gathered}
\forall x\in G,\quad ex=xe=x,\\
\forall x\in G,\ \exists y\in G,\quad xy=yx=e.
\end{gathered}
$$

The same element $$e$$ appears in the identity and inverse conditions. The group $$(G,\cdot)$$ is **abelian** if $$\forall x,y\in G,\ xy=yx$$. In additive notation, the inverse of $$x$$ is written $$-x$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Inverses of products and equations in a group)</p>

In a group $$G$$,

$$
e^{-1}=e,\qquad (x^{-1})^{-1}=x,\qquad (xy)^{-1}=y^{-1}x^{-1}.
$$

For $$a,b\in G$$, the equation $$ax=b$$ has the unique solution $$a^{-1}b$$, and the equation $$ya=b$$ has the unique solution $$ba^{-1}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$ee=e$$, we have $$e^{-1}=e$$. The identities $$x^{-1}x=xx^{-1}=e$$ show that $$x$$ is the inverse of $$x^{-1}$$. For the product, check both sides.

$$
\begin{aligned}
(xy)(y^{-1}x^{-1})&=x(yy^{-1})x^{-1}=e,\\
(y^{-1}x^{-1})(xy)&=y^{-1}(x^{-1}x)y=e.
\end{aligned}
$$

Uniqueness of the inverse gives the stated formula. From $$ax=b$$, multiply on the left by $$a^{-1}$$ to get $$x=a^{-1}b$$. Substitution gives $$a(a^{-1}b)=b$$. For $$ya=b$$, multiply on the right by $$a^{-1}$$ and substitute back to obtain $$y=ba^{-1}$$.

</details>

**Example 5 (Additive and multiplicative groups)**

In $$(\mathbb Z,+)$$, the identity is $$0$$ and the inverse of $$n$$ is $$-n$$. In $$(\mathbb Q\setminus\{0\},\cdot)$$, the identity is $$1$$ and the inverse of $$q$$ is $$1/q$$, still a nonzero rational. Both operations are commutative. In $$(\mathbb N,+)$$, the element $$1$$ has no additive inverse in $$\mathbb N$$, so this monoid is not a group.

**Example 6 (A noncommutative permutation group)**

The bijections $$X\to X$$ form a group $$\operatorname{Sym}(X)$$ under composition. Bijections are closed under composition, composition is associative, the identity map is neutral, and the inverse of each bijection is another bijection of $$X$$.

Take $$X=\{1,2,3\}$$, let $$\sigma$$ swap $$1$$ and $$2$$, and let $$\tau$$ swap $$2$$ and $$3$$. Applying the right-hand function first gives $$(\sigma\circ\tau)(1)=2$$ and $$(\tau\circ\sigma)(1)=3$$. The composites differ, so this group is not abelian.

**Example 7 (The group of subsets under symmetric difference)**

For $$A,B\subseteq\Omega$$, put $$A\triangle B=(A\setminus B)\cup(B\setminus A)$$. This operation is closed on $$\mathcal P(\Omega)$$ and commutative. Since $$A\triangle\varnothing=A$$ and $$A\triangle A=\varnothing$$, the identity is $$\varnothing$$ and every subset is its own inverse.

To prove associativity, fix $$x\in\Omega$$ and let $$\mathbf 1_A(x)$$ equal $$1$$ if $$x\in A$$ and $$0$$ otherwise. The condition $$x\in A\triangle B$$ is equivalent to $$\mathbf 1_A(x)+\mathbf 1_B(x)$$ being odd. Thus $$x\in (A\triangle B)\triangle C$$ exactly when $$\mathbf 1_A(x)+\mathbf 1_B(x)+\mathbf 1_C(x)$$ is odd. The same condition gives membership in $$A\triangle(B\triangle C)$$. The two sides have the same elements, so symmetric difference is associative and makes $$\mathcal P(\Omega)$$ an abelian group.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Groups of functions under pointwise multiplication)</p>

Let $$G$$ be a group and $$I$$ a set. The functions $$G^I=\{f\mid f\colon I\to G\}$$ form a group under $$(fg)(i)=f(i)g(i)$$. The identity is the constant function $$i\mapsto e_G$$, and the inverse of $$f$$ in this group is the function $$i\mapsto(f(i))^{-1}$$. If $$G$$ is abelian, so is $$G^I$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Closure holds because each $$f(i)g(i)$$ belongs to $$G$$. Associativity follows from $$(f(i)g(i))h(i)=f(i)(g(i)h(i))$$. At every index, the constant function with value $$e_G$$ leaves the product unchanged, and both products with the pointwise inverse give that constant function. If multiplication in $$G$$ commutes, then $$f(i)g(i)=g(i)f(i)$$ for all $$i$$, giving commutativity of $$G^I$$.

</details>

## 3. Group homomorphisms and isomorphisms {#group-homomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Operation-preserving map and group homomorphism)</p>

Let $$\star\colon M\times M\to M$$ and $$\diamond\colon M'\times M'\to M'$$ be binary operations. A function $$f\colon M\to M'$$ **preserves the operation** if and only if

$$
\forall x,y\in M,\qquad f(x\star y)=f(x)\diamond f(y).
$$

When the source and target are groups, an operation-preserving function is a **group homomorphism**. In multiplicative notation, the condition is $$f(xy)=f(x)f(y)$$, with the products on the two sides taken in their respective groups.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (A group homomorphism preserves the identity and inverses)</p>

If $$f\colon G\to H$$ is a group homomorphism, then

$$
f(e_G)=e_H,\qquad f(x^{-1})=f(x)^{-1}\quad(x\in G).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

From $$e_Ge_G=e_G$$ and preservation of multiplication, we get $$f(e_G)f(e_G)=f(e_G)$$. The right-hand side also equals $$f(e_G)e_H$$, so canceling $$f(e_G)$$ gives $$f(e_G)=e_H$$. Applying $$f$$ to $$xx^{-1}=e_G$$ and $$x^{-1}x=e_G$$ gives

$$
f(x)f(x^{-1})=e_H,\qquad f(x^{-1})f(x)=e_H.
$$

Thus $$f(x^{-1})$$ is the inverse of $$f(x)$$ in $$H$$.

</details>

**Remark 2 (Homomorphisms between monoids)**

For general monoids, preservation of the operation alone does not force preservation of the identity. For instance, the constant function $$f(n)=0$$ on $$(\mathbb N,\cdot)$$ satisfies $$f(mn)=f(m)f(n)$$, but $$f(1)=0\ne1$$. Under the identity-preserving convention, a monoid homomorphism must satisfy both conditions.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Isomorphisms, endomorphisms, and automorphisms)</p>

Let $$G,H$$ be groups written multiplicatively. A map $$f\colon G\to H$$ is a **group isomorphism** if and only if $$f$$ is bijective and both of the following identities hold.

$$
\begin{gathered}
\forall x,y\in G,\quad f(xy)=f(x)f(y),\\
\forall u,v\in H,\quad f^{-1}(uv)=f^{-1}(u)f^{-1}(v).
\end{gathered}
$$

We write $$G\cong H$$ when there exists an isomorphism $$f\colon G\to H$$. A map $$f\colon G\to G$$ is an **endomorphism** if it preserves the group operation and an **automorphism** if it is an isomorphism.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Bijective homomorphisms and composition)</p>

A bijective homomorphism is an isomorphism. Composing two homomorphisms gives a homomorphism, and composing two isomorphisms gives an isomorphism.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$f\colon G\to H$$ be a bijective homomorphism. For $$u,v\in H$$, put $$x=f^{-1}(u)$$ and $$y=f^{-1}(v)$$. Then $$f(xy)=f(x)f(y)=uv$$, so

$$
f^{-1}(uv)=xy=f^{-1}(u)f^{-1}(v).
$$

Hence the inverse of $$f$$ is a homomorphism. If $$f\colon G\to H$$ and $$g\colon H\to K$$ are homomorphisms, then

$$
(g\circ f)(xy)=g(f(x)f(y))=g(f(x))g(f(y)).
$$

This is the homomorphism condition for $$g\circ f$$. If $$f$$ and $$g$$ are bijective, their composite is bijective and therefore an isomorphism.

</details>

**Example 8 (Evaluating a function at an index)**

For a fixed $$i\in I$$, the evaluation map $$\operatorname{ev}_i\colon G^I\to G$$ given by $$\operatorname{ev}_i(f)=f(i)$$ is a homomorphism because

$$
\operatorname{ev}_i(fg)=(fg)(i)=f(i)g(i)=\operatorname{ev}_i(f)\operatorname{ev}_i(g).
$$

It is surjective because the constant function with value $$a$$ maps to $$a$$ for each $$a\in G$$.

**Example 9 (An isomorphism between additive and multiplicative groups)**

Consider $$f\colon(\mathbb R,+)\to(\mathbb R_{>0},\cdot)$$ given by $$f(x)=\exp(x)$$. The equality $$\exp(x+y)=\exp(x)\exp(y)$$ gives preservation of the operation. The exponential is bijective onto $$\mathbb R_{>0}$$, with inverse $$\log$$. Hence $$f$$ is an isomorphism. It sends $$0$$ to $$1$$ and $$-x$$ to $$1/\exp(x)$$.

## 4. Subgroups {#subgroups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Subgroup and induced operation)</p>

Let $$(G,\cdot)$$ be a group and $$K\subseteq G$$. The operation on $$G$$ induces an operation on $$K$$ precisely when

$$
\forall x,y\in K,\quad xy\in K.
$$

The induced operation is $$\cdot_K\colon K\times K\to K$$, with $$x\cdot_K y=x\cdot y$$ for all $$x,y\in K$$. We write $$K\le G$$ if $$K$$ is closed under the operation of $$G$$ and $$(K,\cdot_K)$$ is a group.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Two subgroup tests)</p>

Let $$K\subseteq G$$. The following conditions are equivalent.

1. $$K$$ is a subgroup of $$G$$.
2. We have $$e_G\in K$$, $$xy\in K$$ for all $$x,y\in K$$, and $$x^{-1}\in K$$ for every $$x\in K$$.
3. The set $$K$$ is nonempty and $$xy^{-1}\in K$$ for all $$x,y\in K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**From (1) to (2).** Let $$e_K$$ be the identity of $$K$$. In $$G$$, the equality $$e_Ke_K=e_K=e_Ke_G$$ gives $$e_K=e_G$$ by cancellation. If $$x\in K$$, its inverse in $$K$$ multiplies with $$x$$ on either side to give $$e_K=e_G$$, hence it is also the inverse of $$x$$ in $$G$$. Closure under multiplication follows from the definition of a subgroup.

**From (2) to (1) and (3).** The operation on $$K$$ inherits associativity from $$G$$. The conditions in (2) provide an internal operation, an identity, and inverses, so $$K$$ is a group. They also give $$xy^{-1}\in K$$ because $$y^{-1}\in K$$. The identity makes $$K$$ nonempty.

**From (3) to (2).** Choose $$t\in K$$. Condition (3) gives $$tt^{-1}=e_G\in K$$. For each $$y\in K$$, use $$e_Gy^{-1}=y^{-1}$$ to obtain $$y^{-1}\in K$$. Finally, for $$x,y\in K$$, apply (3) to $$x$$ and $$y^{-1}$$ to obtain $$x(y^{-1})^{-1}=xy\in K$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Intersection of subgroups)</p>

The intersection of a family of subgroups of $$G$$ is a subgroup of $$G$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The identity belongs to every subgroup and hence to the intersection. If $$x,y$$ lie in the intersection, then $$xy^{-1}$$ lies in each subgroup and therefore in the intersection. Apply test (3). For an empty family, the intersection relative to $$G$$ is $$G$$.

</details>

**Example 10 (Additive and multiplicative subgroups)**

In $$(\mathbb Z,+)$$, the set $$m\mathbb Z=\{mk\mid k\in\mathbb Z\}$$ is a subgroup for every $$m\in\mathbb N$$. It contains $$0$$ and is closed under subtraction because $$mk-m\ell=m(k-\ell)$$. This is the additive form of the test $$xy^{-1}\in K$$. The union $$2\mathbb Z\cup 3\mathbb Z$$, however, contains $$2$$ and $$3$$ but misses $$2+3=5$$, so it is not a subgroup.

In $$(\mathbb R\setminus\{0\},\cdot)$$, the set $$\mathbb R_{>0}$$ contains $$1$$, and the ratio $$x/y$$ of two positive numbers is positive. Therefore $$\mathbb R_{>0}$$ is a multiplicative subgroup.

## 5. Images, preimages, and kernels {#images-and-kernels}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Images and preimages of subgroups)</p>

Let $$f\colon G\to H$$ be a group homomorphism. If $$A\le G$$ then $$f(A)\le H$$. If $$B\le H$$ then $$f^{-1}(B)\le G$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$e_G\in A$$ and $$f(e_G)=e_H$$, the image $$f(A)$$ is nonempty. If $$u,v\in f(A)$$, take $$x,y\in A$$ with $$u=f(x)$$ and $$v=f(y)$$. Then

$$
uv^{-1}=f(x)f(y)^{-1}=f(xy^{-1})\in f(A),
$$

since $$xy^{-1}\in A$$. The subgroup test gives $$f(A)\le H$$.

For the preimage, we have $$e_G\in f^{-1}(B)$$ because $$e_H\in B$$. If $$x,y\in f^{-1}(B)$$, then $$f(x),f(y)\in B$$, so $$f(xy^{-1})=f(x)f(y)^{-1}\in B$$. Thus $$xy^{-1}\in f^{-1}(B)$$, which proves $$f^{-1}(B)\le G$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Image and kernel of a homomorphism)</p>

Let $$f\colon G\to H$$ be a group homomorphism. Its **image** is the set of values of $$f$$ in $$H$$, and its **kernel** is the preimage of the singleton $$\{e_H\}$$.

$$
\begin{aligned}
\operatorname{Im}(f)&=f(G)=\{y\in H\mid \exists x\in G,\ f(x)=y\},\\
\ker f&=f^{-1}(\{e_H\})=\{x\in G\mid f(x)=e_H\}.
\end{aligned}
$$

By the theorem on images and preimages, $$\operatorname{Im}(f)\le H$$ and $$\ker f\le G$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The kernel and injectivity)</p>

For every group homomorphism $$f\colon G\to H$$ and all $$x,y\in G$$,

$$
f(x)=f(y)\quad\Longleftrightarrow\quad y^{-1}x\in\ker f.
$$

Consequently, $$f$$ is injective if and only if $$\ker f=\{e_G\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

We have $$f(y^{-1}x)=f(y)^{-1}f(x)$$. This product equals $$e_H$$ exactly when $$f(x)=f(y)$$, as seen by multiplying on the left by $$f(y)$$. This proves the equivalence.

If $$f$$ is injective and $$x\in\ker f$$, then $$f(x)=e_H=f(e_G)$$, so $$x=e_G$$. Conversely, if $$\ker f=\{e_G\}$$ and $$f(x)=f(y)$$, then $$y^{-1}x=e_G$$, so $$x=y$$.

</details>

**Example 11 (Image and kernel of a coordinate projection)**

On $$\mathbb Z\times\mathbb Z$$, use coordinatewise addition. Consider $$p\colon\mathbb Z\times\mathbb Z\to\mathbb Z$$ with $$p(m,n)=m$$. This is a homomorphism because $$p((m,n)+(m',n'))=m+m'=p(m,n)+p(m',n')$$. We have

$$
\operatorname{Im}(p)=\mathbb Z,\qquad \ker p=\{0\}\times\mathbb Z.
$$

Every $$m$$ is the image of $$(m,0)$$, so $$p$$ is surjective. Its kernel contains $$(0,1)$$ as well as the identity, so $$p$$ is not injective. Two pairs have the same image exactly when their difference has first coordinate zero.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter II, § II.4 *Lois de composition. Structure de groupe*, pp. 62–69. ISBN 978-2-04-016450-8. [Edition details](https://www.abebooks.com/9782040164508/Cours-mathematiques-tome-1-Alg%C3%A8bre-2040164502/plp)
