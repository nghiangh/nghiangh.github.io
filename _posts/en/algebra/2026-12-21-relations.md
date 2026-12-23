---
title: "Relations"
slug: relations
topics: [algebra]
order: 20
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

Functions are a kind of relation. Relations describe patterns in how objects are paired under a given rule. For example, when the rule is “is less than,” the number $$5$$ is paired with $$6,7,8,9$$ in the ordered pairs $$(5,6),(5,7),(5,8),(5,9)$$. In the language of sets, these pairs are elements of the Cartesian product $$\mathbb N\times\mathbb N$$. Cartesian products therefore provide a natural way to describe relations on and between sets.

## 2. Binary relations and families of sets {#binary-relations-and-families}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Binary relation and its graph)</p>

A binary relation $$R$$ on a set $$E$$ is specified by a subset $$G_R\subseteq E\times E$$, called its graph. For $$x,y\in E$$, we write

$$
x\,R\,y\quad\Longleftrightarrow\quad (x,y)\in G_R.
$$

For $$A\subseteq E$$, the restriction to $$A$$ has graph $$G_R\cap(A\times A)$$. The converse relation $$R^{\mathrm{op}}$$ has the graph obtained by swapping the two coordinates, so $$x\,R^{\mathrm{op}}\,y\Leftrightarrow y\,R\,x$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Reflexivity, symmetry, antisymmetry, and transitivity)</p>

A relation on $$E$$ has the corresponding property when it satisfies the following condition.

- **Reflexive** if $$\forall x\in E,\ x\,R\,x$$.
- **Symmetric** if $$\forall x,y\in E,\ x\,R\,y\Rightarrow y\,R\,x$$.
- **Antisymmetric** if $$\forall x,y\in E,\ (x\,R\,y\land y\,R\,x)\Rightarrow x=y$$.
- **Transitive** if $$\forall x,y,z\in E,\ (x\,R\,y\land y\,R\,z)\Rightarrow x\,R\,z$$.
</div>

**Remark 1 (Reading properties from the graph)**

Write $$\Delta_E=\{(x,x)\mid x\in E\}$$. Reflexivity is equivalent to $$\Delta_E\subseteq G_R$$. Symmetry is equivalent to $$G_R=G_{R^{\mathrm{op}}}$$. Antisymmetry is equivalent to $$G_R\cap G_{R^{\mathrm{op}}}\subseteq\Delta_E$$. Equality has graph $$\Delta_E$$ and is both symmetric and antisymmetric.

**Example 1 (A reflexive and symmetric relation can fail transitivity)**

On $$\mathbb Z$$, set $$x\,R\,y\Leftrightarrow\lvert x-y\rvert\le 1$$. Since $$\lvert x-x\rvert=0$$ and $$\lvert x-y\rvert=\lvert y-x\rvert$$, the relation is reflexive and symmetric. But $$0\,R\,1$$ and $$1\,R\,2$$ while $$\lvert 0-2\rvert=2$$, so $$0\,R\,2$$ fails.

### Indexed families, products, and disjoint unions {#indexed-families}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Indexed family and subfamily)</p>

An indexed family $$(a_i)_{i\in I}$$ assigns exactly one element $$a_i$$ to each $$i\in I$$. It can be represented by the graph $$\{(i,a_i)\mid i\in I\}$$ or by the function $$i\mapsto a_i$$ into a set containing its values. For $$J\subseteq I$$, the subfamily $$(a_i)_{i\in J}$$ is obtained by restricting the index set to $$J$$.
</div>

**Remark 2 (Indices retain positions and repetitions)**

The families $$(a,a,b)$$ and $$(a,b,b)$$ on the same index set $$\{1,2,3\}$$ have the same set of values $$\{a,b\}$$ but differ at index $$2$$ when $$a\ne b$$. For the blocks of a partition, we use a set of blocks, so each block occurs only once.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Product and disjoint union of a family of sets)</p>

Let $$(E_i)_{i\in I}$$ be a family of sets. The product consists of families choosing one element from every factor. The disjoint union tags each element with its index to distinguish its copies.

$$
\begin{aligned}
\prod_{i\in I}E_i
  &= \{(x_i)_{i\in I}\mid \forall i\in I,\ x_i\in E_i\},\\
\bigsqcup_{i\in I}E_i
  &= \bigcup_{i\in I}\bigl(\{i\}\times E_i\bigr).
