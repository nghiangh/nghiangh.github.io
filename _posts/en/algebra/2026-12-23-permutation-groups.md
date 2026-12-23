---
title: "Permutation Groups"
slug: permutation-groups
topics: [algebra]
order: 57
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

A permutation rearranges a set by sending each element to exactly one position and using every position. Composition describes what happens when two such rearrangements are performed in succession. On a finite set, following the path of each element breaks a permutation into cycles. We use these cycles to compute order, sign, and conjugacy classes, then apply the results to the subgroups and quotients of $$S_4$$.

## 2. Symmetric groups and composition {#symmetric-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Permutations and symmetric groups)</p>

Let $$X$$ be a set. A **permutation** of $$X$$ is a bijection $$\sigma\colon X\to X$$. The permutations under composition form the **symmetric group** $$\operatorname{Sym}(X)$$. For $$[n]=\{1,\ldots,n\}$$, write $$S_n=\operatorname{Sym}([n])$$. A subgroup $$P\le\operatorname{Sym}(X)$$ is called a **permutation group** on $$X$$.

$$
(\sigma\tau)(x)=\sigma(\tau(x)),\qquad e=\operatorname{id}_X,\qquad
(\sigma\tau)^{-1}=\tau^{-1}\sigma^{-1}.
$$

Composition preserves bijectivity, is associative, and has the identity map as its neutral element. The inverse of a bijection is another bijection, giving all the group axioms. Throughout the article, compositions are read from right to left.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Relabeling and the order of a finite symmetric group)</p>

If $$f\colon X\to Y$$ is a bijection, then $$\sigma\mapsto f\sigma f^{-1}$$ is an isomorphism $$\operatorname{Sym}(X)\to\operatorname{Sym}(Y)$$. If $$\lvert X\rvert=n<\infty$$, then $$\operatorname{Sym}(X)\cong S_n$$ and $$\lvert S_n\rvert=n!$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Relabeling preserves products since $$(f\sigma f^{-1})(f\tau f^{-1})=f(\sigma\tau)f^{-1}$$. Relabeling back by $$f^{-1}$$ gives its inverse. On $$[n]$$, there are $$n$$ choices for the first image. After choosing $$j$$ distinct images, there are $$n-j$$ choices for the next one. Multiplying gives $$n!$$. When $$n=0$$, the empty map is the only permutation, in agreement with $$0!=1$$.

</details>

**Example 1 (A noncommutative permutation group)**

Take $$X=\{1,2,3\}$$, let $$\sigma$$ swap $$1$$ and $$2$$, and let $$\tau$$ swap $$2$$ and $$3$$. Applying the right-hand function first gives $$(\sigma\circ\tau)(1)=2$$ and $$(\tau\circ\sigma)(1)=3$$. The composites differ, so this group is not abelian.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Cayley's theorem)</p>

Every group $$G$$ is isomorphic to a subgroup of $$\operatorname{Sym}(G)$$. Specifically, setting $$L_g(x)=gx$$ gives an injective homomorphism $$g\mapsto L_g$$. If $$G$$ has $$n$$ elements, it is isomorphic to a subgroup of $$S_n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each $$L_g$$ is a bijection with inverse $$L_{g^{-1}}$$. Associativity gives $$L_g(L_h(x))=g(hx)=(gh)x$$, so $$L_gL_h=L_{gh}$$. If $$L_g=L_h$$, evaluating both maps at $$e_G$$ gives $$g=h$$. Thus the map is injective. If $$G$$ is finite, relabel its elements by a bijection $$G\to[n]$$.

</details>

**Remark 1 (Translation actions and cosets)**

The left action $$g\cdot x=gx$$ of $$G$$ on itself is transitive because $$(yx^{-1})\cdot x=y$$. The stabilizer of each $$x$$ is $$\{e_G\}$$ since $$gx=x$$ implies $$g=e_G$$. For $$H\le G$$, letting $$h$$ range over $$H$$ gives $$Hx$$ and $$xH$$ as the orbits of $$x$$ under left and right translation, respectively.

