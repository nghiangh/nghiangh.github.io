---
title: "The Structure of the Rational Numbers"
slug: rational-numbers
topics: [algebra]
order: 80
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

Exact division in the natural numbers is familiar from arithmetic. If $$ab=c$$ and $$a\ne0$$, then the exact quotient $$c\div a$$ is $$b$$. We would like division to make sense even when the dividend is no multiple of the divisor, and we want the new numbers to support arithmetic that extends the operations on $$\mathbb Z$$. The idea is similar to the construction of the integers. We represent numbers by equivalence classes of pairs, this time using integer pairs $$(a,b)$$ with $$b\ne0$$.

## 2. Constructing the rational numbers {#constructing-the-rationals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Rational numbers as equivalence classes of integer pairs)</p>

On $$D=\mathbb Z\times(\mathbb Z\setminus\{0\})$$, define the relation $$\sim$$ by equality of cross-products.

$$
(a,b)\sim(c,d)\quad\Longleftrightarrow\quad ad=bc.
$$

The set of rational numbers is the quotient $$\mathbb Q=D/{\sim}$$. We write $$[a,b]$$ or $$\frac{a}{b}$$ for the class of $$(a,b)$$. At this stage, $$\frac{a}{b}$$ denotes an equivalence class. Division in $$\mathbb Q$$ will be defined once multiplication and inverses are in place.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The cross-product relation is an equivalence relation)</p>

The relation $$\sim$$ on $$D$$ is reflexive, symmetric, and transitive.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Reflexivity follows from $$ab=ba$$. If $$ad=bc$$, then $$cb=da$$, giving symmetry. For transitivity, suppose $$(a,b)\sim(c,d)$$ and $$(c,d)\sim(u,v)$$. Then $$ad=bc$$ and $$cv=du$$, so

$$
ad v=bc v=bd u.
$$

Since $$d\ne0$$ and $$\mathbb Z$$ is an integral domain, canceling $$d$$ gives $$av=bu$$. This is precisely the condition $$(a,b)\sim(u,v)$$.

</details>

**Example 1 (Fractions representing the same rational number)**

We have $$[2,3]=[-4,-6]$$ because $$2(-6)=3(-4)$$. More generally, for $$k\in\mathbb Z\setminus\{0\}$$ we have $$[a,b]=[ka,kb]$$ because $$a(kb)=b(ka)$$. In particular, if $$b<0$$ then $$[-a,-b]$$ is a representative of the same class with a positive denominator.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Addition and multiplication on the quotient)</p>

The following formulas define internal binary operations on $$\mathbb Q$$.

$$
\begin{aligned}
[a,b]+[c,d]&=[ad+bc,bd],\\
[a,b]\cdot[c,d]&=[ac,bd].
\end{aligned}
$$

These operations make $$\mathbb Q$$ a commutative ring with additive identity $$[0,1]$$, multiplicative identity $$[1,1]$$, and additive inverse $$[-a,b]$$ for $$[a,b]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Well-definedness.** Since $$b,d\ne0$$, the product $$bd$$ is nonzero. Suppose $$[a,b]=[a',b']$$, so $$ab'=a'b$$, and keep $$[c,d]$$ fixed. For addition, the two results have equal cross-products because

$$
\begin{aligned}
(ad+bc)b'd
&=(ab')d^2+bb'cd\\
&=(a'b)d^2+b'bcd\\
&=(a'd+b'c)bd.
\end{aligned}
$$

For multiplication, $$(ac)b'd=(a'c)bd$$ follows from $$ab'=a'b$$. Both formulas are symmetric in their two inputs, so the same argument allows replacement of the second representative. Each operation therefore depends only on the two classes.

**Addition.** Commutativity follows from the formula. For three classes $$[a,b],[c,d],[u,v]$$, either parenthesization gives the same numerator $$adv+bcv+bdu$$ and denominator $$bdv$$, proving associativity. We have $$[a,b]+[0,1]=[a,b]$$ and $$[a,b]+[-a,b]=[0,b^2]=[0,1]$$.

**Multiplication.** Commutativity and associativity follow from coordinatewise multiplication. We have $$[a,b][1,1]=[a,b]$$. To check distributivity, set $$x=[a,b]$$, $$y=[c,d]$$, and $$z=[u,v]$$. Then

$$
x(y+z)=[a(cv+du),bdv],\qquad
xy+xz=[ab(cv+du),b^2dv].
$$

The right-hand class is obtained by multiplying the numerator and denominator of the other by $$b\ne0$$, so the classes are equal. Commutativity of multiplication gives the other distributive law.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Embedding the integers into the rationals)</p>