\end{aligned}
$$
</div>

**Example 2 (A shared element in a disjoint union)**

Let $$E_1=\{a,b\}$$ and $$E_2=\{b,c\}$$. In the ordinary union, $$b$$ occurs once. In the disjoint union, $$(1,b)$$ and $$(2,b)$$ are distinct. In the product $$E_1\times E_2$$, the tuple $$(b,b)$$ uses $$b$$ in both coordinates.

**Remark 3 (When the product has an element)**

For $$I\ne\varnothing$$, an empty factor makes the product empty. If every $$E_i$$ is nonempty, an element of the product is exactly a choice function. With finitely many factors, the choices can be made successively. For an arbitrary family, the conclusion that the product is nonempty uses the axiom of choice.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Disjoint cover and partition)</p>

A family $$(B_i)_{i\in I}$$ of subsets of $$E$$ is a **disjoint cover** of $$E$$ if $$\bigcup_{i\in I}B_i=E$$ and $$B_i\cap B_j=\varnothing$$ for every $$i\ne j$$. A **partition** is a set $$\mathcal B\subseteq\mathcal P(E)$$ of nonempty, pairwise disjoint blocks whose union is $$E$$.
</div>

**Example 3 (Empty blocks in an indexed family)**

The family $$(\{1\},\varnothing,\{2,3\})$$ is a disjoint cover of $$\{1,2,3\}$$. Dropping the empty block and collecting the remaining blocks gives the partition $$\{\{1\},\{2,3\}\}$$. For a partition arising from an equivalence relation, each element belongs to exactly one block.

## 3. Equivalence relations and partitions {#equivalence-relations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Equivalence relation and equivalence class)</p>

A binary relation $$\sim$$ on $$E$$ is an equivalence relation if it is reflexive, symmetric, and transitive. For $$x\in E$$, its equivalence class consists of the elements equivalent to $$x$$. Any member of the class can serve as a representative.

$$
[x]_{\sim}=\{y\in E\mid y\sim x\}.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (When two equivalence classes are equal)</p>

For all $$x,y\in E$$,

$$
x\sim y
\quad\Leftrightarrow\quad [x]_{\sim}=[y]_{\sim}
\quad\Leftrightarrow\quad [x]_{\sim}\cap[y]_{\sim}\ne\varnothing.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$x\sim y$$. If $$z\in[x]_{\sim}$$ then $$z\sim x$$, so transitivity gives $$z\sim y$$ and $$[x]_{\sim}\subseteq[y]_{\sim}$$. By symmetry, $$y\sim x$$, and the same argument gives the reverse inclusion.

If the two classes are equal, their intersection is nonempty because reflexivity gives $$x\in[x]_{\sim}$$. Finally, if $$z$$ lies in the intersection, then $$z\sim x$$ and $$z\sim y$$. Symmetry gives $$x\sim z$$, and transitivity gives $$x\sim y$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Quotient set)</p>

The quotient of $$E$$ by $$\sim$$ is the set of all equivalence classes. The three membership levels are $$x\in E$$, $$[x]_{\sim}\subseteq E$$, and $$[x]_{\sim}\in E/{\sim}$$.

$$
E/{\sim}=\{[x]_{\sim}\mid x\in E\}\subseteq\mathcal P(E).
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Equivalence classes form a partition)</p>

Every class in $$E/{\sim}$$ is nonempty, distinct classes are disjoint, and their union is $$E$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Every class $$[x]_{\sim}$$ contains $$x$$. If two classes share an element, the previous proposition makes them equal. Since each $$x\in E$$ belongs to its own class, $$E\subseteq\bigcup_{C\in E/{\sim}}C$$. The reverse inclusion holds because every class is a subset of $$E$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Correspondence between equivalence relations and partitions)</p>

Every equivalence relation determines a partition by its classes. Conversely, for each partition $$\mathcal B$$ of $$E$$, the rule

$$
x\sim_{\mathcal B}y
\quad\Longleftrightarrow\quad
\exists B\in\mathcal B,\quad x\in B\land y\in B
$$

defines the unique equivalence relation whose classes are the blocks of $$\mathcal B$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each $$x\in E$$ belongs to a block, so $$x\sim_{\mathcal B}x$$. The same-block condition is unchanged when $$x$$ and $$y$$ are swapped, giving symmetry. If $$x,y$$ lie in $$B$$ and $$y,z$$ lie in $$D$$, then $$y\in B\cap D$$. Blocks that share an element are equal, so $$x,z$$ lie in the same block. This proves transitivity.

