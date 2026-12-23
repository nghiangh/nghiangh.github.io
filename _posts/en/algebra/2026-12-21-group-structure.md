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

## 1. Introduction {#introduction}

From school arithmetic, we know that adding or multiplying natural numbers gives another natural number. Each operation is therefore closed on $$\mathbb N$$. Each also has an identity. Adding $$0$$ or multiplying by $$1$$ leaves the other operand unchanged. These familiar properties motivate an abstract structure that can describe more complicated sets of objects. Groups are one such structure. Their axioms retain closure and an identity and also require associativity and inverses, allowing us to deduce general properties from the axioms.

## 2. Binary operations and monoids {#binary-operations-and-monoids}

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

## 3. Inverses and group structure {#inverses-and-groups}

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

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Groups of functions under pointwise multiplication)</p>

Let $$G$$ be a group and $$I$$ a set. The functions $$G^I=\{f\mid f\colon I\to G\}$$ form a group under $$(fg)(i)=f(i)g(i)$$. The identity is the constant function $$i\mapsto e_G$$, and the inverse of $$f$$ in this group is the function $$i\mapsto(f(i))^{-1}$$. If $$G$$ is abelian, so is $$G^I$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Closure holds because each $$f(i)g(i)$$ belongs to $$G$$. Associativity follows from $$(f(i)g(i))h(i)=f(i)(g(i)h(i))$$. At every index, the constant function with value $$e_G$$ leaves the product unchanged, and both products with the pointwise inverse give that constant function. If multiplication in $$G$$ commutes, then $$f(i)g(i)=g(i)f(i)$$ for all $$i$$, giving commutativity of $$G^I$$.

</details>

## 4. Group homomorphisms and isomorphisms {#group-homomorphisms}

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

**Example 5 (Evaluating a function at an index)**

For a fixed $$i\in I$$, the evaluation map $$\operatorname{ev}_i\colon G^I\to G$$ given by $$\operatorname{ev}_i(f)=f(i)$$ is a homomorphism because

$$
\operatorname{ev}_i(fg)=(fg)(i)=f(i)g(i)=\operatorname{ev}_i(f)\operatorname{ev}_i(g).
$$

It is surjective because the constant function with value $$a$$ maps to $$a$$ for each $$a\in G$$.

## 5. Subgroups {#subgroups}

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

## 6. Images, preimages, and kernels {#images-and-kernels}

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

## 7. Generated subgroups, direct products, and direct sums {#generated-subgroups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Subgroup generated by a set)</p>

Let $$A\subseteq G$$. The **subgroup generated by** $$A$$ is the intersection of all subgroups of $$G$$ containing $$A$$.

$$
\langle A\rangle=\bigcap_{\substack{H\le G\\ A\subseteq H}}H.
$$

The set $$A$$ **generates** $$G$$ if $$\langle A\rangle=G$$. A group is **finitely generated** if it has a finite generating set, and is **cyclic** if $$\exists g\in G,\ G=\langle\{g\}\rangle=:\langle g\rangle$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Finite products describe the generated subgroup)</p>

Writing $$A^{-1}=\{a^{-1}\mid a\in A\}$$, we have

$$
\langle A\rangle
=\{a_1\cdots a_r\mid r\in\mathbb Z_{\ge 0},\ a_i\in A\cup A^{-1}\text{ for }1\le i\le r\}.
$$

The empty product at $$r=0$$ equals $$e_G$$. In particular, $$\langle\varnothing\rangle=\{e_G\}$$ and $$\langle g\rangle=\{g^k\mid k\in\mathbb Z\}$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$W$$ be the set of products on the right. We have $$e_G\in W$$ and $$A\subseteq W$$. Concatenating the lists of factors gives closure under multiplication. The inverse of $$a_1\cdots a_r$$ is $$a_r^{-1}\cdots a_1^{-1}$$, whose factors still belong to $$A\cup A^{-1}$$. Thus $$W\le G$$. Every subgroup containing $$A$$ contains $$A^{-1}$$ and all such products. Hence $$W=\langle A\rangle$$. If $$A=\{g\}$$, each product reduces to an integer power of $$g$$, and every integer power occurs.

</details>
**Remark 3 (Using a generating set)**

If $$A\subseteq B$$ then $$\langle A\rangle\subseteq\langle B\rangle$$. A family $$(a_i)_{i\in I}$$ generates the same subgroup as its set of values $$\{a_i\mid i\in I\}$$. If two homomorphisms agree on a generating set of $$G$$, they agree on $$G$$ because they preserve products and inverses. For the same reason, any homomorphism $$f\colon G\to L$$ satisfies $$f(\langle A\rangle)=\langle f(A)\rangle$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Direct product)</p>

Let $$(G_i)_{i\in I}$$ be a nonempty family of groups with identities $$e_i$$. The **direct product** $$P=\prod_{i\in I}G_i$$ has coordinatewise multiplication, identity, and inversion.

