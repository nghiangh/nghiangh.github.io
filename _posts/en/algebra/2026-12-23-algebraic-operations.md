---
title: "Algebraic Operations"
slug: algebraic-operations
topics: [algebra]
order: 85
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

A binary operation tells us how to combine two elements. To calculate with more elements, we need to know when we may change the parentheses, reorder the terms, or collect them into blocks. These rules explain how to expand a product of sums in a ring, represent natural numbers by digits, and count a finite set by breaking it into parts that are easier to count.

## 2. Iterating a binary operation {#iterated-operations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (The iterated operation on a finite sequence)</p>

Let $$\star\colon M\times M\to M$$ be a binary operation and let $$(a_1,\ldots,a_n)\in M^n$$ be an ordered sequence with $$n\ge1$$. Set

$$
P_1=a_1,\qquad P_{k+1}=P_k\star a_{k+1}\quad(1\le k<n).
$$

The iterated operation gives $$P(a_1,\ldots,a_n)=P_n$$. If $$\star$$ has an identity $$e$$, set $$P()=e$$ for the empty sequence. In additive notation we write $$\sum_{k=1}^n a_k$$. In multiplicative notation we write $$\prod_{k=1}^n a_k$$ with the factors taken in increasing index order.

</div>

**Example 1 (Parentheses for a nonassociative operation)**

For subtraction on $$\mathbb Z$$ and the sequence $$(8,3,2)$$, the recursive rule gives $$P_1=8$$, $$P_2=8-3=5$$, and $$P_3=5-2=3$$. Evaluating the right-hand parentheses first gives $$8-(3-2)=7$$. Both the sequence and its parenthesization determine the result.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Associativity and grouping consecutive blocks)</p>

Suppose $$\star$$ is associative. For $$1\le i<n$$ we have

$$
P(a_1,\ldots,a_n)=P(a_1,\ldots,a_i)\star P(a_{i+1},\ldots,a_n).
$$

Thus we may split the sequence into consecutive blocks and evaluate each block first. All parenthesizations that preserve the order of the sequence give the same result.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix $$i$$ and induct on the number $$m$$ of terms in the second block. When $$m=1$$, the identity is the recursive rule. If the identity holds for a second block of $$m$$ terms, put $$B=P(a_1,\ldots,a_i)$$ and $$C=P(a_{i+1},\ldots,a_{i+m})$$. Appending $$a_{i+m+1}$$ gives

$$
(B\star C)\star a_{i+m+1}
=B\star(C\star a_{i+m+1})
=B\star P(a_{i+1},\ldots,a_{i+m+1}).
$$

This proves the two-block identity. Repeating it splits the sequence into any number of consecutive blocks. For an arbitrary parenthesization, the outermost operation divides the sequence into two consecutive blocks. Induction on the sequence length shows that each block has its recursive value. The two-block identity then gives the value of the entire sequence.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Commutativity and reordering)</p>

If $$\star$$ is associative and commutative, then for every permutation $$\sigma$$ of $$\{1,\ldots,n\}$$,

$$
P(a_{\sigma(1)},\ldots,a_{\sigma(n)})=P(a_1,\ldots,a_n).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

To exchange two neighbors, use associativity to group them into a block of length two. Commutativity preserves the value of the block, so it preserves the value of the entire sequence. Every rearrangement can be carried out by adjacent swaps. Move the desired first entry to the front by swapping it with the entries before it, then repeat on the remaining sequence until the desired order is reached.

</details>

**Remark 1 (Bound indices and the order of a product)**

Renaming a bound index from $$k$$ to $$j$$ leaves the sequence of terms unchanged. Associativity gives $$(ab)c=a(bc)$$. Exchanging the factors $$a,b$$ requires $$ab=ba$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Combining a finite family)</p>

Let $$(M,\star,e)$$ be a commutative monoid and let $$(a_i)_{i\in I}$$ be a family with finite index set $$I$$. Write $$\underset{i\in I}{\mathop{\star}}\,a_i$$ for the result of listing the indices and applying the iterated operation. The reordering theorem makes the result independent of the listing. For $$I=\varnothing$$, the value is $$e$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Grouping by a partition and the finite Fubini principle)</p>

If the $$I_\lambda$$ are pairwise disjoint and $$I=\bigcup_{\lambda\in L} I_\lambda$$, with $$I,L$$ finite, then

