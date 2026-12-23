---
title: "Field Structure"
slug: field-structure
topics: [algebra]
order: 75
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

This article extends the structure of a ring by looking at two properties of multiplication, its commutativity and the existence of multiplicative inverses for nonzero elements. In a division ring, every nonzero element has a multiplicative inverse. In a field, multiplication is also commutative. These structures give us a framework for constructing and describing the real numbers $$\mathbb R$$, which we use to represent scalar quantities and measure objects in more abstract spaces.

## 2. Division rings, fields, and division {#field-axioms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Division ring and field)</p>

Let $$(K,+,\cdot)$$ be a ring with identity. It is a **division ring** if and only if $$0_K\ne1_K$$ and every nonzero element has a two-sided multiplicative inverse.

$$
0_K\ne1_K,\qquad
\forall a\in K\setminus\{0_K\},\ \exists u\in K,\quad au=ua=1_K.
$$

The inverse $$u$$ is unique and is written $$a^{-1}$$. A division ring $$K$$ is a **field** if and only if multiplication is commutative.

$$
\forall a,b\in K,\quad ab=ba.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The multiplicative group and solutions to linear equations)</p>

Let $$K$$ be a field. The set $$K^\times=K\setminus\{0_K\}$$ is an abelian group under multiplication. Each equation $$ax=b$$ with $$a\in K^\times$$ and $$b\in K$$ has the unique solution

$$
x=a^{-1}b=ba^{-1}=\frac{b}{a}.
$$

Moreover, $$K$$ is an integral domain.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$a\ne0_K$$ and $$ab=0_K$$, multiplying on the left by $$a^{-1}$$ gives $$b=0_K$$. Thus a product of nonzero elements is nonzero, and $$K$$ has no zero divisors. The inverse of a nonzero element is nonzero because their product is $$1_K$$. These facts, together with associativity, commutativity, and the identity, make $$K^\times$$ an abelian group.

Multiplying $$ax=b$$ on the left by $$a^{-1}$$ gives $$x=a^{-1}b$$. Substituting back gives $$a(a^{-1}b)=b$$, proving existence and uniqueness.

</details>

**Remark 1 (Multiplication order in a division ring)**

In a division ring, if $$a\ne0$$, the solution of $$ax=b$$ is $$x=a^{-1}b$$, and the solution of $$ya=b$$ is $$y=ba^{-1}$$. The expressions may differ. In a field, commutativity allows the common notation $$b/a$$.

**Example 1 (The integers and the complex numbers)**

The integers form an integral domain, but $$2$$ has no multiplicative inverse in $$\mathbb Z$$, so $$\mathbb Z$$ is not a field. For a nonzero complex number $$z=a+bi$$, where $$a,b\in\mathbb R$$ and $$i^2=-1$$, we have

$$
z^{-1}=\frac{a-bi}{a^2+b^2}.
$$

Indeed, $$a^2+b^2>0$$ and $$(a+bi)(a-bi)=a^2+b^2$$. With its usual addition and multiplication, $$\mathbb C$$ is a field.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Every finite integral domain is a field)</p>

If an integral domain $$A$$ is finite, then every nonzero element has an inverse in $$A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix $$a\ne0_A$$. The map $$m_a\colon A\to A$$ given by $$m_a(x)=ax$$ is injective because $$ax=ay$$ implies $$a(x-y)=0_A$$, and hence $$x=y$$. An injective self-map of a finite set is surjective, so some $$u\in A$$ satisfies $$au=1_A$$. Commutativity gives $$ua=1_A$$ as well, yielding $$u=a^{-1}$$.

</details>

## 3. Subfields {#subfields}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Subfield and induced operations)</p>

Let $$K$$ be a field and $$F\subseteq K$$. The set $$F$$ is a **subfield** of $$K$$ if $$1_K\in F$$ and the operations of $$K$$ restrict to field operations on $$F$$. Then $$0_F=0_K$$, $$1_F=1_K$$, and each nonzero element of $$F$$ has the same inverse in both fields.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Subfield tests)</p>

Let $$F\subseteq K$$ with $$K$$ a field. The following conditions are equivalent.

