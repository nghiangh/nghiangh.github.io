---
title: "Prime Numbers"
slug: prime-numbers-and-ideals
topics: [algebra]
order: 100
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

For a positive integer $$p>1$$, saying that $$p\mid ab$$ is the same as saying that $$ab\in p\mathbb Z$$. When does $$ab\in p\mathbb Z$$ force at least one factor to belong to that ideal? This question leads to prime ideals. In $$\mathbb Z$$, it also relates to whether $$\mathbb Z/p\mathbb Z$$ is a field. In a prime factorization, each exponent can be read from inclusions between principal ideals. This article gives students more practice with the language of rings and arithmetic in $$\mathbb Z$$. If you are less interested in this perspective, you can leave the article for a later reading.

## 2. Prime and maximal ideals {#prime-and-maximal-ideals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Prime and maximal ideals)</p>

Let $$R$$ be a commutative ring with identity and let $$I\subsetneq R$$ be a proper ideal. The ideal $$I$$ is **prime** if

$$
\forall a,b\in R,\qquad ab\in I\ \Longrightarrow\ a\in I\ \text{or}\ b\in I.
$$

The ideal $$I$$ is **maximal** if, for every ideal $$J$$ of $$R$$,

$$
I\subseteq J\subseteq R\ \Longrightarrow\ J=I\ \text{or}\ J=R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Recognizing prime and maximal ideals from quotient rings)</p>

For every proper ideal $$I$$ of $$R$$,

$$
\begin{aligned}
I\text{ is prime}&\quad\Longleftrightarrow\quad R/I\text{ is an integral domain},\\
I\text{ is maximal}&\quad\Longleftrightarrow\quad R/I\text{ is a field}.
\end{aligned}
$$

Since every field is an integral domain, every maximal ideal is prime.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Prime ideals.** Write $$[a]=a+I$$ in the quotient ring. Since $$I$$ is proper, $$[1_R]\ne[0_R]$$. The condition $$[a][b]=[0_R]$$ is equivalent to $$ab\in I$$. Likewise, $$[a]=[0_R]$$ is equivalent to $$a\in I$$. Thus the prime ideal condition is exactly the absence of nonzero zero divisors in the quotient.

**Maximal ideals.** If $$I$$ is maximal and $$[a]\ne[0_R]$$, then $$a\notin I$$. The ideal $$I+(a)$$ properly contains $$I$$, so it equals $$R$$. Thus some $$b\in R$$ and $$x\in I$$ satisfy $$1_R=x+ba$$. Passing to classes gives $$[b][a]=[1_R]$$. Every nonzero class is invertible, so the quotient is a field.

Conversely, suppose $$R/I$$ is a field and $$J$$ properly contains $$I$$. Take $$a\in J\setminus I$$. Since $$[a]$$ has an inverse, some $$b\in R$$ satisfies $$1_R-ba\in I\subseteq J$$. Also $$ba\in J$$ because $$J$$ is an ideal. Adding the two elements gives $$1_R\in J$$, so $$J=R$$.

</details>

**Example 1 (A prime ideal in ℤ[X])**

Consider the ideal $$(X)$$ in the polynomial ring $$\mathbb Z[X]$$. Evaluation $$f(X)\mapsto f(0)$$ is onto $$\mathbb Z$$ and has kernel $$(X)$$. Each class modulo $$(X)$$ is determined by its constant term, so $$\mathbb Z[X]/(X)\cong\mathbb Z$$. Since $$\mathbb Z$$ is an integral domain, $$(X)$$ is prime. It is properly contained in $$(2,X)$$, which is itself proper because the polynomial one has an odd constant term. Thus $$(X)$$ is not maximal.

## 3. Prime elements and prime numbers {#prime-elements-and-integers}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Irreducible and prime elements)</p>

In an integral domain $$R$$, let $$a\ne0_R$$ be a nonunit. The element $$a$$ is **irreducible** if every factorization $$a=bc$$ has at least one unit factor. The element $$a$$ is **prime** if

$$
\forall b,c\in R,\qquad a\mid bc\ \Longrightarrow\ a\mid b\ \text{or}\ a\mid c.
$$

