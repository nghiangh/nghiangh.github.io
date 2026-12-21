---
title: "The Natural Numbers"
slug: natural-numbers
topics: [algebra]
order: 40
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Natural numbers label positions and count elements. Both uses start from the same structure, consisting of zero and a successor operation. We use this structure to construct arithmetic, define order through addition, and use initial segments of $$\mathbb N$$ to measure the size of sets.

The article uses functions, total orders, and least elements.

## 1. Peano axioms, induction, and recursion {#peano-induction-recursion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="axiom">Axioms</span> (The structure of the natural numbers)</p>

Let $$(\mathbb N,0,S)$$ consist of a set $$\mathbb N$$, a distinguished element $$0\in\mathbb N$$, and a **successor function** $$S\colon\mathbb N\to\mathbb N$$. The following three conditions hold.

1. $$S$$ is injective, so $$S(m)=S(n)\Rightarrow m=n$$.
2. $$S(\mathbb N)=\mathbb N\setminus\{0\}$$. Thus $$0$$ has no predecessor, and every nonzero natural number has exactly one predecessor.
3. For $$A\subseteq\mathbb N$$, if $$0\in A$$ and $$n\in A\Rightarrow S(n)\in A$$ for every $$n\in\mathbb N$$, then $$A=\mathbb N$$.

</div>

Set $$1=S(0)$$, $$2=S(1)$$, $$3=S(2)$$, and so on. We use $$\mathbb N=\{0,1,2,\ldots\}$$ and $$\mathbb N_{>0}=\mathbb N\setminus\{0\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Principle of induction)</p>

Let $$P(n)$$ be a statement with variable $$n\in\mathbb N$$. If $$P(0)$$ holds and $$P(n)\Rightarrow P(S(n))$$ for every $$n\in\mathbb N$$, then $$P(n)$$ holds for all $$n\in\mathbb N$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$A=\{n\in\mathbb N\mid P(n)\}$$. The statement $$P(0)$$ gives $$0\in A$$. The induction step gives $$n\in A\Rightarrow S(n)\in A$$. The third axiom yields $$A=\mathbb N$$.

</details>

**Example 1 (A number differs from its successor)**

We have $$S(0)\ne0$$ because zero is outside the image of $$S$$. Suppose $$S(n)\ne n$$. If $$S(S(n))=S(n)$$, injectivity of $$S$$ would give $$S(n)=n$$, a contradiction. Hence $$S(S(n))\ne S(n)$$. Induction proves $$S(n)\ne n$$ for all $$n\in\mathbb N$$.

### Defining functions by recursion {#recursion-on-naturals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Recursion theorem on the natural numbers)</p>

Let $$X$$ be a set, $$b\in X$$ an initial value, and $$g\colon X\to X$$ a function. There is a unique function $$u\colon\mathbb N\to X$$ satisfying

$$
u(0)=b,\qquad u(S(n))=g(u(n))\quad(n\in\mathbb N).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Uniqueness.** If $$u,v$$ both satisfy the conditions, then $$u(0)=v(0)$$. From $$u(n)=v(n)$$ we get $$g(u(n))=g(v(n))$$, hence $$u(S(n))=v(S(n))$$. Induction gives $$u=v$$.

**Existence.** Define $$H(n,x)=(S(n),g(x))$$ on $$\mathbb N\times X$$. Let $$G$$ be the intersection of all subsets containing $$(0,b)$$ and closed under $$H$$. This family is nonempty because it contains $$\mathbb N\times X$$. The set $$G$$ itself contains $$(0,b)$$ and is closed under $$H$$. Moreover,

$$
G=\{(0,b)\}\cup H(G).
$$

The two properties of $$G$$ give the inclusion from right to left. For the reverse inclusion, put $$B=\{(0,b)\}\cup H(G)$$. Since $$B\subseteq G$$, we have $$H(B)\subseteq H(G)\subseteq B$$. Thus $$B$$ belongs to the family defining the intersection and $$G\subseteq B$$.

Put $$G_n=\{x\in X\mid(n,x)\in G\}$$. Since $$0$$ lies outside the image of $$S$$, the equality above gives $$G_0=\{b\}$$. Injectivity of $$S$$ ensures that a pair in $$G$$ with first coordinate $$S(n)$$ comes from a pair in $$G$$ whose first coordinate is $$n$$. More precisely,

$$
G_{S(n)}=\{g(x)\mid x\in G_n\}.
$$

