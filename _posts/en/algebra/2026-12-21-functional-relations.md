---
title: "Functional Relations"
slug: functional-relations
topics: [algebra]
order: 30
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

In the equivalence and order relations we have studied, a single element $$x$$ can be related to several different elements $$y$$. When modeling phenomena in physics and other experimental sciences, we often want a given input to determine a single output. This motivates a special kind of relation in which, if $$x$$ is related to both $$y$$ and $$y'$$, then $$y=y'$$. This is called a **functional relation** and provides a way to generalize the familiar notion of a numerical function.

## 2. Correspondences and functions {#correspondences-and-functions}

### Graphs, correspondences, and binary relations {#graphs-and-relations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Graph and its two projections)</p>

In this context, a **graph** is a set of ordered pairs. For $$G\subseteq E\times F$$, the first projection consists of elements occurring in the first position, and the second projection consists of elements occurring in the second position.

$$
\begin{aligned}
\operatorname{pr}_1(G)&=\{x\in E\mid \exists y\in F,\ (x,y)\in G\},\\
\operatorname{pr}_2(G)&=\{y\in F\mid \exists x\in E,\ (x,y)\in G\}.
\end{aligned}
$$

Each pair in $$G$$ has both coordinates in the corresponding projections, so $$G\subseteq\operatorname{pr}_1(G)\times\operatorname{pr}_2(G)$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Correspondence, domain of definition, and converse correspondence)</p>

A **correspondence** $$R$$ from $$E$$ to $$F$$ is a triple $$(G_R,E,F)$$ with $$G_R\subseteq E\times F$$. The sets $$E,F$$ are its source and target. Its domain of definition is $$D_R=\operatorname{pr}_1(G_R)$$. The converse correspondence $$R^{-1}$$ from $$F$$ to $$E$$ has the graph obtained by swapping the coordinates of each pair.

$$
G_{R^{-1}}=\{(y,x)\in F\times E\mid(x,y)\in G_R\}.
$$

For $$A\subseteq E$$, the image of $$A$$ under the correspondence consists of the $$y$$ related to at least one $$x$$ in $$A$$. For $$B\subseteq F$$, its inverse image consists of the $$x$$ related to at least one $$y$$ in $$B$$.

$$
\begin{aligned}
R(A)&=\{y\in F\mid \exists x\in A,\ (x,y)\in G_R\},\\
R^{-1}(B)&=\{x\in E\mid \exists y\in B,\ (x,y)\in G_R\}.
\end{aligned}
$$
</div>

**Example 1 (A correspondence with several values at one input)**

Take $$E=\{1,2,3\}$$, $$F=\{a,b,c\}$$, and $$G_R=\{(1,a),(1,b),(2,b)\}$$. Then $$D_R=\{1,2\}$$ and $$\operatorname{pr}_2(G_R)=\{a,b\}$$. In particular, $$R(\{1\})=\{a,b\}$$, $$R(\{3\})=\varnothing$$, and $$R^{-1}(\{b\})=\{1,2\}$$. The same graph can define a correspondence with target $$\{a,b\}$$. The two correspondences differ because their target sets differ.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Binary relation)</p>

A binary relation on $$E$$ is a correspondence from $$E$$ to itself. We write $$x\,R\,y$$ when $$(x,y)\in G_R\subseteq E\times E$$.
</div>

**Example 2 (Equality and inclusion as relations)**

Equality on $$E$$ has graph $$\Delta_2(E)$$. Inclusion on $$\mathcal P(\Omega)$$ has graph $$\{(A,B)\in\mathcal P(\Omega)\times\mathcal P(\Omega)\mid A\subseteq B\}$$. For each $$A\subseteq\Omega$$, the pair $$(A,A)$$ lies in the graph because $$A\subseteq A$$. The domain of definition is therefore all of $$\mathcal P(\Omega)$$.

### Functional graphs and functions {#functional-graphs-and-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Functional graph and function)</p>

A graph $$G\subseteq E\times F$$ is **functional** if for each $$x\in E$$ there is at most one $$y\in F$$ such that $$(x,y)\in G$$. A **function** from $$E$$ to $$F$$ is a correspondence whose graph is functional and whose domain of definition is $$E$$. Thus each $$x$$ has exactly one image $$y$$.