$$
(x_i)_{i\in I}(y_i)_{i\in I}=(x_i y_i)_{i\in I},
\qquad e_P=(e_i)_{i\in I},
\qquad (x_i)_{i\in I}^{-1}=(x_i^{-1})_{i\in I}.
$$

Associativity and the identity and inverse laws can all be checked coordinatewise.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Universal property of the direct product)</p>

The projections $$p_i\colon P\to G_i$$, $$p_i((x_j)_{j\in I})=x_i$$, are surjective homomorphisms. For every group $$L$$, the map below is a bijection.

$$
\operatorname{Hom}(L,P)\longrightarrow
\prod_{i\in I}\operatorname{Hom}(L,G_i),
\qquad f\longmapsto(p_i\circ f)_{i\in I}.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

The projection preserves products by definition and attains all values in $$G_i$$ by leaving the other coordinates at their identities. Its kernel consists of tuples with coordinate $$e_i$$ at $$i$$. Given homomorphisms $$f_i\colon L\to G_i$$, set $$f(u)=(f_i(u))_{i\in I}$$. Then $$f(uv)=(f_i(u)f_i(v))_{i\in I}=f(u)f(v)$$ and $$p_i\circ f=f_i$$. These equations determine every coordinate, so $$f$$ is unique.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Direct sum of abelian groups)</p>

For a family of abelian groups $$(G_i,+)_{i\in I}$$, the **support** of $$x=(x_i)_{i\in I}$$ is $$\operatorname{supp}(x)=\{i\in I\mid x_i\ne 0_i\}$$. The **direct sum** is the subgroup

$$
D=\bigoplus_{i\in I}G_i=\left\{x\in\prod_{i\in I}G_i\mid \operatorname{supp}(x)\text{ is finite}\right\}.
$$

Write $$j_i\colon G_i\to D$$ for the injective homomorphism that places its input in coordinate $$i$$ and puts zero in all other coordinates.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Universal property of the direct sum)</p>

The group $$D$$ is generated by $$\bigcup_{i\in I}j_i(G_i)$$. For every abelian group $$L$$, the map below is an abelian group isomorphism, with homomorphisms added pointwise.

$$
\operatorname{Hom}(D,L)\longrightarrow
\prod_{i\in I}\operatorname{Hom}(G_i,L),\qquad
f\longmapsto(f\circ j_i)_{i\in I}.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$\operatorname{supp}(x-y)\subseteq\operatorname{supp}(x)\cup\operatorname{supp}(y)$$, the set $$D$$ contains $$0$$ and is closed under subtraction. Every $$x\in D$$ has the finite expression

$$
x=\sum_{i\in\operatorname{supp}(x)}j_i(x_i).
$$

Given homomorphisms $$f_i\colon G_i\to L$$, set $$f(x)=\sum_{i\in\operatorname{supp}(x)}f_i(x_i)$$. To compute $$f(x+y)$$, sum over the union of the two supports, since each $$f_i(0_i)=0_L$$. Additivity of each $$f_i$$ and commutativity in $$L$$ give $$f(x+y)=f(x)+f(y)$$. We have $$f\circ j_i=f_i$$, and the finite expression for $$x$$ forces the stated value of $$f$$. Taking the family of restrictions preserves addition since $$(f+g)\circ j_i=f\circ j_i+g\circ j_i$$.

</details>
**Remark 4 (Finite direct sums)**

When $$I$$ is finite and the groups $$G_i$$ are abelian, every tuple has finite support. Thus $$\bigoplus_{i\in I}G_i=\prod_{i\in I}G_i$$ with the same operation.

## 8. Orders of elements and cyclic groups {#element-orders}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Order of an element)</p>

For $$g\in G$$, consider the homomorphism $$\theta_g\colon(\mathbb Z,+)\to G$$, $$\theta_g(k)=g^k$$. The element $$g$$ has **finite order** if $$\exists n\ge1,\ g^n=e_G$$. Its order is the least positive integer with this property. Otherwise $$g$$ has **infinite order**, written $$\operatorname{ord}(g)=\infty$$.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The kernel of the power map and order)</p>

If $$\operatorname{ord}(g)=n<\infty$$, then $$\ker\theta_g=n\mathbb Z$$ and $$\langle g\rangle=\{e_G,g,\ldots,g^{n-1}\}$$ has exactly $$n$$ elements. If $$\operatorname{ord}(g)=\infty$$, then $$\ker\theta_g=\{0\}$$ and $$\theta_g$$ is an isomorphism from $$\mathbb Z$$ onto $$\langle g\rangle$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

In the finite case, write $$k=qn+r$$ with $$0\le r<n$$. Then $$g^k=(g^n)^qg^r=g^r$$. By minimality of $$n$$, we have $$g^r=e_G$$ only if $$r=0$$. Hence $$g^k=e_G$$ exactly when $$n\mid k$$. Likewise $$g^i=g^j$$ exactly when $$n\mid(i-j)$$, so the powers with exponents from $$0$$ through $$n-1$$ are distinct. In the infinite case, $$g^k=e_G$$ with $$k<0$$ would give $$g^{-k}=e_G$$, a contradiction. The kernel is therefore $$\{0\}$$ and $$\theta_g$$ is injective. Its image is always $$\langle g\rangle$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Orders of powers, products, and homomorphic images)</p>