$$
\underset{i\in I}{\mathop{\star}}\,a_i
=
\underset{\lambda\in L}{\mathop{\star}}
\left(\underset{i\in I_\lambda}{\mathop{\star}}\,a_i\right).
$$

For addition and a finite set $$D\subseteq I\times J$$, put $$D_i=\{j\in J\mid(i,j)\in D\}$$ and $$D^j=\{i\in I\mid(i,j)\in D\}$$. Then

$$
\sum_{(i,j)\in D}a_{ij}
=\sum_{i\in I}\sum_{j\in D_i}a_{ij}
=\sum_{j\in J}\sum_{i\in D^j}a_{ij}
\qquad (I,J\text{ finite}).
$$

The analogous formula holds for products in a commutative monoid written multiplicatively.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

List the indices one block $$I_\lambda$$ at a time. The grouping theorem lets us evaluate each block and combine the results. An empty block contributes the identity. Because the listing order does not affect the result, this proves the first identity. For the set $$D$$, grouping pairs by the first coordinate gives the row sums. Grouping by the second coordinate gives the column sums. Both methods count each pair in $$D$$ exactly once.

</details>

**Example 2 (Reversing a sum over a triangular index set)**

In the region $$1\le j\le i\le n$$, fixing $$j$$ makes $$i$$ range from $$j$$ to $$n$$. The term $$j$$ therefore occurs exactly $$n-j+1$$ times.

$$
\sum_{i=1}^{n}\sum_{j=1}^{i}j
=\sum_{j=1}^{n}\sum_{i=j}^{n}j
=\sum_{j=1}^{n}j(n-j+1).
$$

## 3. Calculations in a ring {#ring-calculations}

Throughout this section, $$R$$ is a ring with identity $$1_R$$. Addition is commutative. Multiplication is associative and distributes over addition on both sides.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Distribution over finite sums)</p>

For $$a\in R$$ and a finite family $$(b_j)_{j\in J}$$ in $$R$$,

$$
a\left(\sum_{j\in J} b_j\right)=\sum_{j\in J}ab_j,\qquad
\left(\sum_{j\in J} b_j\right)a=\sum_{j\in J}b_ja.
$$

Consequently, for finite families $$(a_i)_{i\in I}$$ and $$(b_j)_{j\in J}$$,

$$
\left(\sum_{i\in I}a_i\right)\left(\sum_{j\in J}b_j\right)
=\sum_{(i,j)\in I\times J}a_i b_j.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The empty sum equals $$0_R$$. The identities $$a0_R=0_R$$ and $$0_Ra=0_R$$ follow from distributivity and additive cancellation. For example, $$a0_R=a(0_R+0_R)=a0_R+a0_R$$. For a sum with one more term $$b$$, expand $$a(S+b)=aS+ab$$ and apply the induction hypothesis to $$S$$. For right multiplication, use $$(S+b)a=Sa+ba$$. Finally, put $$B=\sum_{j\in J}b_j$$ and write

$$
\left(\sum_{i\in I}a_i\right)B
=\sum_{i\in I}a_iB
=\sum_{i\in I}\sum_{j\in J}a_i b_j
=\sum_{(i,j)\in I\times J}a_i b_j.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Expanding a product of finite sums)</p>

Let $$n\ge1$$, let $$J_1,\ldots,J_n$$ be finite index sets, and let $$a_{r,j}\in R$$ for $$j\in J_r$$. Then

$$
\prod_{r=1}^{n}\left(\sum_{j\in J_r}a_{r,j}\right)
=
\sum_{(j_1,\ldots,j_n)\in J_1\times\cdots\times J_n}
a_{1,j_1}a_{2,j_2}\cdots a_{n,j_n}.
$$

Each term chooses one element from every sum. The factors of that term retain the order $$1,\ldots,n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The case $$n=1$$ is immediate. Suppose the formula holds for $$n$$ and multiply its right-hand side by the next sum. The product-of-two-sums identity gives one term for each pair consisting of the tuple $$(j_1,\ldots,j_n)$$ and an index $$j_{n+1}$$. Join these to form $$(j_1,\ldots,j_{n+1})$$. The new factor appears on the right of the previous product, preserving the required order.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Difference of powers and finite geometric sums)</p>