$$
\begin{gathered}
\forall x\in E,\ \forall y,z\in F,\quad
 \bigl((x,y)\in G\land(x,z)\in G\bigr)\Rightarrow y=z,\\
\forall x\in E,\ \exists!y\in F,\quad (x,y)\in G_f.
\end{gathered}
$$

We write $$y=f(x)$$ when $$(x,y)\in G_f$$. For $$A\subseteq E$$, the image of the set $$A$$ is written $$f(A)=\{f(x)\mid x\in A\}$$. In particular, $$f(\{x\})=\{f(x)\}$$ and $$\operatorname{Im}(f)=f(E)=\operatorname{pr}_2(G_f)$$.
</div>

**Remark 1 (Functions defined on part of the source)**

A functional graph $$G\subseteq E\times F$$ determines a function $$\operatorname{pr}_1(G)\to F$$ because every input in that projection has a value and functionality makes it unique. For example, $$G=\{(1,a),(2,b)\}$$ is functional in $$\{1,2,3\}\times\{a,b\}$$ and defines a function from $$\{1,2\}$$ to $$\{a,b\}$$. The exactly-one-output condition is a condition on the graph. A formula or an algorithm is one way to describe that graph.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Functions with empty source or target)</p>

For every set $$F$$, there is exactly one function $$\varnothing\to F$$. If $$E\ne\varnothing$$, there is no function $$E\to\varnothing$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The product $$\varnothing\times F$$ is empty, so the only possible graph is $$\varnothing$$. An empty source has no input that could violate the unique-image condition. If the source contains an element $$x$$ and the target is empty, no element $$y$$ can serve as the image of $$x$$.
</details>

**Remark 2 (The set of functions)**

With source $$E$$ and target $$F$$ fixed, a function $$E\to F$$ is determined by its graph. The set of functions, written $$F^E$$, can therefore be identified with the family of subsets $$G\subseteq E\times F$$ for which each $$x\in E$$ has exactly one image.

### Identity functions and composition {#composition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Identity function and canonical inclusion)</p>

The identity function $$\operatorname{id}_E\colon E\to E$$ sends each $$x$$ to itself. If $$L\subseteq E$$, the canonical inclusion $$j_{L,E}\colon L\to E$$ also sends $$x$$ to itself, with graph $$\Delta_2(L)$$ viewed as a subset of $$L\times E$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Composition of functions)</p>

Let $$f\colon E\to F$$ and $$g\colon F\to H$$. The composite function $$g\circ f\colon E\to H$$ applies $$f$$ first and then applies $$g$$ to the resulting value.

$$
(g\circ f)(x)=g(f(x)),\qquad x\in E.
$$
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Associativity and identity laws)</p>

If $$f\colon E\to F$$, $$g\colon F\to H$$, and $$h\colon H\to K$$, then

$$
h\circ(g\circ f)=(h\circ g)\circ f,
\qquad
f\circ\operatorname{id}_E=f=\operatorname{id}_F\circ f.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Both sides of the associativity equation map $$E$$ into $$K$$ and send each $$x\in E$$ to $$h(g(f(x)))$$. In the other identities, applying the identity function at the input or at the output preserves the value $$f(x)$$.
</details>

**Example 3 (The order of composition can change the result)**

On $$\mathbb R$$, set $$f(x)=x+1$$ and $$g(x)=2x$$. Then $$(g\circ f)(x)=2x+2$$, whereas $$(f\circ g)(x)=2x+1$$. Both composites are defined because all sources and targets are $$\mathbb R$$.

### Restriction, corestriction, and extension {#restrictions-and-extensions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Restriction and corestriction)</p>

Let $$f\colon E\to F$$. For $$L\subseteq E$$, the **restriction to** $$L$$ is $$f|_L\colon L\to F$$ with graph $$G_f\cap(L\times F)$$. For $$H\subseteq F$$ with $$f(E)\subseteq H$$, the **corestriction** is $$f^H\colon E\to H$$ with the same graph $$G_f$$. We can combine the two operations to obtain a function $$L\to H$$ whenever $$f(L)\subseteq H$$. If $$f\colon E\to E$$ and $$f(L)\subseteq L$$, the resulting function $$L\to L$$ is the function induced by $$f$$ on $$L$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Extension of a function)</p>

