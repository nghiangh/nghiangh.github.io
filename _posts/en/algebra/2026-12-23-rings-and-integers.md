---
title: "Ring Structure"
slug: rings-and-integers
topics: [algebra]
order: 70
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

A [group]({{ '/writing/algebra/group-structure/' | relative_url }}) is defined by axioms for one binary operation. To extend this structure to two operations, we introduce axioms for a second operation and specify how it interacts with the first. The resulting structure is a ring. Rings provide a common framework for objects that arise in mathematics, science, and engineering. Examples include integer residue classes modulo an integer and polynomials with rational coefficients, both of which we will study in later articles.

## 2. Ring structure {#ring-structure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Unital ring and commutative ring)</p>

Let $$A$$ carry two internal operations $$+,\cdot\colon A\times A\to A$$. The triple $$(A,+,\cdot)$$ is a **unital ring** if and only if all three conditions below hold.

1. $$(A,+)$$ is an abelian group. Write $$0_A$$ for the additive identity and $$-a$$ for the additive inverse of $$a$$.
2. Multiplication is associative and has an identity $$1_A$$.

$$
\begin{gathered}
\forall a,b,c\in A,\quad (ab)c=a(bc),\\
\exists 1_A\in A,\ \forall a\in A,\quad 1_A a=a1_A=a.
\end{gathered}
$$

3. Multiplication distributes over addition on both sides.

$$
\forall a,b,c\in A,\qquad
a(b+c)=ab+ac,\qquad (a+b)c=ac+bc.
$$

The ring is **commutative** if it also satisfies $$\forall a,b\in A,\ ab=ba$$. Following the textbook, **ring** throughout this article means a ring with identity. A ring is **nonzero** if $$0_A\ne1_A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Multiplication by zero and the sign rules)</p>

In every ring $$A$$ and for all $$a,b\in A$$,

$$
\begin{aligned}
a0_A&=0_Aa=0_A,\\
(-a)b&=a(-b)=-(ab),\\
(-a)(-b)&=ab,\qquad (-1_A)a=a(-1_A)=-a .
\end{aligned}
$$

If $$0_A=1_A$$ then $$A=\{0_A\}$$, the **zero ring**.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Distributivity gives $$a0_A=a(0_A+0_A)=a0_A+a0_A$$. Canceling $$a0_A$$ in the additive group gives $$a0_A=0_A$$. Distributivity on the other side gives $$0_Aa=0_A$$.

Since $$ab+(-a)b=(a+(-a))b=0_A$$, we get $$(-a)b=-(ab)$$. Likewise, $$ab+a(-b)=a(b+(-b))=0_A$$ gives $$a(-b)=-(ab)$$. Applying the two sign rules gives $$(-a)(-b)=ab$$. Taking one factor to be $$1_A$$ gives the rule for multiplication by $$-1_A$$. Finally, if $$0_A=1_A$$, then every $$a$$ satisfies $$a=a1_A=a0_A=0_A$$.

</details>

**Remark 1 (Powers in a ring)**

Set $$a^0=1_A$$ and $$a^{n+1}=a^n a$$ for $$n\in\mathbb N$$. Associativity always gives $$a^{m+n}=a^m a^n$$. If $$ab=ba$$, then $$(ab)^n=a^n b^n$$ as well. The commutation assumption allows us to move $$a$$ past the factors $$b$$ in the induction step.

## 3. Cancellation, zero divisors, and units {#zero-divisors-and-units}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Cancellative elements and zero divisors)</p>

Let $$A$$ be a nonzero ring and $$a\in A$$. The element $$a$$ is **left-cancellative** if $$x\mapsto ax$$ is injective and **right-cancellative** if $$x\mapsto xa$$ is injective. The corresponding conditions are

$$
\forall x\in A,\quad ax=0_A\Rightarrow x=0_A,\qquad
\forall x\in A,\quad xa=0_A\Rightarrow x=0_A.
$$

For example, if $$ax=ay$$ then $$a(x-y)=0_A$$. The first condition gives $$x-y=0_A$$, proving injectivity of left multiplication. The converse follows from $$a0_A=0_A$$. The argument for right multiplication is analogous.

A nonzero element $$a$$ is a **left zero divisor** if $$ab=0_A$$ for some $$b\ne0_A$$ and a **right zero divisor** if $$ba=0_A$$ for some $$b\ne0_A$$. In a commutative ring the two notions coincide.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Integral domain)</p>

An **integral domain** is a nonzero commutative ring satisfying