Let $$g,u,v\in G$$ and let $$f\colon G\to L$$ be a homomorphism.

1. If $$\operatorname{ord}(g)=n<\infty$$, then $$\operatorname{ord}(g^k)=n/\gcd(n,k)$$ for every $$k\in\mathbb Z$$. If $$g$$ has infinite order, then so does $$g^k$$ for $$k\ne0$$.
2. If $$uv=vu$$ and $$u,v$$ have coprime finite orders $$m,n$$, then $$\operatorname{ord}(uv)=mn$$.
3. If $$g$$ has finite order, then $$\operatorname{ord}(f(g))\mid\operatorname{ord}(g)$$. If $$f$$ is injective, then $$\operatorname{ord}(f(g))=\operatorname{ord}(g)$$, including infinite order.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

**(1)** Put $$d=\gcd(n,k)$$, $$n=dn_0$$, and $$k=dk_0$$. For $$r\ge1$$,

$$
(g^k)^r=e_G\ \Longleftrightarrow\ n\mid kr
\ \Longleftrightarrow\ n_0\mid k_0r
\ \Longleftrightarrow\ n_0\mid r.
$$

The last step uses $$\gcd(n_0,k_0)=1$$. The least positive $$r$$ is $$n_0$$. If $$g$$ has infinite order and $$k\ne0$$, then $$kr$$ is nonzero for every $$r>0$$, so $$(g^k)^r\ne e_G$$.

**(2)** Since $$uv=vu$$, we have $$(uv)^r=u^rv^r$$ for $$r\ge1$$. In particular, $$(uv)^{mn}=e_G$$. If $$(uv)^r=e_G$$, raising this equality to the power $$n$$ gives $$u^{rn}=e_G$$, so $$m\mid rn$$. Since $$\gcd(m,n)=1$$, this implies $$m\mid r$$. Raising to the power $$m$$ similarly gives $$n\mid r$$. Thus $$mn\mid r$$ and the order is $$mn$$.

**(3)** Since $$f(g)^r=f(g^r)$$, if $$g^n=e_G$$ then $$f(g)^n=e_L$$. If $$f$$ is injective, $$f(g)^r=e_L$$ also implies $$g^r=e_G$$, so the two elements have the same set of exponents yielding the identity.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Generators and subgroups of groups generated by one element)</p>

Let $$G=\langle g\rangle$$. If $$g$$ has infinite order, the generators of $$G$$ are $$g,g^{-1}$$, and its subgroups are $$\langle g^d\rangle$$ for a unique $$d\in\mathbb Z_{\ge0}$$. If $$g$$ has finite order $$n$$, then

$$
\begin{gathered}
\langle g^k\rangle=G\ \Longleftrightarrow\ \gcd(k,n)=1,\\
\{H\mid H\le G\}=\{\langle g^d\rangle\mid d\ge1,\ d\mid n\},
\qquad \lvert\langle g^d\rangle\rvert=n/d.
\end{gathered}
$$

Thus $$G$$ has exactly $$\varphi(n)=\lvert\{0\le k<n\mid \gcd(k,n)=1\}\rvert$$ generators and exactly one subgroup of each order dividing $$n$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$H\le G$$ and take the preimage $$M=\theta_g^{-1}(H)\le\mathbb Z$$. If $$M=\{0\}$$, set $$d=0$$. Otherwise $$M$$ contains a positive integer. Let $$d$$ be its least positive member. For each $$k\in M$$, division $$k=qd+r$$ with $$0\le r<d$$ gives $$r=k-qd\in M$$, so $$r=0$$. Every multiple of $$d$$ belongs to $$M$$, hence $$M=d\mathbb Z$$ for a unique $$d$$.

Since $$\theta_g$$ maps onto $$G$$, we get $$H=\theta_g(M)=\langle g^d\rangle$$. In the infinite case, injectivity of $$\theta_g$$ gives distinct subgroups for distinct $$d$$, and $$k\mathbb Z=\mathbb Z$$ exactly when $$k=\pm1$$. In the finite case, $$n\mathbb Z=\ker\theta_g\subseteq M$$, so $$d\ge1$$ and $$d\mid n$$. Conversely, for each $$d\mid n$$, the preimage of $$\langle g^d\rangle$$ is precisely $$d\mathbb Z$$ because $$g^k=g^{dj}$$ implies $$n\mid(k-dj)$$, hence $$d\mid k$$. The order formula for powers gives $$\operatorname{ord}(g^d)=n/d$$ and $$\operatorname{ord}(g^k)=n$$ exactly when $$\gcd(k,n)=1$$.

</details>
## 9. Cosets and index {#cosets-and-index}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Left cosets, right cosets, and index)</p>

Let $$H\le G$$ and $$x\in G$$. The **left coset** is $$xH$$, and the **right coset** is $$Hx$$.

