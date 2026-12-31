---
title: "Vector Spaces"
slug: vector-spaces
topics: [linear-algebra]
order: 10
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

Consider a robot moving on a flat floor. A point records its position, while a vector records its **displacement**, the change from its initial position to its final position. The example illustrates two operations on vectors.

- **Translation.** Translating a point $$P$$ by the vector $$\mathbf u$$ takes it to $$P+\mathbf u$$. If the robot moves $$4\,\mathrm m$$ to the right from $$O$$ along $$\mathbf u$$ and then $$2\,\mathrm m$$ up along $$\mathbf v$$, the displacement of the two successive translations is $$\mathbf u+\mathbf v=(4,2)\,\mathrm m$$.
- **Homothety.** Keep $$O$$ as the center. If the robot moves straight from $$O$$ to $$Q$$ with displacement $$\mathbf w=(2,1)\,\mathrm m$$, multiplying that displacement by $$2$$ keeps its direction and doubles its length. The new point $$Q'$$ satisfies $$\overrightarrow{OQ'}=2\mathbf w=(4,2)\,\mathrm m$$. Scalar multiplication describes how the displacement changes under this homothety.

<figure class="article-figure">
  <img src="{{ '/assets/vector-displacement-translation-scaling.png' | relative_url }}" alt="Panel a: the robot moves 4 meters right from O and then 2 meters up, with a diagonal arrow showing the combined displacement. Panel b: two displacements from O end at (2, 1) and (4, 2) meters.">
  <figcaption>Two ways to reach the position (4, 2) meters. Panel (a) adds successive displacements. Panel (b) doubles a displacement along a straight line from O.</figcaption>
</figure>

A **vector space** abstracts these two operations. It keeps the rules for combining displacements by addition and for scaling them by scalar multiplication. The same rules apply to coordinate tuples, polynomial coefficients, and functions. A **linear map** between vector spaces preserves both operations. For vectors $$\mathbf u,\mathbf v$$ and a scalar $$\lambda$$, this means

$$
T(\mathbf u+\mathbf v)=T(\mathbf u)+T(\mathbf v),\qquad
T(\lambda\mathbf u)=\lambda T(\mathbf u).
$$

After defining subspaces, we examine when each vector decomposes uniquely into components. This uniqueness lets us define projections and distinguish products, sums, and direct sums of vector spaces.

## 2. Vector space axioms {#vector-space-axioms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Vector space over a field)</p>

Let $$K$$ be a field with zero $$0_K$$ and identity $$1_K$$. A **vector space over** $$K$$ is a set $$E$$ equipped with addition $$+\colon E\times E\to E$$ and scalar multiplication $$K\times E\to E$$, $$(\lambda,x)\mapsto\lambda x$$. These operations satisfy the following two groups of conditions.

**Group I. Axioms for vector addition**

These four axioms make $$(E,+)$$ an abelian group.

**(A1) Associativity**

$$
(x+y)+z=x+(y+z)\qquad(\forall x,y,z\in E).
$$

When adding three vectors in the same order, we can add either the left pair or the right pair first.

**(A2) Commutativity**

$$
x+y=y+x\qquad(\forall x,y\in E).
$$

Swapping the two vectors gives the same sum.

**(A3) Additive identity**

$$
\exists\,0_E\in E,\quad
\forall x\in E,\qquad x+0_E=0_E+x=x.
$$

Adding the zero vector on either side leaves the original vector unchanged.

**(A4) Additive inverse**

$$
\forall x\in E,\ \exists y\in E,\qquad x+y=y+x=0_E.
$$

The vector $$y$$ cancels $$x$$ under addition. We call it the additive inverse of $$x$$ and write it as $$-x$$.

**Group II. Axioms for scalar multiplication**

In this group, $$\lambda,\mu$$ are arbitrary scalars in $$K$$ and $$x,y$$ are arbitrary vectors in $$E$$.

**(S1) Distributivity over vector addition**

$$
\lambda(x+y)=\lambda x+\lambda y.
$$

Scaling a sum gives the same result as scaling each vector and then adding.

**(S2) Distributivity over scalar addition**

$$
(\lambda+\mu)x=\lambda x+\mu x.
$$

Adding two scalars before scaling a vector gives the same result as scaling by each scalar and adding the resulting vectors.

**(S3) Compatibility with field multiplication**

$$
\lambda(\mu x)=(\lambda\mu)x.
$$

Scaling first by $$\mu$$ and then by $$\lambda$$ is equivalent to scaling once by their product $$\lambda\mu$$ in the field.

**(S4) Scalar identity**

$$
1_Kx=x.
$$

Multiplying by the field identity leaves the vector unchanged.

The elements of $$K$$ are **scalars**, and the elements of $$E$$ are **vectors**. The symbol $$0_E$$ denotes the zero vector. A vector space consisting only of its zero vector is the **zero space**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Zero vectors, additive inverses, and multiplication by a nonzero scalar)</p>