If $$x\in B$$, its class under $$\sim_{\mathcal B}$$ equals $$B$$ because no other block contains $$x$$. Every block is nonempty and hence occurs as a class. For uniqueness, any equivalence relation with classes $$\mathcal B$$ must relate $$x$$ and $$y$$ exactly when they lie in the same block.
</details>

**Remark 4 (The finest and coarsest partitions)**

For $$E\ne\varnothing$$, equality gives the partition into singleton blocks $$\{x\}$$. The relation in which all pairs are equivalent gives a partition with one block $$E$$. If $$E=\varnothing$$, the quotient and corresponding partition are both empty.

**Example 4 (Congruence classes modulo 3)**

For $$m,n\in\mathbb Z$$, set $$m\sim n$$ if $$m-n=3k$$ for some $$k\in\mathbb Z$$. Subtracting an integer from itself gives $$0$$ and proves reflexivity. Swapping $$m,n$$ replaces $$k$$ by $$-k$$ and proves symmetry. If $$m-n=3k$$ and $$n-p=3\ell$$, then $$m-p=3(k+\ell)$$, proving transitivity.

$$
\begin{aligned}
[0]_{\sim}&=\{3k\mid k\in\mathbb Z\},\\
[1]_{\sim}&=\{3k+1\mid k\in\mathbb Z\},\\
[2]_{\sim}&=\{3k+2\mid k\in\mathbb Z\}.
\end{aligned}
$$

Every integer has a unique remainder in $$\{0,1,2\}$$ upon division by $$3$$. These three classes are therefore the three elements of the quotient $$\mathbb Z/{\sim}$$. For instance, $$[-2]_{\sim}=[1]_{\sim}=[4]_{\sim}$$.

## 4. Canonical projections and maps on quotients {#quotient-maps}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Canonical projection)</p>

The canonical projection sends each element to its equivalence class.

$$
\pi\colon E\longrightarrow E/{\sim},\qquad \pi(x)=[x]_{\sim}.
$$

The projection is surjective because every class has at least one representative. Two elements have the same image precisely when they are equivalent. For each class $$C$$, the inverse image $$\pi^{-1}(\{C\})$$ is $$C$$ itself.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (When a function factors through the quotient)</p>

Let $$f\colon E\to F$$. There is a unique $$\bar f\colon E/{\sim}\to F$$ with $$f=\bar f\circ\pi$$ if and only if $$f$$ is constant on each equivalence class. In that case,

$$
\bar f([x]_{\sim})=f(x).
$$
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$f=\bar f\circ\pi$$ and $$x\sim y$$, then $$\pi(x)=\pi(y)$$, so $$f(x)=\bar f(\pi(x))=\bar f(\pi(y))=f(y)$$.

Conversely, suppose $$f$$ is constant on each class. Define $$\bar f(C)$$ as the common value of $$f$$ on $$C$$. This value exists because $$C\ne\varnothing$$ and is unique because every representative of $$C$$ gives the same value. Thus the formula defines a function, and $$(\bar f\circ\pi)(x)=\bar f([x]_{\sim})=f(x)$$.

If $$g\colon E/{\sim}\to F$$ also satisfies $$g\circ\pi=f$$, fix an arbitrary class $$C$$ and take $$x\in C$$. Then $$g(C)=f(x)=\bar f(C)$$, so $$g=\bar f$$.
</details>

**Example 5 (Checking whether a formula depends on the representative)**

On the quotient modulo $$3$$, sending $$[n]_{\sim}$$ to the remainder of $$n$$ on division by $$3$$ defines a function, because equivalent integers have the same remainder. The rule $$[n]_{\sim}\mapsto n^2$$ fails to define a function into $$\mathbb Z$$. The single class $$[1]_{\sim}=[4]_{\sim}$$ would be sent to both $$1$$ and $$16$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Canonical factorization of a function)</p>

Let $$f\colon E\to F$$. Define $$x\sim_f y$$ if $$f(x)=f(y)$$. This is an equivalence relation, and its classes are the fibers $$f^{-1}(\{u\})$$ for $$u\in f(E)$$. Let $$\pi_f\colon E\to E/{\sim_f}$$ be the projection and $$j\colon f(E)\hookrightarrow F$$ the inclusion. There is a unique bijection $$\widetilde f\colon E/{\sim_f}\to f(E)$$ such that