$$
xH=\{xh\mid h\in H\},\qquad Hx=\{hx\mid h\in H\}.
$$

Write $$G/H=\{xH\mid x\in G\}$$ for the left coset set and $$H\backslash G=\{Hx\mid x\in G\}$$ for the right coset set. The **index** is $$[G:H]=\lvert G/H\rvert$$.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Coset partitions)</p>

The following conditions define equivalence relations on $$G$$. Each coset has the same cardinality as $$H$$. The two coset sets have equal cardinality via the bijection $$xH\mapsto Hx^{-1}$$.

$$
xH=yH\ \Longleftrightarrow\ x^{-1}y\in H,\qquad
Hx=Hy\ \Longleftrightarrow\ yx^{-1}\in H.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

For left cosets, $$x^{-1}y\in H$$ exactly when $$y=xh$$ for some $$h\in H$$. Then $$yH=xhH=xH$$ because left multiplication by $$h$$ permutes the elements of $$H$$. Conversely, use $$y\in yH$$. Likewise, $$yx^{-1}\in H$$ exactly when $$y=hx$$, which gives $$Hy=Hhx=Hx$$. Equality of cosets is an equivalence relation. Multiplication by $$x$$ on the appropriate side is a bijection from $$H$$ onto its coset. Inverting every element in $$xH$$ gives $$Hx^{-1}$$. Inverting again gives $$xH$$, proving bijectivity.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Multiplicativity of index)</p>

If $$K\le H\le G$$, then $$G/K$$ and $$(G/H)\times(H/K)$$ have equal cardinality. In particular, $$[G:K]$$ is finite exactly when both $$[G:H]$$ and $$[H:K]$$ are finite, in which case

$$
[G:K]=[G:H]\,[H:K].
$$

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Choose a set $$R$$ of representatives of the left cosets of $$H$$ in $$G$$, and a set $$S$$ of representatives of the left cosets of $$K$$ in $$H$$. Consider $$R\times S\to G/K$$, $$(r,s)\mapsto rsK$$. For $$x\in G$$, choose $$r\in R$$ with $$xH=rH$$. Then $$r^{-1}x\in H$$, so some $$s\in S$$ satisfies $$r^{-1}xK=sK$$. Thus $$xK=rsK$$, proving surjectivity. If $$rsK=r's'K$$, these cosets lie in $$rH$$ and $$r'H$$ respectively, so $$rH=r'H$$ and then $$r=r'$$. Cancelling $$r$$ on the left gives $$sK=s'K$$ and hence $$s=s'$$. The map is bijective.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Lagrange's theorem)</p>

Let $$G$$ be finite and $$H\le G$$. Then $$\lvert G\rvert=[G:H]\lvert H\rvert$$. For every $$g\in G$$, we have $$\operatorname{ord}(g)\mid\lvert G\rvert$$ and $$g^{\lvert G\rvert}=e_G$$. If $$\lvert G\rvert$$ is prime, every element other than $$e_G$$ generates $$G$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$K=\{e_G\}$$ in the index formula to obtain $$[G:K]=\lvert G\rvert$$ and $$[H:K]=\lvert H\rvert$$. Apply the result to $$H=\langle g\rangle$$ and use $$\lvert\langle g\rangle\rvert=\operatorname{ord}(g)$$ for the two conclusions about $$g$$. When $$\lvert G\rvert=p$$ is prime and $$g\ne e_G$$, the order of $$g$$ is greater than $$1$$ and divides $$p$$. Thus $$\lvert\langle g\rangle\rvert=p$$ and $$\langle g\rangle=G$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Sizes of the image and kernel)</p>

If $$G$$ is finite and $$f\colon G\to L$$ is a homomorphism, then $$\lvert G\rvert=\lvert\ker f\rvert\,\lvert\operatorname{Im}(f)\rvert$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$N=\ker f$$. If $$y=f(x)$$, then $$f^{-1}(\{y\})=xN$$ because $$f(z)=f(x)$$ exactly when $$x^{-1}z\in N$$. Thus the left cosets of $$N$$ correspond bijectively to the elements of $$\operatorname{Im}(f)$$. Apply Lagrange's formula to $$N$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Exponent of a finite group)</p>

The **exponent** of a finite group $$G$$ is $$m=\operatorname{lcm}\{\operatorname{ord}(x)\mid x\in G\}$$. Since $$x^k=e_G$$ exactly when $$\operatorname{ord}(x)\mid k$$, we also have

$$
m=\min\{k\ge1\mid \forall x\in G,\ x^k=e_G\}.
$$

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Exponent of a finite abelian group)</p>