The image of a singleton under $$g$$ is again a singleton, so induction shows that each $$G_n$$ has exactly one element. Call it $$u(n)$$. The two formulas for the fibers give the required initial value and recursion step.

</details>

**Remark 1 (Induction and recursion)**

Induction proves a statement $$P(n)$$ at every index. Recursion constructs an object $$u(n)$$ at every index and shows that the defining rule determines it uniquely. If the initial value or the update depends on a parameter $$a$$, fix $$a$$, apply the theorem, and combine the resulting functions into a function of two variables.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Peano structures are isomorphic)</p>

If $$(\mathbb N',0',S')$$ also satisfies the three axioms, there is a unique bijection $$\varphi\colon\mathbb N\to\mathbb N'$$ preserving zero and successors.

$$
\varphi(0)=0',\qquad \varphi(S(n))=S'(\varphi(n)).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Recursion with initial value $$0'$$ and update $$S'$$ gives the unique function $$\varphi$$. Swapping the two structures gives $$\psi\colon\mathbb N'\to\mathbb N$$. The composite $$\psi\circ\varphi$$ preserves $$0,S$$ and therefore equals the identity on $$\mathbb N$$ by uniqueness in the recursion theorem. Likewise $$\varphi\circ\psi$$ is the identity on $$\mathbb N'$$.

</details>

### Addition, multiplication, and powers {#recursive-arithmetic}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Addition)</p>

For each $$a\in\mathbb N$$, define $$b\mapsto a+b$$ by taking $$a$$ as the initial value and $$S$$ as the update.

$$
a+0=a,\qquad a+S(b)=S(a+b).
$$

The recursion theorem gives a unique addition operation on $$\mathbb N\times\mathbb N$$. In particular $$a+1=a+S(0)=S(a+0)=S(a)$$, so from now on we write $$S(a)=a+1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Laws of addition)</p>

For all $$a,b,c\in\mathbb N$$,

$$
\begin{aligned}
0+a&=a+0=a,\\
(a+b)+c&=a+(b+c),\\
a+b&=b+a,\\
a+c=b+c&\ \Longrightarrow\ a=b,\\
a+b=0&\ \Longleftrightarrow\ a=b=0.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Zero and a successor on the left.** Induction on $$b$$ gives $$0+b=b$$ because $$0+0=0$$ and $$0+S(b)=S(0+b)$$. Similarly, $$S(a)+b=S(a+b)$$. At $$b=0$$ both sides equal $$S(a)$$, and advancing from $$b$$ to $$S(b)$$ applies $$S$$ to both sides.

**Associativity.** Induct on $$c$$. The case $$c=0$$ follows from the definition. If the identity holds at $$c$$, then

$$
(a+b)+S(c)=S((a+b)+c)=S(a+(b+c))=a+(b+S(c)).
$$

**Commutativity.** Induct on $$b$$ with base case $$a+0=0+a$$. From $$a+b=b+a$$ we get $$a+S(b)=S(a+b)=S(b+a)=S(b)+a$$.

**Cancellation and a zero sum.** For cancellation, induct on $$c$$. At $$c=0$$ the equality already says $$a=b$$. If $$a+S(c)=b+S(c)$$, injectivity of $$S$$ gives $$a+c=b+c$$, and the induction hypothesis gives $$a=b$$. If $$b\ne0$$ then $$b=S(k)$$ for some $$k$$, so $$a+b=S(a+k)\ne0$$. Thus $$a+b=0$$ forces $$b=0$$ and then $$a=0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Multiplication and exponentiation)</p>

Fix $$a\in\mathbb N$$. To define $$b\mapsto ab$$, start at $$0$$ and repeatedly add $$a$$. To define $$b\mapsto a^b$$, start at $$1$$ and repeatedly multiply by $$a$$.

$$
\begin{aligned}
a\cdot0&=0,& a(b+1)&=ab+a,\\
a^0&=1,& a^{b+1}&=a^b a.
\end{aligned}
$$

Here $$0^0=1$$ by the definition of powers with natural exponents.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Laws of multiplication)</p>

For all $$a,b,c\in\mathbb N$$,

$$
\begin{aligned}
0a&=a0=0,& 1a&=a1=a,\\
ab&=ba,& (ab)c&=a(bc),\\
a(b+c)&=ab+ac,& (a+b)c&=ac+bc,\\
ab=0&\ \Longleftrightarrow\ (a=0\lor b=0).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**The roles of $$0$$ and $$1$$.** The definition gives $$a0=0$$ and $$a1=a0+a=a$$. Induction on $$b$$ gives $$0b=0$$ because $$0(b+1)=0b+0$$.