## 3. Orbits, cycles, and order {#cycles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Orbits and support of a permutation)</p>

Let $$\sigma\in\operatorname{Sym}(X)$$. The **orbit** of $$x\in X$$ under powers of $$\sigma$$ and the **support** of $$\sigma$$ are

$$
O_\sigma(x)=\{\sigma^k(x)\mid k\in\mathbb Z\},\qquad
\operatorname{supp}(\sigma)=\{x\in X\mid \sigma(x)\ne x\}.
$$

The relation $$y=\sigma^k(x)$$ for some $$k\in\mathbb Z$$ is an equivalence relation. The zeroth power gives reflexivity, opposite exponents give symmetry, and adding exponents gives transitivity. Thus the orbits partition $$X$$. An orbit contains one element exactly when that element is fixed.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Cycles and transpositions)</p>

Let $$a_1,\ldots,a_r$$ be distinct, with $$r\ge2$$. The **cycle** $$(a_1\,a_2\,\ldots\,a_r)$$ sends $$a_i$$ to $$a_{i+1}$$ for $$i<r$$, sends $$a_r$$ to $$a_1$$, and fixes the rest. Its support is $$\{a_1,\ldots,a_r\}$$. A cycle of length two is a **transposition**.

Rotating the list of entries keeps the same permutation. Its inverse runs in the opposite direction, namely $$(a_1\,a_r\,\ldots\,a_2)$$. When recording cycle type, we count each fixed point as a cycle of length one.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Decomposition into disjoint cycles)</p>

Every permutation of a finite set is a product of cycles with pairwise disjoint supports. The decomposition is unique up to the order of the factors and the starting point of each cycle. If the cycle lengths are $$r_1,\ldots,r_s$$, then

$$
\operatorname{ord}(\sigma)=\operatorname{lcm}(r_1,\ldots,r_s).
$$

The identity has order one and corresponds to the empty product.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix $$x\in X$$. Since $$X$$ is finite, two entries of $$x,\sigma(x),\sigma^2(x),\ldots$$ coincide. Applying an inverse power gives $$\sigma^r(x)=x$$ for some $$r>0$$. Take the least such $$r$$. Then $$x,\sigma(x),\ldots,\sigma^{r-1}(x)$$ are distinct, because an earlier repetition would give a smaller positive exponent returning $$x$$ to itself. Reducing exponents modulo $$r$$ puts every power of $$\sigma$$ applied to $$x$$ in this list.

On every orbit with at least two elements, the successive images form one cycle. The supports are distinct orbits and hence disjoint. Disjoint cycles commute because on the support of one cycle the other acts as the identity, while outside both supports they both fix the point. Their product therefore acts exactly as $$\sigma$$. The permutation determines its orbits and the order in which each is traversed, giving uniqueness.

On a cycle of length $$r_i$$, the power $$\sigma^k$$ is the identity exactly when $$r_i\mid k$$. Hence $$\sigma^k$$ fixes the entire set exactly when all the $$r_i$$ divide $$k$$. The least positive such integer is their least common multiple.

</details>

**Example 2 (The natural action of a permutation group)**

If $$P\le\operatorname{Sym}(X)$$, then $$\sigma\cdot x=\sigma(x)$$ is a faithful action of $$P$$ on $$X$$. When $$P=\langle\sigma\rangle$$, the orbit of $$x$$ is $$\{\sigma^k(x)\mid k\in\mathbb Z\}$$. For $$\sigma=(123)(45)$$ on $$\{1,2,3,4,5,6\}$$, the orbits are $$\{1,2,3\}$$, $$\{4,5\}$$, and $$\{6\}$$. They correspond to the two cycles and one fixed point of $$\sigma$$. The action is faithful because a permutation fixing every point is the identity.

A permutation group acts on ordered tuples coordinate by coordinate. The action is 2-transitive if every ordered pair of distinct points can be sent to any other such pair. For example, $$S_3$$ acts $$2$$-transitively on $$\{1,2,3\}$$ because the images of two distinct elements determine the image of the remaining one.