If $$L\subseteq E$$ and $$f\colon L\to F$$, an **extension** of $$f$$ to $$E$$ is a function $$g\colon E\to F$$ satisfying $$g|_L=f$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Existence of an extension)</p>

If $$F\ne\varnothing$$, then every $$f\colon L\to F$$ extends to $$E$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix an element $$c\in F$$ and define

$$
g(x)=
\begin{cases}
f(x),& x\in L,\\
c,& x\in E\setminus L.
\end{cases}
$$

Every input belongs to exactly one case, so the formula defines a function $$g\colon E\to F$$. On $$L$$ it agrees with $$f$$. If $$E\setminus L\ne\varnothing$$ and $$F$$ contains at least two elements, two different choices of $$c$$ yield distinct extensions.
</details>

**Example 4 (The squaring rule with different sources and targets)**

The function $$f\colon\mathbb R\to\mathbb R$$ given by $$f(x)=x^2$$ can be corestricted to $$[0,\infty)$$ because $$f(\mathbb R)=[0,\infty)$$. We can also restrict the source to $$[0,\infty)$$ while corestricting the target to $$[0,\infty)$$. The three functions use the same formula on common inputs, but they have different sources or targets. The next section uses this example to explain how those differences affect injectivity and surjectivity.

### Injections, surjections, and bijections {#injective-surjective-bijective}

Let $$f\colon E\to F$$ be a function. For each $$y\in F$$, the set of all preimages of $$y$$ under $$f$$ is the **fiber over** $$y$$.

$$
f^{-1}(\{y\})=\{x\in E\mid f(x)=y\}.
$$

In the diagrams below, each element of the source $$E$$ has exactly one outgoing arrow. The number of arrows entering a target element $$y\in F$$ gives the size of the fiber over $$y$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Injective function)</p>

The function $$f$$ is **injective** if two inputs with the same image must be equal.

$$
\forall x_1,x_2\in E,\quad f(x_1)=f(x_2)\ \Longrightarrow\ x_1=x_2.
$$

Equivalently, each $$y\in F$$ has **at most one** preimage, so $$\lvert f^{-1}(\{y\})\rvert\le 1$$. To disprove injectivity, find $$x_1\ne x_2$$ in $$E$$ with $$f(x_1)=f(x_2)$$.
</div>

<figure class="article-figure">
  <img src="{{ '/assets/function-injective.png' | relative_url }}" alt="Three arrows go from E to F, from a to 1, from b to 2, and from c to 4. No arrow reaches 3." width="1200" height="520" loading="lazy">
  <figcaption>Injective. Each element of F receives at most one arrow. The fiber over 3 is empty.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Surjective function)</p>

The function $$f$$ is **surjective** if every target element is the image of at least one source element.

$$
\forall y\in F,\ \exists x\in E,\quad f(x)=y.
$$

Equivalently, every fiber $$f^{-1}(\{y\})$$ with $$y\in F$$ is nonempty, or $$f(E)=F$$. To disprove surjectivity, find $$y\in F\setminus f(E)$$.
</div>

<figure class="article-figure">
  <img src="{{ '/assets/function-surjective.png' | relative_url }}" alt="Four arrows go from E to F, from a to 1, from both b and c to 2, and from d to 3." width="1200" height="520" loading="lazy">
  <figcaption>Surjective. Each element of F receives at least one arrow. The element 2 has two preimages, b and c.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Bijective function)</p>

The function $$f$$ is **bijective** if every target element has exactly one preimage in the source.

$$
\forall y\in F,\ \exists!x\in E,\quad f(x)=y.
$$

The symbol $$\exists!$$ means **there exists exactly one**. Equivalently, $$\lvert f^{-1}(\{y\})\rvert=1$$ for every $$y\in F$$. Surjectivity gives existence, and injectivity gives uniqueness. Thus $$f$$ is bijective if and only if it is both injective and surjective.
</div>