**Commutativity.** First, $$(a+1)b=ab+b$$ by induction on $$b$$. At $$b=0$$ both sides equal $$0$$. The next step is

$$
(a+1)(b+1)=(a+1)b+(a+1)=(ab+b)+(a+1)=a(b+1)+(b+1).
$$

Now if $$ab=ba$$, then $$a(b+1)=ab+a=ba+a=(b+1)a$$. The base case $$a0=0a$$ completes the induction, and commutativity also gives $$1a=a$$ from $$a1=a$$.

**Distributivity and associativity.** Induction on $$c$$ gives $$a(b+c)=ab+ac$$. Both sides equal $$ab$$ at $$c=0$$. In the induction step, $$a(b+(c+1))=a(b+c)+a=(ab+ac)+a=ab+a(c+1)$$. Commutativity gives the other distributive law. For associativity, both sides equal $$0$$ at $$c=0$$. If $$(ab)c=a(bc)$$, then

$$
(ab)(c+1)=(ab)c+ab=a(bc)+ab=a(bc+b)=a(b(c+1)).
$$

Finally, if $$a,b\ne0$$, write $$b=k+1$$. Then $$ab=ak+a\ne0$$ because a sum can vanish only when both summands are zero.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Laws of powers)</p>

For $$a,b,m,n\in\mathbb N$$,

$$
a^{m+n}=a^m a^n,\qquad (a^m)^n=a^{mn},\qquad (ab)^n=a^n b^n.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Induct on $$n$$. All base cases follow from $$x^0=1$$. For the first identity, $$a^{m+(n+1)}=a^{m+n}a=(a^m a^n)a=a^m a^{n+1}$$. For the second, the first identity gives $$(a^m)^{n+1}=(a^m)^n a^m=a^{mn}a^m=a^{m(n+1)}$$. For the last, $$a^n b^n(ab)=(a^n a)(b^n b)$$ by associativity and commutativity of multiplication.

</details>

**Example 2 (A sum of consecutive odd numbers)**

Put $$T_0=0$$ and $$T_{n+1}=T_n+(2n+1)$$. We prove $$T_n=n^2$$ by induction. The base case is $$T_0=0^2$$. If $$T_n=n^2$$, then

$$
T_{n+1}=n^2+(2n+1)=(n+1)^2.
$$

Thus the sum of the first $$n$$ positive odd numbers is $$n^2$$.

## 2. The natural order {#natural-order}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Order defined by addition)</p>

For $$a,b\in\mathbb N$$, write $$a\le b$$ if adding some natural number to $$a$$ gives $$b$$. Write $$a<b$$ if $$a\le b$$ and $$a\ne b$$.

$$
\begin{aligned}
a\le b&\quad\Longleftrightarrow\quad \exists d\in\mathbb N,\ b=a+d,\\
a<b&\quad\Longleftrightarrow\quad \exists d\in\mathbb N_{>0},\ b=a+d.
\end{aligned}
$$

Cancellation makes $$d$$ unique when it exists. We then write $$d=b-a$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The natural order is total)</p>

The relation $$\le$$ on $$\mathbb N$$ is reflexive, antisymmetric, transitive, and every pair is comparable. Zero is the least element, and $$\mathbb N$$ has no greatest element. Moreover,

$$
a<b\quad\Longleftrightarrow\quad a+1\le b.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Reflexivity follows from $$a=a+0$$. If $$b=a+d$$ and $$c=b+e$$, then $$c=a+(d+e)$$, giving transitivity. If also $$a=b+e$$, then $$a=a+(d+e)$$, so cancellation gives $$d+e=0$$. Thus $$d=e=0$$ and $$a=b$$, proving antisymmetry.

For totality, first observe that $$a\le b$$ is equivalent to $$a+1\le b+1$$. Indeed, $$b=a+d$$ is equivalent to $$b+1=(a+1)+d$$ by the addition laws and cancellation. Now induct on $$a$$ for the statement “$$a$$ is comparable with every $$b$$.” At $$a=0$$ this follows from $$b=0+b$$. For the step, $$a+1$$ is comparable with $$0$$. If $$b\ne0$$, write $$b=b'+1$$. The induction hypothesis compares $$a$$ with $$b'$$, and adding $$1$$ compares $$a+1$$ with $$b$$.