**Example 3 (Permutations with disjoint supports)**

In the permutation group of $$\{1,2,3,4\}$$, let $$s=(12)$$ and $$t=(34)$$. The two swaps act on disjoint pairs of points, so applying them in either order has the same effect. Thus $$st=ts$$ and $$s^2=t^2=e$$. The set $$\{e,s,t,st\}$$ is an abelian group with four elements. In fact, $$(a,b)\mapsto s^at^b$$ is an isomorphism from $$C_2\times C_2$$, where $$C_2=(\mathbb Z/2\mathbb Z,+)$$, onto this group.

**Example 4 (Reading orbits from two-line notation)**

In two-line notation, an entry on the top row is mapped to the entry directly beneath it. Consider

$$
\sigma=
\begin{pmatrix}
1&2&3&4&5&6&7\\
4&5&1&3&2&7&6
\end{pmatrix}
=(1\,4\,3)(2\,5)(6\,7).
$$

Starting at $$1$$ leads through $$4,3$$ and back to $$1$$. The next unused point is $$2$$, which goes through $$5$$ and back to $$2$$. Finally, $$6$$ and $$7$$ swap. Thus the order is $$\operatorname{lcm}(3,2,2)=6$$.

**Example 5 (Two cosets in a permutation group)**

In $$S_3=\operatorname{Sym}(\{1,2,3\})$$, let $$H=\{e,(12)\}$$ and $$x=(23)$$. Composing permutations from right to left gives

$$
xH=\{(23),(132)\},\qquad Hx=\{(23),(123)\}.
$$

The two cosets contain the same $$x$$ and are distinct sets. Each left coset has two elements, so $$[S_3:H]=6/2=3$$.

## 4. Transpositions, sign, and alternating groups {#sign-and-alternating-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Generating the symmetric group by transpositions)</p>

Every cycle of length $$r\ge2$$ has the expression

$$
(a_1\,a_2\,\ldots\,a_r)
=(a_1\,a_r)(a_1\,a_{r-1})\cdots(a_1\,a_2).
$$

Consequently every permutation of a finite set is a product of transpositions. On $$[n]$$, the adjacent transpositions $$(1\,2),(2\,3),\ldots,(n-1\,n)$$ are already enough to generate $$S_n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

In the product on the right, $$a_1$$ is sent directly to $$a_2$$. For $$2\le j<r$$, the transposition $$(a_1\,a_j)$$ sends $$a_j$$ to $$a_1$$, and the next transposition sends it to $$a_{j+1}$$. The last transposition applied sends $$a_r$$ to $$a_1$$. Points outside the support stay fixed. Apply the formula to each cycle of a permutation to get the first claim.

For a permutation of $$[n]$$, list its images in order as $$\sigma(1),\ldots,\sigma(n)$$. Move $$1$$ to the front by swapping adjacent positions, then move $$2$$ to the second position and continue. Swapping entries at positions $$i,i+1$$ amounts to composing on the right with $$(i\,i+1)$$. Thus adjacent transpositions can reduce any permutation to the identity. Each transposition is its own inverse, so reversing the steps constructs the original permutation.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Inversions and the sign of a permutation)</p>

For $$\sigma\in S_n$$, an **inversion** is a pair of indices $$i<j$$ for which $$\sigma(i)>\sigma(j)$$. Set

$$
I(\sigma)=\bigl\lvert\{(i,j)\in[n]^2\mid i<j,\ \sigma(i)>\sigma(j)\}\bigr\rvert,
\qquad \operatorname{sgn}(\sigma)=(-1)^{I(\sigma)}.
$$

A permutation is **even** if its sign is $$+1$$ and **odd** if its sign is $$-1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The sign is a homomorphism)</p>

We have $$\operatorname{sgn}(\sigma\tau)=\operatorname{sgn}(\sigma)\operatorname{sgn}(\tau)$$. Each transposition has sign $$-1$$. If a permutation is a product of $$m$$ transpositions, its sign is $$(-1)^m$$. For $$\sigma\in S_n$$ with $$c$$ cycles, counting fixed points,