For every $$x\in E$$ and $$\lambda\in K$$,

$$
\begin{aligned}
(1)\quad &0_Kx=0_E,\\
(2)\quad &\lambda 0_E=0_E,\\
(3)\quad &(-1_K)x=-x,\\
(4)\quad &\lambda x=0_E\ \Longleftrightarrow\ \lambda=0_K\ \lor\ x=0_E.
\end{aligned}
$$

If $$\lambda\ne0_K$$, the map $$h_\lambda\colon E\to E$$, $$x\mapsto\lambda x$$ is an automorphism of the additive group with inverse $$h_{\lambda^{-1}}$$. If $$x\ne0_E$$, the map $$K\to E$$, $$\lambda\mapsto\lambda x$$ is an injective homomorphism of additive groups.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Distributivity over scalars gives $$0_Kx=(0_K+0_K)x=0_Kx+0_Kx$$. Canceling one summand in the additive group $$E$$ gives $$0_Kx=0_E$$. Similarly, $$\lambda0_E=\lambda(0_E+0_E)=\lambda0_E+\lambda0_E$$ implies $$\lambda0_E=0_E$$. We also have

$$
x+(-1_K)x=(1_K+(-1_K))x=0_Kx=0_E .
$$

Uniqueness of the additive inverse gives $$(-1_K)x=-x$$. If $$\lambda\ne0_K$$ and $$\lambda x=0_E$$, multiplying by $$\lambda^{-1}$$ gives $$x=\lambda^{-1}0_E=0_E$$. The cases $$\lambda=0_K$$ and $$x=0_E$$ were proved above.

Distributivity over vector addition gives additivity of $$h_\lambda$$. If $$\lambda\ne0_K$$, each composition $$h_\lambda\circ h_{\lambda^{-1}}$$ and $$h_{\lambda^{-1}}\circ h_\lambda$$ is the identity. Finally, distributivity over scalars gives additivity of $$\lambda\mapsto\lambda x$$. If $$\lambda x=\mu x$$, then $$(\lambda-\mu)x=0_E$$. For $$x\ne0_E$$, this forces $$\lambda=\mu$$.

</details>

**Example 1 (Coordinate tuples, functions, and polynomials)**

In $$K^n$$, both operations are coordinatewise. For instance, in $$\mathbb R^2$$ we have $$2(1,3)+(-1,4)=(1,10)$$. The field $$K$$ itself is a vector space over $$K$$ with its field addition and multiplication.

For a set $$S$$, write $$K^S$$ for the set of functions $$S\to K$$. The operations are defined pointwise.

$$
(f+g)(s)=f(s)+g(s),\qquad (\lambda f)(s)=\lambda f(s)\quad(s\in S).
$$

Each axiom holds at every $$s$$ because it holds in $$K$$. The zero vector is the constant function $$0_K$$. Similarly, $$K[T]$$ is a vector space under coefficientwise addition and scalar multiplication. A polynomial has only finitely many nonzero coefficients, and both operations preserve this property.

**Remark 1 (Restriction of scalars)**

If $$K\subseteq L$$ are fields and $$E$$ is a vector space over $$L$$, we can keep addition and use only scalars from $$K$$. The axioms continue to hold for all these scalars, so we obtain a vector space over $$K$$. This is called **restriction of scalars**. For instance, viewing $$\mathbb C$$ as a vector space over $$\mathbb R$$, each $$z$$ has a unique expression $$a+bi$$ with $$a,b\in\mathbb R$$.

## 3. Subspaces and linear combinations {#subspaces}

### 3.1. The subspace criterion {#subspace-criterion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Vector subspace)</p>

Let $$E$$ be a vector space over $$K$$. A subset $$F\subseteq E$$ is a **vector subspace** if $$F$$ is a subgroup of $$(E,+)$$ and

$$
\forall\lambda\in K,\ \forall x\in F,\qquad \lambda x\in F .
$$

The two operations on $$F$$ are inherited from $$E$$, so the vector space axioms hold on $$F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Subspace criterion)</p>

A nonempty subset $$F\subseteq E$$ is a subspace if and only if it is closed under linear combinations of two vectors.

$$
\forall x,y\in F,\ \forall\lambda,\mu\in K,\qquad
\lambda x+\mu y\in F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$F$$ is a subspace, both addition and scalar multiplication keep its elements in $$F$$. Conversely, choose some $$x\in F$$. Taking both coefficients zero gives $$0_E\in F$$. For arbitrary $$x,y\in F$$, the coefficients $$1_K,1_K$$ give $$x+y\in F$$, while $$-1_K,0_K$$ give $$-x\in F$$. Thus $$F$$ is an additive subgroup. Taking the second coefficient zero gives closure under scalar multiplication.

</details>

**Example 2 (A plane given by a linear equation)**