<figure class="article-figure">
  <img src="{{ '/assets/function-bijective.png' | relative_url }}" alt="Three arrows go from E to F, from a to 1, from b to 2, and from c to 3. Each target receives exactly one arrow." width="1200" height="520" loading="lazy">
  <figcaption>Bijective. Every element of F receives exactly one arrow. Following that arrow backward gives its unique preimage.</figcaption>
</figure>

**Remark 3 (Immediate consequences of the definitions)**

The identity and the empty function $$\varnothing\to\varnothing$$ are bijective. A bijection from $$E$$ to itself is a **permutation** of $$E$$. The inclusion $$j_{L,E}$$ is always injective. Restricting the source of an injection preserves injectivity because the condition already held for every pair in the original source. Every function from a singleton is injective. Corestricting $$f$$ to $$f(E)$$ always gives a surjection.

**Example 5 (Classifying three squaring functions)**

The function $$\mathbb R\to\mathbb R$$ given by $$x\mapsto x^2$$ fails injectivity because $$1^2=(-1)^2$$ and fails surjectivity because $$-1$$ has no preimage. With target $$[0,\infty)$$ it is surjective, since for every $$y\ge0$$ we can take $$x=\sqrt y$$. The inputs $$1,-1$$ still show failure of injectivity. With source and target both equal to $$[0,\infty)$$, each $$y$$ has exactly one nonnegative square root, so this function is bijective.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Injectivity and surjectivity under composition)</p>

Let $$f\colon E\to F$$ and $$g\colon F\to H$$. If both are injective then $$g\circ f$$ is injective, if both are surjective then $$g\circ f$$ is surjective, and if both are bijective then $$g\circ f$$ is bijective. In the reverse direction, injectivity of $$g\circ f$$ implies injectivity of $$f$$, and surjectivity of $$g\circ f$$ implies surjectivity of $$g$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$f,g$$ are injective and $$g(f(x))=g(f(x'))$$, then injectivity of $$g$$ gives $$f(x)=f(x')$$, and injectivity of $$f$$ gives $$x=x'$$. If $$f,g$$ are surjective, given $$z\in H$$ choose $$y\in F$$ with $$g(y)=z$$ and then choose $$x\in E$$ with $$f(x)=y$$. Thus $$(g\circ f)(x)=z$$. The bijective case combines these two results.

If $$g\circ f$$ is injective, then $$f(x)=f(x')$$ gives $$(g\circ f)(x)=(g\circ f)(x')$$ and hence $$x=x'$$. If $$g\circ f$$ is surjective, every $$z\in H$$ equals $$g(f(x))$$ for some $$x\in E$$, so $$f(x)\in F$$ is a preimage of $$z$$ under $$g$$.
</details>

**Example 6 (A bijective composite with one-sided factors)**

Let $$E=\{0\}$$, $$F=\{a,b\}$$, and define $$f\colon E\to F$$ by $$f(0)=a$$ and $$g\colon F\to E$$ by $$g(a)=g(b)=0$$. Then $$g\circ f=\operatorname{id}_E$$ is bijective. However, $$f$$ misses $$b$$ and $$g$$ maps two different inputs to the same value.

### Inverse functions and the axiom of choice {#inverses-and-choice}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Inverse of a bijection)</p>

If $$f\colon E\to F$$ is a bijection, the reversed graph $$G^{\mathrm{op}}=\{(y,x)\in F\times E\mid (x,y)\in G_f\}$$ defines a bijection $$g\colon F\to E$$ satisfying the following identities.

$$
g\circ f=\operatorname{id}_E,\qquad f\circ g=\operatorname{id}_F.
$$
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For each $$y\in F$$, surjectivity gives at least one $$x$$ with $$f(x)=y$$, and injectivity gives at most one. Define $$g(y)$$ to be that unique $$x$$. Substituting $$y=f(x)$$ gives $$g(f(x))=x$$. The definition directly gives $$f(g(y))=y$$. The two identities yield surjectivity and injectivity of $$g$$, respectively.
</details>

We call $$g$$ the **inverse function** of $$f$$ and denote it by $$f^{-1}$$. For example, the inverse of $$x\mapsto x^2$$ on $$[0,\infty)$$ is $$y\mapsto\sqrt y$$. The equality $$\sqrt{x^2}=x$$ holds on this domain, and $$(\sqrt y)^2=y$$ holds for every $$y\ge0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="axiom">Axiom</span> (Choosing one element from each set)</p>

Let $$I$$ be an index set and $$(E_i)_{i\in I}$$ a family of nonempty sets. The axiom of choice asserts that there is a function $$c$$ with $$c(i)\in E_i$$ for every $$i\in I$$. For pairwise disjoint sets $$E_i$$, an equivalent formulation gives a set $$S\subseteq\bigcup_{i\in I}E_i$$ such that each intersection $$S\cap E_i$$ has exactly one element.

For a disjoint family, take $$S=\{c(i)\mid i\in I\}$$. Conversely, the unique element of $$S\cap E_i$$ defines $$c(i)$$. For an arbitrary family, replacing each $$E_i$$ by the tagged set $$\{i\}\times E_i$$ gives a disjoint family. After choosing one tagged element from each set, discard the tag.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Left and right inverses)</p>