If $$G$$ is a finite abelian group with exponent $$m$$, then some $$x\in G$$ has order $$m$$. Moreover, $$m\mid\lvert G\rvert$$, and $$m=\lvert G\rvert$$ exactly when $$G$$ is cyclic.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$m=1$$, take $$x=e_G$$. If $$m>1$$, write $$m=p_1^{a_1}\cdots p_r^{a_r}$$ with distinct primes $$p_i$$. By the definition of least common multiple, for each $$i$$ some $$x_i$$ has order $$p_i^{a_i}b_i$$ with $$p_i\nmid b_i$$. Set $$y_i=x_i^{b_i}$$. The order formula for powers gives $$\operatorname{ord}(y_i)=p_i^{a_i}$$. The elements $$y_i$$ commute and have pairwise coprime orders. Repeated application of the product formula gives an element $$x=y_1\cdots y_r$$ of order $$m$$.

By Lagrange's theorem, every order divides $$\lvert G\rvert$$, so $$m$$ also divides $$\lvert G\rvert$$. If $$m=\lvert G\rvert$$, then $$\langle x\rangle=G$$. Conversely, a generator of a cyclic group has order $$\lvert G\rvert$$, giving $$m=\lvert G\rvert$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (A criterion for finite cyclic groups)</p>

Let $$G$$ be a finite abelian group. If for every positive divisor $$d$$ of $$\lvert G\rvert$$ the set $$\{x\in G\mid x^d=e_G\}$$ has at most $$d$$ elements, then $$G$$ is cyclic.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Take $$d=m$$ equal to the exponent of $$G$$. It is a positive divisor of $$\lvert G\rvert$$, and every $$x\in G$$ satisfies $$x^m=e_G$$. The hypothesis gives $$\lvert G\rvert\le m$$. Since $$m\mid\lvert G\rvert$$, we have $$m=\lvert G\rvert$$, and the preceding proposition shows that $$G$$ is cyclic.

</details>
## 10. Group actions on sets {#group-actions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Left and right group actions)</p>

Let $$G$$ be a group and $$X$$ a set. A **left action** is a map $$G\times X\to X$$, $$(g,x)\mapsto g\cdot x$$, satisfying the following for all $$g,h\in G$$ and $$x\in X$$.

$$
e_G\cdot x=x,\qquad (gh)\cdot x=g\cdot(h\cdot x).
$$

A **right action** is a map $$X\times G\to X$$, $$(x,g)\mapsto x\cdot g$$, satisfying

$$
x\cdot e_G=x,\qquad x\cdot(gh)=(x\cdot g)\cdot h.
$$

</div>
**Remark 5 (Changing the side of an action)**

A right action gives a left action $$g\triangleright x=x\cdot g^{-1}$$. Indeed, $$(gh)\triangleright x=x\cdot(h^{-1}g^{-1})=(x\cdot h^{-1})\cdot g^{-1}=g\triangleright(h\triangleright x)$$, and $$e_G\triangleright x=x$$. Applying inversion again gives the reverse construction.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Actions and homomorphisms into permutation groups)</p>

Write $$\operatorname{Sym}(X)$$ for the group of bijections from $$X$$ onto itself under composition. Left actions of $$G$$ on $$X$$ correspond bijectively to homomorphisms $$\rho\colon G\to\operatorname{Sym}(X)$$ via

$$
\rho(g)(x)=g\cdot x,\qquad
\ker\rho=\{g\in G\mid \forall x\in X,\ g\cdot x=x\}.
$$

The action is **faithful** if $$\ker\rho=\{e_G\}$$, equivalently if $$\rho$$ is injective.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

For each $$g$$, the map $$x\mapsto g\cdot x$$ has inverse $$x\mapsto g^{-1}\cdot x$$ because both composites are the action of $$e_G$$. The action law gives $$\rho(gh)(x)=\rho(g)(\rho(h)(x))$$. Conversely, given a homomorphism $$\rho$$, the formula $$g\cdot x=\rho(g)(x)$$ satisfies both left action laws. The two constructions are inverse to each other. The kernel consists exactly of those $$g$$ with $$\rho(g)=\operatorname{id}_X$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Orbits, transitivity, stabilizers, and fixed points)</p>

Let $$G$$ act on the left on $$X$$. For $$x\in X$$, the **orbit** of $$x$$ is $$Gx$$, and the **stabilizer** of $$x$$ is $$G_x$$.

$$
Gx=\{g\cdot x\mid g\in G\},\qquad G_x=\{g\in G\mid g\cdot x=x\}.
$$

For $$X\ne\varnothing$$, the action is **transitive** if $$\forall x,y\in X,\ \exists g\in G,\ y=g\cdot x$$. For $$g\in G$$, put $$\operatorname{Fix}_X(g)=\{x\in X\mid g\cdot x=x\}$$. A point $$x$$ is **fixed by the whole group** if $$x\in\bigcap_{g\in G}\operatorname{Fix}_X(g)$$.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Orbit partition and stabilizer properties)</p>

The orbits partition $$X$$. For every $$x\in X$$, we have $$G_x\le G$$ and

$$
G_{g\cdot x}=gG_xg^{-1},\qquad
\ker\rho=\bigcap_{x\in X}G_x,\qquad
Gx=\{x\}\ \Longleftrightarrow\ G_x=G.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