In $$\mathbb R^3$$, take $$F=\{(a,b,c):a+2b-c=0\}$$. The zero vector belongs to $$F$$. For two vectors satisfying the equation, the corresponding linear combination with coefficients $$\lambda,\mu$$ has left-hand side $$\lambda\cdot0+\mu\cdot0=0$$. Thus $$F$$ is a subspace. We can also describe the same set by

$$
(a,b,c)=a(1,0,1)+b(0,1,2),\qquad a,b\in\mathbb R .
$$

If we replace the right-hand side of the equation by $$1$$, the solution set excludes the zero vector and therefore fails the subspace criterion. The choice of scalars also matters. The set $$\mathbb R\subseteq\mathbb C$$ is a real subspace, and the calculation $$i\cdot1=i$$ shows that it fails closure under complex scalars.

### 3.2. Linear combinations and spans {#linear-combinations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Linear combination of a family of vectors)</p>

Let $$(v_i)_{i\in I}$$ be a family of vectors in a vector space $$E$$ over a field $$K$$. A vector $$x\in E$$ is a **linear combination** of this family if there is a family of coefficients $$(\lambda_i)_{i\in I}$$ in $$K$$ such that

$$
\operatorname{supp}(\lambda)=\{i\in I:\lambda_i\ne0_K\},
\qquad
\lvert\operatorname{supp}(\lambda)\rvert<\infty,
\qquad
x=\sum_{i\in\operatorname{supp}(\lambda)}\lambda_i v_i.
$$

The set $$\operatorname{supp}(\lambda)$$ is the **support** of the coefficient family. The notation $$\sum_{i\in I}\lambda_i v_i$$ denotes the same finite sum. If all coefficients vanish, the support is empty and the sum equals $$0_E$$. For a finite family $$v_1,\ldots,v_n$$, we can simply write $$x=\lambda_1v_1+\cdots+\lambda_nv_n$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Intersections and the subspace generated by a set)</p>

The intersection of any family of subspaces of $$E$$ is a subspace, with the empty intersection taken to be $$E$$. For $$A\subseteq E$$, the **linear span** $$\operatorname{span}_K(A)$$ is the intersection of all subspaces containing $$A$$. We have

$$
\operatorname{span}_K(A)
=\left\{\sum_{j=1}^{m}\lambda_jx_j:
  m\ge0,\ \lambda_j\in K,\ x_j\in A\right\},
$$

where the empty sum equals $$0_E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The zero vector belongs to every subspace in the family. If $$x,y$$ lie in the intersection, each subspace contains every combination $$\lambda x+\mu y$$, so the intersection does too. Since $$E$$ contains $$A$$, the family defining the span is nonempty.

The finite sums on the right contain $$A$$ and $$0_E$$. Adding two such sums or multiplying one by a scalar gives another finite sum of the same kind, so the set is a subspace. Every subspace containing $$A$$ contains those sums by closure. Thus the set of finite sums is the smallest subspace containing $$A$$.

</details>

### 3.3. Linear dependence and independence {#linear-dependence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Linear dependence and independence)</p>

The family $$(v_i)_{i\in I}$$ is **linearly dependent** over $$K$$ if there is a finitely supported family of coefficients with at least one nonzero entry such that

$$
\sum_{i\in I}\lambda_i v_i=0_E.
$$

Such an equality is a **linear dependence relation**. The family $$(v_i)_{i\in I}$$ is **linearly independent** over $$K$$ if for every finitely supported family of coefficients,

$$
\sum_{i\in I}\lambda_i v_i=0_E
\quad\Longrightarrow\quad
\forall i\in I,\ \lambda_i=0_K.
$$

The empty family is linearly independent.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (A family containing the zero vector or a repeated vector)</p>

Let $$(v_i)_{i\in I}$$ be a family of vectors in a vector space $$E$$ over $$K$$. The family is **linearly dependent** if at least one of the following conditions holds.

1. There is a $$j\in I$$ such that $$v_j=0_E$$.
2. There are indices $$i,j\in I$$ with $$i\ne j$$ and $$v_i=v_j$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$v_j=0_E$$, set $$\lambda_j=1_K$$ and all other coefficients to $$0_K$$. Then $$\sum_{k\in I}\lambda_k v_k=v_j=0_E$$ and $$\lambda_j\ne0_K$$. The family is linearly dependent.

If $$v_i=v_j$$ with $$i\ne j$$, set $$\lambda_i=1_K$$, $$\lambda_j=-1_K$$, and all other coefficients to $$0_K$$. Then $$\sum_{k\in I}\lambda_k v_k=v_i-v_j=0_E$$ and $$\lambda_i\ne0_K$$. The family is linearly dependent in this case as well.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Dependence criteria and uniqueness of coefficients)</p>

**(1)** The family $$(v_i)_{i\in I}$$ is linearly dependent if and only if there is at least one index $$j$$ with