Finally, $$a<b$$ holds precisely when $$b=a+d$$ with $$d\ne0$$. Writing $$d=k+1$$ gives $$b=(a+1)+k$$, so $$a+1\le b$$. Conversely, $$b=(a+1)+k$$ gives $$b=a+(k+1)$$ with a nonzero added term. In particular $$a<a+1$$ for every $$a$$, so there is no greatest element.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Compatibility with addition and multiplication)</p>

For $$a,b,c\in\mathbb N$$, if $$a\le b$$ then $$a+c\le b+c$$ and $$ac\le bc$$. If $$a<b$$ then $$a+c<b+c$$, and when $$c>0$$ we also have $$ac<bc$$. Consequently $$ac=bc$$ with $$c>0$$ implies $$a=b$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$b=a+d$$. Then $$b+c=(a+c)+d$$ and $$bc=ac+dc$$. If $$a<b$$, then $$d\ne0$$. When $$c>0$$, the product $$dc$$ is also nonzero by the multiplication laws. Finally, if $$a\ne b$$, totality gives $$a<b$$ or $$b<a$$. Multiplying by $$c>0$$ preserves strict inequality, so the products differ.

</details>

### Least and greatest elements and integer intervals {#least-and-greatest-elements}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Least-element principle)</p>

Every nonempty subset of $$\mathbb N$$ has a least element in the natural order.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$A\subseteq\mathbb N$$ be nonempty, and let $$L$$ be its set of lower bounds in $$\mathbb N$$. Then $$0\in L$$. For any $$a\in A$$, $$a+1\notin L$$, so $$L\ne\mathbb N$$. By the induction axiom, $$L$$ cannot be closed under succession. Thus some $$m\in L$$ satisfies $$m+1\notin L$$.

If $$m\notin A$$, then for every $$a\in A$$, $$m\in L$$ implies $$m\le a$$ and $$m\ne a$$. Thus $$m<a$$, so $$m+1\le a$$ and $$m+1\in L$$, a contradiction. Therefore $$m$$ belongs to $$A$$ and is a lower bound of $$A$$, so $$m=\min A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Greatest element of a bounded set)</p>

Every nonempty subset of $$\mathbb N$$ that is bounded above has a greatest element.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The upper bounds of $$A$$ form a nonempty set, so they have a least member $$M$$. If $$M=0$$ then $$A=\{0\}$$. If $$M>0$$ then $$M-1$$ fails to be an upper bound. Thus some $$a\in A$$ satisfies $$M-1<a\le M$$. Discreteness gives $$M\le a$$, so $$a=M$$. Hence $$M\in A$$ and is its greatest element.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Integer intervals and rays)</p>

A subset $$I\subseteq\mathbb N$$ is an interval in the order if whenever $$a,b\in I$$ and $$a\le n\le b$$, we have $$n\in I$$. Write

$$
[a,b]_{\mathbb N}=\{n\in\mathbb N\mid a\le n\le b\},
\qquad
[a,\infty)_{\mathbb N}=\{n\in\mathbb N\mid a\le n\}.
$$

Every nonempty interval has a least element $$a$$. If it is bounded above, it has a greatest element $$b$$ and equals $$[a,b]_{\mathbb N}$$. If it is unbounded above, then for each $$n\ge a$$ some $$b\in I$$ satisfies $$b\ge n$$. Hence $$n\in I$$ and $$I=[a,\infty)_{\mathbb N}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Strong induction and the least counterexample)</p>

If, for every $$n\in\mathbb N$$, the truth of $$P(k)$$ for all $$k<n$$ implies $$P(n)$$, then $$P(n)$$ holds for all $$n\in\mathbb N$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If a counterexample exists, take the least one $$n$$. Every $$k<n$$ satisfies $$P(k)$$, so the hypothesis gives $$P(n)$$, a contradiction. At $$n=0$$, the condition on all $$k<0$$ holds vacuously.

</details>

**Remark 2 (Induction on intervals and infinite descent)**

To induct from $$a$$ onward, apply ordinary induction to $$P(a+n)$$. On $$[a,b]_{\mathbb N}$$, it is enough to check $$P(a)$$ and the step $$P(n)\Rightarrow P(n+1)$$ for $$a\le n<b$$. Any least counterexample would lie above $$a$$ and would be ruled out by the step from its predecessor. Starting at $$b$$ with the step $$P(n)\Rightarrow P(n-1)$$ for $$a<n\le b$$ gives the analogous argument using a greatest counterexample.