1. The set $$F$$ is a subfield of $$K$$.
2. The set $$F$$ is a subring of $$K$$ containing $$1_K$$, and $$x^{-1}\in F$$ for every $$x\in F\setminus\{0_K\}$$.
3. We have $$1_K\in F$$, $$x-y\in F$$ for every $$x,y\in F$$, and $$x/y\in F$$ for every $$x\in F$$ and $$y\in F\setminus\{0_K\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Condition (1) implies (2) because a field is a ring and uniqueness makes the inverse in $$F$$ agree with the inverse in $$K$$. Conversely, (2) gives an inverse in $$F$$ for each of its nonzero elements. Its identities remain distinct as in $$K$$, so $$F$$ is a field.

Under (2), the set $$F$$ is closed under subtraction, and $$x/y=xy^{-1}$$ belongs to $$F$$ by closure under products. Under (3), $$0_K=1_K-1_K\in F$$, $$-x=0_K-x\in F$$, and $$x+y=x-(-y)\in F$$. Also $$y^{-1}=1_K/y\in F$$ for nonzero $$y$$. If $$y\ne0_K$$ then $$xy=x/(y^{-1})\in F$$. If $$y=0_K$$ then the product is $$0_K\in F$$. Thus (2) holds.

</details>

**Example 2 (The field generated by the rationals and i)**

Consider $$\mathbb Q(i)=\{a+bi\mid a,b\in\mathbb Q\}\subseteq\mathbb C$$. It contains $$1$$ and is closed under subtraction. It is closed under products because

$$
(a+bi)(c+di)=(ac-bd)+(ad+bc)i.
$$

If $$a+bi\ne0$$, then $$a^2+b^2\ne0$$. The inverse is $$\frac{a}{a^2+b^2}-\frac{b}{a^2+b^2}i$$, with rational coefficients. Thus $$\mathbb Q(i)$$ is a subfield of $$\mathbb C$$. Any subfield containing $$\mathbb Q$$ and $$i$$ contains every $$a+bi$$, so $$\mathbb Q(i)$$ is the smallest such subfield.

## 4. Field homomorphisms and extensions {#field-embeddings-and-extensions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Field homomorphism and field embedding)</p>

Let $$K,L$$ be fields. A map $$f\colon K\to L$$ is a **field homomorphism** if it is an identity-preserving ring homomorphism, so

$$
\begin{gathered}
f(1_K)=1_L,\\
\forall x,y\in K,\quad f(x+y)=f(x)+f(y),\qquad f(xy)=f(x)f(y).
\end{gathered}
$$

An injective homomorphism is a **field embedding**. A bijective homomorphism is a **field isomorphism**. An isomorphism from $$K$$ to itself is an **automorphism**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (A homomorphism from a field into a nonzero ring)</p>

Let $$K$$ be a field, $$R$$ a nonzero ring, and $$f\colon K\to R$$ an identity-preserving ring homomorphism. Then $$f$$ is injective, and $$f(K)$$ is a field with identity $$1_R$$ under the induced operations.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$x\ne0_K$$ and $$f(x)=0_R$$, applying $$f$$ to $$xx^{-1}=1_K$$ gives

$$
1_R=f(xx^{-1})=f(x)f(x^{-1})=0_R,
$$

contradicting $$1_R\ne0_R$$. Thus $$\ker f=\{0_K\}$$. If $$f(x)=f(y)$$ then $$f(x-y)=0_R$$, hence $$x=y$$.

The image $$f(K)$$ is a commutative subring because its operations are induced through $$f$$. For each $$f(x)\ne0_R$$, the element $$f(x^{-1})$$ lies in the image and is its inverse. Thus $$f(K)$$ is a field. In particular, every field homomorphism is an embedding.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Field extension)</p>

A **field extension** of $$K$$ is a pair $$(L,\iota)$$ in which $$L$$ is a field and $$\iota\colon K\to L$$ is a field embedding. Using $$\iota$$, we identify $$K$$ with the subfield $$\iota(K)\subseteq L$$. When $$\iota$$ is inclusion, we write $$K\subseteq L$$ or write $$L/K$$ for the extension.

</div>

**Example 3 (An automorphism fixing the base field)**

In the extension $$\mathbb Q(i)/\mathbb Q$$, conjugation $$\sigma(a+bi)=a-bi$$ fixes every rational number. It preserves addition coefficientwise. For multiplication,

$$
\sigma((a+bi)(c+di))=(ac-bd)-(ad+bc)i=(a-bi)(c-di).
$$

Since $$\sigma(1)=1$$ and $$\sigma\circ\sigma=\operatorname{id}$$, the map $$\sigma$$ is an automorphism. It sends $$i$$ to $$-i$$.

## 5. The field of fractions of an integral domain {#field-of-fractions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Field of fractions)</p>

Let $$A$$ be an integral domain. A **field of fractions** of $$A$$ is a pair $$(K,j)$$ in which $$K$$ is a field, $$j\colon A\to K$$ is an injective ring homomorphism, and

$$
\forall x\in K,\ \exists a,b\in A,\quad b\ne0_A\ \land\ x=j(a)j(b)^{-1}.
$$

The last condition says that every element of $$K$$ is a quotient of elements coming from $$A$$, with nonzero denominator. We write $$\operatorname{Frac}(A)$$ for a field of fractions of $$A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Every integral domain has a field of fractions)</p>

Let $$D=A\times(A\setminus\{0_A\})$$ for an integral domain $$A$$. Set

$$
(a,b)\sim(c,d)\quad\Longleftrightarrow\quad ad=bc.
$$

The quotient $$D/{\sim}$$ with the embedding $$j(a)=[a,1_A]$$ is a field of fractions of $$A$$ under the operations

$$
[a,b]+[c,d]=[ad+bc,bd],\qquad
[a,b][c,d]=[ac,bd].
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Commutativity gives reflexivity and symmetry of $$\sim$$. If $$ad=bc$$ and $$cv=du$$, then $$adv=bcv=bdu$$. Since $$d\ne0_A$$, canceling $$d$$ gives $$av=bu$$, or $$(a,b)\sim(u,v)$$. Thus $$\sim$$ is an equivalence relation.