The relation $$x\sim y$$ if $$\exists g,\ y=g\cdot x$$ is reflexive by $$e_G$$, symmetric by $$g^{-1}$$, and transitive by group multiplication. Its equivalence classes are precisely the orbits. Each orbit is invariant because if $$y=h\cdot x$$ then $$g\cdot y=(gh)\cdot x$$ is still in the orbit of $$x$$. The action is transitive exactly when it has a single orbit.

We have $$e_G\in G_x$$. If $$a,b\in G_x$$, then $$b^{-1}\cdot x=x$$ and $$(ab^{-1})\cdot x=a\cdot x=x$$, so $$G_x$$ is a subgroup. The condition $$h\cdot(g\cdot x)=g\cdot x$$ is equivalent to $$(g^{-1}hg)\cdot x=x$$, giving the conjugation formula. An element belongs to $$\ker\rho$$ exactly when it stabilizes every point. Finally, $$Gx=\{x\}$$ exactly when every $$g\in G$$ stabilizes $$x$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Conjugacy classes, centralizers, center, and normalizers)</p>

The formula $$g\cdot x=gxg^{-1}$$ defines the **conjugation** action of $$G$$ on itself. Its orbits are the **conjugacy classes** $$\operatorname{Cl}_G(x)$$ and its stabilizers are the **centralizers** $$C_G(x)$$. The **center** $$Z(G)$$ is the set of points fixed by the whole action.

$$
\begin{aligned}
\operatorname{Cl}_G(x)&=\{gxg^{-1}\mid g\in G\},\\
C_G(x)&=\{g\in G\mid gx=xg\},\\
Z(G)&=\{x\in G\mid \forall g\in G,\ gx=xg\}
=\bigcap_{x\in G}C_G(x).
\end{aligned}
$$

Conjugation also acts on the set of subgroups of $$G$$ by $$g\cdot H=gHg^{-1}$$. The **normalizer** of $$H$$ in $$G$$ is the stabilizer

$$
N_G(H)=\{g\in G\mid gHg^{-1}=H\},\qquad H\le N_G(H)\le G.
$$

</div>

The action law follows from $$(gh)x(gh)^{-1}=g(hxh^{-1})g^{-1}$$. Fixing $$x$$ is equivalent to $$gx=xg$$. Conjugation by $$g$$ preserves products and has inverse conjugation by $$g^{-1}$$, so it maps subgroups to subgroups. The composition identity holds on subgroups as well. The center is abelian because any two of its elements commute, and $$Z(G)=G$$ exactly when $$G$$ is abelian. Since $$hHh^{-1}=H$$ for all $$h\in H$$, we have $$H\le N_G(H)$$.

**Example 6 (Actions on ordered tuples and on functions)**

If $$G$$ acts on $$X$$, the formula $$g\cdot(x_1,\ldots,x_r)=(g\cdot x_1,\ldots,g\cdot x_r)$$ defines an action on $$X^r$$. Since each $$g$$ acts by a bijection, pairwise distinct coordinates remain pairwise distinct. For $$\lvert X\rvert\ge r\ge1$$, the action is **$$r$$-transitive** if the action on ordered tuples of $$r$$ distinct elements is transitive.

For a set of values $$Y$$, the group $$G$$ also acts on the function set $$Y^X$$ by $$(g\cdot f)(x)=f(g^{-1}\cdot x)$$. Indeed, $$\bigl(g\cdot(h\cdot f)\bigr)(x)=f(h^{-1}g^{-1}\cdot x)=\bigl((gh)\cdot f\bigr)(x)$$. If $$f$$ is a coloring of the points of $$X$$, this formula moves the color at $$x$$ to the point $$g\cdot x$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Orbit–stabilizer theorem)</p>

Let $$G$$ act on $$X$$ and let $$x\in X$$. The map $$gG_x\mapsto g\cdot x$$ is a bijection from the left coset set $$G/G_x$$ onto $$Gx$$. The preimage of $$y=g\cdot x$$ under $$G\to X$$, $$h\mapsto h\cdot x$$, is the left coset $$gG_x$$. Thus

$$
\lvert Gx\rvert=[G:G_x],\qquad
\lvert Gx\rvert=\frac{\lvert G\rvert}{\lvert G_x\rvert}\quad (G\text{ finite}).
$$

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since acting by $$g^{-1}$$ gives a bijection,

$$
h\cdot x=g\cdot x
\ \Longleftrightarrow\ (g^{-1}h)\cdot x=x
\ \Longleftrightarrow\ g^{-1}h\in G_x
\ \Longleftrightarrow\ hG_x=gG_x.
$$

This proves well-definedness on cosets, injectivity, and the preimage claim. Every point in the orbit has the form $$g\cdot x$$, so the map is surjective. The finite group formula follows from Lagrange's theorem.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (The class equation and the center of finite prime-power groups)</p>

If $$X$$ is finite and $$R$$ contains one representative of each orbit, then

$$
\lvert X\rvert=\sum_{x\in R}[G:G_x].
$$