For all $$a,b\in R$$ and $$n\ge1$$,

$$
a^n-b^n=\sum_{k=0}^{n-1}a^{n-1-k}(a-b)b^k.
$$

If $$ab=ba$$, put $$S=\sum_{k=0}^{n-1}a^{n-1-k}b^k$$. Then $$a^n-b^n=(a-b)S=S(a-b)$$. In particular, if $$S_n=\sum_{k=0}^{n-1}a^k$$, then

$$
(1_R-a)S_n=S_n(1_R-a)=1_R-a^n.
$$

When $$1_R-a$$ is invertible, $$S_n=(1_R-a)^{-1}(1_R-a^n)$$. In a field, for $$a\ne1$$, this is $$S_n=(1-a^n)/(1-a)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The term indexed by $$k$$ in the first sum equals $$a^{n-k}b^k-a^{n-1-k}b^{k+1}$$. The subtracted term at index $$k$$ matches the added term at index $$k+1$$. After cancellation, $$a^n-b^n$$ remains. When $$a,b$$ commute, $$a-b$$ commutes with every power of $$a$$ and $$b$$, so it can be factored out on either side. Substitute $$b=1_R$$, reverse the listing of the powers, and change the sign on both sides to obtain the geometric identity.

</details>

**Remark 2 (The case without an inverse)**

The identity $$(1_R-a)S_n=1_R-a^n$$ holds for every $$a\in R$$. Multiplication by $$(1_R-a)^{-1}$$ requires that inverse to exist. When $$a=1_R$$, direct evaluation gives $$S_n=n1_R$$, the sum of $$n$$ copies of $$1_R$$.

## 4. Finite support and positional numeration {#finite-support-and-numeration}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Support of a family and combination over its support)</p>

Let $$(M,\star,e)$$ be a commutative monoid and let $$(a_i)_{i\in I}$$ have an arbitrary index set. Its **support** is

$$
\operatorname{supp}(a)=\{i\in I\mid a_i\ne e\}.
$$

If $$\operatorname{supp}(a)$$ is finite, the family is **finitely supported**, and we set

$$
\underset{i\in I}{\mathop{\star}}\,a_i
=\underset{i\in\operatorname{supp}(a)}{\mathop{\star}}\,a_i.
$$

The formula gives $$e$$ when the support is empty. In additive notation the support consists of the indices with value different from zero. In multiplicative notation it consists of the indices with value different from one.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Grouping and combining finitely supported families)</p>

Let $$(a_i)_{i\in I}$$ have finite support. If $$I$$ is the disjoint union of the $$I_\lambda$$ for $$\lambda\in L$$, then the family of block values has finite support and

$$
\underset{i\in I}{\mathop{\star}}\,a_i
=
\underset{\lambda\in L}{\mathop{\star}}
\left(\underset{i\in I_\lambda}{\mathop{\star}}\,a_i\right).
$$

For another finitely supported family $$(b_i)_{i\in I}$$, the family $$(a_i\star b_i)_{i\in I}$$ has finite support and

$$
\underset{i\in I}{\mathop{\star}}\,(a_i\star b_i)
=
\left(\underset{i\in I}{\mathop{\star}}\,a_i\right)
\star
\left(\underset{i\in I}{\mathop{\star}}\,b_i\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Put $$S=\operatorname{supp}(a)$$. Only blocks that meet $$S$$ can have a value different from $$e$$. There are finitely many such blocks, since each element of $$S$$ belongs to exactly one block. Apply the finite grouping theorem to the sets $$S\cap I_\lambda$$ to get the first identity. For two families, use the finite set $$S\cup\operatorname{supp}(b)$$. Every index outside that set gives $$a_i\star b_i=e$$. Within the set, use associativity and commutativity to put all the $$a_i$$ in one block and all the $$b_i$$ in another.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Fubini for finitely supported families)</p>

Let $$I,J$$ be sets and let $$D\subseteq I\times J$$. If $$(a_{ij})_{(i,j)\in D}$$ has finite support in a commutative additive monoid, the sums below are all defined and equal.

$$
\sum_{(i,j)\in D}a_{ij}
=\sum_{i\in I}\ \sum_{j:\,(i,j)\in D}a_{ij}
=\sum_{j\in J}\ \sum_{i:\,(i,j)\in D}a_{ij}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each row and column contains only finitely many nonzero entries. Moreover, only finitely many rows and columns meet the support of the original family. Apply the grouping proposition to the two partitions of $$D$$ to obtain both equalities.