$$
E \xrightarrow{\ \pi_f\ } E/{\sim_f}
  \xrightarrow{\ \widetilde f\ } f(E)
  \xrightarrow{\ j\ } F,
\qquad
f=j\circ\widetilde f\circ\pi_f.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Reflexivity, symmetry, and transitivity of $$\sim_f$$ follow from the corresponding properties of equality on $$F$$. The class of $$x$$ consists of the elements with value $$f(x)$$, so it is the fiber over $$f(x)$$. Corestricting $$f$$ to $$f(E)$$ and applying the preceding theorem gives the unique map $$\widetilde f([x]_{\sim_f})=f(x)$$.

This map is surjective because every $$u\in f(E)$$ is $$f(x)$$ for some $$x$$. If $$\widetilde f([x]_{\sim_f})=\widetilde f([y]_{\sim_f})$$, then $$f(x)=f(y)$$, so $$x\sim_f y$$ and the classes are equal. Thus $$\widetilde f$$ is injective and hence bijective. Finally $$j(\widetilde f(\pi_f(x)))=j(f(x))=f(x)$$.
</details>

**Example 6 (Quotienting by distance from the origin)**

Consider $$f\colon\mathbb R\to\mathbb R$$ with $$f(x)=\lvert x\rvert$$. The class of $$0$$ is $$\{0\}$$. The class of each $$x\ne0$$ is $$\{x,-x\}$$. The map $$\widetilde f$$ matches each class to exactly one number in $$[0,\infty)$$. For instance, $$\{-2,2\}$$ corresponds to $$2$$. Following this with the inclusion $$[0,\infty)\hookrightarrow\mathbb R$$ recovers the original function $$f$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Restricting an equivalence relation to a subset)</p>

Let $$A\subseteq E$$ and let $$\sim_A$$ be the restriction of $$\sim$$ to $$A$$. Then $$\sim_A$$ is an equivalence relation and, for $$a\in A$$,

$$
[a]_{\sim_A}=A\cap[a]_{\sim}.
$$

The map $$\iota_A\colon A/{\sim_A}\to E/{\sim}$$ given by $$[a]_{\sim_A}\mapsto[a]_{\sim}$$ is injective. Its image consists exactly of the classes in $$E$$ that intersect $$A$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The three equivalence properties continue to hold when their variables range only over $$A$$. The formula for the restricted class follows because $$b\in[a]_{\sim_A}$$ holds precisely when $$b\in A$$ and $$b\sim a$$. If two representatives $$a,a'\in A$$ lie in the same restricted class, then $$a\sim a'$$, so they give the same class in $$E$$. Conversely, $$[a]_{\sim}=[a']_{\sim}$$ makes their intersections with $$A$$ equal, proving injectivity. If a class $$C$$ in $$E/{\sim}$$ has $$a\in C\cap A$$, then $$\iota_A([a]_{\sim_A})=C$$. Every class in the image meets $$A$$ because it contains its representative $$a\in A$$.
</details>

## 5. Order relations {#order-relations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Partial, total, and strict orders)</p>

A relation $$\preceq$$ is a **partial order** on $$E$$ if it is reflexive, antisymmetric, and transitive. Then $$(E,\preceq)$$ is a partially ordered set. If every pair of elements is comparable, meaning $$x\preceq y$$ or $$y\preceq x$$, the order is **total**. Its strict part is written

$$
x\prec y\quad\Longleftrightarrow\quad x\preceq y\land x\ne y.
$$

The relation $$\prec$$ is irreflexive and transitive. Indeed, if $$x\prec y\prec z$$, then $$x\preceq z$$. If $$x=z$$, then $$y\preceq x$$ and $$x\preceq y$$ give $$x=y$$, contradicting $$x\prec y$$. Therefore $$x\prec z$$.
</div>

**Remark 5 (Terminology for partial orders)**

Here a total order is a special case of a partial order. The textbook uses *ordre partiel* for the case with at least one incomparable pair. The statements below use the convention that includes total orders.

**Example 7 (Three ways to order elements)**

The usual order $$\le$$ on $$\mathbb R$$ is total. Inclusion $$\subseteq$$ on $$\mathcal P(\{1,2\})$$ is a partial order, and $$\{1\}$$ and $$\{2\}$$ are incomparable. On $$\mathbb N_{>0}$$, write $$a\mid b$$ if $$b=ak$$ for some $$k\in\mathbb N_{>0}$$. We have $$a\mid a$$ because $$a=a\cdot1$$. If $$b=ak$$ and $$a=b\ell$$, then $$k\ell=1$$, giving $$k=\ell=1$$ and $$a=b$$. If $$b=ak$$ and $$c=b\ell$$, then $$c=a(k\ell)$$. Divisibility is therefore a partial order. The elements $$2$$ and $$3$$ are incomparable in this order.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Induced and reverse orders)</p>