Let $$f\colon E\to F$$ with $$E,F$$ nonempty. A function $$\ell\colon F\to E$$ is a **left inverse** if $$\ell\circ f=\operatorname{id}_E$$, and $$r\colon F\to E$$ is a **right inverse** if $$f\circ r=\operatorname{id}_F$$. The following equivalences hold.

- $$f$$ is injective if and only if it has a left inverse.
- With the axiom of choice, $$f$$ is surjective if and only if it has a right inverse.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$\ell$$ is a left inverse and $$f(x)=f(x')$$, applying $$\ell$$ to both sides gives $$x=x'$$. If $$f$$ is injective, corestrict it to the bijection $$E\to f(E)$$. Invert that bijection on $$f(E)$$, then extend the resulting function to $$F$$ by assigning a fixed value $$x_0\in E$$ on $$F\setminus f(E)$$. This extension $$\ell$$ satisfies $$\ell(f(x))=x$$ for every $$x\in E$$.

If $$r$$ is a right inverse, each $$y\in F$$ has the preimage $$r(y)$$. If $$f$$ is surjective, each fiber $$f^{-1}(\{y\})$$ is nonempty. Fibers over distinct $$y$$ are disjoint because an input has only one image. The axiom of choice gives an element $$r(y)$$ from each fiber, so $$f(r(y))=y$$.
</details>

**Remark 4 (The hypotheses and the role of choice)**

If $$E=\varnothing$$ and $$F\ne\varnothing$$, the function $$E\to F$$ is injective, while there is no function $$F\to E$$ that could serve as a left inverse. When a formula selects an element of each fiber, we can construct a right inverse directly. For $$f\colon\mathbb R\to[0,\infty)$$ given by $$f(x)=x^2$$, the rule $$r(y)=\sqrt y$$ gives $$f(r(y))=y$$, while $$r(f(x))=\lvert x\rvert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Characterizing bijections by a two-sided inverse)</p>

For any $$f\colon E\to F$$, including the empty-set case, $$f$$ is bijective if and only if there is a function $$g\colon F\to E$$ satisfying $$g\circ f=\operatorname{id}_E$$ and $$f\circ g=\operatorname{id}_F$$. This $$g$$ is unique.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$f$$ is bijective, the reversed graph gives a two-sided inverse. If $$g$$ satisfies both identities, applying $$g$$ to $$f(x)=f(x')$$ gives $$x=x'$$, and each $$y\in F$$ has the preimage $$g(y)$$. Thus $$f$$ is bijective. To prove uniqueness, let $$\ell$$ be a left inverse and $$r$$ a right inverse. By associativity,

$$
\ell=\ell\circ\operatorname{id}_F
     =\ell\circ(f\circ r)
     =(\ell\circ f)\circ r
     =\operatorname{id}_E\circ r=r.
$$

Hence any two two-sided inverses coincide.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Involution)</p>

A function $$u\colon E\to E$$ is an **involution** if $$u\circ u=\operatorname{id}_E$$. It is then bijective and satisfies $$u^{-1}=u$$ because it is its own two-sided inverse.
</div>

**Example 7 (Complementation and duality)**

The function $$A\mapsto A^c$$ on $$\mathcal P(\Omega)$$ is an involution. Taking complements in $$A\subseteq B\cap C$$ reverses inclusion and changes the intersection into a union. Thus