</details>

**Remark 3 (What finite support guarantees)**

The index set may be infinite, while the operation here still combines finitely many elements. Giving a value to a sum or product with infinite support requires an additional notion of accumulation, such as a limit in a space with suitable structure.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence and uniqueness of base expansions)</p>

Fix an integer $$q\ge2$$. Put $$D_q=\{0,1,\ldots,q-1\}$$ and let $$\mathcal D_q$$ be the set of finitely supported sequences $$(d_k)_{k\in\mathbb N}$$ with $$d_k\in D_q$$, where $$\mathbb N$$ includes zero. The map

$$
\Phi_q\colon \mathcal D_q\longrightarrow\mathbb N,\qquad
\Phi_q((d_k)_{k\in\mathbb N})=\sum_{k\ge0}d_kq^k
$$

is a bijection. For a nonzero natural number, its usual finite notation starts with the nonzero digit at the largest index.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Existence.** The number zero corresponds to the all-zero sequence. For $$N>0$$, use Euclidean division $$N=qQ+r_0$$ with $$0\le r_0<q$$. Since $$Q<N$$, strong induction gives $$Q=\sum_{k\ge0}c_kq^k$$ with finitely many nonzero digits. Multiply by $$q$$ and add $$r_0$$. The resulting sequence, with $$d_0=r_0$$ and $$d_{k+1}=c_k$$, still has finite support.

**Uniqueness.** If two sequences represent the same number, taking the remainder modulo $$q$$ gives $$d_0=d'_0$$, since both digits lie between zero and $$q-1$$. Remove the common term and divide by $$q$$ to get equality of the two shifted expansions. Repeating the argument gives $$d_1=d'_1,d_2=d'_2,\ldots$$, so the sequences agree at every index.

</details>

**Example 3 (Converting from base ten to base two)**

Divide $$45$$ and the successive quotients by $$2$$. The remainders appear from the lowest-position digit to the highest.

$$
\begin{aligned}
45&=2\cdot22+1, &22&=2\cdot11+0,\\
11&=2\cdot5+1,  &5&=2\cdot2+1,\\
2&=2\cdot1+0,   &1&=2\cdot0+1.
\end{aligned}
$$

Reading the remainders in reverse gives $$(101101)_2$$. Check by evaluating $$2^5+2^3+2^2+1=45$$. To represent a negative integer, use the expansion of its absolute value and put a minus sign in front.

## 5. Counting finite configurations {#enumeration}

### Addition, multiplication, and factorials {#counting-principles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Factorial and falling factorial)</p>

For $$n\in\mathbb N$$, put $$n!=\prod_{i=1}^{n}i$$. Thus $$0!=1$$ and $$n!=n(n-1)!$$ for $$n\ge1$$. For $$0\le k\le n$$, the **falling factorial** of $$n$$ has $$k$$ consecutive factors starting at $$n$$.

$$
n^{\underline{k}}=n(n-1)\cdots(n-k+1)=\frac{n!}{(n-k)!},
\qquad n^{\underline{0}}=1.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Counting by partitions and fibers)</p>

If a finite set $$E$$ is a disjoint union of subsets $$E_i$$, then $$\lvert E\rvert=\sum_i\lvert E_i\rvert$$. In particular, for a map $$f\colon E\to F$$ of finite sets,

$$
\lvert E\rvert=\sum_{y\in F}\bigl\lvert f^{-1}(\{y\})\bigr\rvert.
$$

If every fiber has exactly $$m$$ elements, then $$\lvert E\rvert=m\lvert F\rvert$$. For finite sets $$E_1,\ldots,E_r$$,

$$
\lvert E_1\times\cdots\times E_r\rvert=\prod_{i=1}^r\lvert E_i\rvert.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$\lvert E\rvert=\sum_{x\in E}1$$ and group the terms by their blocks in the partition. The fibers $$f^{-1}(\{y\})$$ are pairwise disjoint and cover $$E$$, so the fiber formula is an instance of the addition rule. For a product of two sets, project onto the first. Each fiber has the cardinality of the second set, which proves the multiplication rule. Induction gives the result for multiple factors. An empty product of sets contains exactly the empty tuple, matching the empty product of numbers, which is one.