The least-element principle also rules out an infinite strictly decreasing sequence $$u_0>u_1>\cdots$$ in $$\mathbb N$$. If $$u_j$$ is the least value in the sequence, then $$u_{j+1}<u_j$$ contradicts its minimality.

### Exact division and Euclidean division {#euclidean-division}

Let $$a\in\mathbb N$$ and $$b\in\mathbb N_{>0}$$. We say that $$b$$ divides $$a$$, written $$b\mid a$$, if there exists $$q\in\mathbb N$$ with $$a=bq$$. When it exists, the exact quotient $$q$$ is unique by multiplicative cancellation.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Euclidean division)</p>

For each $$a\in\mathbb N$$ and $$b\in\mathbb N_{>0}$$, there is a unique pair $$(q,r)\in\mathbb N\times\mathbb N$$ satisfying

$$
a=bq+r,\qquad 0\le r<b.
$$

The number $$q$$ is the quotient and $$r$$ is the remainder.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Existence.** Since $$b\ge1$$, we have $$b(a+1)\ge a+1>a$$. The set $$\{m\in\mathbb N\mid bm>a\}$$ is nonempty and therefore has a least element $$m_0$$. We have $$m_0>0$$ because $$b\cdot0=0\le a$$. Put $$q=m_0-1$$. The choice of $$m_0$$ gives

$$
bq\le a<b(q+1)=bq+b.
$$

The first inequality allows us to set $$r=a-bq$$. The second becomes $$bq+r<bq+b$$, so $$r<b$$ by totality and compatibility with addition.

**Uniqueness.** Suppose $$(q,r)$$ and $$(q',r')$$ both satisfy the conditions. If $$q<q'$$, then $$q+1\le q'$$ and

$$
a=bq+r<b(q+1)\le bq'\le bq'+r'=a,
$$

a contradiction. Swapping the pairs rules out $$q'<q$$. Hence $$q=q'$$, and cancellation of $$bq$$ in $$bq+r=bq+r'$$ gives $$r=r'$$.

</details>

**Example 3 (Reading quotient and remainder from consecutive multiples)**

We have $$6\cdot4=24\le29<30=6\cdot5$$, so dividing $$29$$ by $$6$$ gives quotient $$4$$ and remainder $$29-24=5$$. Exact division occurs precisely when the remainder is zero.

## 3. Finite, infinite, and countable sets {#finite-infinite-countable}

### Finite sets and their cardinality {#finite-cardinality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Finite and infinite sets)</p>

For $$n\in\mathbb N$$, set $$[n]=\{k\in\mathbb N\mid 1\le k\le n\}$$, so $$[0]=\varnothing$$. A set $$A$$ is **finite** if there is a bijection $$[n]\to A$$ for some $$n\in\mathbb N$$. If there is no such $$n$$, then $$A$$ is **infinite**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Comparing finite initial segments)</p>

There is an injection $$[p]\to[q]$$ if and only if $$p\le q$$. Consequently $$[p]$$ and $$[q]$$ admit a bijection if and only if $$p=q$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$p\le q$$, the inclusion $$[p]\subseteq[q]$$ is injective. For the converse, induct on $$p$$. The case $$p=0$$ holds since $$0\le q$$ for every $$q$$.

Suppose $$f\colon[p+1]\to[q]$$ is injective. Then $$q\ge1$$. If $$f(p+1)\ne q$$, swap $$f(p+1)$$ and $$q$$ in the target and fix all other elements. Composing with this permutation gives an injection sending $$p+1$$ to $$q$$. If $$f(p+1)=q$$, keep $$f$$ itself.

Restricting this injection to $$[p]$$ leaves all images different from $$q$$, giving an injection $$[p]\to[q-1]$$. The induction hypothesis gives $$p\le q-1$$, hence $$p+1\le q$$. If there is a bijection between the two intervals, injectivity in both directions gives $$p=q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Cardinality of a finite set)</p>

If $$A$$ is finite, the number $$n$$ for which $$[n]$$ is in bijection with $$A$$ is unique. We call it the cardinality of $$A$$ and write $$\lvert A\rvert=n$$. In particular $$\lvert\varnothing\rvert=0$$.

Indeed, if there are two enumerations $$[p]\to A$$ and $$[q]\to A$$, composing the first bijection with the inverse of the second gives a bijection $$[p]\to[q]$$. The preceding theorem gives $$p=q$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Injections, surjections, and bijections between finite sets)</p>