$$
\operatorname{sgn}(\sigma)=(-1)^{n-c}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For a tuple of real numbers $$x=(x_1,\ldots,x_n)$$, put $$\Delta(x)=\prod_{i<j}(x_j-x_i)$$. In $$\Delta(x_{\sigma(1)},\ldots,x_{\sigma(n)})$$ every unordered pair of indices still occurs exactly once. For $$i<j$$ the factor $$x_{\sigma(j)}-x_{\sigma(i)}$$ reverses the standard order of indices exactly when $$(i,j)$$ is an inversion. Changing the sign of those factors and reordering the product gives

$$
\Delta(x_{\sigma(1)},\ldots,x_{\sigma(n)})
=\operatorname{sgn}(\sigma)\Delta(x_1,\ldots,x_n).
$$

First set $$y_i=x_{\sigma(i)}$$, then reorder $$y$$ by $$\tau$$. Calculating in two steps gives $$\operatorname{sgn}(\tau)\operatorname{sgn}(\sigma)\Delta(x)$$. The resulting tuple is $$x_{\sigma(\tau(1))},\ldots,x_{\sigma(\tau(n))}$$, so the result is also $$\operatorname{sgn}(\sigma\tau)\Delta(x)$$. Choose $$x_i=i$$ so that $$\Delta(x)\ne0$$, then cancel.

The transposition $$(a\,b)$$ with $$a<b$$ creates the inversion $$(a,b)$$ and two inversions $$(a,i),(i,b)$$ for every $$a<i<b$$. The total is $$1+2(b-a-1)$$, which is odd. Multiplicativity gives the sign of a product of transpositions. A cycle of length $$r$$ is a product of $$r-1$$ transpositions, with a fixed point contributing zero. Summing $$r-1$$ over all cycles gives $$n-c$$.

</details>

**Remark 2 (Relabeling and restrictions to invariant subsets)**

Sign is invariant under conjugation since $$\operatorname{sgn}(\tau\sigma\tau^{-1})=\operatorname{sgn}(\sigma)$$. Thus on any finite set, we may label the elements however we like to compute sign. If the set splits into two subsets invariant under $$\sigma$$, every cycle lies in one subset. Adding the exponents $$n-c$$ for the two subsets shows that the sign of $$\sigma$$ is the product of the signs of its two restrictions.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Alternating groups)</p>

The **alternating group** $$A_n$$ consists of the even permutations in $$S_n$$. For $$n\ge2$$, sign is surjective because the identity has sign $$+1$$ and a transposition has sign $$-1$$. Thus

$$
A_n=\ker(\operatorname{sgn})\trianglelefteq S_n,\qquad
[S_n:A_n]=2,\qquad \lvert A_n\rvert=\frac{n!}{2}.
$$

The two cosets of $$A_n$$ correspond to the two sign values. For $$n=0,1$$, the group $$A_n=S_n$$ contains only the identity.

</div>

**Example 6 (The sign of a product of cycles)**

The permutation $$(1\,4\,3)(2\,5)(6\,7)$$ in $$S_7$$ has three cycles and sign $$(-1)^{7-3}=+1$$. The 3-cycle contributes sign $$+1$$ and the two transpositions contribute two signs of $$-1$$. The permutation belongs to $$A_7$$.

## 5. Conjugacy classes and cycle type {#conjugacy}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conjugacy in a symmetric group)</p>

Two permutations in $$S_n$$ are conjugate exactly when they have the same number of cycles of each length, including length one. The sequence $$(m_1,\ldots,m_n)$$ of counts by length is the **cycle type**. It satisfies $$\sum_{j=1}^n j m_j=n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Conjugating a cycle by $$\tau$$ gives

$$
\tau(a_1\,\ldots\,a_r)\tau^{-1}
=(\tau(a_1)\,\ldots\,\tau(a_r)).
$$