</details>

### Functions, injections, and permutations {#functions-injections-permutations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Counting functions, injections, and bijections)</p>

Suppose the source has $$k$$ elements and the target has $$n$$ elements. The number of functions from source to target is $$n^k$$. The number of injections is $$n^{\underline{k}}$$ if $$k\le n$$ and zero if $$k>n$$. There are $$n!$$ bijections between two sets of size $$n$$.

Equivalently, the number of ordered selections of length $$k$$ from $$n$$ types is $$n^k$$ when repetition is allowed and $$n^{\underline{k}}$$ when the selected entries must be distinct. A permutation of an $$n$$-element set is a bijection from that set to itself.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

List the source as $$(x_1,\ldots,x_k)$$. Each function corresponds to exactly one tuple $$(f(x_1),\ldots,f(x_k))$$ in the product of $$k$$ copies of the target, giving $$n^k$$ functions. For an injection there are $$n$$ choices for the first image. After $$r$$ distinct choices, $$n-r$$ choices remain for the next image. Multiplying these counts gives $$n(n-1)\cdots(n-k+1)$$. For $$k>n$$ there are too few distinct images. When $$k=n$$, an injection uses all $$n$$ target elements and is a bijection, giving $$n!$$.

The empty source has exactly one function into any target. If both sets are empty, the counting formula uses the convention $$0^0=1$$ in this sense.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Cardinality of the power set)</p>

If $$\lvert E\rvert=n$$, then $$\lvert\mathcal P(E)\rvert=2^n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each subset $$A\subseteq E$$ determines an indicator function $$\mathbf 1_A\colon E\to\{0,1\}$$. Conversely, a function $$f$$ into $$\{0,1\}$$ determines the subset $$f^{-1}(\{1\})$$. The two constructions are inverse to one another. Apply the function count with two target values.

</details>

### Combinations and binomial coefficients {#combinations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Counting subsets of a given size)</p>

The number of $$k$$-element subsets of an $$n$$-element set is the binomial coefficient

$$
\binom nk=\frac{n^{\underline{k}}}{k!}
=\frac{n!}{k!(n-k)!}\qquad(0\le k\le n).
$$

Set $$\binom nk=0$$ when $$k<0$$ or $$k>n$$, for $$n\ge0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Send each ordered tuple of $$k$$ distinct entries to its underlying set. The fiber over a $$k$$-element subset $$S$$ consists of all listings of $$S$$, of which there are exactly $$k!$$. Multiplying the number of subsets by $$k!$$ gives the number of ordered tuples, namely $$n^{\underline{k}}$$. Dividing by $$k!$$ proves the formula. The convention $$0!=1$$ agrees with the existence of one empty subset.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Symmetry, Pascal's identity, and row sums)</p>

$$
\begin{aligned}
\binom nk&=\binom n{n-k} &&(0\le k\le n),\\
\binom nk&=\binom{n-1}{k}+\binom{n-1}{k-1} &&(n\ge1),\\
\sum_{k=0}^{n}\binom nk&=2^n &&(n\ge0).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Taking complements pairs each $$k$$-element subset with an $$(n-k)$$-element subset, giving symmetry. For Pascal's identity, fix $$x\in E$$. The $$k$$-element subsets that omit $$x$$ are $$k$$-element subsets of $$E\setminus\{x\}$$. Those containing $$x$$ correspond to $$(k-1)$$-element subsets of $$E\setminus\{x\}$$ by removing $$x$$. Add the two counts. Finally, the sizes $$k=0,\ldots,n$$ partition $$\mathcal P(E)$$, so the row sum is $$\lvert\mathcal P(E)\rvert=2^n$$.

</details>

**Remark 4 (Calculating binomial coefficients row by row)**

Start with row $$n=0$$, which contains only $$1$$. Pascal's identity constructs the next row by adding neighboring entries of the previous row, taking all out-of-row entries to be zero. For example, row $$n=4$$ is $$1,4,6,4,1$$. The factorial formula also gives

$$
\frac{\binom n{k+1}}{\binom nk}=\frac{n-k}{k+1}\qquad(0\le k<n).
$$