In $$\mathbb N$$, a **prime number** is an integer $$p\ge2$$ whose only positive divisors are one and $$p$$. Equivalently, $$p$$ is irreducible in $$\mathbb Z$$. Allowing negative integers, the irreducible elements of $$\mathbb Z$$ are precisely the numbers $$\pm p$$ with $$p$$ prime.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Prime elements, principal ideals, and irreducibility)</p>

Let $$a\in R$$ be nonzero and noninvertible in an integral domain. Then $$a$$ is a prime element exactly when the principal ideal $$(a)$$ is prime. Every prime element is irreducible. In a principal ideal domain (PID), the following three conditions are equivalent.

$$
a\text{ is irreducible}
\quad\Longleftrightarrow\quad
(a)\text{ is maximal}
\quad\Longleftrightarrow\quad
(a)\text{ is prime}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The condition $$a\mid bc$$ means $$bc\in(a)$$, and similarly for each factor. Since $$a$$ is a nonunit, $$(a)$$ is proper, so the two notions of primality agree. If $$a$$ is prime and $$a=bc$$, then $$a\mid b$$ or $$a\mid c$$. In the first case, write $$b=ar$$ and substitute to get $$a=arc$$. Cancelling $$a\ne0_R$$ gives $$rc=1_R$$, so $$c$$ is a unit. The case $$a\mid c$$ similarly makes $$b$$ a unit.

Suppose $$R$$ is a PID and $$a$$ is irreducible. If an ideal $$J$$ contains $$(a)$$, then $$J=(b)$$ for some $$b\in R$$. Since $$a\in(b)$$, write $$a=bc$$. If $$b$$ is a unit then $$J=R$$. If $$c$$ is a unit then $$a,b$$ generate the same ideal and $$J=(a)$$. Thus $$(a)$$ is maximal. A maximal ideal is prime by the quotient criterion, and primality of $$(a)$$ makes $$a$$ irreducible as above.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Prime numbers and the ideals of ℤ)</p>

Let $$n\ge2$$. The following conditions are equivalent.

$$
\begin{gathered}
n\text{ is prime}
\quad\Longleftrightarrow\quad n\mathbb Z\text{ is maximal}
\quad\Longleftrightarrow\quad n\mathbb Z\text{ is prime},\\
\mathbb Z/n\mathbb Z\text{ is a field}
\quad\Longleftrightarrow\quad \mathbb Z/n\mathbb Z\text{ is an integral domain}.
\end{gathered}
$$

The first and second lines are connected by the quotient criteria. For prime $$p$$, write $$\mathbb F_p=\mathbb Z/p\mathbb Z$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each ideal of $$\mathbb Z$$ has the form $$d\mathbb Z$$ for a unique $$d\ge0$$. For $$n\ge2$$, ideals containing $$n\mathbb Z$$ correspond to the positive divisors $$d$$ of $$n$$, because $$n\mathbb Z\subseteq d\mathbb Z$$ exactly when $$d\mid n$$. The endpoints are $$n\mathbb Z$$, corresponding to $$d=n$$, and the whole ring, corresponding to $$d=1$$. Thus $$n\mathbb Z$$ is maximal exactly when $$n$$ has only these two positive divisors. The preceding proposition and the quotient criteria give the remaining equivalences.

</details>

**Remark 1 (The zero ideal and the nonzero prime ideals of ℤ)**

The zero ideal of $$\mathbb Z$$ is prime because its quotient is $$\mathbb Z$$. It is properly contained in $$2\mathbb Z\subsetneq\mathbb Z$$, so it is not maximal. Since every ideal of $$\mathbb Z$$ has a nonnegative generator, the nonzero prime ideals are precisely $$p\mathbb Z$$ with $$p$$ prime. These are also all the maximal ideals of $$\mathbb Z$$.

**Example 2 (Two computations in residue class rings)**

In $$\mathbb Z/6\mathbb Z$$, the classes $$[2]$$ and $$[3]$$ are nonzero but $$[2][3]=[0]$$. This corresponds to $$2\cdot3\in6\mathbb Z$$ even though each factor lies outside the ideal. In $$\mathbb F_7$$, the class $$[5]$$ is the inverse of $$[3]$$ because $$3\cdot5\equiv1\pmod7$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Coprimality and divisibility of products)</p>