$$
v_j\in\operatorname{span}_K\bigl(\{v_i:i\in I,\ i\ne j\}\bigr).
$$

**(2)** The family is linearly independent if and only if every finite subfamily is linearly independent.

**(3)** The family is linearly independent if and only if every vector in its span has a unique finitely supported family of coefficients.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**(1)** From a dependence relation, choose an index $$j$$ with $$\lambda_j\ne0_K$$. Move the other terms to the right and divide by $$\lambda_j$$ in the field $$K$$.

$$
v_j=-\sum_{i\ne j}\frac{\lambda_i}{\lambda_j}v_i.
$$

Conversely, if $$v_j=\sum_{i\ne j}\mu_i v_i$$ with only finitely many nonzero coefficients, move all terms to one side. The coefficient of $$v_j$$ is $$1_K$$, so this is a dependence relation.

**(2)** A dependence relation uses only the vectors indexed by the finite support of the coefficients. Conversely, a dependence relation on a finite subfamily extends to the entire family by setting all other coefficients to zero.

**(3)** If two coefficient families give the same vector, subtract their expressions to obtain

$$
\sum_{i\in I}(\lambda_i-\mu_i)v_i=0_E.
$$

The difference has finite support because its support lies in the union of the original supports. If the family of vectors is independent, the equality forces every $$\lambda_i=\mu_i$$. Conversely, if every vector has a unique coefficient family, this applies to $$0_E$$. The zero coefficient family already represents $$0_E$$, so any relation summing to zero must have all coefficients zero.

</details>

**Example 3 (Finding coefficients and testing linear dependence)**

Return to the plane in Example 2 and put $$v_1=(1,0,1)$$ and $$v_2=(0,1,2)$$. To represent $$x=(2,-1,0)$$ as $$\lambda v_1+\mu v_2$$, compare coordinates.

$$
\lambda v_1+\mu v_2=(\lambda,\mu,\lambda+2\mu)=(2,-1,0).
$$

The first two coordinates give $$\lambda=2$$ and $$\mu=-1$$. The last coordinate confirms that $$2+2(-1)=0$$. In the same way, the first two coordinates of $$\lambda v_1+\mu v_2=0_E$$ force $$\lambda=\mu=0_K$$. Thus $$(v_1,v_2)$$ is linearly independent.

Now add $$v_3=(1,1,3)$$. Since $$v_3=v_1+v_2$$, the equality $$v_1+v_2-v_3=0_E$$ is a dependence relation with coefficients $$(1,1,-1)$$. With all three vectors available, $$x$$ has two representations, $$2v_1-v_2=3v_1-v_3$$. This shows how adding a vector already in the span of the others makes the coefficient family nonunique.

## 4. Complementary subspaces and projections {#complements-and-projections}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Sum of two subspaces and complements)</p>

For two subspaces $$F,G\subseteq E$$, their sum is

$$
F+G=\{u+v:u\in F,\ v\in G\}.
$$

This is the smallest subspace containing both $$F$$ and $$G$$. We call $$G$$ a **complement** of $$F$$ in $$E$$ if $$F+G=E$$ and $$F\cap G=\{0_E\}$$. We then write $$E=F\oplus G$$ and call this an **internal direct sum**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Unique decomposition into two components)</p>

Two subspaces $$F,G$$ are complementary in $$E$$ if and only if every $$x\in E$$ has a unique pair $$(u,v)\in F\times G$$ with $$x=u+v$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

First, $$F+G$$ is a subspace because

$$
\lambda(u_1+v_1)+\mu(u_2+v_2)
=(\lambda u_1+\mu u_2)+(\lambda v_1+\mu v_2)\in F+G
$$

for $$u_1,u_2\in F$$ and $$v_1,v_2\in G$$. The sum contains each subspace by taking the other component to be $$0_E$$. Every subspace containing both must contain every $$u+v$$, so $$F+G$$ is the smallest such subspace.

The condition $$F+G=E$$ gives existence of a decomposition for each $$x$$. If $$u+v=u'+v'$$, then $$u-u'=v'-v\in F\cap G$$. When the intersection is zero, the respective components are equal. Conversely, if every decomposition is unique and $$z\in F\cap G$$, the equality $$z+(-z)=0_E+0_E$$ gives $$z=0_E$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Linear maps, kernels, and images)</p>

Let $$E,H$$ be vector spaces over the same field $$K$$. A map $$T\colon E\to H$$ is **linear** if $$T(\lambda x+\mu y)=\lambda T(x)+\mu T(y)$$ for all $$x,y\in E$$ and $$\lambda,\mu\in K$$. The kernel and image of $$T$$ are

$$
\ker T=\{x\in E:T(x)=0_H\},\qquad
\operatorname{im}T=\{T(x): x\in E\}.
$$

Linearity ensures that both sets contain zero and are closed under linear combinations. A linear map $$E\to E$$ is an **endomorphism**. A bijective linear map is an **isomorphism**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Projections associated with a direct sum)</p>