If $$A\subseteq E$$, the restriction of $$\preceq$$ to $$A$$ is an order, called the induced order. If the order on $$E$$ is total, the induced order is total as well. The reverse relation $$\preceq^{\mathrm{op}}$$ given by $$x\preceq^{\mathrm{op}}y\Leftrightarrow y\preceq x$$ is also an order on $$E$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For the induced order, the properties are preserved when the variables are restricted to $$A$$. For the reverse order, reflexivity is unchanged, and $$x\preceq^{\mathrm{op}}y\preceq^{\mathrm{op}}x$$ gives $$y\preceq x\preceq y$$, so $$x=y$$. If $$x\preceq^{\mathrm{op}}y\preceq^{\mathrm{op}}z$$, then $$z\preceq y\preceq x$$, hence $$z\preceq x$$ and $$x\preceq^{\mathrm{op}}z$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Ordering equivalence relations by refinement)</p>

For equivalence relations $$R,S$$ on $$E$$, set $$R\preceq S$$ if $$x\,R\,y\Rightarrow x\,S\,y$$ for every $$x,y\in E$$. Then $$R$$ is said to **refine** $$S$$. This is a partial order. The condition $$R\preceq S$$ is equivalent to each $$R$$-class being contained in an $$S$$-class.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

By definition, $$R\preceq S$$ holds when $$G_R\subseteq G_S$$. Reflexivity, antisymmetry, and transitivity follow from inclusion. If $$R\preceq S$$, every element of $$[x]_R$$ belongs to $$[x]_S$$. Conversely, if $$[x]_R$$ is contained in an $$S$$-class, that class contains $$x$$ and must therefore be $$[x]_S$$. If $$x\,R\,y$$, we then have $$y\in[x]_R\subseteq[x]_S$$, which gives $$x\,S\,y$$.
</details>

## 6. Extremal elements, bounds, and well-orders {#extrema-and-bounds}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Least, greatest, minimal, and maximal elements)</p>

Let $$A\subseteq E$$ in an ordered set $$(E,\preceq)$$. Each element below must belong to $$A$$ itself.

- $$m$$ is the **least element** if $$\forall x\in A,\ m\preceq x$$.
- $$M$$ is the **greatest element** if $$\forall x\in A,\ x\preceq M$$.
- $$a$$ is **minimal** if $$\forall x\in A,\ x\preceq a\Rightarrow x=a$$.
- $$a$$ is **maximal** if $$\forall x\in A,\ a\preceq x\Rightarrow x=a$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Comparing least and minimal elements)</p>

A least element is unique if it exists and is always minimal. In a total order, a minimal element is also least. The dual statements hold for greatest and maximal elements.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If both $$m,m'$$ are least, then $$m\preceq m'$$ and $$m'\preceq m$$, giving $$m=m'$$. If $$x\preceq m$$ and $$m$$ is least, then also $$m\preceq x$$, so $$x=m$$. Hence $$m$$ is minimal. If $$a$$ is minimal in a total order, each $$x\in A$$ satisfies $$a\preceq x$$ or $$x\preceq a$$. In the latter case, minimality gives $$x=a$$. Thus every $$x$$ satisfies $$a\preceq x$$. Reversing the order gives the remaining statements.
</details>

**Example 8 (Several maximal and minimal elements)**

Consider $$A=\{2,3,6,10,15\}$$ ordered by divisibility. Its minimal elements are $$2,3$$ because neither has a distinct divisor in $$A$$. Its maximal elements are $$6,10,15$$ because none divides a distinct element of $$A$$. There is no least element because no element of $$A$$ divides both $$2$$ and $$3$$, and no greatest element because no element of $$A$$ is a common multiple of $$6,10,15$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Upper bounds, lower bounds, supremum, and infimum)</p>

For $$A\subseteq E$$, the sets of upper and lower bounds in $$E$$ are