$$
A\subseteq B\cap C\quad\Leftrightarrow\quad B^c\cup C^c\subseteq A^c.
$$

Taking complements once more gives the reverse implication.

### Direct images and inverse images of sets {#direct-and-inverse-images}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Direct and inverse images under a function)</p>

Let $$f\colon E\to F$$. For $$A\subseteq E$$ and $$B\subseteq F$$, the direct image of $$A$$ is the set of values obtained from inputs in $$A$$. The inverse image of $$B$$ consists of the inputs whose values lie in $$B$$.

$$
\begin{aligned}
f(A)&=\{y\in F\mid \exists x\in A,\ f(x)=y\},\\
f^{-1}(B)&=\{x\in E\mid f(x)\in B\}.
\end{aligned}
$$
</div>

**Remark 5 (Two uses of inverse notation)**

The notation $$f^{-1}(B)$$ for the inverse image is defined for every function $$f$$. The notation $$f^{-1}(y)$$ for the value of the **inverse function** is used when $$f$$ is bijective. In that case, the inverse image of a singleton is $$f^{-1}(\{y\})=\{f^{-1}(y)\}$$. For a general function, the inverse image of a singleton may be empty or contain several elements.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Direct images of unions and intersections)</p>

For $$A,C\subseteq E$$,

$$
\begin{aligned}
f(A\cup C)&=f(A)\cup f(C),\\
f(A\cap C)&\subseteq f(A)\cap f(C).
\end{aligned}
$$

If $$f$$ is injective, the inclusion in the second line is an equality. We also have $$f(\varnothing)=\varnothing$$, and $$A\ne\varnothing$$ implies $$f(A)\ne\varnothing$$.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

A value $$y$$ belongs to $$f(A\cup C)$$ if it has a preimage in $$A$$ or in $$C$$. This is equivalent to $$y\in f(A)\cup f(C)$$. If a preimage lies in $$A\cap C$$, its value belongs to both $$f(A)$$ and $$f(C)$$, which gives the second inclusion.

If $$f$$ is injective and $$y\in f(A)\cap f(C)$$, choose $$a\in A$$ and $$c\in C$$ with $$f(a)=y=f(c)$$. Injectivity gives $$a=c$$, so $$y=f(a)\in f(A\cap C)$$. Finally, the empty set has no input to produce a value, while a nonempty $$A$$ contains an $$a$$ and therefore $$f(A)$$ contains $$f(a)$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Inverse images of unions, intersections, and complements)</p>

For $$B,D\subseteq F$$,

$$
\begin{aligned}
f^{-1}(B\cup D)&=f^{-1}(B)\cup f^{-1}(D),\\
f^{-1}(B\cap D)&=f^{-1}(B)\cap f^{-1}(D),\\
f^{-1}(F\setminus B)&=E\setminus f^{-1}(B),\\
f^{-1}(\varnothing)&=\varnothing,\qquad f^{-1}(F)=E.
\end{aligned}
$$
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix $$x\in E$$. For the union, $$f(x)\in B\cup D$$ is equivalent to $$f(x)\in B$$ or $$f(x)\in D$$. For the intersection, use “and” in place of “or.” For the complement, since $$f(x)\in F$$, the condition $$f(x)\in F\setminus B$$ is equivalent to $$f(x)\notin B$$, or $$x\notin f^{-1}(B)$$. The last two identities follow because every $$f(x)$$ belongs to $$F$$ and no value belongs to $$\varnothing$$.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Composing direct and inverse images)</p>

For $$A\subseteq E$$ and $$B\subseteq F$$,

$$
\begin{aligned}
A&\subseteq f^{-1}(f(A)),\\
f(f^{-1}(B))&=B\cap f(E)\subseteq B.
\end{aligned}
$$

The first inclusion is an equality if $$f$$ is injective. The last inclusion is an equality for every $$B\subseteq F$$ if $$f$$ is surjective.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$x\in A$$, then $$f(x)\in f(A)$$, so $$x\in f^{-1}(f(A))$$. Conversely, if $$x\in f^{-1}(f(A))$$, there is an $$a\in A$$ with $$f(x)=f(a)$$. When $$f$$ is injective, we get $$x=a\in A$$.