Let $$A,B$$ be finite with $$\lvert A\rvert=p$$ and $$\lvert B\rvert=q$$. There is an injection $$A\to B$$ exactly when $$p\le q$$. If $$B\ne\varnothing$$, there is a surjection $$A\to B$$ exactly when $$p\ge q$$. There is a bijection $$A\to B$$ exactly when $$p=q$$. For a self-map of a finite set, injectivity, surjectivity, and bijectivity are equivalent.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Use the enumerating bijections to reduce to $$[p]$$ and $$[q]$$. The claims about injections and bijections follow from the comparison theorem. If $$f\colon[p]\to[q]$$ is surjective, every fiber is nonempty. Taking the least element of each fiber gives an injection $$[q]\to[p]$$ because distinct fibers are disjoint. Thus $$q\le p$$. Conversely, if $$1\le q\le p$$, the map $$k\mapsto\min\{k,q\}$$ is surjective onto $$[q]$$.

If an injective self-map of $$[p]$$ missed an element, relabeling the target without that element would give an injection $$[p]\to[p-1]$$, contradicting the comparison theorem. If a surjective self-map sent two distinct elements to the same value, deleting one of those inputs would preserve surjectivity. Relabeling the source would give a surjection $$[p-1]\to[p]$$, again a contradiction. When $$p=0$$ the only map is the empty function, which is bijective.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Subsets of finite sets)</p>

If $$C\subseteq A$$ and $$A$$ is finite, then $$C$$ is finite, $$\lvert C\rvert\le\lvert A\rvert$$, and equality holds precisely when $$C=A$$. In particular, a subset of $$\mathbb N$$ is finite if and only if it is bounded above in $$\mathbb N$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

To prove that every subset of $$[p]$$ is finite, induct on $$p$$. For $$p=0$$ the only subset is empty. A subset of $$[p+1]$$ either lies in $$[p]$$ or is obtained by adjoining $$p+1$$ to a subset of $$[p]$$. In the latter case, extend the enumeration by one new index. Thus all subsets of $$[p+1]$$ are finite. Transporting the result along a bijection $$[p]\to A$$ proves it for $$C$$.

The inclusion $$C\hookrightarrow A$$ gives the cardinality inequality. If the cardinalities are equal, this injection between finite sets of the same size is surjective, so $$C=A$$. A subset of $$\mathbb N$$ bounded above by $$M$$ lies in $$\{0,1,\ldots,M\}$$, which is finite by the bijection $$k\mapsto k-1$$ from $$[M+1]$$. Conversely, a nonempty finite list of natural numbers has an upper bound, for instance the sum of the listed numbers. The empty set is also bounded above.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Cardinality of unions and products)</p>

For finite sets $$A,B$$, both $$A\cup B$$ and $$A\times B$$ are finite, and

$$
\begin{aligned}
\lvert A\cup B\rvert&=\lvert A\rvert+\lvert B\rvert-\lvert A\cap B\rvert,\\
\lvert A\times B\rvert&=\lvert A\rvert\lvert B\rvert.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For disjoint sets, enumerate all of $$A$$ first, then shift the indices of $$B$$ by $$\lvert A\rvert$$. This gives a bijection onto $$[\lvert A\rvert+\lvert B\rvert]$$. For arbitrary sets, split their union into the disjoint parts $$A\setminus B$$, $$B\setminus A$$, and $$A\cap B$$. The sum $$\lvert A\rvert+\lvert B\rvert$$ counts the intersection twice, so subtract it once.

For the product, put $$p=\lvert A\rvert$$ and $$q=\lvert B\rvert$$. If either is zero, the product is empty. Otherwise enumerate $$A,B$$ by $$[p],[q]$$ and send $$(i,j)$$ to $$q(i-1)+j\in[pq]$$. For each $$k\in[pq]$$, divide $$k-1$$ by $$q$$ to obtain a quotient $$t<p$$ and remainder $$r<q$$. The unique pair that produces $$k$$ is $$(t+1,r+1)$$, proving bijectivity.

</details>

**Example 4 (The pigeonhole principle in a counting problem)**

If $$q+1$$ objects are placed in $$q$$ boxes with $$q\ge1$$, some box contains at least two objects. If each box contained at most one object, the assignment of objects to boxes would give an injection $$[q+1]\to[q]$$, which the comparison theorem rules out.