The ratio is greater than one when $$2k+1<n$$, equal to one when $$2k+1=n$$, and less than one when $$2k+1>n$$. Thus an even-numbered row has its largest entry in the middle, and an odd-numbered row has two equal largest entries in the middle.

### Combinations with repetition {#combinations-with-repetition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Counting nonnegative integer tuples with a prescribed sum)</p>

For $$n\ge1$$ and $$k\ge0$$,

$$
\begin{aligned}
\left\lvert\{(a_1,\ldots,a_n)\in\mathbb N^n\mid a_1+\cdots+a_n\le k\}\right\rvert
&=\binom{n+k}{n},\\
\left\lvert\{(a_1,\ldots,a_n)\in\mathbb N^n\mid a_1+\cdots+a_n=k\}\right\rvert
&=\binom{n+k-1}{n-1}=\binom{n+k-1}{k}.
\end{aligned}
$$

The second formula counts selections of $$k$$ entries from $$n$$ types with repetition allowed and order ignored. The coordinate $$a_i$$ records the number selected from type $$i$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For a tuple $$(a_1,\ldots,a_n)$$ with sum at most $$k$$, set $$s_i=i+\sum_{j=1}^i a_j$$. Since $$s_i-s_{i-1}=1+a_i$$ with $$s_0=0$$, we have $$1\le s_1<\cdots<s_n\le n+k$$. Send the original tuple to the subset $$\{s_1,\ldots,s_n\}$$. Conversely, list an $$n$$-element subset of $$\{1,\ldots,n+k\}$$ in increasing order and set $$a_i=s_i-s_{i-1}-1$$. All $$a_i$$ are nonnegative and their sum is $$s_n-n\le k$$. The constructions are inverse to each other, proving the first formula.

If the sum is exactly $$k$$, then $$s_n=n+k$$. The final point is fixed, leaving a choice of $$n-1$$ elements from $$\{1,\ldots,n+k-1\}$$. Counting these subsets gives the second formula.

</details>

**Example 4 (Distributing identical objects and counting monomials)**

There are $$\binom{6+3-1}{3-1}=\binom82=28$$ ways to distribute six identical objects among three distinct boxes. If every box must receive at least one object, put $$b_i=a_i-1$$. Then $$b_1+b_2+b_3=3$$ and $$b_i\ge0$$, leaving $$\binom52=10$$ ways. The same argument with $$n$$ boxes and $$k\ge n$$ objects gives $$\binom{k-1}{n-1}$$ ways when every box must be occupied.

Similarly, a monomial $$X_1^{a_1}\cdots X_n^{a_n}$$ has degree exactly $$k$$ when $$\sum_i a_i=k$$. There are therefore $$\binom{n+k-1}{k}$$ monomials of degree $$k$$ and $$\binom{n+k}{k}$$ monomials of degree at most $$k$$.

**Remark 5 (Choosing the counting model)**

With $$n$$ types and $$k$$ selections, first decide whether order distinguishes outcomes and whether a type may be chosen more than once. The four cases give the formulas below for $$n\ge1$$.

| Selection | Repetition allowed | Count |
| --- | --- | --- |
| Ordered | Yes | $$n^k$$ |
| Ordered | No | $$n^{\underline{k}}$$ if $$k\le n$$, zero if $$k>n$$ |
| Unordered | Yes | $$\binom{n+k-1}{k}$$ |
| Unordered | No | $$\binom nk$$ |

### Summing powers with binomial coefficients {#sums-of-powers}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Generalized binomial coefficient)</p>

For $$x\in\mathbb C$$ and $$j\in\mathbb N$$, set

$$
\binom{x}{0}=1,\qquad
\binom{x}{j}=\frac{x(x-1)\cdots(x-j+1)}{j!}\quad(j\ge1).
$$

For $$x=n\in\mathbb N$$, this definition agrees with the subset count. If $$j>n$$, the numerator contains the factor $$n-n=0$$. For fixed $$j$$, $$\binom{x}{j}$$ is a polynomial of degree $$j$$ in $$x$$ with leading coefficient $$1/j!$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Two identities for summation)</p>

For every $$x\in\mathbb C$$ and $$j\ge0$$,

$$
\begin{aligned}
\binom{x+1}{j+1}-\binom{x}{j+1}&=\binom{x}{j},\\
x\binom{x}{j}&=j\binom{x}{j}+(j+1)\binom{x}{j+1}.
\end{aligned}
$$