A product of two nonzero denominators is nonzero. Suppose $$[a,b]=[a',b']$$, so $$ab'=a'b$$. Adding $$[c,d]$$ gives equal classes because $$(ad+bc)b'd=(a'd+b'c)bd$$. Multiplication by $$[c,d]$$ gives equal classes because $$(ac)b'd=(a'c)bd$$. Symmetry in the inputs also permits replacing the second representative.

Addition and multiplication are commutative and associative by the numerator and denominator formulas. For example, either parenthesization of the sum of $$[a,b],[c,d],[u,v]$$ gives numerator $$adv+bcv+bdu$$ and denominator $$bdv$$. For the product, both give $$(acu,bdv)$$. For distributivity, compute

$$
\begin{aligned}
[a,b]\bigl([c,d]+[u,v]\bigr)&=[a(cv+du),bdv],\\
[a,b][c,d]+[a,b][u,v]&=[ab(cv+du),b^2dv].
\end{aligned}
$$

These classes are equal because multiplying numerator and denominator by the same $$b\ne0_A$$ preserves the equivalence class. This proves distributivity, and commutativity gives the other distributive law.

The identities are $$[0_A,1_A]$$ and $$[1_A,1_A]$$, which are distinct because $$0_A\ne1_A$$. The additive inverse of $$[a,b]$$ is $$[-a,b]$$. The equality $$[a,b]=[0_A,1_A]$$ holds exactly when $$a=0_A$$. When $$a\ne0_A$$, the class $$[b,a]$$ exists and $$[a,b][b,a]=[1_A,1_A]$$. Thus the quotient is a field.

The formulas show that $$j(a)=[a,1_A]$$ preserves addition, multiplication, and the identity. The equality $$[a,1_A]=[c,1_A]$$ forces $$a=c$$. Finally, $$j(a)j(b)^{-1}=[a,1_A][1_A,b]=[a,b]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Extension property of the field of fractions)</p>

Let $$A$$ be an integral domain, $$j\colon A\to\operatorname{Frac}(A)$$ its embedding, and $$f\colon A\to L$$ an injective ring homomorphism into a field $$L$$. There is a unique ring homomorphism $$\bar f\colon\operatorname{Frac}(A)\to L$$ satisfying

$$
\bar f\circ j=f,\qquad
\bar f([a,b])=f(a)f(b)^{-1}.
$$

The homomorphism $$\bar f$$ is injective. Its image is the smallest subfield of $$L$$ containing $$f(A)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Injectivity of $$f$$ ensures that $$b\ne0_A$$ implies $$f(b)\ne0_L$$, so the formula is defined. If $$[a,b]=[c,d]$$, then $$f(a)f(d)=f(b)f(c)$$. Multiplying by the inverse of $$f(b)f(d)$$ in $$L$$ shows that both expressions give the same value, so the formula defines a map on the classes.

For addition, applying the formula to the sum of two classes gives

$$
\begin{aligned}
\bar f([a,b]+[c,d])
&=f(ad+bc)f(bd)^{-1}\\
&=\bigl(f(a)f(d)+f(b)f(c)\bigr)
       \bigl(f(b)f(d)\bigr)^{-1}\\
&=f(a)f(b)^{-1}+f(c)f(d)^{-1}.
\end{aligned}
$$

For multiplication, use $$f(ac)f(bd)^{-1}=f(a)f(b)^{-1}f(c)f(d)^{-1}$$. Since $$\bar f([a,1_A])=f(a)$$, the map preserves the identity and extends $$f$$. It is a homomorphism between fields and is therefore injective.

For uniqueness, every extension must send $$j(a)j(b)^{-1}$$ to $$f(a)f(b)^{-1}$$ because a homomorphism preserves products and inverses. For minimality, any subfield containing $$f(A)$$ must contain the products $$f(a)f(b)^{-1}$$ for all $$b\ne0_A$$. These form exactly the image of $$\bar f$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Uniqueness of the field of fractions)</p>

Suppose $$(K',j')$$ is also a field of fractions of $$A$$. Applying the extension theorem to $$f=j'$$ gives an injection $$\operatorname{Frac}(A)\to K'$$. Every element of $$K'$$ has the form $$j'(a)j'(b)^{-1}$$ by the field-of-fractions property, so this injection is surjective. Therefore there is a unique isomorphism between the two fields that preserves the embedding of $$A$$.

</div>

**Example 4 (The field of fractions of the integers)**

For $$A=\mathbb Z$$, each class $$[a,b]$$ with $$b\ne0$$ represents a rational number. The embedding $$j(a)=[a,1]$$ identifies $$\mathbb Z$$ with a subring of $$\mathbb Q$$. Since $$[a,b]=j(a)j(b)^{-1}$$, the field $$\mathbb Q$$ is the field of fractions of $$\mathbb Z$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter II, § II.6 *Les nombres rationnels, la structure de corps*, pp. 80–84. ISBN 978-2-04-016450-8.