### Countability and enumeration {#countability}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Equinumerous, countably infinite, and at most countable sets)</p>

Two sets $$A,B$$ are **equinumerous** if there is a bijection $$A\to B$$. A set is **countably infinite** if it is equinumerous with $$\mathbb N$$. It is **at most countable** if it is finite or countably infinite.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Infinitude of the natural numbers)</p>

The set $$\mathbb N$$ is infinite. With the axiom of choice, a set $$A$$ is infinite if and only if there is an injection $$\mathbb N\to A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The map $$S\colon\mathbb N\to\mathbb N$$ is injective and misses $$0$$. If $$\mathbb N$$ were finite, every injective self-map would be surjective, a contradiction. An injection of $$\mathbb N$$ into a finite set $$A$$ would likewise make $$\mathbb N$$ bijective with a finite subset of $$A$$.

Conversely, use the axiom of choice to obtain a choice function $$c$$ on the nonempty subsets of $$A$$. Start with $$D_0=\varnothing$$. At stage $$n$$, set $$x_n=c(A\setminus D_n)$$ and $$D_{n+1}=D_n\cup\{x_n\}$$. Each $$D_n$$ is finite, so $$A\setminus D_n$$ is nonempty. The recursion theorem on the set of finite subsets of $$A$$ constructs the sequence $$D_n$$. By construction, $$x_n$$ differs from every $$x_k$$ with $$k<n$$, so $$n\mapsto x_n$$ is injective.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Increasing enumeration of an infinite subset of the naturals)</p>

If $$A\subseteq\mathbb N$$ is infinite, there is a unique strictly increasing bijection $$u\colon\mathbb N\to A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The set $$A$$ is unbounded above, since bounded subsets of $$\mathbb N$$ are finite. We can therefore define

$$
u(0)=\min A,\qquad u(n+1)=\min\{a\in A\mid a>u(n)\}.
$$

The construction makes $$u$$ strictly increasing. Since $$u(0)\ge0$$ and $$u(n+1)\ge u(n)+1$$, induction gives $$u(n)\ge n$$. Suppose some $$a\in A$$ is missing from the image. Then $$u(n)>a$$ for some index $$n$$. Take the least such index. It is positive because $$u(0)=\min A$$, and $$u(n-1)<a<u(n)$$. This contradicts the choice of $$u(n)$$ as the least element of $$A$$ above $$u(n-1)$$.

Any strictly increasing bijection onto $$A$$ must send $$0$$ to $$\min A$$. After enumerating through $$u(n)$$, it must send $$n+1$$ to the least remaining element. Thus every such bijection satisfies the same recursion, giving uniqueness.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Recognizing at most countable sets)</p>

A set $$A$$ is at most countable exactly when there is an injection $$A\to\mathbb N$$. Consequently every subset and every image of an at most countable set is at most countable.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

A finite set admits a bijection with $$[n]\subseteq\mathbb N$$, and a countably infinite set admits a bijection with $$\mathbb N$$. Conversely, an injection into $$\mathbb N$$ identifies $$A$$ with its image. That image is either finite or countably infinite by increasing enumeration.

For subsets, restrict the injection. For images, let $$f\colon A\to B$$ and let $$i\colon A\to\mathbb N$$ be injective. To each $$y\in f(A)$$ assign the least member of $$\{i(a)\mid f(a)=y\}$$. Distinct values of $$y$$ have disjoint index sets, so this assignment is an injection into $$\mathbb N$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Products and unions of at most countable sets)</p>

The product $$\mathbb N\times\mathbb N$$ is countably infinite. Every finite product of at most countable sets is at most countable. The union of an at most countable family of at most countable sets is at most countable once an injection into $$\mathbb N$$ has been chosen for each member of the family.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Consider $$\pi(a,b)=2^a(2b+1)$$ from $$\mathbb N\times\mathbb N$$ into $$\mathbb N_{>0}$$. For each $$m>0$$, take the largest exponent $$a$$ such that $$2^a\mid m$$. It exists because $$2^0=1$$ and induction gives $$2^a\ge a+1$$, so $$2^a\mid m$$ implies $$a\le m-1$$. The quotient $$m/2^a$$ must be odd, since an even quotient would imply $$2^{a+1}\mid m$$. Thus $$m=2^a(2b+1)$$ for some $$b\in\mathbb N$$.