If $$p$$ is prime and $$a\notin p\mathbb Z$$ then $$(p)+(a)=\mathbb Z$$, or $$\gcd(p,a)=1$$. In particular, distinct prime numbers are coprime. Moreover, for a finite product,

$$
p\mid a_1a_2\cdots a_s
\quad\Longleftrightarrow\quad
\exists i\in\{1,\ldots,s\},\ p\mid a_i.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The ideal $$(p)+(a)$$ contains $$a\notin(p)$$, so it properly contains the maximal ideal $$(p)$$ and must equal $$\mathbb Z$$. Since $$1\in(p)+(a)$$, there are integers $$u,v$$ with $$up+va=1$$. Any common divisor of $$p,a$$ divides one, so their gcd is one. If $$p,q$$ are distinct primes then $$p\nmid q$$, so the claim applies to that pair. For a product, use the primality of $$(p)$$ to separate the first factor from the remaining product, then induct on $$s$$. The converse follows from divisibility.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Prime divisors and the infinitude of primes)</p>

Each natural number $$n\ge2$$ has a prime divisor. There are infinitely many primes.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$p$$ be the least positive divisor of $$n$$ greater than one. Such a divisor exists because the set contains $$n$$. If $$p$$ had a divisor $$d$$ with $$1<d<p$$, then $$d\mid n$$, contradicting the choice of $$p$$. Thus $$p$$ is prime.

Suppose the list $$p_1,\ldots,p_s$$ contains every prime number. The integer $$N=1+p_1\cdots p_s$$ has residue one modulo each ideal $$p_i\mathbb Z$$. It therefore lies outside every ideal on that list. But $$N\ge2$$ has a prime divisor $$q$$, meaning $$N\in q\mathbb Z$$. The prime $$q$$ cannot be on the list, a contradiction.

</details>

## 4. Prime fields, Fermat, and Wilson {#prime-fields}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Fermat's little theorem and Wilson's theorem)</p>

If $$p$$ is prime, then every $$a\notin p\mathbb Z$$ satisfies

$$
a^{p-1}\equiv1\pmod p.
$$

Equivalently, $$a^p-a\in p\mathbb Z$$ for every integer $$a$$. Also, for every $$n\ge2$$,

$$
n\text{ is prime}\quad\Longleftrightarrow\quad(n-1)!\equiv-1\pmod n.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Fermat.** Let $$P$$ be the product of the $$p-1$$ nonzero elements of $$\mathbb F_p$$. Multiplication by $$[a]$$ permutes the nonzero elements because $$[a]$$ is invertible. Hence $$[a]^{p-1}P=P$$. The product $$P$$ is a unit, so $$[a]^{p-1}=1$$. Multiplication by $$[a]$$ gives $$[a]^p=[a]$$. This also holds for $$[a]=0$$. Conversely, for $$[a]\ne0$$, divide the latter identity by $$[a]$$ to recover the original form.

**Wilson.** For an odd prime $$p$$, pair each nonzero element of $$\mathbb F_p$$ with its inverse. The pairs of distinct elements have product one. A self-inverse element satisfies $$x^2=1$$, or $$(x-1)(x+1)=0$$. Since $$\mathbb F_p$$ is an integral domain, the only possibilities are $$x=1$$ and $$x=-1$$. The product of all nonzero elements is therefore $$-1$$, giving $$(p-1)!\equiv-1\pmod p$$. For $$p=2$$, the result follows from $$1\equiv-1\pmod2$$.

Conversely, if $$n$$ has a divisor $$d$$ with $$1<d<n$$, then $$d$$ divides $$(n-1)!$$. If $$n\mid((n-1)!+1)$$ also held, then $$d$$ would divide $$(n-1)!+1$$. Subtracting gives $$d\mid1$$, contradicting $$d>1$$. Thus $$n$$ is prime.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Characteristic and the prime subfield)</p>