Let $$E=F\oplus G$$. For the unique decomposition $$x=u+v$$ with $$u\in F$$ and $$v\in G$$, set $$p(x)=u$$ and $$q(x)=v$$. We call $$p$$ the **projection onto** $$F$$ **along** $$G$$, and define $$q$$ similarly. These linear maps satisfy

$$
\begin{aligned}
p+q&=\operatorname{id}_E,&
p^2&=p,&q^2&=q,&p\circ q&=q\circ p=0,\\
\operatorname{im}p&=F=\ker q,&
\operatorname{im}q&=G=\ker p .
\end{aligned}
$$

Here $$p^2=p\circ p$$ and $$0$$ in the first row is the zero map.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$x=u_x+v_x$$ and $$y=u_y+v_y$$ in the direct sum. Then $$\lambda x+\mu y$$ has component $$\lambda u_x+\mu u_y$$ in $$F$$ and component $$\lambda v_x+\mu v_y$$ in $$G$$. Uniqueness of decomposition gives linearity of $$p,q$$.

For $$u\in F$$, the decomposition is $$u+0_E$$, so $$p(u)=u$$ and $$q(u)=0_E$$. For $$v\in G$$, we have $$p(v)=0_E$$ and $$q(v)=v$$. Applying these formulas to $$p(x),q(x)$$ gives the identities for compositions and images. Finally, $$p(x)=0_E$$ exactly when the $$F$$ component is zero, meaning $$x\in G$$. Similarly, $$\ker q=F$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Characterizing projections by idempotence)</p>

An endomorphism $$p\colon E\to E$$ is a **projection operator** if $$p^2=p$$, the idempotence condition. In that case

$$
E=\operatorname{im}p\oplus\ker p,\qquad
\operatorname{im}(\operatorname{id}_E-p)=\ker p,
$$

and $$p$$ projects onto $$\operatorname{im}p$$ along $$\ker p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For any $$x\in E$$, write $$x=p(x)+(x-p(x))$$. The first part belongs to the image. The second belongs to the kernel because $$p(x-p(x))=p(x)-p^2(x)=0_E$$. If $$z\in\operatorname{im}p\cap\ker p$$, write $$z=p(y)$$. Then $$p(z)=p^2(y)=p(y)=z$$, while $$z\in\ker p$$ gives $$p(z)=0_E$$. The intersection is therefore zero and the decomposition is unique.

The argument also shows that $$\operatorname{id}_E-p$$ takes values in $$\ker p$$. For $$z\in\ker p$$, we have $$(\operatorname{id}_E-p)(z)=z$$, so its image is exactly $$\ker p$$.

</details>

**Example 4 (Projecting onto a line along another line)**

In $$\mathbb R^2$$, take $$F=\{(a,0):a\in\mathbb R\}$$ and $$G=\{(b,b):b\in\mathbb R\}$$. Each $$(x,y)$$ decomposes uniquely as

$$
(x,y)=(x-y,0)+(y,y).
$$

The projection onto $$F$$ along $$G$$ is $$p(x,y)=(x-y,0)$$. We can check that $$p(p(x,y))=p(x-y,0)=(x-y,0)$$ and that $$p(x,y)=0$$ exactly when $$x=y$$.

The figure takes $$z=(4,2)$$. The arrows from $$O$$ along $$F$$ and $$G$$ represent $$p(z)=(2,0)$$ and $$q(z)=(2,2)$$, respectively. Adding the two components gives $$z=p(z)+q(z)$$.

<figure class="article-figure">
  <img src="{{ '/assets/vector-direct-sum-projection.png' | relative_url }}" alt="Coordinate plane with F as the horizontal axis and G as the diagonal x₂ = x₁. From z = (4, 2), a dashed arrow parallel to G reaches p(z) = (2, 0), and a dashed arrow parallel to F reaches q(z) = (2, 2).">
  <figcaption>To project onto F, follow the line parallel to G from the tip of z. To project onto G, follow the line parallel to F.</figcaption>
</figure>

Choosing the vertical axis as the complement of $$F$$ instead gives the projection $$(x,y)\mapsto(x,0)$$. The same target subspace can have different projections because the component being removed depends on the chosen complement.

**Example 5 (Splitting a function into even and odd parts)**

On $$E=\mathbb R^{\mathbb R}$$, define $$J(f)(t)=f(-t)$$. The map $$J$$ is linear and $$J^2=\operatorname{id}_E$$. Put

$$
p=\frac{\operatorname{id}_E+J}{2},\qquad
q=\frac{\operatorname{id}_E-J}{2}.
$$

Expanding gives $$p^2=(\operatorname{id}_E+2J+J^2)/4=p$$, and similarly $$q^2=q$$. In coordinates, $$p(f)(t)=(f(t)+f(-t))/2$$ is even and $$q(f)(t)=(f(t)-f(-t))/2$$ is odd. If $$f$$ is already even, then $$p(f)=f$$. If $$f$$ is odd, then $$q(f)=f$$. Thus the images are exactly the even and odd subspaces, and $$f=p(f)+q(f)$$ is the unique decomposition.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Complements of the kernel)</p>