The map $$j\colon\mathbb Z\to\mathbb Q$$ given by $$j(n)=[n,1]$$ is an injective ring homomorphism.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

By cross-multiplication, $$[m,1]=[n,1]$$ is equivalent to $$m=n$$. The formulas above give

$$
[m,1]+[n,1]=[m+n,1],\qquad
[m,1][n,1]=[mn,1],\qquad j(1)=[1,1].
$$

Thus $$j$$ is injective and preserves addition, multiplication, and the identity. We identify each integer $$n$$ with the element $$[n,1]$$ of $$\mathbb Q$$.

</details>

## 3. The field structure of the rationals {#rational-field}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The rational numbers form a field)</p>

With the addition and multiplication constructed above, $$\mathbb Q$$ is a field. For $$a\ne0$$, the multiplicative inverse of $$[a,b]$$ is

$$
[a,b]^{-1}=[b,a].
$$

Its multiplicative group is $$\mathbb Q^\times=\mathbb Q\setminus\{0\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The preceding section established that $$\mathbb Q$$ is a commutative ring with zero $$[0,1]$$ and identity $$[1,1]$$. The equality $$[a,b]=[0,1]$$ is equivalent to $$a\cdot1=b\cdot0$$, hence to $$a=0$$. In particular, $$[1,1]\ne[0,1]$$. For each $$[a,b]\ne[0,1]$$, we have $$a\ne0$$, so $$[b,a]$$ is defined and

$$
[a,b][b,a]=[ab,ba]=[1,1].
$$

By commutativity, $$[b,a]$$ is a two-sided inverse. Uniqueness of the inverse ensures the formula gives the same class when the representative of $$[a,b]$$ changes. Thus the identity of $$\mathbb Q$$ is nonzero and every nonzero element is invertible, so $$\mathbb Q$$ is a field.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Division in a field)</p>

Let $$x,y\in K$$ with $$y\ne0_K$$. Their quotient is defined by $$x/y=xy^{-1}$$ and is the unique solution to $$yz=x$$. In $$\mathbb Q$$, if $$x=[a,b]$$ and $$y=[c,d]$$ with $$c\ne0$$, then

$$
\frac{[a,b]}{[c,d]}=[a,b][d,c]=[ad,bc].
$$

In particular, $$[a,b]=j(a)j(b)^{-1}$$. Thus the fraction $$a/b$$ represents the quotient of the embedded integers in $$\mathbb Q$$.

</div>

**Example 2 (Dividing two rationals)**

For $$x=[3,4]$$ and $$y=[-5,6]$$, we have $$x/y=[18,-20]=[-9,10]$$. Multiplication verifies the quotient.

$$
[-5,6][-9,10]=[45,60]=[3,4].
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Subfield)</p>

Let $$K$$ be a field. A subset $$L\subseteq K$$ is a **subfield** if it is a subring containing the same identity $$1_K$$ and is closed under inversion of nonzero elements. Equivalently,

$$
\begin{gathered}
0_K,1_K\in L,\qquad
\forall x,y\in L,\quad (x-y\in L)\land(xy\in L),\\
\forall x\in L\setminus\{0_K\},\quad x^{-1}\in L.
\end{gathered}
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Every subfield of the rationals is the entire field)</p>

If $$L$$ is a subfield of $$\mathbb Q$$, then $$L=\mathbb Q$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$1\in L$$, repeated addition puts every natural number in $$L$$. Taking additive inverses gives $$\mathbb Z\subseteq L$$. For any $$a,b\in\mathbb Z$$ with $$b\ne0$$, the subfield contains $$b^{-1}$$ and hence contains $$ab^{-1}=[a,b]$$. Every rational has this form.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (A homomorphism from a field into a nonzero ring)</p>

Let $$K$$ be a field, $$A$$ a nonzero ring, and $$f\colon K\to A$$ an identity-preserving ring homomorphism. Then $$f$$ is injective and $$f(K)$$ is a field under the induced operations.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$f(x)=0_A$$ for some $$x\ne0_K$$, then $$1_A=f(xx^{-1})=f(x)f(x^{-1})=0_A$$, a contradiction. Thus $$f(x)=f(y)$$ implies $$f(x-y)=0_A$$ and hence $$x=y$$. The image is a commutative ring containing $$1_A$$. Each nonzero element $$f(x)$$ has inverse $$f(x^{-1})$$ in the image, making the image a field.