Let $$K$$ be a field. The map $$\iota\colon\mathbb Z\to K$$, $$n\mapsto n1_K$$, is a unital ring homomorphism. The **characteristic** of $$K$$ is the nonnegative integer $$c$$ satisfying $$\ker\iota=c\mathbb Z$$. The **prime subfield** of $$K$$ is its smallest subfield.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The kernel of the map from ℤ determines the prime subfield)</p>

The characteristic of a field is either zero or a prime $$p$$. In characteristic zero its prime subfield is isomorphic to $$\mathbb Q$$. In characteristic $$p$$ its prime subfield is isomorphic to $$\mathbb F_p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$ab\in\ker\iota$$ then $$\iota(a)\iota(b)=0$$. Since $$K$$ is a field, one of the two images is zero, so $$a\in\ker\iota$$ or $$b\in\ker\iota$$. The kernel is proper because $$\iota(1)=1_K\ne0_K$$. Thus it is a prime ideal of $$\mathbb Z$$, either $$0\mathbb Z$$ or $$p\mathbb Z$$ for a prime $$p$$.

If the kernel is $$p\mathbb Z$$, the assignment $$[n]\mapsto n1_K$$ is an isomorphism from $$\mathbb F_p$$ onto the image of $$\iota$$. This image is a field. Every subfield of $$K$$ contains $$1_K$$ and hence contains the image, making it the smallest subfield.

If the kernel is $$0\mathbb Z$$, then $$\iota$$ is injective. For $$b\ne0$$, the element $$b1_K$$ is nonzero, so $$a/b\mapsto(a1_K)(b1_K)^{-1}$$ defines an embedding of $$\mathbb Q$$ into $$K$$. Equal fractions have equal cross-products and hence equal images. Conversely, equal images give equal cross-products by injectivity of $$\iota$$. The addition and multiplication rules for fractions are preserved. Every subfield contains $$\iota(\mathbb Z)$$ and the inverses of its nonzero elements, so it contains the whole image of $$\mathbb Q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (The Frobenius map)</p>

If $$K$$ has characteristic $$p>0$$ then for all $$x,y\in K$$,

$$
(x+y)^p=x^p+y^p,\qquad (xy)^p=x^py^p.
$$

Thus $$x\mapsto x^p$$ is a ring endomorphism called the **Frobenius map**.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$1\le k<p$$ we have $$k\binom pk=p\binom{p-1}{k-1}$$. Since $$p\nmid k$$ and $$p\mathbb Z$$ is prime, it follows that $$p\mid\binom pk$$. In the expansion of $$(x+y)^p$$, the middle coefficients therefore vanish in $$K$$, since $$\iota$$ has kernel $$p\mathbb Z$$. Only $$x^p+y^p$$ remains. Multiplicativity follows from commutativity, and $$1_K^p=1_K$$.

</details>

## 5. Prime factorization and powers of ideals {#prime-factorization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (The exponent of a prime in an integer)</p>

Let $$a\in\mathbb Z\setminus\{0\}$$ and let $$p$$ be prime. The **$$p$$-adic valuation** of $$a$$ is

$$
v_p(a)=\max\{k\in\mathbb N\mid a\in p^k\mathbb Z\}.
$$

Here $$\mathbb N$$ includes zero. Exponent zero always belongs to the set. If $$p^k>\lvert a\rvert$$ then $$p^k$$ cannot divide the nonzero integer $$a$$, so the maximum exists. The **prime support** of $$a$$ is the set $$S(a)=\{p\mid p\text{ prime and }v_p(a)>0\}$$. It is finite because each member is a positive divisor of $$\lvert a\rvert$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The fundamental theorem of arithmetic)</p>

Every nonzero integer has a unique expression

$$
a=\varepsilon\prod_{p\in S(a)}p^{v_p(a)},\qquad \varepsilon\in\{-1,1\}.
$$

The empty product is one, so the formula includes $$a=\pm1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Existence.** First let $$n>0$$. For $$n=1$$ use the empty product. When $$n\ge2$$, take a prime divisor $$p$$ and write $$n=pb$$ with $$1\le b<n$$. Strong induction gives a prime factorization for $$b$$ and hence for $$n$$. Group equal factors into powers of distinct primes. For $$a<0$$, apply the argument to $$\lvert a\rvert$$ and restore the sign.