Let $$T\colon E\to H$$ be linear and suppose $$E=\ker T\oplus S$$. Then restricting $$T$$ to $$S$$ gives an isomorphism $$T\colon S\to\operatorname{im}T$$. In particular, two complements of the same subspace $$N\subseteq E$$ are isomorphic.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$s\in S$$ and $$T(s)=0_H$$, then $$s\in S\cap\ker T=\{0_E\}$$. The restriction is therefore injective. Also, each $$y\in\operatorname{im}T$$ has the form $$y=T(x)$$. Write $$x=n+s$$ with $$n\in\ker T$$ and $$s\in S$$. Then $$y=T(n)+T(s)=T(s)$$, so the restriction is surjective onto the image.

If both $$S_1,S_2$$ complement $$N$$, take $$T$$ to be the projection onto $$S_1$$ along $$N$$. Then $$\ker T=N$$ and $$\operatorname{im}T=S_1$$. Restricting $$T$$ to $$S_2$$ gives an isomorphism $$S_2\to S_1$$.

</details>

**Remark 2 (Kernel and image of an endomorphism)**

The identity $$E=\operatorname{im}p\oplus\ker p$$ above uses $$p^2=p$$. For instance, for $$T(x,y)=(y,0)$$ on $$\mathbb R^2$$, both $$\ker T$$ and $$\operatorname{im}T$$ equal the horizontal axis. The vertical axis complements $$\ker T$$, and the restriction of $$T$$ maps the vertical axis isomorphically onto the horizontal one.

## 5. Products and external direct sums {#products-and-external-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Product of vector spaces)</p>

Let $$I$$ be an index set and $$(V_i,+_i,\cdot_i)_{i\in I}$$ a family of vector spaces over the same field $$K$$. Their **product** is the triple $$(V,+_V,\cdot_V)$$ defined as follows.

**(1) The set of vectors.** Each element of $$V$$ is a family with one coordinate $$x_i\in V_i$$ for each index $$i\in I$$.

$$
V=\prod_{i\in I}V_i
=\bigl\{(x_i)_{i\in I}:\ \forall i\in I,\ x_i\in V_i\bigr\}.
$$

Two families $$x=(x_i)_{i\in I}$$ and $$y=(y_i)_{i\in I}$$ are equal if and only if $$x_i=y_i$$ for every $$i\in I$$.

**(2) The two operations.** Addition $$+_V\colon V\times V\to V$$ and scalar multiplication $$\cdot_V\colon K\times V\to V$$ are defined coordinatewise. For $$x,y\in V$$ and $$\lambda\in K$$,

$$
x+_V y=(x_i+_i y_i)_{i\in I},\qquad
\lambda\cdot_V x=(\lambda\cdot_i x_i)_{i\in I}.
$$

Each coordinate on the right belongs to its corresponding $$V_i$$, so the two operations take values in $$V$$. The zero vector and additive inverse are

$$
0_V=(0_{V_i})_{i\in I},\qquad -x=(-x_i)_{i\in I}.
$$

Both sides of each vector space axiom have the same $$i$$th coordinate because the corresponding axiom holds in $$V_i$$. Thus the axioms hold in $$V$$. If $$I=\varnothing$$, the product consists of the empty family and is the zero space.

**(3) Coordinate projections.** For each $$i\in I$$, the **coordinate projection** is the map

$$
\pi_i\colon V\to V_i,\qquad (x_j)_{j\in I}\mapsto x_i.
$$

The formulas in (2) give $$\pi_i(x+_V y)=\pi_i(x)+_i\pi_i(y)$$ and $$\pi_i(\lambda\cdot_V x)=\lambda\cdot_i\pi_i(x)$$. Thus $$\pi_i$$ is linear.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (External direct sum and finite support)</p>

The **support** of $$x=(x_i)_{i\in I}$$ is $$\operatorname{supp}(x)=\{i\in I:x_i\ne0_{V_i}\}$$. The **external direct sum** is the subspace of the product consisting of tuples with finite support.

$$
\bigoplus_{i\in I}V_i
=\left\{x\in\prod_{i\in I}V_i:\#\operatorname{supp}(x)<\infty\right\}.
$$

In fact, the support of $$\lambda x+\mu y$$ is contained in $$\operatorname{supp}(x)\cup\operatorname{supp}(y)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Canonical inclusion into the external direct sum)</p>

Fix $$i\in I$$. The **canonical inclusion** of $$V_i$$ into the external direct sum is the map

$$
\iota_i\colon V_i\longrightarrow\bigoplus_{j\in I}V_j,\qquad
v\longmapsto (y_j)_{j\in I},
\qquad
y_j=
\begin{cases}
v,&j=i,\\
0_{V_j},&j\ne i.
\end{cases}
$$