If two representations had different exponents, canceling the smaller power of $$2$$ would make an odd number equal to an even one. Thus the exponents are equal, and then the odd factors and the values of $$b$$ are equal. So $$\pi$$ is bijective. The map $$m\mapsto m-1$$ identifies $$\mathbb N_{>0}$$ with $$\mathbb N$$.

For a product of two at most countable sets, apply an injection into $$\mathbb N$$ in each coordinate to embed the product into $$\mathbb N\times\mathbb N$$. Iterate this argument for finite products. For the union, index the family by $$I\subseteq\mathbb N$$, and write $$i_j\colon A_j\to\mathbb N$$ for the chosen injection. For each $$x\in\bigcup_{j\in I}A_j$$, set $$j_x=\min\{j\in I\mid x\in A_j\}$$. The map

$$
x\longmapsto (j_x,i_{j_x}(x))
$$

is injective into $$\mathbb N\times\mathbb N$$. Two elements with the same image lie in the same set $$A_{j_x}$$ and have the same image under an injection, so they are equal.

</details>

**Remark 3 (Choice in countable unions)**

If each member of the family already comes with an enumeration, the proof uses those enumerations directly. If we only know that each set is at most countable, countable choice supplies the required family of injections.

**Example 5 (Encoding a pair of natural numbers)**

The pair $$(3,2)$$ maps to $$2^3(2\cdot2+1)=40$$. To decode it, repeatedly divide $$40$$ by $$2$$ until reaching the odd number $$5$$. There are three divisions, giving first coordinate $$3$$. The second coordinate is $$(5-1)/2=2$$.

### Comparing infinite cardinalities {#infinite-cardinality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Cantor–Schröder–Bernstein)</p>

If there are injections $$f\colon A\to B$$ and $$g\colon B\to A$$, then there is a bijection $$A\to B$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$A_0=A\setminus g(B)$$, $$A_{n+1}=g(f(A_n))$$, and $$U=\bigcup_{n\in\mathbb N}A_n$$. Then $$g(f(U))=\bigcup_{n\in\mathbb N}A_{n+1}$$, so

$$
U=A_0\cup g(f(U)).
$$

On $$U$$ use $$f$$. On $$A\setminus U$$, since $$A_0\subseteq U$$, each $$x$$ lies in $$g(B)$$ and has a unique preimage under $$g$$. We can therefore define

$$
h(x)=
\begin{cases}
f(x),&x\in U,\\
g^{-1}(x),&x\in A\setminus U,
\end{cases}
$$

where $$g^{-1}$$ is the inverse of the bijection $$g\colon B\to g(B)$$. Each branch of $$h$$ is injective. If $$y=f(x)$$ for $$x\in U$$, then $$g(y)\in U$$, so $$y$$ cannot be the image of an input from the second branch. Thus $$h$$ is injective.

For $$y\in B$$, if $$g(y)\notin U$$ then $$h(g(y))=y$$. If $$g(y)\in U$$, it cannot belong to $$A_0$$, so it lies in $$g(f(U))$$. Then $$g(y)=g(f(x))$$ for some $$x\in U$$, and injectivity of $$g$$ gives $$y=f(x)=h(x)$$. Hence $$h$$ is surjective.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Cantor's diagonal argument and the power set)</p>

For every set $$A$$, there is no surjection $$A\to\mathcal P(A)$$. In particular, $$\mathcal P(\mathbb N)$$ is infinite and uncountable.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$f\colon A\to\mathcal P(A)$$. Put $$D=\{a\in A\mid a\notin f(a)\}$$. Then $$D\in\mathcal P(A)$$. If $$D=f(d)$$ for some $$d\in A$$, then

$$
d\in D\quad\Longleftrightarrow\quad d\notin f(d)
\quad\Longleftrightarrow\quad d\notin D,
$$

a contradiction. Thus $$D$$ is outside the image of $$f$$. For $$A=\mathbb N$$, the map $$n\mapsto\{n\}$$ injects $$\mathbb N$$ into $$\mathcal P(\mathbb N)$$, making the power set infinite. The result just proved rules out any bijection onto it from $$\mathbb N$$.

</details>

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter II, § II.1 *Axiomes de Peano. Récurrence*, § II.2 *Ordre naturel dans* $$\mathbb N$$, and § II.3 *Ensembles finis, ensembles infinis. Ensembles dénombrables*, pp. 41–61. ISBN 978-2-04-016450-8. [Edition details](https://www.abebooks.com/9782040164508/Cours-mathematiques-tome-1-Alg%C3%A8bre-2040164502/plp)