**Uniqueness.** Fix a prime $$p$$. In any factorization of $$\lvert a\rvert$$, separate all factors equal to $$p$$ to write $$\lvert a\rvert=p^e b$$. Every prime factor of $$b$$ lies outside $$p\mathbb Z$$. Since this ideal is prime, the product $$b$$ also lies outside it, including the case $$b=1$$. Thus $$p^e$$ divides $$a$$. If $$p^{e+1}$$ divided $$a$$, cancelling $$p^e$$ in $$\mathbb Z$$ would give $$p\mid b$$, a contradiction. Hence $$e=v_p(a)$$, including when $$p$$ is absent and $$e=0$$. Thus every prime exponent and the sign of $$a$$ are determined.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Factoring a principal ideal into prime ideals)</p>

For ideals $$I,J$$, the **ideal product** $$IJ$$ consists of the finite sums of products $$xy$$ with $$x\in I,y\in J$$. For principal ideals, $$(a)(b)=(ab)$$. In $$\mathbb Z$$, write $$P_p=p\mathbb Z$$ and set $$P_p^0=\mathbb Z$$. Then

$$
P_p^k=p^k\mathbb Z,\qquad
a\mathbb Z=\prod_{p\in S(a)}P_p^{v_p(a)}\quad(a\ne0).
$$

The expression of a nonzero ideal as a product of powers of nonzero prime ideals is unique up to order. Moreover,

$$
v_p(a)=\max\{k\in\mathbb N\mid a\mathbb Z\subseteq P_p^k\}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The sums used to define $$IJ$$ form an ideal. The empty sum gives zero, differences still have the same form, and multiplying a term $$xy$$ by $$r\in R$$ gives $$(rx)y$$ with $$rx\in I$$. If $$x=ra$$ and $$y=sb$$, then $$xy=(rs)ab\in(ab)$$, so every finite sum of products also belongs to $$(ab)$$. Conversely, each $$rab=(ra)b$$ is a product of an element of $$(a)$$ and an element of $$(b)$$. Thus $$(a)(b)=(ab)$$. Repeat this for powers and apply the fundamental theorem of arithmetic to $$\lvert a\rvert$$. The integers $$a$$ and $$\lvert a\rvert$$ generate the same ideal because they differ by a unit.

Each nonzero ideal of $$\mathbb Z$$ has exactly one positive generator, so two ideal factorizations would give two factorizations of the same positive integer. The previous theorem makes the exponents unique. Finally, $$a\in p^k\mathbb Z$$ holds exactly when all integer multiples of $$a$$ belong to $$p^k\mathbb Z$$, giving the inclusion formula.

</details>

## 6. Valuations, the gcd, the lcm, and Euler's totient {#valuations-and-applications}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Products, divisibility, and ideal inclusion)</p>

For $$a,b\in\mathbb Z\setminus\{0\}$$ and every prime $$p$$,

$$
\begin{aligned}
v_p(ab)&=v_p(a)+v_p(b),\\
a\mid b
&\quad\Longleftrightarrow\quad
\forall p,\ v_p(a)\le v_p(b)
\quad\Longleftrightarrow\quad b\mathbb Z\subseteq a\mathbb Z.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Multiply the two factorizations and group the powers of each prime to obtain the addition rule. If $$b=ac$$, then $$v_p(b)=v_p(a)+v_p(c)\ge v_p(a)$$. Conversely, if every difference $$v_p(b)-v_p(a)$$ is nonnegative, the product of the corresponding prime powers is a positive integer. Give it the sign of $$b/a$$ to obtain an integer $$c$$ with $$b=ac$$. The inclusion criterion follows from $$b\in a\mathbb Z$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Exponents in sums and intersections of ideals of ℤ)</p>

For nonzero integers $$a_1,\ldots,a_s$$, set

$$
d=\prod_p p^{\min_i v_p(a_i)},\qquad
m=\prod_p p^{\max_i v_p(a_i)}.
$$

Both products have only finitely many nonzero exponents. We have

$$
a_1\mathbb Z+\cdots+a_s\mathbb Z=d\mathbb Z,\qquad
\bigcap_{i=1}^s a_i\mathbb Z=m\mathbb Z.
$$