Indeed, $$\tau(a_i)$$ is first sent back to $$a_i$$, then to $$a_{i+1}$$, and finally to $$\tau(a_{i+1})$$, with indices wrapping around. Conjugation therefore preserves each cycle length and the number of fixed points. Conversely, if two permutations have the same cycle type, match each cycle of the first with one of the same length in the second. Within each pair, map corresponding entries to one another. Since the cycles, including fixed points, partition $$[n]$$, this defines a bijection $$\tau$$. The conjugation formula sends each cycle to its matching cycle.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Size of a conjugacy class)</p>

For a cycle type $$(m_1,\ldots,m_n)$$, the number of permutations of that type is

$$
\frac{n!}{\displaystyle\prod_{j=1}^n j^{m_j}m_j!}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

List the $$n$$ elements in an order, then cut the list into blocks in nondecreasing order of length, with exactly $$m_j$$ blocks of length $$j$$. Read each block as a cycle. Each permutation of the given type arises from all lists that can be obtained by two operations. We may choose any of the $$j$$ starting points of each cycle of length $$j$$ and reorder the $$m_j$$ blocks of that length. These two operations give exactly $$j^{m_j}m_j!$$ listings at length $$j$$. Multiplying over lengths gives the number of listings per permutation. Divide $$n!$$ by this number.

</details>

## 6. The symmetric group on four elements {#symmetric-group-s4}

**Example 7 (Conjugacy classes, actions, and quotients of the symmetric group)**

Consider $$S_4=\operatorname{Sym}(\{1,2,3,4\})$$, which has $$4!=24$$ elements. The five ways to partition the four points into cycle lengths give the five conjugacy classes below. Their sizes follow from the cycle-type count.

| Representative | Cycle type | Number of elements |
| --- | --- | --- |
| $$e$$ | Identity | $$1$$ |
| $$(12)$$ | One transposition | $$\binom{4}{2}=6$$ |
| $$(12)(34)$$ | Two disjoint transpositions | $$3$$ |
| $$(123)$$ | One 3-cycle | $$\binom{4}{3}\cdot2=8$$ |
| $$(1234)$$ | One 4-cycle | $$3!=6$$ |

Put $$u=(12)(34)$$, $$v=(13)(24)$$, $$w=(14)(23)$$, and $$D=\{u,v,w\}$$. There are three ways to pair four points, giving the three elements of $$D$$. We have $$u^2=v^2=w^2=e$$ and $$uv=vu=w$$. Thus $$V=\{e,u,v,w\}$$ is a Klein four group, and $$V\trianglelefteq S_4$$ because $$D$$ is a conjugacy class. The alternating group $$A_4$$ consists of the even permutations. The sign is the determinant of the permutation matrix, hence a homomorphism, and a cycle of length $$k$$ has sign $$(-1)^{k-1}$$ by its decomposition into $$k-1$$ transpositions. The table shows that $$A_4$$ consists of $$e$$, the three elements of $$D$$, and the eight 3-cycles. It has order $$12$$ and is normal as the kernel of the sign homomorphism.

The conjugation action on $$D$$ gives a homomorphism $$\rho\colon S_4\to\operatorname{Sym}(D)$$. Conjugation by $$(12)$$ fixes $$u$$ and swaps $$v,w$$. Conjugation by $$(23)$$ swaps $$u,v$$ and fixes $$w$$. These two transpositions generate the permutation group on $$D$$, so $$\rho$$ is surjective. The subgroup $$V$$ is abelian, so all its elements fix each member of $$D$$ under conjugation. Since $$\lvert\ker\rho\rvert=24/6=4$$, we get $$\ker\rho=V$$. Apply the first isomorphism theorem to $$\rho$$, to the sign homomorphism, and to the restriction $$\rho\vert_{A_4}$$ to obtain

$$
S_4/V\cong S_3,\qquad
S_4/A_4\cong\mathbb Z/2\mathbb Z,\qquad
A_4/V\cong\mathbb Z/3\mathbb Z.
$$