$$
\forall a,b\in A,\quad ab=0_A\ \Longrightarrow\ (a=0_A)\lor(b=0_A).
$$

Equivalently, multiplication by every nonzero element is cancellative.

</div>

**Example 1 (The integers and a product ring)**

The ring $$\mathbb Z$$ is an integral domain. If $$x,y\ne0$$, each is a positive natural number or its negative. The sign rules give $$xy=\pm(\lvert x\rvert\lvert y\rvert)$$. A product of two positive natural numbers is nonzero, so $$xy\ne0$$.

Coordinatewise addition and multiplication make $$\mathbb Z\times\mathbb Z$$ a commutative ring with identity $$(1,1)$$. The elements $$(1,0)$$ and $$(0,1)$$ are both nonzero, but their product is $$(0,0)$$. Thus the product ring has zero divisors.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Units and the group of units)</p>

An element $$a\in A$$ is a **unit**, or an invertible element for multiplication, if it has a two-sided inverse. Write

$$
A^\times=\{a\in A\mid \exists b\in A,\ ab=ba=1_A\}.
$$

Such a $$b$$ is unique if it exists. Indeed, if $$ab=1_A$$ and $$ca=1_A$$, then $$c=c(ab)=(ca)b=b$$. We write it as $$a^{-1}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The units form a group)</p>

The set $$A^\times$$ is a group under multiplication in $$A$$. Each unit is cancellative on both sides.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The multiplicative identity $$1_A$$ belongs to $$A^\times$$ because $$1_A1_A=1_A$$. If $$a,b\in A^\times$$, then

$$
(ab)(b^{-1}a^{-1})=1_A=(b^{-1}a^{-1})(ab).
$$

Thus $$ab\in A^\times$$. The inverse of $$a$$ is itself invertible, with inverse $$a$$. Associativity is inherited from $$A$$. To cancel $$a$$ in $$ax=ay$$, multiply on the left by $$a^{-1}$$. For $$xa=ya$$, multiply on the right by $$a^{-1}$$.

</details>

**Example 2 (Units in the ring of integers)**

If $$ab=1$$ in $$\mathbb Z$$, the sign rules give $$\lvert a\rvert\lvert b\rvert=1$$. Both factors are positive natural numbers, so each must be $$1$$. Since $$1\cdot1=1$$ and $$(-1)(-1)=1$$, we have $$\mathbb Z^\times=\{-1,1\}$$. The element $$2$$ is cancellative because $$\mathbb Z$$ is an integral domain, but it is not invertible in $$\mathbb Z$$.

## 4. Ring homomorphisms and subrings {#ring-homomorphisms-and-subrings}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Ring homomorphism and isomorphism)</p>

Let $$A,B$$ be rings. A map $$f\colon A\to B$$ is a **ring homomorphism** if and only if it preserves addition, multiplication, and the multiplicative identity.

$$
\begin{gathered}
\forall a,b\in A,\quad f(a+b)=f(a)+f(b),\qquad f(ab)=f(a)f(b),\\
f(1_A)=1_B.
\end{gathered}
$$

A **ring isomorphism** is a bijection $$f\colon A\to B$$ for which both $$f$$ and $$f^{-1}$$ are ring homomorphisms.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Consequences of the homomorphism conditions)</p>

Every ring homomorphism satisfies $$f(0_A)=0_B$$ and $$f(-a)=-f(a)$$ for every $$a\in A$$. If $$a\in A^\times$$, then $$f(a)\in B^\times$$ and $$f(a^{-1})=f(a)^{-1}$$. Every bijective ring homomorphism is an isomorphism.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Preservation of addition gives $$f(0_A)=f(0_A)+f(0_A)$$, hence $$f(0_A)=0_B$$ by cancellation. Applying $$f$$ to $$a+(-a)=0_A$$ gives $$f(a)+f(-a)=0_B$$, so $$f(-a)=-f(a)$$. If $$a$$ is a unit, applying $$f$$ to $$aa^{-1}=a^{-1}a=1_A$$ shows that $$f(a^{-1})$$ is the two-sided inverse of $$f(a)$$.

If $$f$$ is bijective, write $$u=f(a)$$ and $$v=f(b)$$ for $$u,v\in B$$. Then $$f^{-1}(u+v)=a+b$$, $$f^{-1}(uv)=ab$$, and $$f^{-1}(1_B)=1_A$$. Hence $$f^{-1}$$ is also a ring homomorphism.

</details>