Thus $$d=\gcd(a_1,\ldots,a_s)$$ and $$m=\operatorname{lcm}(a_1,\ldots,a_s)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The minimum exponent ensures that $$d\mid a_i$$ for every $$i$$. Every common divisor has valuations no larger than any of the $$v_p(a_i)$$ and hence divides $$d$$. Thus $$d$$ is the gcd and the nonnegative generator of the sum. Similarly, the maximum exponent ensures that every $$a_i$$ divides $$m$$. A nonzero common multiple has each valuation at least $$\max_i v_p(a_i)$$, so it is divisible by $$m$$. The common multiple zero is also divisible by $$m$$. Hence $$m$$ is the lcm and generates the intersection.

</details>

**Example 3 (Computing the sum and intersection of 84ℤ and 90ℤ)**

We have $$84=2^2\cdot3\cdot7$$ and $$90=2\cdot3^2\cdot5$$. Take the smaller or larger exponent in each column.

| Prime $$p$$ | $$2$$ | $$3$$ | $$5$$ | $$7$$ |
| --- | ---: | ---: | ---: | ---: |
| $$v_p(84)$$ | $$2$$ | $$1$$ | $$0$$ | $$1$$ |
| $$v_p(90)$$ | $$1$$ | $$2$$ | $$1$$ | $$0$$ |
| Minimum | $$1$$ | $$1$$ | $$0$$ | $$0$$ |
| Maximum | $$2$$ | $$2$$ | $$1$$ | $$1$$ |

$$
84\mathbb Z+90\mathbb Z=6\mathbb Z,\qquad
84\mathbb Z\cap90\mathbb Z=1260\mathbb Z.
$$

The identity $$6=90-84$$ also shows directly that the generator six belongs to the sum.

**Remark 2 (Positive divisors and ideals containing nℤ)**

For $$n\ge1$$, each positive divisor $$d$$ of $$n$$ corresponds to an ideal $$d\mathbb Z$$ containing $$n\mathbb Z$$. Each exponent in $$d$$ can be chosen independently from zero to $$v_p(n)$$. Thus the number of positive divisors, or equivalently the number of ideals containing $$n\mathbb Z$$, equals $$\prod_{p\in S(n)}(v_p(n)+1)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Euler's totient from the prime exponents)</p>

For $$n\ge1$$, let $$\varphi(n)$$ count the invertible classes modulo $$n$$, with $$\varphi(1)=1$$. Then

$$
\varphi(n)=\prod_{p\in S(n)}p^{v_p(n)-1}(p-1)
=n\prod_{p\in S(n)}\left(1-\frac1p\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

In $$\mathbb Z/p^e\mathbb Z$$ with $$e\ge1$$, the class $$[a]$$ is invertible exactly when $$p\nmid a$$. Indeed, if $$p\mid a$$, every product with $$a$$ still lies in $$p\mathbb Z$$ and cannot be congruent to one modulo $$p^e$$. If $$p\nmid a$$, then $$\gcd(a,p^e)=1$$ and Bézout's identity gives an inverse. Among the $$p^e$$ classes, exactly $$p^{e-1}$$ are multiples of $$p$$. Hence $$\varphi(p^e)=p^e-p^{e-1}$$.

The powers $$p^{v_p(n)}$$ for $$p\in S(n)$$ are pairwise coprime. The Chinese remainder theorem identifies the ring of residue classes modulo $$n$$ with the product of the residue class rings modulo those prime powers. An element of a product ring is invertible exactly when each coordinate is invertible, so the unit count is the product of the $$\varphi(p^{v_p(n)})$$. Substitute the prime-power count and use $$n=\prod_{p\in S(n)}p^{v_p(n)}$$ to obtain both expressions. For $$n=1$$ the empty products give one.

</details>

**Example 4 (Counting the units modulo 84)**

From $$84=2^2\cdot3\cdot7$$, the three factors in the formula are $$\varphi(4)=2$$, $$\varphi(3)=2$$, and $$\varphi(7)=6$$. There are therefore $$24$$ invertible classes.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter IV, §§ IV.4–IV.5, pp. 139–148.