For conjugation of a finite group $$G$$ on itself, take $$R_0$$ to contain one representative of each class having more than one element. Then

$$
\lvert G\rvert=\lvert Z(G)\rvert+\sum_{x\in R_0}[G:C_G(x)].
$$

If $$\lvert G\rvert=p^a$$ with $$p$$ prime and $$a\ge1$$, then $$p\mid\lvert Z(G)\rvert$$. In particular, the center has at least $$p$$ elements.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Sum the orbit cardinalities in the partition and apply the orbit–stabilizer theorem. For conjugation, singleton orbits correspond precisely to $$Z(G)$$, and $$G_x=C_G(x)$$. If $$\lvert G\rvert=p^a$$, each index in the second sum is a divisor of $$p^a$$ greater than $$1$$ and is therefore divisible by $$p$$. Thus $$\lvert Z(G)\rvert\equiv0\pmod p$$. Since $$e_G\in Z(G)$$, we have $$\lvert Z(G)\rvert\ge p$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Burnside's lemma)</p>

If $$G$$ and $$X$$ are finite, write $$X/G$$ for the set of orbits. Then

$$
\lvert X/G\rvert=\frac{1}{\lvert G\rvert}\sum_{g\in G}\lvert\operatorname{Fix}_X(g)\rvert.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Count the set $$F=\{(g,x)\in G\times X\mid g\cdot x=x\}$$ by its two coordinates.

$$
\lvert F\rvert=\sum_{g\in G}\lvert\operatorname{Fix}_X(g)\rvert
=\sum_{x\in X}\lvert G_x\rvert.
$$

By the orbit–stabilizer theorem, all points $$x$$ in the same orbit $$O$$ satisfy $$\lvert G_x\rvert=\lvert G\rvert/\lvert O\rvert$$. Each orbit contributes exactly $$\lvert G\rvert$$ to the sum on the right. Thus $$\lvert F\rvert=\lvert G\rvert\lvert X/G\rvert$$, giving the formula.

</details>
## 11. Normal subgroups and quotient groups {#normal-subgroups-and-quotients}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Normal subgroups and simple groups)</p>

Let $$N\le G$$. We say that $$N$$ is **normal** in $$G$$, written $$N\trianglelefteq G$$, if it is invariant under conjugation by every element of $$G$$. The group $$G$$ is **simple** if $$G\ne\{e_G\}$$ and each of its normal subgroups is either $$\{e_G\}$$ or $$G$$.

$$
\begin{aligned}
N\trianglelefteq G
&\ \Longleftrightarrow\ \forall g\in G,\ gNg^{-1}=N\\
&\ \Longleftrightarrow\ \forall g\in G,\ gN=Ng\\
&\ \Longleftrightarrow\ N_G(N)=G.
\end{aligned}
$$

</div>

Multiplying $$gNg^{-1}=N$$ on the right by $$g$$ gives $$gN=Ng$$. Multiplying by $$g^{-1}$$ reverses the step. If only $$gNg^{-1}\subseteq N$$ is known for all $$g$$, apply the condition to $$g^{-1}$$ and conjugate by $$g$$ to get the reverse inclusion.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Intersections, images, preimages, and products of normal subgroups)</p>

The intersection of a family of normal subgroups of $$G$$ is normal in $$G$$. If $$f\colon G\to L$$ is a homomorphism, then

$$
B\trianglelefteq L\ \Longrightarrow\ f^{-1}(B)\trianglelefteq G,
\qquad
N\trianglelefteq G\ \Longrightarrow\ f(N)\trianglelefteq \operatorname{Im}(f).
$$

If $$N_i\trianglelefteq G_i$$ for each $$i\in I$$, then $$\prod_{i\in I}N_i\trianglelefteq\prod_{i\in I}G_i$$. In particular, $$\ker f\trianglelefteq G$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

The intersection is a subgroup. Each conjugation map is a bijection carrying every subgroup in the family onto itself, so it does the same for their intersection. For $$x\in f^{-1}(B)$$ and $$g\in G$$, we have $$f(gxg^{-1})=f(g)f(x)f(g)^{-1}\in B$$, proving normality of the preimage. For $$f(n)\in f(N)$$ and $$f(g)\in\operatorname{Im}(f)$$, we have $$f(g)f(n)f(g)^{-1}=f(gng^{-1})\in f(N)$$. This proves normality of the image in $$\operatorname{Im}(f)$$. In a direct product, coordinatewise conjugation preserves the $$N_i$$. Finally, set $$B=\{e_L\}$$ for the kernel claim.

</details>
**Example 7 (Recognizing normal subgroups as kernels)**

In the multiplicative group $$\operatorname{GL}_n(\mathbb R)$$ of invertible matrices, $$\det(AB)=\det(A)\det(B)$$. Thus the group of determinant-one matrices, written $$\operatorname{SL}_n(\mathbb R)$$, is normal as the kernel of the determinant homomorphism.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Construction of the quotient group)</p>