</details>

## 4. The order on the rational numbers {#rational-order}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Nonnegative rationals and the natural order)</p>

Every class $$x\in\mathbb Q$$ has a representative $$[a,b]$$ with $$b>0$$. We call $$x$$ **nonnegative** if $$a\ge0$$ and **positive** if $$a>0$$. The condition is independent of the representative with positive denominator. If $$[a,b]=[c,d]$$ and $$b,d>0$$, then $$ad=bc$$, so $$a$$ and $$c$$ have the same sign or are both zero.

Write $$\mathbb Q_{\ge0}$$ for the set of nonnegative rationals. For $$x,y\in\mathbb Q$$, put

$$
x\le y\quad\Longleftrightarrow\quad y-x\in\mathbb Q_{\ge0}.
$$

For $$x=[a,b]$$ and $$y=[c,d]$$ with $$b,d>0$$, this is equivalent to $$ad\le bc$$ because $$y-x=[bc-ad,bd]$$ has positive denominator.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Totality and compatibility with the operations)</p>

The relation $$\le$$ is a total order on $$\mathbb Q$$ extending the order on $$\mathbb Z$$. For $$x,y,z\in\mathbb Q$$ and $$t>0$$, we have

$$
x\le y\quad\Longleftrightarrow\quad x+z\le y+z,
\qquad
x\le y\quad\Longleftrightarrow\quad tx\le ty.
$$

Both equivalences also hold with $$<$$ in place of $$\le$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Zero is nonnegative, giving reflexivity. A sum of two nonnegative rationals is nonnegative, because with positive denominators its numerator is nonnegative. If $$x\le y$$ and $$y\le z$$, then $$z-x=(z-y)+(y-x)$$ is nonnegative, giving transitivity. If both $$y-x$$ and $$x-y$$ are nonnegative, then $$y-x=0$$ because a rational and its negative can both be nonnegative only if they are zero. This gives antisymmetry. Totality follows from the sign of the numerator in a positive-denominator representative of $$y-x$$.

Integers are represented with denominator $$1$$, so cross-multiplication recovers the integer order. Adding the same $$z$$ leaves the difference unchanged. Multiplying by $$t>0$$ replaces the difference by $$t(y-x)$$, which has the same sign as $$y-x$$ because multiplication by a positive numerator and denominator preserves the sign of the numerator. The same arguments apply to positive differences, giving the strict inequalities.

</details>

**Remark 1 (The sign of the denominator in cross-multiplication)**

The equality test $$ad=bc$$ applies for all $$b,d\ne0$$. For order comparisons, the sign of $$bd$$ determines how to read the sign of the difference $$[bc-ad,bd]$$. If $$bd<0$$, then $$[a,b]\le[c,d]$$ is equivalent to $$ad\ge bc$$.

**Example 3 (Comparing fractions with a negative denominator)**

To compare $$[3,-4]$$ and $$[-2,3]$$, first replace $$[3,-4]$$ with $$[-3,4]$$. With positive denominators, compare $$(-3)\cdot3=-9$$ with $$(-2)\cdot4=-8$$. Since $$-9<-8$$, we have $$[3,-4]<[-2,3]$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Order density and the Archimedean property)</p>

Between any two rationals $$x<y$$ there is another rational. Moreover, for every $$t>0$$ and $$r\in\mathbb Q$$, there is an $$n\in\mathbb N$$ such that $$nt>r$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The midpoint $$m=(x+y)/2$$ is rational, and $$m-x=y-m=(y-x)/2>0$$. Hence $$x<m<y$$. Repeatedly taking midpoints with the fixed left endpoint $$x$$ gives infinitely many distinct rationals in $$(x,y)$$.

If $$r<0$$, take $$n=0$$. If $$r\ge0$$, write $$t=[a,b]$$ and $$r=[c,d]$$ with $$a,b,d>0$$ and $$c\ge0$$. Since $$d\ge1$$, we have $$r\le c$$. Taking $$n=b(c+1)$$ gives $$nt=a(c+1)\ge c+1>r$$.

</details>

## 5. The field of fractions of an integral domain {#field-of-fractions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Constructing the field of fractions)</p>

Let $$A$$ be an integral domain. There is a field $$K$$ and an injective ring homomorphism $$j_A\colon A\to K$$ such that every element of $$K$$ has the form