**Example 3 (Functions with values in a ring)**

Let $$A$$ be a ring and $$I$$ an index set. On the set $$A^I$$ of functions $$I\to A$$, put $$(f+g)(i)=f(i)+g(i)$$ and $$(fg)(i)=f(i)g(i)$$. The ring axioms hold at each index by the axioms of $$A$$. The constant functions $$i\mapsto0_A$$ and $$i\mapsto1_A$$ are the additive and multiplicative identities. For any fixed $$i\in I$$, the evaluation map $$f\mapsto f(i)$$ preserves both operations and the multiplicative identity, so it is a ring homomorphism.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The unique homomorphism from the integers)</p>

For each ring $$A$$, there is a unique ring homomorphism $$\iota_A\colon\mathbb Z\to A$$. It takes $$n$$ to $$n1_A$$, defined by repeated addition for $$n\ge0$$ and by additive inverses for $$n<0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

A ring homomorphism must send $$1$$ to $$1_A$$. Preservation of addition forces each natural number $$n$$ to map to the sum of $$n$$ copies of $$1_A$$, with the empty sum equal to $$0_A$$. Preservation of additive inverses then forces $$-n$$ to map to the negative of $$n1_A$$. Thus the only possible map is $$n\mapsto n1_A$$.

For $$m,n\ge0$$, concatenating the repeated sums gives $$(m+n)1_A=m1_A+n1_A$$. If both numbers are negative, apply the formula to their negatives and take the additive inverse. If they have opposite signs, express the larger absolute value as the sum of the smaller absolute value and the difference. Canceling the corresponding repeated sums in the additive group of $$A$$ gives the same formula. Thus the map preserves addition on all of $$\mathbb Z$$.

Distributivity expands the repeated sums to give $$(m1_A)(n1_A)=(mn)1_A$$ for $$m,n\ge0$$. The sign rules extend this equality to all integers. Since the map sends $$1$$ to $$1_A$$, it is a ring homomorphism.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Subring and induced operations)</p>

Let $$A$$ be a ring. A subset $$B\subseteq A$$ is a **subring** if it contains $$1_A$$ and the restrictions to $$B$$ of the operations of $$A$$ make $$B$$ a ring. An equivalent test is

$$
1_A\in B,\qquad
\forall x,y\in B,\quad x-y\in B\ \land\ xy\in B.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

A subring is closed under subtraction by its additive group structure and closed under multiplication by definition. Conversely, from $$1_A\in B$$ and closure under subtraction we obtain $$0_A=1_A-1_A\in B$$. Then $$0_A-x$$ gives $$-x\in B$$ for each $$x\in B$$, and $$x-(-y)$$ gives $$x+y\in B$$ for $$x,y\in B$$. Thus $$B$$ is an additive subgroup. Multiplication is closed and has identity $$1_A$$. Associativity and both distributive laws are inherited from $$A$$, so $$B$$ is a subring.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Intersections, images, and preimages of subrings)</p>

An intersection of subrings of $$A$$ is a subring of $$A$$. If $$f\colon A\to B$$ is a ring homomorphism, the image of a subring of $$A$$ is a subring of $$B$$, and the preimage of a subring of $$B$$ is a subring of $$A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For intersections, all the subrings contain $$1_A$$ and are closed under subtraction and multiplication, so their intersection has these properties. For the image of a subring $$S\subseteq A$$, we have $$f(1_A)=1_B\in f(S)$$. The difference and product of $$f(x),f(y)\in f(S)$$ are $$f(x-y)$$ and $$f(xy)$$, both in $$f(S)$$. For the preimage of a subring $$T\subseteq B$$, we have $$1_A\in f^{-1}(T)$$. If $$x,y\in f^{-1}(T)$$, then $$f(x-y)$$ and $$f(xy)$$ lie in $$T$$, so $$x-y,xy\in f^{-1}(T)$$.

</details>

**Example 4 (The identity condition in the subring definition)**

In $$\mathbb Z\times\mathbb Z$$, the diagonal $$D=\{(n,n)\mid n\in\mathbb Z\}$$ contains $$(1,1)$$ and is closed under differences and products, so it is a subring. The set $$\mathbb Z\times\{0\}$$ is also closed under differences and products, but its own identity is $$(1,0)$$. Since it does not contain $$(1,1)$$, it fails the subring condition under the common-identity convention.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter II, § II.5 *L’anneau des entiers relatifs, la structure d’anneau*, pp. 73–76. ISBN 978-2-04-016450-8.