For the last isomorphism, $$\rho(A_4)$$ has order $$12/4=3$$ and is therefore cyclic. In the conjugation action of $$S_4$$, the stabilizer of each of $$u,v,w$$ has order $$24/3=8$$. For example, the stabilizer of $$v=(13)(24)$$ consists precisely of the permutations preserving the partition $$\{\{1,3\},\{2,4\}\}$$. Place the four points in order around a square. The two pairs are then its diagonals. The eight symmetries of the square preserve the partition and give eight distinct permutations, so they form exactly this stabilizer.

Every normal subgroup is a union of conjugacy classes containing $$e$$. From the sizes $$1,6,3,8,6$$, the only sums that include the identity class and divide $$24$$ are $$1,4,12,24$$. The sums $$4=1+3$$ and $$12=1+3+8$$ force the classes forming $$V$$ and $$A_4$$ respectively. Thus the normal subgroups of $$S_4$$ are exactly $$\{e\}, V, A_4, S_4$$.

**Example 8 (Classifying the subgroups on four letters)**

By Lagrange's theorem, a subgroup $$H\le S_4$$ has order among $$1,2,3,4,6,8,12,24$$. Orders $$1$$, $$12$$, and $$24$$ each give one subgroup. For order $$12$$, this follows because every subgroup of index two is normal. For $$g\notin H$$, both $$gH$$ and $$Hg$$ equal the complement of $$H$$. Orders $$2$$ and $$3$$ give cyclic groups, yielding $$6+3=9$$ and $$8/2=4$$ subgroups respectively by counting generators.

**Order four.** There are $$6/2=3$$ cyclic subgroups generated by 4-cycles. If $$H$$ has no element of order four, all its nonidentity elements have order two. It follows that $$ab=(ab)^{-1}=ba$$ for all $$a,b\in H$$. If the only nonidentity elements of $$H$$ are double transpositions, then $$H=V$$. If it contains a transposition, say $$(12)$$, then $$H\subseteq C_{S_4}((12))$$. That centralizer is $$\{e,(12),(34),(12)(34)\}$$ because conjugation must preserve $$\{1,2\}$$ and its complement $$\{3,4\}$$. Both groups have four elements, so they coincide. There are three such groups, one for each partition into two pairs. This gives $$3+1+3=7$$ subgroups of order four.

**Order six.** We have $$\lvert\rho(H)\rvert=6/\lvert H\cap V\rvert$$ with $$\lvert H\cap V\rvert\in\{1,2\}$$. If the intersection had order two, $$\rho(H)$$ would have order three and cycle through $$u,v,w$$. But the unique nonidentity element of $$H\cap V$$ must be fixed by conjugation by $$H$$, since $$H\cap V$$ is the kernel of $$\rho\vert_H$$. Thus the intersection is trivial and $$\rho(H)=\operatorname{Sym}(D)$$. An element of $$H$$ whose image is a 3-cycle also has order three because $$\rho\vert_H$$ is injective. Hence the natural action of $$H$$ on the four points has an orbit with at least three points. That orbit cannot have four points since $$4\nmid6$$. Thus $$H$$ fixes the remaining point and equals its stabilizer, which has order $$3!=6$$. There are four such subgroups.

**Order eight.** Since $$\lvert\rho(H)\rvert$$ divides both $$8$$ and $$6$$, it equals $$1$$ or $$2$$. If it equaled $$1$$, then $$H\subseteq V$$, contradicting $$\lvert H\rvert=8$$. Thus $$\rho(H)$$ has order two. The preimage of this subgroup has eight elements because each fiber is a coset of $$V$$. It contains $$H$$ and hence equals $$H$$. The group $$\operatorname{Sym}(D)$$ has three subgroups of order two, each stabilizing one of $$u,v,w$$. The three order-eight subgroups of $$S_4$$ are therefore the three stabilizers for conjugation on $$D$$.

The numbers of subgroups of orders $$1,2,3,4,6,8,12,24$$ are respectively $$1,9,4,7,4,3,1,1$$, for a total of $$30$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter V, §§ V.4–V.7, pp. 168–201.