If $$y\in f(f^{-1}(B))$$, there is an $$x\in E$$ such that $$y=f(x)$$ and $$f(x)\in B$$. Hence $$y\in B\cap f(E)$$. Conversely, for $$y\in B\cap f(E)$$, choose $$x\in E$$ with $$f(x)=y$$. Since $$y\in B$$, we have $$x\in f^{-1}(B)$$ and thus $$y\in f(f^{-1}(B))$$. If $$f$$ is surjective, $$f(E)=F$$ and the right-hand intersection equals $$B$$.
</details>

**Example 8 (Strict inclusions)**

Consider $$f\colon\mathbb R\to\mathbb R$$ given by $$f(x)=x^2$$. With $$A=\{-2\}$$ and $$C=\{2\}$$, we have $$f(A\cap C)=\varnothing$$ and $$f(A)\cap f(C)=\{4\}$$. The inputs $$-2$$ and $$2$$ lie in the same fiber over $$4$$, so $$f^{-1}(f(A))=\{-2,2\}$$ strictly contains $$A$$. Finally, for $$B=\{-1\}$$ we have $$f^{-1}(B)=\varnothing$$ and $$f(f^{-1}(B))=\varnothing\subsetneq B$$.

## 3. Monotone maps and order isomorphisms {#monotone-maps}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Monotone function)</p>

Let $$f\colon E\to F$$ be a function between ordered sets. The following conditions are quantified over all $$x,y\in E$$. A function is monotone if it is increasing or decreasing.

- **Increasing** if $$x\preceq_E y\Rightarrow f(x)\preceq_F f(y)$$.
- **Decreasing** if $$x\preceq_E y\Rightarrow f(y)\preceq_F f(x)$$.
- **Strictly increasing** if $$x\prec_E y\Rightarrow f(x)\prec_F f(y)$$.
- **Strictly decreasing** if $$x\prec_E y\Rightarrow f(y)\prec_F f(x)$$.
</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Injectivity and composition)</p>

An injective increasing function is strictly increasing. If the source is totally ordered, a strictly increasing function is injective. Analogous statements hold for decreasing functions. The composite of two increasing functions or of two decreasing functions is increasing.
</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$x\prec_E y$$, increasingness gives $$f(x)\preceq_F f(y)$$ and injectivity gives $$f(x)\ne f(y)$$. Thus $$f(x)\prec_F f(y)$$. If the source is total and $$x\ne y$$, then either $$x\prec_E y$$ or $$y\prec_E x$$. Strict increase forces distinct images. Reversing the order on the target gives the decreasing cases. Composing two increasing maps preserves the comparison twice. Composing two decreasing maps reverses it twice, restoring its original direction.
</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Order isomorphism)</p>

A bijection $$f\colon E\to F$$ is an order isomorphism if both $$f$$ and $$f^{-1}$$ are increasing. Equivalently,

$$
\forall x,y\in E,\qquad x\preceq_E y\quad\Longleftrightarrow\quad f(x)\preceq_F f(y).
$$
</div>

**Example 9 (An increasing bijection and order reflection)**

Take $$E=\{a,b\}$$ with equality as its order and $$F=\{0,1\}$$ with $$0<1$$. The bijection $$f(a)=0,\ f(b)=1$$ is increasing because the only comparisons in $$E$$ are of the form $$x=x$$. But $$0<1$$ while $$f^{-1}(0)=a$$ and $$f^{-1}(1)=b$$ are incomparable. Hence $$f$$ is not an order isomorphism.

**Example 10 (Reversing order by taking complements)**

On $$\mathcal P(\Omega)$$, complementation $$A\mapsto A^c$$ is a strictly decreasing bijection under inclusion. If $$A\subsetneq B$$, then $$B^c\subseteq A^c$$. Taking $$x\in B\setminus A$$ gives $$x\in A^c\setminus B^c$$, so $$B^c\subsetneq A^c$$. Taking complements twice recovers the original set.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter I, § I.3 *Correspondances et applications* (pp. 14–21) and the section on monotone maps in § I.6 *Relations d’ordre* (pp. 34–35). ISBN 978-2-04-016450-8.