Let $$N\trianglelefteq G$$. The coset set $$G/N$$ has a unique group structure making the projection $$\pi_N\colon G\to G/N$$, $$x\mapsto xN$$, a homomorphism. This is the **quotient group** of $$G$$ by $$N$$.

$$
(xN)(yN)=(xy)N,\qquad e_{G/N}=N,\qquad (xN)^{-1}=x^{-1}N,
\qquad \ker\pi_N=N.
$$

The projection $$\pi_N$$ is surjective. If $$G$$ is abelian, so is $$G/N$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Independence of representatives.** If $$x'N=xN$$ and $$y'N=yN$$, write $$x'=xn_1$$ and $$y'=yn_2$$ with $$n_1,n_2\in N$$. Then

$$
x'y'=xn_1yn_2=xy(y^{-1}n_1y)n_2.
$$

Since $$N$$ is normal, $$y^{-1}n_1y\in N$$. Thus $$x'y'\in xyN$$ and $$x'y'N=xyN$$. The product formula gives an internal binary operation on $$G/N$$.

**Group axioms.** The two parenthesizations of the product of $$xN,yN,zN$$ give $$((xy)z)N$$ and $$(x(yz))N$$, which agree by associativity in $$G$$. The coset $$e_GN=N$$ is a two-sided identity. Multiplying $$xN$$ by $$x^{-1}N$$ in either order gives $$N$$.

**Projection and uniqueness.** Each coset has a representative, so $$\pi_N$$ is surjective. The product formula makes it a homomorphism, and $$xN=N$$ exactly when $$x\in N$$. Any operation making $$\pi_N$$ a homomorphism must satisfy $$(xN)(yN)=\pi_N(xy)$$. If $$xy=yx$$ for all $$x,y\in G$$, the formula also gives commutativity of coset multiplication.

</details>
**Remark 6 (When is coset multiplication well-defined?)**

If $$H\le G$$ and the formula $$(xH)(yH)=(xy)H$$ is independent of representatives, then for $$h\in H$$ we have $$(hH)(yH)=(e_GH)(yH)$$, hence $$hyH=yH$$. Equivalently, $$y^{-1}hy\in H$$ for all $$h,y$$. This forces $$H\trianglelefteq G$$, making normality both necessary and sufficient for multiplication of representatives.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Universal property of the quotient)</p>

Let $$N\trianglelefteq G$$ and let $$f\colon G\to L$$ be a homomorphism. There is a unique homomorphism $$\bar f\colon G/N\to L$$ with $$f=\bar f\circ\pi_N$$ if and only if $$N\subseteq\ker f$$. In that case $$\bar f(xN)=f(x)$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$f=\bar f\circ\pi_N$$, then for $$n\in N$$ we have $$f(n)=\bar f(N)=e_L$$. Conversely, assume $$N\subseteq\ker f$$. If $$xN=yN$$, then $$x^{-1}y\in N$$, so $$f(x)^{-1}f(y)=e_L$$. Thus $$\bar f(xN)=f(x)$$ is well-defined. Moreover,

$$
\bar f((xN)(yN))=f(xy)=f(x)f(y)=\bar f(xN)\bar f(yN).
$$

The formula gives $$f=\bar f\circ\pi_N$$. Surjectivity of $$\pi_N$$ makes $$\bar f$$ unique.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (First isomorphism theorem)</p>

For every homomorphism $$f\colon G\to L$$, the map below is a group isomorphism.

$$
G/\ker f\ \longrightarrow\ \operatorname{Im}(f),\qquad x\ker f\longmapsto f(x).
$$

If $$j\colon\operatorname{Im}(f)\hookrightarrow L$$ is the inclusion, then $$f=j\circ\bar f\circ\pi_{\ker f}$$.

</div>
<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$N=\ker f$$ and apply the universal property with $$\operatorname{Im}(f)$$ as the codomain of $$f$$. The induced homomorphism $$\bar f$$ is surjective because every element of the image has the form $$f(x)$$. If $$\bar f(xN)=e_L$$, then $$f(x)=e_L$$, so $$x\in N$$ and $$xN=N$$. The kernel of $$\bar f$$ is trivial, so $$\bar f$$ is injective.

</details>
**Example 8 (The quotient by the center and inner automorphisms)**

For any group $$G$$, put $$c_g(x)=gxg^{-1}$$. Each $$c_g$$ is an automorphism and $$c_{gh}=c_g\circ c_h$$. The image of the homomorphism $$G\to\operatorname{Aut}(G)$$, $$g\mapsto c_g$$, is the group of **inner automorphisms** $$\operatorname{Inn}(G)$$. We have $$c_g=\operatorname{id}_G$$ exactly when $$gx=xg$$ for every $$x\in G$$. Its kernel is $$Z(G)$$, so $$G/Z(G)\cong\operatorname{Inn}(G)$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter II, § II.4 *Lois de composition. Structure de groupe*, pp. 62–69. Chapter V, §§ V.1–V.3, pp. 153–167, and §§ V.6–V.7, pp. 184–201. ISBN 978-2-04-016450-8.