$$
\begin{aligned}
U_E(A)&=\{u\in E\mid \forall a\in A,\ a\preceq u\},\\
L_E(A)&=\{\ell\in E\mid \forall a\in A,\ \ell\preceq a\}.
\end{aligned}
$$

If $$U_E(A)\ne\varnothing$$, then $$A$$ is bounded above. If $$L_E(A)\ne\varnothing$$, then $$A$$ is bounded below. The **supremum** $$\sup_E A$$ is the least element of $$U_E(A)$$ when it exists. The **infimum** $$\inf_E A$$ is the greatest element of $$L_E(A)$$ when it exists.
</div>

**Remark 6 (Bounds depend on the ambient ordered set)**

If $$A$$ has a greatest element, it is $$\sup_E A$$ because it is an upper bound and every upper bound lies above it. Conversely, if $$\sup_E A\in A$$ then it is the greatest element. A bound can lie outside $$A$$ and can change with the ambient set. For instance, $$A=(-1,0)$$ has supremum $$0$$ in $$\mathbb R$$. In $$F=A\cup\{1\}$$ with the induced order, the only upper bound in $$F$$ is $$1$$, so $$\sup_F A=1$$.

A set can be bounded above and still have no supremum. On $$E=\{a,b,u,v\}$$, suppose the only strict comparisons are $$a\prec u$$, $$a\prec v$$, $$b\prec u$$, and $$b\prec v$$. The set $$\{a,b\}$$ has upper bounds $$u,v$$. They are incomparable, so the set of upper bounds has no least element.

**Example 9 (Bounds under inclusion and divisibility)**

In $$\mathcal P(\Omega)$$ ordered by inclusion, let $$\mathcal A\subseteq\mathcal P(\Omega)$$ be nonempty. Then

$$
\sup_{\mathcal P(\Omega)}\mathcal A=\bigcup_{A\in\mathcal A}A,
\qquad
\inf_{\mathcal P(\Omega)}\mathcal A=\bigcap_{A\in\mathcal A}A.
$$

The union contains every member of the family, and any set containing every member also contains the union. The intersection is contained in every member, and any set contained in every member is also contained in the intersection.

In $$\mathbb N_{>0}$$ ordered by divisibility, the lower bounds of a nonempty finite set are its common divisors, while the upper bounds are its common multiples. Every common divisor divides the greatest common divisor, and the least common multiple divides every common multiple. Thus $$\inf\{12,18\}=6$$ and $$\sup\{12,18\}=36$$ in this order.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Characterizing a supremum in a total order)</p>

Let $$A\subseteq E$$ with $$E$$ totally ordered. An element $$s\in E$$ equals $$\sup_E A$$ if and only if

$$
\begin{aligned}
&\forall a\in A,\quad a\preceq s,\\
&\forall c\in E,\quad c\prec s\Rightarrow\exists a\in A,\ c\prec a.
\end{aligned}
$$

The second condition says that every element strictly below $$s$$ fails to bound $$A$$ above. Reversing the order gives the corresponding characterization of the infimum.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$s=\sup_E A$$, then $$s$$ is an upper bound. If $$c\prec s$$ and every $$a\in A$$ satisfied $$a\preceq c$$, then $$c$$ would also be an upper bound, contradicting that $$s$$ is the least upper bound. Thus some $$a\in A$$ fails $$a\preceq c$$. Totality gives $$c\prec a$$.

Conversely, suppose both conditions hold. For any upper bound $$u$$, the case $$u\prec s$$ would yield $$a\in A$$ with $$u\prec a$$, contradicting $$a\preceq u$$. Totality then gives $$s\preceq u$$, so $$s$$ is the least upper bound.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Well-order)</p>

An order on $$E$$ is a **well-order** if every nonempty subset of $$E$$ has a least element in the induced order.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Totality and bounds in a well-order)</p>

A well-order is always total. Every nonempty subset of a well-ordered set has an infimum, and if the subset is bounded above then it also has a supremum.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Applying the definition to $$\{x,y\}$$ gives a least element, so $$x$$ and $$y$$ are comparable. When $$A$$ is nonempty, its least element is its infimum. If $$A$$ is bounded above then $$U_E(A)$$ is nonempty. Applying the definition again to $$U_E(A)$$ gives its least element, namely $$\sup_E A$$.
</details>

**Example 10 (Total orders and well-orders on number sets)**