Since $$\operatorname{supp}(\iota_i(v))\subseteq\{i\}$$, the family $$\iota_i(v)$$ always belongs to the external direct sum. For example, in $$V_1\oplus V_2\oplus V_3$$, a vector $$v\in V_2$$ gives $$\iota_2(v)=(0_{V_1},v,0_{V_3})$$.

In coordinate $$i$$, the map $$\iota_i$$ keeps the input vector. In every other coordinate, it gives the zero vector of the corresponding space. Since direct-sum operations are coordinatewise, $$\iota_i$$ is linear. Write $$\pi_j$$ for the $$j$$th coordinate projection restricted to the direct sum. Then

$$
\pi_i\circ\iota_i=\operatorname{id}_{V_i},\qquad
\pi_j\circ\iota_i=0_{V_i\to V_j}\quad(j\ne i),
$$

where $$0_{V_i\to V_j}$$ is the zero map. The first identity recovers $$v$$ by projecting $$\iota_i(v)$$ onto coordinate $$i$$, so $$\iota_i$$ is injective.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Linear maps into products and out of external direct sums)</p>

Given a vector space $$A$$ and linear maps $$f_i\colon A\to V_i$$, there is a unique linear $$f\colon A\to\prod_{i\in I}V_i$$ with $$\pi_i\circ f=f_i$$ for every $$i$$. Given a vector space $$B$$ and linear maps $$g_i\colon V_i\to B$$, there is a unique linear $$g\colon\bigoplus_{i\in I}V_i\to B$$ with $$g\circ\iota_i=g_i$$ for every $$i$$. The respective formulas are

$$
f(a)=\bigl(f_i(a)\bigr)_{i\in I},\qquad
g(x)=\sum_{i\in\operatorname{supp}(x)}g_i(x_i).
$$

These are the **universal properties** of the product and the external direct sum.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For the product, the condition $$\pi_i\circ f=f_i$$ determines every coordinate of $$f(a)$$, hence determines $$f(a)$$ uniquely. The stated formula produces exactly this tuple. Linearity follows coordinatewise from linearity of each $$f_i$$.

For the external direct sum, every $$x$$ has the finite expression $$x=\sum_{i\in\operatorname{supp}(x)}\iota_i(x_i)$$. Thus any linear extension of the maps $$g_i$$ must satisfy the stated formula. Conversely, that formula is a finite sum. To check $$g(\lambda x+\mu y)$$, we may sum over the union of the two supports and pad with zeros. Linearity of each $$g_i$$ gives $$g(\lambda x+\mu y)=\lambda g(x)+\mu g(y)$$. For $$x=\iota_i(v)$$, the formula reduces to $$g_i(v)$$.

</details>

**Example 6 (Arbitrary sequences and finitely supported sequences)**

If $$I$$ is finite, every tuple has finite support, so the product and the external direct sum coincide. If $$V_i=K$$ for $$i\in\mathbb N$$, the sequence $$(1_K,1_K,\ldots)$$ belongs to the product $$K^{\mathbb N}$$. Its support is all of $$\mathbb N$$, so it lies outside the external direct sum $$K^{(\mathbb N)}$$.

Taking coefficients, $$\sum_n a_nT^n\mapsto(a_n)_{n\in\mathbb N}$$, gives a vector-space isomorphism $$K[T]\cong K^{(\mathbb N)}$$. It is injective because coefficients determine the polynomial. It is surjective because each finitely supported sequence gives a finite sum of monomials. Both operations act coefficientwise.

Write $$K^{(I)}$$ for the space of finitely supported coefficient families in $$K$$. For a family of vectors $$(v_i)_{i\in I}$$, apply the universal property of the external direct sum to the maps $$K\to E$$, $$\lambda\mapsto\lambda v_i$$. This gives the linear map

$$
A_v\colon K^{(I)}\to E,\qquad
(\lambda_i)_{i\in I}\mapsto\sum_{i\in I}\lambda_i v_i.
$$

The image of $$A_v$$ is the span of $$(v_i)$$. Its kernel consists of the coefficient families that sum to $$0_E$$, so $$A_v$$ is injective exactly when $$(v_i)$$ is linearly independent. It is surjective onto $$E$$ exactly when the family spans $$E$$.

## 6. Internal sums and internal direct sums {#internal-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Sum of a family of subspaces)</p>

Let $$(E_i)_{i\in I}$$ be subspaces of a common space $$E$$. Their **internal sum** consists of finite sums of vectors from the respective $$E_i$$. It is also the span of their union.

$$
\sum_{i\in I}E_i
=\left\{\sum_{i\in J}x_i:
      J\subseteq I,\ \lvert J\rvert<\infty,\ x_i\in E_i\right\}
=\operatorname{span}_K\left(\bigcup_{i\in I}E_i\right).
$$