$$
j_A(a)j_A(b)^{-1},\qquad a\in A,\quad b\in A\setminus\{0_A\}.
$$

The field $$K$$ is called the **field of fractions** of $$A$$, written $$\operatorname{Frac}(A)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

On $$A\times(A\setminus\{0_A\})$$, set $$(a,b)\sim(c,d)$$ when $$ad=bc$$. Transitivity uses cancellation of a nonzero denominator, which holds in an integral domain. The product $$bd$$ of two nonzero denominators is nonzero, so both formulas below always give valid pairs.

$$
[a,b]+[c,d]=[ad+bc,bd],\qquad [a,b][c,d]=[ac,bd].
$$

The checks for representative independence and the ring axioms in the construction of $$\mathbb Q$$ use only commutativity, distributivity, and cancellation of nonzero denominators. These all hold in $$A$$, so the same argument gives a commutative ring with zero $$[0_A,1_A]$$ and identity $$[1_A,1_A]$$. They are distinct because $$0_A\ne1_A$$.

If $$[a,b]\ne[0_A,1_A]$$ then $$a\ne0_A$$ and $$[b,a]$$ is its inverse. The ring is therefore a field. The map $$j_A(a)=[a,1_A]$$ preserves both operations and the identity, and is injective by cross-multiplication. Finally, $$[a,b]=j_A(a)j_A(b)^{-1}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Unique extension from a domain to a field)</p>

Let $$f\colon A\to L$$ be an injective ring homomorphism from an integral domain into a field. There is a unique ring homomorphism $$\bar f\colon\operatorname{Frac}(A)\to L$$ satisfying $$\bar f\circ j_A=f$$. This extension is injective and is given by

$$
\bar f([a,b])=f(a)f(b)^{-1}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Uniqueness.** An extension must send $$[a,1_A]$$ to $$f(a)$$ and the inverse of $$[b,1_A]$$ to $$f(b)^{-1}$$. Since $$[a,b]=j_A(a)j_A(b)^{-1}$$, the stated formula is forced.

**Existence.** Injectivity gives $$f(b)\ne0_L$$ when $$b\ne0_A$$. If $$[a,b]=[c,d]$$, then $$ad=bc$$, so $$f(a)f(d)=f(b)f(c)$$. Multiplying by $$f(b)^{-1}f(d)^{-1}$$ gives $$f(a)f(b)^{-1}=f(c)f(d)^{-1}$$. Thus $$\bar f$$ is well-defined.

For addition, we compute

$$
\begin{aligned}
\bar f([a,b]+[c,d])
&=f(ad+bc)f(bd)^{-1}\\
&=\bigl(f(a)f(d)+f(b)f(c)\bigr)
  \bigl(f(b)f(d)\bigr)^{-1}\\
&=f(a)f(b)^{-1}+f(c)f(d)^{-1}.
\end{aligned}
$$

Similarly, $$\bar f([ac,bd])=f(a)f(c)f(b)^{-1}f(d)^{-1}$$ is the product of the two images. The identity $$\bar f([a,1_A])=f(a)$$ gives the extension condition and preservation of the multiplicative identity. Finally, $$\bar f([a,b])=0_L$$ forces $$f(a)=0_L$$ and hence $$a=0_A$$, so the kernel is trivial. Thus $$\bar f$$ is injective.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Uniqueness of the field of fractions)</p>

Two fields of fractions of the same integral domain are isomorphic by a unique isomorphism preserving the domain's embedding. In particular, the construction above identifies $$\operatorname{Frac}(\mathbb Z)$$ with $$\mathbb Q$$. Its image in any field containing a copy of $$\mathbb Z$$ is the smallest subfield containing that copy.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$j'\colon A\to K'$$ is another embedding such that every element of $$K'$$ has the form $$j'(a)j'(b)^{-1}$$, the extension theorem gives an injection $$\operatorname{Frac}(A)\to K'$$ taking $$[a,b]$$ to $$j'(a)j'(b)^{-1}$$. The representation assumption gives surjectivity, so this is the unique isomorphism preserving the embedding. In a field containing a copy of $$\mathbb Z$$, every subfield containing that copy also contains inverses of all its nonzero integers and products $$j(a)j(b)^{-1}$$. Hence it contains the image of $$\mathbb Q$$.

</details>

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter II, § II.6 *Les nombres rationnels, la structure de corps*, pp. 78–84. ISBN 978-2-04-016450-8.