In particular, summing the first identity at consecutive integers gives

$$
\sum_{k=0}^{n}\binom{k}{j}=\binom{n+1}{j+1}\qquad(n\ge0).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The first identity is Pascal's identity when $$x$$ is a natural number. Both sides are polynomials in $$x$$ that agree at infinitely many points, so they are identical on $$\mathbb C$$. For the second identity, write $$x=j+(x-j)$$ and use $$(x-j)\binom{x}{j}=(j+1)\binom{x}{j+1}$$, which follows from the product definition. Finally,

$$
\sum_{k=0}^{n}\binom{k}{j}
=\sum_{k=0}^{n}\left(\binom{k+1}{j+1}-\binom{k}{j+1}\right)
=\binom{n+1}{j+1}-\binom{0}{j+1}
=\binom{n+1}{j+1}.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Expressing power sums as polynomials)</p>

Set $$c_{0,0}=1$$ and $$c_{p,j}=0$$ when $$j<0$$ or $$j>p$$. Construct the remaining coefficients by

$$
c_{p+1,j}=j(c_{p,j}+c_{p,j-1})\qquad(0\le j\le p+1).
$$

For every $$p\ge0$$, the following polynomial identity expresses a power in terms of binomial coefficients.

$$
x^p=\sum_{j=0}^{p}c_{p,j}\binom{x}{j}.
$$

For $$p\ge1$$, it follows that

$$
\sum_{k=1}^{n} k^p=\sum_{j=0}^{p}c_{p,j}\binom{n+1}{j+1}.
$$

The right-hand side is a polynomial in $$n$$ of degree $$p+1$$ with leading coefficient $$1/(p+1)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$p=0$$, the constant polynomial $$1$$ equals $$\binom{x}{0}$$. Suppose the expansion of $$x^p$$ is known. Multiply the identity by $$x$$ and apply the identity for multiplying a binomial coefficient by $$x$$.

$$
\begin{aligned}
x^{p+1}
&=\sum_{j=0}^{p}c_{p,j}
  \left(j\binom{x}{j}+(j+1)\binom{x}{j+1}\right)\\
&=\sum_{j=0}^{p+1}j(c_{p,j}+c_{p,j-1})\binom{x}{j}.
\end{aligned}
$$

In the last line, shift the index of the part containing $$\binom{x}{j+1}$$, then collect coefficients of the same polynomial. This gives the recurrence. For $$p\ge1$$, the $$k=0$$ term of the power sum is zero, so we can sum from zero to $$n$$. Interchange the two finite sums and apply the binomial summation formula.

Finally, the recurrence gives $$c_{p+1,p+1}=(p+1)c_{p,p}$$, hence $$c_{p,p}=p!$$. Only the term $$p!\binom{n+1}{p+1}$$ has degree $$p+1$$. Its leading coefficient is $$p!/(p+1)!=1/(p+1)$$.

</details>

**Example 5 (Sums of squares and cubes)**

Starting with $$c_{0,0}=1$$, the recurrence gives these coefficient rows, each beginning at $$j=0$$.

$$
\begin{array}{crrrr}
p&c_{p,0}&c_{p,1}&c_{p,2}&c_{p,3}\\ \hline
1&0&1&0&0\\
2&0&1&2&0\\
3&0&1&6&6
\end{array}
$$

The row $$p=2$$ gives $$k^2=\binom{k}{1}+2\binom{k}{2}$$. Summing the two columns and simplifying gives

$$
\begin{aligned}
\sum_{k=1}^{n}k^2
&=\binom{n+1}{2}+2\binom{n+1}{3}\\
&=\frac{n(n+1)}2+\frac{n(n+1)(n-1)}3
=\frac{n(n+1)(2n+1)}6.
\end{aligned}
$$

For $$p=3$$, apply the same calculation to the three nonzero columns.

$$
\begin{aligned}
\sum_{k=1}^{n}k^3
&=\binom{n+1}{2}+6\binom{n+1}{3}+6\binom{n+1}{4}\\
&=n(n+1)\left(\frac12+(n-1)+\frac{(n-1)(n-2)}4\right)
=\left(\frac{n(n+1)}2\right)^2.
\end{aligned}
$$

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter III, §§ III.1–III.4, pp. 86–106.