A linear combination of elements of the union can be grouped by index $$i$$ because each $$E_i$$ is closed under linear combinations. Thus the span and the finite-sum description agree.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Criterion for an internal direct sum)</p>

The canonical sum map

$$
s\colon\bigoplus_{i\in I} E_i\longrightarrow E,\qquad
(x_i)_{i\in I}\longmapsto\sum_{i\in I}x_i
$$

has image $$\sum_{i\in I}E_i$$. The following three conditions are equivalent.

1. The map $$s$$ is injective.
2. Each vector in $$\sum_i E_i$$ has a unique finitely supported family of components $$(x_i)_{i\in I}$$.
3. For every $$i\in I$$, $$E_i\cap\sum_{j\ne i}E_j=\{0_E\}$$.

Under these conditions the internal sum is direct and also written $$\bigoplus_{i\in I}E_i$$. If in addition $$\sum_i E_i=E$$, then $$s$$ is an isomorphism from the external direct sum onto $$E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The map $$s$$ adds only finitely many nonzero components, so it is well-defined and linear. Its image is exactly the set of finite sums. Thus injectivity is equivalent to uniqueness of components for every vector in the image.

Suppose $$s$$ is injective. If $$z\in E_i\cap\sum_{j\ne i}E_j$$, express it as $$z=\sum_{j\ne i}x_j$$ with only finitely many nonzero $$x_j$$. The tuple whose $$i$$th component is $$z$$ and whose other components are $$-x_j$$ sums to $$0_E$$. Injectivity forces every component to vanish, so $$z=0_E$$.

Conversely, if every such intersection is zero and $$\sum_i x_i=0_E$$, then for each $$i$$ we have $$x_i=-\sum_{j\ne i}x_j\in E_i\cap\sum_{j\ne i}E_j$$. Hence every $$x_i=0_E$$. The kernel of $$s$$ is zero, so $$s$$ is injective.

</details>

**Example 7 (Three lines with pairwise zero intersection)**

In $$\mathbb R^2$$, take

$$
E_1=\mathbb R(1,0),\qquad E_2=\mathbb R(0,1),\qquad E_3=\mathbb R(1,1).
$$

Every pair of these lines intersects only at zero. However, $$E_3\subseteq E_1+E_2$$, and $$(1,1)$$ has the two decompositions

$$
(1,1)=(1,0)+(0,1)+(0,0)
     =(0,0)+(0,0)+(1,1).
$$

The sum of the three lines therefore fails to be direct. For three or more subspaces, the criterion checks each subspace against the **sum of all the others**.

**Remark 3 (Direct sums of lines spanned by vectors)**

Let $$(v_i)_{i\in I}$$ be a family of nonzero vectors in $$E$$ and put $$E_i=Kv_i$$. Each component $$x_i\in E_i$$ has a unique form $$x_i=\lambda_i v_i$$. Thus the sum $$\sum_i Kv_i$$ is direct exactly when every finite relation $$\sum_i\lambda_i v_i=0_E$$ forces all $$\lambda_i=0_K$$. This is the **linear independence** condition for $$(v_i)$$. If their direct sum also equals $$E$$, then $$(v_i)$$ is a **basis** of $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Projections and maps preserving the summands)</p>

If $$E=E_1\oplus\cdots\oplus E_n$$, the component map $$p_i(x)=x_i$$ is the projection onto $$E_i$$ along $$\sum_{j\ne i}E_j$$. These projections satisfy

$$
\sum_{i=1}^n p_i=\operatorname{id}_E,\qquad p_i^2=p_i,\qquad p_i\circ p_j=0\quad(i\ne j).
$$

For each $$i$$, let $$T_i\colon E_i\to E_i$$ be an endomorphism. There is a unique endomorphism $$T\colon E\to E$$ whose restriction to $$E_i$$ is $$T_i$$. Write $$T=\bigoplus_{i=1}^nT_i$$. Every endomorphism preserving each $$E_i$$ has this form.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$x=x_i+\sum_{j\ne i}x_j$$. The direct-sum criterion makes the two subspaces in this decomposition complementary, so $$p_i$$ is the stated projection. Adding the $$p_i(x)$$ gives $$x$$. The composition identities follow because $$p_i$$ is the identity on $$E_i$$ and zero on every other $$E_j$$.

Linearity forces $$T(x)=\sum_{i=1}^{n}T_i(x_i)$$. Conversely, this formula defines a linear map because each component projection $$p_i$$ and each $$T_i$$ is linear. For $$x\in E_i$$, only the $$i$$th component can be nonzero, so the restriction is exactly $$T_i$$. If $$T(E_i)\subseteq E_i$$ for every $$i$$, its restrictions give the required tuple of endomorphisms. Composition with another family $$(U_i)$$ acts componentwise because $$T_i(x_i)$$ still belongs to $$E_i$$.

</details>

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