The natural numbers are well-ordered by their usual order. The integers are also totally ordered, but $$\mathbb Z$$ itself has no least element because $$n-1<n$$ for every $$n$$. Likewise, the set $$\{x\in\mathbb Q\mid x>0\}$$ has no least element because $$0<x/2<x$$. It is also a subset of $$\mathbb R$$, so the usual order on $$\mathbb R$$ is not a well-order.

## 7. Orders on products {#orders-on-products}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Product order)</p>

Let $$(E_i,\preceq_i)_{i\in I}$$ be a family of ordered sets. In the product $$E=\prod_{i\in I}E_i$$, two elements are compared using **every** coordinate.

$$
x\preceq_{\mathrm{prod}}y
\quad\Longleftrightarrow\quad
\forall i\in I,\ x_i\preceq_i y_i.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The product order is a partial order)</p>

The relation $$\preceq_{\mathrm{prod}}$$ is reflexive, antisymmetric, and transitive.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Reflexivity follows from $$x_i\preceq_i x_i$$ at every coordinate. If $$x\preceq_{\mathrm{prod}}y$$ and $$y\preceq_{\mathrm{prod}}x$$, coordinatewise antisymmetry gives $$x_i=y_i$$ for every $$i$$, hence $$x=y$$. If $$x\preceq_{\mathrm{prod}}y\preceq_{\mathrm{prod}}z$$, then $$x_i\preceq_i y_i\preceq_i z_i$$ at every $$i$$, so $$x\preceq_{\mathrm{prod}}z$$.
</details>

**Remark 7 (Pointwise order on functions)**

If every factor is the same ordered set $$(F,\preceq_F)$$, the product is the set of functions $$I\to F$$. The product order becomes pointwise order, so $$f\preceq g$$ holds if $$f(i)\preceq_F g(i)$$ for every $$i\in I$$. On $$\mathbb R$$ the functions $$f(t)=t$$ and $$g(t)=-t$$ are incomparable in this order, because the direction of comparison reverses between $$t=-1$$ and $$t=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Lexicographic order)</p>

Suppose the index set $$I$$ is well-ordered and each $$E_i$$ is totally ordered. If $$x=y$$, then $$x\preceq_{\mathrm{lex}}y$$. If $$x\ne y$$, take the least index $$i_0$$ at which their coordinates differ. Then

$$
i_0=\min\{i\in I\mid x_i\ne y_i\},
\qquad
x\prec_{\mathrm{lex}}y\quad\Longleftrightarrow\quad x_{i_0}\prec_{i_0} y_{i_0}.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The lexicographic order is total)</p>

Under these assumptions, $$\preceq_{\mathrm{lex}}$$ is a total order on $$\prod_{i\in I}E_i$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Reflexivity follows from the equality case. If $$x\ne y$$, the set of differing indices has a least element by the well-order assumption. Exactly one strict direction holds at that coordinate because $$E_{i_0}$$ is totally ordered. This gives totality and antisymmetry.

For transitivity, it suffices to consider $$x\prec_{\mathrm{lex}}y\prec_{\mathrm{lex}}z$$. Let $$i$$ be the first difference between $$x,y$$ and $$j$$ the first difference between $$y,z$$. All three coordinates agree before $$\min\{i,j\}$$.

- If $$i<j$$ in the index order, then $$x_i\prec_i y_i=z_i$$.
- If $$j<i$$, then $$x_j=y_j\prec_j z_j$$.
- If $$i=j$$, then $$x_i\prec_i y_i\prec_i z_i$$.

In all three cases, $$x$$ is strictly below $$z$$ at their first differing coordinate, so $$x\prec_{\mathrm{lex}}z$$.
</details>

**Example 11 (The same two tuples under two comparison rules)**

Consider $$x=(1,9)$$ and $$y=(2,0)$$ in $$\mathbb N^2$$. In the product order, $$x\preceq_{\mathrm{prod}}y$$ fails because $$9>0$$ and $$y\preceq_{\mathrm{prod}}x$$ fails because $$2>1$$. In lexicographic order with the first coordinate first, $$x\prec_{\mathrm{lex}}y$$ because $$1<2$$ at the first differing coordinate.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter I, § I.4 *Familles*, § I.5 *Relations d’équivalence. Ensemble quotient*, and § I.6 *Relations d’ordre*, pp. 22–39. ISBN 978-2-04-016450-8.
