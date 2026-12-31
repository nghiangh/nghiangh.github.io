---
title: "Determinants"
slug: determinants
topics: [linear-algebra]
order: 70
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

In the real plane, two vectors $$u=(a,c)$$ and $$v=(b,d)$$ determine a parallelogram. The expression $$ad-bc$$ gives its signed area. The absolute value gives its area, the sign reverses when the two vectors are exchanged, and the expression vanishes exactly when the vectors are linearly dependent.

This example suggests three requirements. The determinant is linear in each vector, vanishes when two vectors coincide, and takes the value $$1$$ on a chosen basis. These properties lead to determinants of vector families, endomorphisms, and square matrices. Throughout, $$K$$ is a field.

## 2. Multilinear maps {#multilinear-maps}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Multilinear map)</p>

Let $$E_1,\ldots,E_r,F$$ be vector spaces over $$K$$. A map $$L:E_1\times\cdots\times E_r\to F$$ is **multilinear** if fixing every argument except the $$j$$th makes the map linear in that argument, for every $$j$$. Explicitly, for $$u,v\in E_j$$ and $$a,b\in K$$,

$$
L(\ldots,au+bv,\ldots)
=aL(\ldots,u,\ldots)+bL(\ldots,v,\ldots).
$$

When $$F=K$$, $$L$$ is called a **multilinear form**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Determining a multilinear map on bases)</p>

For each $$j$$, choose a basis $$(e_{ji})_{i=1}^{d_j}$$ of $$E_j$$ and write $$x_j=\sum_i x_{ij}e_{ji}$$. Then

$$
L(x_1,\ldots,x_r)
=\sum_{i_1=1}^{d_1}\cdots\sum_{i_r=1}^{d_r}
     \left(\prod_{j=1}^r x_{i_j j}\right)
     L(e_{1i_1},\ldots,e_{ri_r}).
$$

Conversely, any assignment of values in $$F$$ to the tuples of basis vectors determines exactly one multilinear map.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$L$$ is multilinear. For $$0\le k\le r$$, we prove by induction that expanding the first $$k$$ arguments gives

$$
L(x_1,\ldots,x_r)
=\sum_{i_1=1}^{d_1}\cdots\sum_{i_k=1}^{d_k}
\left(\prod_{j=1}^k x_{i_j j}\right)
L(e_{1i_1},\ldots,e_{ki_k},x_{k+1},\ldots,x_r).
$$

When $$k=0$$, the right-hand side consists of the single term $$L(x_1,\ldots,x_r)$$ with coefficient $$1_K$$. Suppose the formula holds at $$k<r$$. In each term, fix all arguments except the one in slot $$k+1$$. Linearity in this slot gives

$$
\begin{aligned}
&L(e_{1i_1},\ldots,e_{ki_k},x_{k+1},x_{k+2},\ldots,x_r)\\
&\quad=\sum_{i_{k+1}=1}^{d_{k+1}}x_{i_{k+1},k+1}
L(e_{1i_1},\ldots,e_{ki_k},e_{k+1,i_{k+1}},x_{k+2},\ldots,x_r).
\end{aligned}
$$

Substituting this equality into the sum at step $$k$$ adds a sum over $$i_{k+1}$$. The coefficient of each term becomes $$\bigl(\prod_{j=1}^k x_{i_j j}\bigr)x_{i_{k+1},k+1}=\prod_{j=1}^{k+1}x_{i_j j}$$. This proves the formula at $$k+1$$. Setting $$k=r$$ gives the formula in the proposition.

Conversely, let $$\mathcal I=\{1,\ldots,d_1\}\times\cdots\times\{1,\ldots,d_r\}$$ and prescribe $$y_{\mathbf i}\in F$$ for each index tuple $$\mathbf i=(i_1,\ldots,i_r)\in\mathcal I$$. Define

$$
L_0(x_1,\ldots,x_r)
=\sum_{\mathbf i\in\mathcal I}
\left(\prod_{j=1}^r x_{i_j j}\right)y_{\mathbf i}.
$$

The coordinates $$x_{ij}$$ are unique in the basis of $$E_j$$, so the sum determines a unique value in $$F$$ for each input tuple. Fix slot $$\ell$$ and hold the other arguments fixed. For $$u=\sum_i u_i e_{\ell i}$$, $$v=\sum_i v_i e_{\ell i}$$, and $$a,b\in K$$, coordinate $$i$$ of $$au+bv$$ is $$au_i+bv_i$$. Set $$w_{\mathbf i}=\bigl(\prod_{j\ne\ell}x_{i_j j}\bigr)y_{\mathbf i}$$. The vectors $$w_{\mathbf i}$$ are independent of the argument in slot $$\ell$$, so

$$
\begin{aligned}
L_0(\ldots,au+bv,\ldots)
&=\sum_{\mathbf i\in\mathcal I}(au_{i_\ell}+bv_{i_\ell})w_{\mathbf i}\\
&=a\sum_{\mathbf i\in\mathcal I}u_{i_\ell}w_{\mathbf i}
  +b\sum_{\mathbf i\in\mathcal I}v_{i_\ell}w_{\mathbf i}\\
&=aL_0(\ldots,u,\ldots)+bL_0(\ldots,v,\ldots).
\end{aligned}
$$

Since $$\ell$$ was arbitrary, $$L_0$$ is multilinear. For $$\mathbf p=(p_1,\ldots,p_r)\in\mathcal I$$, coordinate $$i_j$$ of $$e_{jp_j}$$ is $$\delta_{i_jp_j}$$, which is $$1_K$$ if $$i_j=p_j$$ and $$0_K$$ otherwise. Hence

$$
L_0(e_{1p_1},\ldots,e_{rp_r})
=\sum_{\mathbf i\in\mathcal I}
\left(\prod_{j=1}^r\delta_{i_jp_j}\right)y_{\mathbf i}
=y_{\mathbf p}.
$$

Thus $$L_0$$ takes the prescribed values. If another multilinear map $$M$$ takes the same values, the expansion already proved gives $$M(x_1,\ldots,x_r)=L_0(x_1,\ldots,x_r)$$ for every input tuple. Hence $$M=L_0$$.

If some $$d_j=0$$, then $$E_j=\{0\}$$. Every input tuple has the zero vector in slot $$j$$, so linearity in that slot forces the value to be $$0_F$$. The index set $$\mathcal I$$ is empty, and the empty sum in the formula also gives the zero map.

</details>

Multilinear maps form a vector space under pointwise operations. If $$F=K$$ and the $$E_j$$ are finite-dimensional, each index tuple $$(i_1,\ldots,i_r)$$ gives a coordinate form $$x_{i_1 1}\cdots x_{i_r r}$$. These forms span by the formula above and are independent by evaluation on the basis tuples. The space of forms therefore has dimension $$d_1\cdots d_r$$.

## 3. Alternating forms and permutation sign {#alternating-forms}

For $$\sigma\in S_r$$, the parity of its inversion count determines its sign $$\operatorname{sgn}(\sigma)$$. If $$\sigma$$ is a product of $$k$$ transpositions, its sign is $$(-1)^k$$. We use multiplicativity of the sign and the fact that each transposition has sign $$-1$$. See the proofs in [Transpositions, sign, and alternating groups]({{ '/writing/algebra/permutation-groups/' | relative_url }}#sign-and-alternating-groups).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Symmetric, asymmetric, and alternating forms)</p>

Let $$L:E^r\to K$$ be an $$r$$-linear form. It is **symmetric** if $$L(x_{\sigma(1)},\ldots,x_{\sigma(r)})=L(x_1,\ldots,x_r)$$ for every permutation $$\sigma$$, and **asymmetric** if

$$
L(x_{\sigma(1)},\ldots,x_{\sigma(r)})
=\operatorname{sgn}(\sigma)L(x_1,\ldots,x_r).
$$

It is **alternating** if $$L(x_1,\ldots,x_r)=0$$ whenever there are indices $$i<j$$ with $$x_i=x_j$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Swapping, adding linear combinations, and dependence)</p>

The notation $$\operatorname{char}K$$ denotes the [characteristic]({{ '/writing/algebra/prime-numbers-and-ideals/' | relative_url }}#field-characteristic) of the field $$K$$.

An alternating multilinear form is asymmetric. The converse holds if $$\operatorname{char}K\ne 2$$. Replacing $$x_j$$ by $$x_j+\sum_{i\ne j}c_i x_i$$ preserves the value of an alternating form. Every alternating form vanishes on a linearly dependent family.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix two slots $$p<q$$ and every argument outside those slots. Write $$B(u,v)$$ for the value of $$L$$ with $$u$$ in slot $$p$$ and $$v$$ in slot $$q$$. Suppose $$L$$ is alternating. Then $$B(w,w)=0_K$$ for every $$w$$. Expanding in both arguments gives

$$
\begin{aligned}
0_K
 &=B(u+v,u+v)\\
 &=B(u,u)+B(u,v)+B(v,u)+B(v,v)\\
 &=B(u,v)+B(v,u).
\end{aligned}
$$

Thus $$B(v,u)=-B(u,v)$$. The slots were arbitrary, so exchanging any two arguments multiplies the value by $$-1_K$$. If $$\sigma=\tau_1\circ\cdots\circ\tau_m$$ is a product of $$m$$ transpositions, applying the exchange identity $$m$$ times gives

$$
L(x_{\sigma(1)},\ldots,x_{\sigma(r)})
=(-1_K)^mL(x_1,\ldots,x_r)
=\operatorname{sgn}(\sigma)L(x_1,\ldots,x_r).
$$

Conversely, suppose $$L$$ is asymmetric and $$x_p=x_q$$. Set $$\tau=(p\,q)$$. Exchanging these equal arguments fixes the input tuple, while $$\operatorname{sgn}(\tau)=-1$$. Therefore

$$
L(x_1,\ldots,x_r)=L(x_{\tau(1)},\ldots,x_{\tau(r)})
=-L(x_1,\ldots,x_r).
$$

It follows that $$(2\cdot1_K)L(x_1,\ldots,x_r)=0_K$$. If $$\operatorname{char}K\ne2$$, then $$2\cdot1_K$$ is invertible, so $$L(x_1,\ldots,x_r)=0_K$$. This is the alternating condition.

For alternating $$L$$, linearity in slot $$j$$ gives

$$
\begin{aligned}
L\left(\ldots,x_j+\sum_{i\ne j}c_i x_i,\ldots\right)
&=L(x_1,\ldots,x_r)\\
&\quad+\sum_{i\ne j}c_i L(x_1,\ldots,x_{j-1},x_i,x_{j+1},\ldots,x_r).
\end{aligned}
$$

In each added term, the same vector $$x_i$$ occupies slots $$i$$ and $$j$$, so all those terms vanish. If $$(x_1,\ldots,x_r)$$ is dependent, choose $$a_1,\ldots,a_r$$ satisfying $$\sum_i a_i x_i=0_E$$ with $$a_j\ne0_K$$. Solve for $$x_j=-\sum_{i\ne j}(a_i/a_j)x_i$$ and expand in slot $$j$$ to obtain

$$
L(x_1,\ldots,x_r)
=-\sum_{i\ne j}\frac{a_i}{a_j}
 L(x_1,\ldots,x_{j-1},x_i,x_{j+1},\ldots,x_r)=0_K.
$$

The last equality again follows from alternation, since every term has $$x_i$$ in two slots.

</details>

In characteristic $$2$$, the form $$B(x,y)=xy$$ on $$K\times K$$ satisfies skew-symmetry because $$-1_K=1_K$$. Since $$B(1_K,1_K)=1_K$$, alternation is a stronger condition in this case.

## 4. Determinant of vectors in a basis {#determinant-of-vectors}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence and uniqueness of the normalized alternating form)</p>

Let $$E$$ have dimension $$n\ge1$$ and ordered basis $$\mathcal B=(e_1,\ldots,e_n)$$. There is a unique alternating $$n$$-linear form $$D_{\mathcal B}$$ with $$D_{\mathcal B}(e_1,\ldots,e_n)=1_K$$. We call $$D_{\mathcal B}(x_1,\ldots,x_n)$$ the **determinant of the vector tuple in the basis** $$\mathcal B$$. The Leibniz formula is
$$
D_{\mathcal B}(x_1,\ldots,x_n)
=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
  \prod_{j=1}^n a_{\sigma(j),j},
\qquad x_j=\sum_{i=1}^n a_{ij}e_i.
$$

Every alternating $$n$$-linear form $$L$$ on $$E$$ is $$L(e_1,\ldots,e_n)D_{\mathcal B}$$. The space of such forms has dimension $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$L$$ be an alternating $$n$$-linear form and write $$x_j=\sum_i a_{ij}e_i$$. The expansion in basis vectors gives

$$
L(x_1,\ldots,x_n)
=\sum_{i_1,\ldots,i_n=1}^n
   \left(\prod_{j=1}^n a_{i_j,j}\right)L(e_{i_1},\ldots,e_{i_n}).
$$

If $$i_p=i_q$$ for $$p\ne q$$, two arguments of $$L(e_{i_1},\ldots,e_{i_n})$$ coincide, so that term vanishes. When the indices are pairwise distinct, the map $$j\mapsto i_j$$ is a bijection of $$\{1,\ldots,n\}$$. Write $$i_j=\sigma(j)$$. Asymmetry gives

$$
L(e_{\sigma(1)},\ldots,e_{\sigma(n)})
=\operatorname{sgn}(\sigma)L(e_1,\ldots,e_n).
$$

Thus every $$L$$ equals $$L(e_1,\ldots,e_n)$$ times the Leibniz expression. In particular, when $$L(e_1,\ldots,e_n)=1_K$$, that expression determines the value of $$L$$ on every input tuple.

Define $$D_{\mathcal B}$$ by the Leibniz sum. If all arguments except $$x_q$$ are fixed, the term for $$\sigma$$ is $$a_{\sigma(q),q}$$ times a fixed scalar. The coordinate $$a_{\sigma(q),q}$$ is linear in $$x_q$$, so the entire sum is linear in $$x_q$$. This holds for every $$q$$, proving multilinearity.

Suppose $$x_p=x_q$$ for $$p\ne q$$ and put $$\tau=(p\,q)$$. Coordinate columns $$p,q$$ coincide. The map $$\sigma\mapsto\sigma\circ\tau$$ is an involution on $$S_n$$ with no fixed points, since $$\sigma\circ\tau=\sigma$$ would imply $$\tau=\operatorname{id}$$. It therefore partitions the Leibniz sum into pairs. In each pair,

$$
\begin{aligned}
\prod_{j=1}^n a_{\sigma(\tau(j)),j}
&=a_{\sigma(q),p}\,a_{\sigma(p),q}
  \prod_{j\ne p,q}a_{\sigma(j),j}\\
&=a_{\sigma(q),q}\,a_{\sigma(p),p}
  \prod_{j\ne p,q}a_{\sigma(j),j}
 =\prod_{j=1}^n a_{\sigma(j),j}.
\end{aligned}
$$

Also, $$\operatorname{sgn}(\sigma\circ\tau)=-\operatorname{sgn}(\sigma)$$, so the two terms sum to $$0_K$$. This holds in characteristic $$2$$ as well, since a scalar plus its additive inverse is $$0_K$$. Thus $$D_{\mathcal B}$$ is alternating.

On $$(e_1,\ldots,e_n)$$ we have $$a_{ij}=\delta_{ij}$$. The term for $$\sigma$$ contains the product $$\prod_j\delta_{\sigma(j),j}$$, which is $$1_K$$ for the identity and $$0_K$$ if any position moves. Hence $$D_{\mathcal B}(e_1,\ldots,e_n)=1_K$$. The initial expansion now gives uniqueness of the normalized form and shows that every alternating $$n$$-linear form is its scalar multiple. Since $$D_{\mathcal B}\ne0$$, the space of forms has basis $$(D_{\mathcal B})$$ and dimension $$1$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Change of basis and the basis criterion)</p>

For two ordered bases $$\mathcal B$$ and $$\mathcal C=(f_1,\ldots,f_n)$$,
$$
D_{\mathcal B}(x_1,\ldots,x_n)
=D_{\mathcal B}(f_1,\ldots,f_n)\,D_{\mathcal C}(x_1,\ldots,x_n).
$$

A tuple of $$n$$ vectors is a basis of $$E$$ exactly when its determinant is nonzero.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$x_j=\sum_{i=1}^n b_{ij}f_i$$ in the basis $$\mathcal C$$. Expanding $$D_{\mathcal B}$$ on these inputs, all terms with repeated basis vectors vanish. Applying asymmetry to the remaining terms gives

$$
\begin{aligned}
D_{\mathcal B}(x_1,\ldots,x_n)
&=\sum_{\sigma\in S_n}\left(\prod_{j=1}^n b_{\sigma(j),j}\right)
   D_{\mathcal B}(f_{\sigma(1)},\ldots,f_{\sigma(n)})\\
&=D_{\mathcal B}(f_1,\ldots,f_n)
   \sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
   \prod_{j=1}^n b_{\sigma(j),j}\\
&=D_{\mathcal B}(f_1,\ldots,f_n)D_{\mathcal C}(x_1,\ldots,x_n).
\end{aligned}
$$

To see that the change-of-basis factor is nonzero, substitute $$x_j=e_j$$ for every $$j$$. Since $$D_{\mathcal B}(e_1,\ldots,e_n)=1_K$$,

$$
1_K=D_{\mathcal B}(f_1,\ldots,f_n)D_{\mathcal C}(e_1,\ldots,e_n).
$$

Thus $$D_{\mathcal B}(f_1,\ldots,f_n)\ne0_K$$ and $$D_{\mathcal C}(e_1,\ldots,e_n)=D_{\mathcal B}(f_1,\ldots,f_n)^{-1}$$. If $$(x_1,\ldots,x_n)$$ is a basis, take it for $$\mathcal C$$ to see that its determinant in $$\mathcal B$$ is nonzero. If $$D_{\mathcal B}(x_1,\ldots,x_n)\ne0_K$$, the proposition on alternating forms forces the tuple to be independent. It has exactly $$n=\dim_K(E)$$ elements, so it is a basis.

</details>

## 5. Determinant of an endomorphism {#endomorphism-determinant}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Determinant of an endomorphism)</p>

Let $$E$$ be finite-dimensional and $$T:E\to E$$ linear. The **determinant** $$\det(T)$$ is the unique scalar satisfying
$$
D(T(x_1),\ldots,T(x_n))=\det(T)D(x_1,\ldots,x_n).
$$

for every alternating $$n$$-linear form $$D$$ on $$E$$, where $$n=\dim_K(E)\ge1$$. If $$E=\{0\}$$, set $$\det(T)=1_K$$.

</div>

To see that the scalar is uniquely determined, fix a nonzero alternating form $$D$$. The map $$(x_1,\ldots,x_n)\mapsto D(T(x_1),\ldots,T(x_n))$$ is multilinear because $$T(ax+by)=aT(x)+bT(y)$$ and $$D$$ is linear in each slot. If $$x_i=x_j$$, then $$T(x_i)=T(x_j)$$, so the new form is alternating. Since the space of alternating $$n$$-linear forms has dimension $$1$$, the new form equals $$cD$$ for a unique $$c\in K$$. For any other alternating form $$D'=\lambda D$$,

$$
\begin{aligned}
D'(T(x_1),\ldots,T(x_n))
&=\lambda D(T(x_1),\ldots,T(x_n))\\
&=\lambda c D(x_1,\ldots,x_n)\\
&=cD'(x_1,\ldots,x_n).
\end{aligned}
$$

Thus the same scalar $$c$$ works for every $$D'$$ and equals $$\det(T)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Multiplicativity and invertibility)</p>

For $$S,T\in\operatorname{End}_K(E)$$,

$$
\det(\operatorname{id}_E)=1_K,\qquad
\det(S\circ T)=\det(S)\det(T).
$$

The map $$T$$ is invertible exactly when $$\det(T)\ne0_K$$. If $$T$$ is invertible, then $$\det(T^{-1})=\det(T)^{-1}$$. In the basis $$\mathcal B=(e_1,\ldots,e_n)$$,

$$
\det(T)=D_{\mathcal B}(T(e_1),\ldots,T(e_n)).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$n\ge1$$ and put $$D=D_{\mathcal B}$$. Taking $$x_j=e_j$$ in the defining identity for $$\det(T)$$ gives

$$
D(T(e_1),\ldots,T(e_n))=\det(T)D(e_1,\ldots,e_n)=\det(T).
$$

When $$T=\operatorname{id}_E$$, the left-hand side is $$1_K$$. For endomorphisms $$S,T$$, use the defining identity for $$S$$ on the tuple $$(T(e_1),\ldots,T(e_n))$$, then use the formula just obtained for $$T$$.

$$
\begin{aligned}
\det(S\circ T)
&=D(S(T(e_1)),\ldots,S(T(e_n)))\\
&=\det(S)D(T(e_1),\ldots,T(e_n))\\
&=\det(S)\det(T).
\end{aligned}
$$

By the basis criterion, $$\det(T)\ne0_K$$ exactly when $$(T(e_1),\ldots,T(e_n))$$ is a basis of $$E$$. If it is a basis, define $$U:E\to E$$ linearly by $$U(T(e_j))=e_j$$ for every $$j$$. The composition $$U\circ T$$ fixes each $$e_j$$, and $$T\circ U$$ fixes each $$T(e_j)$$. Each composition is the identity because it fixes every vector of a basis. Hence $$U=T^{-1}$$. Conversely, if $$T$$ is invertible, multiplicativity for $$T^{-1}\circ T$$ gives

$$
1_K=\det(T^{-1}\circ T)=\det(T^{-1})\det(T).
$$

Since this product is $$1_K$$, we have $$\det(T)\ne0_K$$ and $$\det(T^{-1})=\det(T)^{-1}$$. In the zero space, the sole endomorphism is the identity. The identities then follow from the convention that its determinant is $$1_K$$.

</details>

For $$n\ge1$$, the determinant is a surjective group homomorphism from $$\operatorname{GL}_K(E)$$ to $$K^\times$$. Indeed, the map sending $$e_1$$ to $$a e_1$$ and fixing the remaining basis vectors has determinant $$a$$ for any $$a\ne0_K$$. Its kernel $$\operatorname{SL}_K(E)=\{T\in\operatorname{GL}_K(E):\det(T)=1_K\}$$ is called the **special linear group**.

For each $$\sigma\in S_n$$, the basis permutation map $$P_\sigma(e_j)=e_{\sigma(j)}$$ satisfies $$\det(P_\sigma)=\operatorname{sgn}(\sigma)$$ in $$K$$. Over $$\mathbb R$$, a positive value corresponds to an even permutation and a negative value to an odd one. Over an arbitrary field, the sign here is the coefficient $$1_K$$ or $$-1_K$$, and these coefficients coincide in characteristic $$2$$.

## 6. Determinants of square matrices and elementary operations {#matrix-determinant}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Determinant of a square matrix)</p>

Let $$A=(a_{ij})\in M_n(K)$$ have columns $$A_1,\ldots,A_n$$. Its determinant is $$D_{\mathcal B}(A_1,\ldots,A_n)$$, where $$\mathcal B$$ is the standard basis of $$K^n$$. The Leibniz formula gives

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
 a_{\sigma(1),1}\cdots a_{\sigma(n),n}.
$$

The determinant of the square matrix of size $$0$$ is defined to be $$1_K$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Products, similarity, and transpose)</p>

For $$A,B\in M_n(K)$$ and $$P\in\operatorname{GL}_n(K)$$,

$$
\det(AB)=\det A\det B,\qquad
\det(P^{-1}AP)=\det A,\qquad
\det(A^\top)=\det A.
$$

The matrix $$A$$ is invertible exactly when $$\det A\ne0_K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$T_A(x)=Ax$$ and $$T_B(x)=Bx$$ on $$K^n$$. On a standard basis vector, $$T_A(e_j)=A_j$$, the $$j$$th column of $$A$$. The formula for the determinant of an endomorphism in terms of the basis images gives $$\det(T_A)=\det A$$ and similarly $$\det(T_B)=\det B$$. For every $$x\in K^n$$,

$$
(T_A\circ T_B)(x)=A(Bx)=(AB)x=T_{AB}(x).
$$

Hence $$\det(AB)=\det(T_{AB})=\det(T_A)\det(T_B)=\det A\det B$$. The matrix $$A$$ is invertible exactly when $$T_A$$ is invertible. A matrix inverse gives a linear inverse, and the standard matrix of a linear inverse satisfies both matrix product identities with $$A$$. The criterion for endomorphisms therefore gives the equivalence with $$\det A\ne0_K$$.

For invertible $$P$$, multiplicativity applied to $$P^{-1}P=I_n$$ gives $$\det(P^{-1})\det P=1_K$$. It follows that

$$
\begin{aligned}
\det(P^{-1}AP)
&=\det(P^{-1})\det A\det P\\
&=\det A\bigl(\det(P^{-1})\det P\bigr)
=\det A.
\end{aligned}
$$

For transposition, use the Leibniz formula and $$1=\operatorname{sgn}(\sigma\sigma^{-1})=\operatorname{sgn}(\sigma)\operatorname{sgn}(\sigma^{-1})$$. Since the sign takes values $$\pm1$$, $$\operatorname{sgn}(\sigma^{-1})=\operatorname{sgn}(\sigma)$$. Within each product, set $$i=\sigma(j)$$, so $$j=\sigma^{-1}(i)$$ and $$i$$ ranges over the same index set. In the sum, set $$\pi=\sigma^{-1}$$, a bijective change of variable on $$S_n$$. The two reindexings give

$$
\begin{aligned}
\det(A^\top)
 &=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)
     \prod_{j=1}^n a_{j,\sigma(j)}\\
 &=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma^{-1})
     \prod_{i=1}^n a_{\sigma^{-1}(i),i}\\
 &=\sum_{\pi\in S_n}\operatorname{sgn}(\pi)
     \prod_{i=1}^n a_{\pi(i),i}
 =\det A.
\end{aligned}
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Elementary operations and triangular determinants)</p>

Elementary row operations affect the determinant as follows.
$$
\begin{aligned}
R_i\leftrightarrow R_j \ (i\ne j)&:\quad \det\mapsto-\det,\\
R_i\leftarrow aR_i&:\quad \det\mapsto a\det,\\
R_i\leftarrow R_i+cR_j \ (i\ne j)&:\quad \det\mapsto\det.
\end{aligned}
$$

The same rules hold for columns. If $$A$$ is upper or lower triangular, $$\det A=\prod_{j=1}^n a_{jj}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$D=D_{\mathcal B}$$ for the standard basis and write $$\det A=D(A_1,\ldots,A_n)$$. Exchanging columns $$p$$ and $$q$$ is a transposition of the arguments. Asymmetry multiplies the value by $$\operatorname{sgn}((p\,q))=-1_K$$. Scaling column $$p$$ by $$a$$ gives

$$
D(A_1,\ldots,aA_p,\ldots,A_n)=aD(A_1,\ldots,A_p,\ldots,A_n).
$$

For $$p\ne q$$, linearity in column $$p$$ also gives

$$
\begin{aligned}
&D(A_1,\ldots,A_{p-1},A_p+cA_q,A_{p+1},\ldots,A_n)\\
&\quad=D(A_1,\ldots,A_n)
+cD(A_1,\ldots,A_{p-1},A_q,A_{p+1},\ldots,A_n)\\
&\quad=D(A_1,\ldots,A_n).
\end{aligned}
$$

Alternation kills the second term because $$A_q$$ appears in both slots $$p$$ and $$q$$. If $$B$$ is obtained from $$A$$ by a row operation, $$B^\top$$ is obtained from $$A^\top$$ by the corresponding column operation with the same coefficient. Apply the column rule and use $$\det(B^\top)=\det B$$ and $$\det(A^\top)=\det A$$ to obtain the row rule.

If $$A$$ is upper triangular, $$a_{\sigma(j),j}=0_K$$ whenever $$\sigma(j)>j$$. Thus a nonzero Leibniz term can only arise from a permutation satisfying $$\sigma(j)\le j$$ for every $$j$$. But a permutation preserves the sum of indices, so

$$
\sum_{j=1}^n(j-\sigma(j))=\sum_{j=1}^n j-\sum_{j=1}^n \sigma(j)=0.
$$

Every difference on the left is a nonnegative integer, so each is zero. Thus all permutations except the identity contribute zero. The identity term has sign $$1_K$$ and gives $$\prod_j a_{jj}$$, including when that product is zero. If $$A$$ is lower triangular, $$A^\top$$ is upper triangular with the same diagonal, so $$\det A=\det(A^\top)=\prod_j a_{jj}$$.

</details>

**Example 1 (Computing a determinant by row elimination).** The operations $$R_2\leftarrow R_2-2R_1$$, $$R_3\leftarrow R_3-R_1$$, and $$R_3\leftarrow R_3+R_2$$ all preserve the determinant. Hence

$$
\det\begin{pmatrix}1&2&1\\2&5&3\\1&1&2\end{pmatrix}
=\det\begin{pmatrix}1&2&1\\0&1&1\\0&0&2\end{pmatrix}=2.
$$

Over $$\mathbb R$$ this matrix is invertible. If the entries are interpreted in a field of characteristic $$2$$, the result is $$0_K$$.

Over $$\mathbb R$$ the sign of $$\det A$$ can be read during elimination. If row additions and $$q$$ row swaps reduce $$A$$ to an upper triangular matrix $$U=(u_{ij})$$, then $$\det A=(-1)^q\prod_i u_{ii}$$. When every $$u_{ii}$$ is nonzero, the sign is the product of the row permutation sign and the signs of the diagonal entries. If any diagonal entry is zero, the determinant is zero.

### 6.1. Determinant, orientation, and volume {#geometric-meaning}

Work in $$\mathbb R^n$$ with its standard orthonormal basis $$\mathcal E=(e_1,\ldots,e_n)$$. The ordered vectors $$(x_1,\ldots,x_n)$$ generate the parallelotope

$$
P(x_1,\ldots,x_n)
=\left\{\sum_{i=1}^n t_i x_i:\ 0\le t_i\le1\text{ for every }i\right\}.
$$

In the plane this is a parallelogram. In three dimensions it is a solid with parallelogram faces. When the edges are independent, the sign of $$D_{\mathcal E}(x_1,\ldots,x_n)$$ compares the orientation of the ordered edges with the orientation of $$\mathcal E$$. Exchanging two edges leaves the solid unchanged and reverses its orientation, so the signed volume changes sign.

To see why signed volume is linear in each edge, fix the other edges as a base. If they are independent, they span a hyperplane. Once the positive normal direction is chosen in accordance with the ordering, the signed height of the varying edge is its component along that normal. This component is linear in the edge. Multiplying by the fixed volume of the base gives linearity in that slot. Adding a linear combination of the base edges also leaves the volume unchanged because that combination has zero normal component. If the base edges are dependent, every resulting parallelotope has zero $$n$$-dimensional volume. Alternation captures the case of two coincident edges, while normalization sets the volume of the unit cube to $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Signed volume and the volume scale factor)</p>

Let $$P=P(x_1,\ldots,x_n)$$ and let $$T:\mathbb R^n\to\mathbb R^n$$ be linear. Write $$\operatorname{vol}_n$$ for $$n$$-dimensional Euclidean volume. Then

$$
\begin{aligned}
\operatorname{vol}_n(P(x_1,\ldots,x_n))
&=\bigl\lvert D_{\mathcal E}(x_1,\ldots,x_n)\bigr\rvert,\\
D_{\mathcal E}(T(x_1),\ldots,T(x_n))
&=\det(T)D_{\mathcal E}(x_1,\ldots,x_n),\\
\operatorname{vol}_n(T(P))
&=\lvert\det(T)\rvert\,\operatorname{vol}_n(P).
\end{aligned}
$$

When $$\operatorname{vol}_n(P)>0$$, these identities give two ratios.

$$
\det(T)=\frac{D_{\mathcal E}(T(x_1),\ldots,T(x_n))}
                   {D_{\mathcal E}(x_1,\ldots,x_n)},\qquad
\lvert\det(T)\rvert
=\frac{\operatorname{vol}_n(T(P))}{\operatorname{vol}_n(P)}.
$$

If $$\det(T)>0$$, orientation is preserved. If $$\det(T)<0$$, orientation is reversed. If $$\det(T)=0$$, the image lies in a subspace of dimension less than $$n$$ and has zero $$n$$-dimensional volume.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$(x_1,\ldots,x_n)$$ is dependent, the parallelotope lies in a subspace of dimension less than $$n$$, so its $$n$$-dimensional volume is zero. Its determinant also vanishes by alternation. Now assume that the edges are independent. Set $$W_0=\{0\}$$ and, for each $$1\le i\le n$$, take

$$
W_{i-1}=\operatorname{span}\{x_1,\ldots,x_{i-1}\},\qquad
u_i=x_i-\operatorname{proj}_{W_{i-1}}(x_i).
$$

Consider the parallelotope generated by $$x_1,\ldots,x_i$$ in its $$i$$-dimensional span. Its base is generated by $$x_1,\ldots,x_{i-1}$$. The cross-sections parallel to the base are translates of the base at perpendicular distances spanning an interval of length $$\lVert u_i\rVert$$. Thus the $$i$$-dimensional volume is the base volume times the height $$\lVert u_i\rVert$$. Successive applications of the base-times-height formula, starting with the length $$\lVert u_1\rVert=\lVert x_1\rVert$$, give

$$
\operatorname{vol}_n(P(x_1,\ldots,x_n))
=\prod_{i=1}^n\lVert u_i\rVert.
$$

Each replacement of $$x_i$$ by $$u_i$$ subtracts a linear combination of the preceding edges. The already replaced edges $$(u_1,\ldots,u_{i-1})$$ still span $$W_{i-1}$$, because each difference $$x_j-u_j$$ belongs to the span of the edges preceding slot $$j$$. The replacement therefore preserves the determinant. The vectors $$q_i=u_i/\lVert u_i\rVert$$ form an orthonormal basis. The matrix $$Q$$ with columns $$q_i$$ satisfies $$Q^\top Q=I_n$$, so $$1=\det(Q^\top Q)=(\det Q)^2$$. Multilinearity lets us factor out the edge lengths, giving

$$
D_{\mathcal E}(x_1,\ldots,x_n)
=D_{\mathcal E}(u_1,\ldots,u_n)
=\left(\prod_{i=1}^n\lVert u_i\rVert\right)\det Q.
$$

Since $$\lvert\det Q\rvert=1$$, taking absolute values proves the first volume identity.

Linearity sends $$\sum_i t_i x_i$$ to $$\sum_i t_i T(x_i)$$ with the same coefficients $$t_i$$. As the coefficients range over $$[0,1]$$, this gives the set equality

$$
T(P(x_1,\ldots,x_n))=P(T(x_1),\ldots,T(x_n)).
$$

The signed volume identity is the defining formula for $$\det(T)$$ applied to the normalized form $$D_{\mathcal E}$$. Take absolute values and apply the volume formula to both sets of edges to obtain the scale factor $$\lvert\det(T)\rvert$$. If $$\det(T)=0$$, $$T$$ is singular, so the image of the parallelotope lies in the proper subspace $$\operatorname{im}T$$.

</details>

In the plane, take $$x_1=(1,0)$$, $$x_2=(1,2)$$, and $$T(a,b)=(-2a+b,3b)$$. Then $$T(x_1)=(-2,0)$$ and $$T(x_2)=(0,6)$$. The standard matrix of $$T$$ is upper triangular with diagonal entries $$-2$$ and $$3$$, so $$\det(T)=-6$$. Computing on the two edge tuples gives

$$
D_{\mathcal E}(x_1,x_2)
=\det\begin{pmatrix}1&1\\0&2\end{pmatrix}=2,\qquad
D_{\mathcal E}(T(x_1),T(x_2))
=\det\begin{pmatrix}-2&0\\0&6\end{pmatrix}=-12.
$$

The area goes from $$2$$ to $$12$$, a factor of $$6$$. The curved arrows run from the first edge to the second. The original pair turns counterclockwise and its image turns clockwise.

<figure class="article-figure">
  <img src="{{ '/assets/determinant-volume-scaling.png' | relative_url }}" alt="Two coordinate plots at the same scale. On the left, edges from the origin to (1, 0) and (1, 2) form a counterclockwise parallelogram of area 2. On the right, their images end at (−2, 0) and (0, 6), forming a clockwise rectangle of area 12." width="2064" height="1284" loading="lazy">
  <figcaption>The transformation multiplies area by 6 and reverses orientation. The signed area changes from 2 to −12.</figcaption>
</figure>

## 7. Minors, Laplace expansion, and the adjugate {#minors-and-laplace}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Minors, cofactors, and the adjugate)</p>

For index sets $$I,J$$ of equal cardinality, let $$A[I,J]$$ be the submatrix formed by the rows in $$I$$ and columns in $$J$$, each in increasing order. The value $$\det A[I,J]$$ is a **minor** of order $$\lvert I\rvert$$. When $$I=J$$, it is a principal minor.

For a square matrix $$A\in M_n(K)$$, complements are taken in $$\{1,\ldots,n\}$$. The **cofactor** at $$(i,j)$$ and the **adjugate** are
$$
C_{ij}=(-1)^{i+j}\det A[\{i\}^c,\{j\}^c],
\qquad
\operatorname{adj}(A)=(C_{ji})_{i,j=1}^n.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Laplace expansion along a set of columns)</p>

Fix a column set $$J$$ of size $$p$$ and write $$s(J)=\sum_{j\in J}j$$. Then
$$
\det A
=\sum_{\substack{I\subseteq\{1,\ldots,n\}\\ \lvert I\rvert=p}}
(-1)^{s(I)+s(J)}\det A[I,J]\,\det A[I^c,J^c].
$$

Taking $$p=1$$ and $$J=\{j\}$$ gives the expansion along column $$j$$. Transposition gives the expansion along row $$i$$. Explicitly,

$$
\det A=\sum_{i=1}^n a_{ij}C_{ij}\quad(j\text{ fixed}),\qquad
\det A=\sum_{j=1}^n a_{ij}C_{ij}\quad(i\text{ fixed}).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each Leibniz term has a permutation $$\sigma$$ and selects row $$\sigma(j)$$ in column $$j$$. Since $$\sigma$$ is bijective, the row set $$I=\sigma(J)$$ has exactly $$p$$ elements. The permutation sets for the different choices of $$I$$ partition $$S_n$$, so

$$
\det A=\sum_{\substack{I\subseteq\{1,\ldots,n\}\\ \lvert I\rvert=p}} S_I,\qquad
S_I=\sum_{\substack{\sigma\in S_n\\\sigma(J)=I}}
  \operatorname{sgn}(\sigma)\prod_{j=1}^n a_{\sigma(j),j}.
$$

Fix $$I$$. Let $$\alpha$$ list the elements of $$I$$ in increasing order and then those of $$I^c$$ in increasing order. Likewise, let $$\beta$$ list $$J$$ and then $$J^c$$. If $$I=\{i_1<\cdots<i_p\}$$, the new list places $$i_k$$ before exactly $$i_k-k$$ smaller elements of $$I^c$$. These are all inversions with $$i_k$$ as their first entry because order is preserved within each group. Thus

$$
\operatorname{sgn}(\alpha)=(-1)^{s(I)-p(p+1)/2},\qquad
\operatorname{sgn}(\beta)=(-1)^{s(J)-p(p+1)/2}.
$$

For each $$\sigma$$ satisfying $$\sigma(J)=I$$, pass to positions within the reordered lists by setting

$$
\tau=\alpha^{-1}\circ\sigma\circ\beta,\qquad
\operatorname{sgn}(\sigma)
 =\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta)\operatorname{sgn}(\tau).
$$

Since $$\beta(\{1,\ldots,p\})=J$$ and $$\alpha(\{1,\ldots,p\})=I$$, $$\tau$$ maps $$\{1,\ldots,p\}$$ onto itself. It therefore determines a pair $$(u,v)\in S_p\times S_{n-p}$$ with $$\tau(k)=u(k)$$ for $$1\le k\le p$$ and $$\tau(p+k)=p+v(k)$$ for $$1\le k\le n-p$$. Conversely, each pair uniquely determines $$\tau$$ and hence $$\sigma=\alpha\circ\tau\circ\beta^{-1}$$. There are no inversions between the blocks because every image in the first block comes before every image in the second. Thus $$\operatorname{sgn}(\tau)=\operatorname{sgn}(u)\operatorname{sgn}(v)$$.

In the entry product, substitute $$j=\beta(k)$$ and use $$\sigma(\beta(k))=\alpha(\tau(k))$$. This gives

$$
\begin{aligned}
\prod_{j=1}^n a_{\sigma(j),j}
 &=\prod_{k=1}^n a_{\sigma(\beta(k)),\beta(k)}\\
 &=\prod_{k=1}^p a_{\alpha(u(k)),\beta(k)}
   \prod_{k=1}^{n-p}a_{\alpha(p+v(k)),\beta(p+k)}.
\end{aligned}
$$

The first factor selects entries of $$A[I,J]$$ by the permutation $$u$$, and the second selects entries of $$A[I^c,J^c]$$ by $$v$$. Since the two permutations vary independently, the double sum of signed products factors into two Leibniz sums. Hence

$$
S_I=\operatorname{sgn}(\alpha)\operatorname{sgn}(\beta)
       \det A[I,J]\,\det A[I^c,J^c].
$$

The product of the two signs is $$(-1)^{s(I)+s(J)-p(p+1)}=(-1)^{s(I)+s(J)}$$, since $$p(p+1)$$ is even. Substitution into the sum over $$I$$ gives the Laplace formula. If $$p=0$$ or $$p=n$$, the sum has a single term equal to $$\det A$$ by the convention for the determinant of size zero.

For $$J=\{j\}$$, each row set is $$I=\{i\}$$. The first minor is $$a_{ij}$$ and $$(-1)^{s(I)+s(J)}\det A[I^c,J^c]=C_{ij}$$. This gives the column expansion along $$j$$. Apply it to column $$i$$ of $$A^\top$$. The cofactor at $$(j,i)$$ in $$A^\top$$ is $$C_{ij}$$ in $$A$$ because their submatrices are transposes of each other. Combining this with $$\det(A^\top)=\det A$$ gives the row expansion along $$i$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The adjugate and the inverse formula)</p>

For every square matrix $$A$$,

$$
A\operatorname{adj}(A)=\operatorname{adj}(A)A=(\det A)I_n.
$$

If $$\det A\ne0_K$$, then $$A^{-1}=(\det A)^{-1}\operatorname{adj}(A)$$. If the entries belong to a subring $$R\subseteq K$$ with the same identity, $$A$$ is invertible in $$M_n(R)$$ exactly when $$\det A$$ is a unit in $$R$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

By definition, entry $$(i,j)$$ of $$\operatorname{adj}(A)$$ is $$C_{ji}$$. Computing the entries of the two products gives

$$
\begin{aligned}
(A\operatorname{adj}(A))_{ij}&=\sum_{k=1}^n a_{ik}C_{jk},\\
(\operatorname{adj}(A)A)_{ij}&=\sum_{k=1}^n C_{ki}a_{kj}.
\end{aligned}
$$

If $$i=j$$, the first sum is the expansion of $$\det A$$ along row $$i$$ and the second is the expansion of $$\det A$$ along column $$i$$.

If $$i\ne j$$, let $$H$$ be the matrix obtained by replacing row $$j$$ of $$A$$ with row $$i$$. The cofactor of $$H$$ at $$(j,k)$$ equals $$C_{jk}$$ of $$A$$, since deleting row $$j$$ and column $$k$$ removes the changed row. Expansion along row $$j$$ gives $$\det H=\sum_k a_{ik}C_{jk}$$. Rows $$i,j$$ of $$H$$ are equal, so $$\det H=0_K$$. Thus every off-diagonal entry of $$A\operatorname{adj}(A)$$ is zero.

Still with $$i\ne j$$, let $$G$$ be the matrix obtained by replacing column $$i$$ of $$A$$ with column $$j$$. The cofactor at $$(k,i)$$ is unchanged because its submatrix deletes column $$i$$. Expanding along column $$i$$ gives $$\det G=\sum_k C_{ki}a_{kj}$$. Columns $$i,j$$ of $$G$$ are equal, so $$\det G=0_K$$. This proves that both products equal $$(\det A)I_n$$.

When $$d=\det A\ne0_K$$, set $$B=d^{-1}\operatorname{adj}(A)$$. The two product identities give $$AB=d^{-1}dI_n=I_n$$ and $$BA=I_n$$, so $$B=A^{-1}$$. If the entries of $$A$$ belong to $$R$$, its minors belong to $$R$$ because they are signed sums of products of those entries. When $$d$$ is a unit in $$R$$, the formula above gives $$B\in M_n(R)$$. Conversely, if $$B$$ is an inverse in $$M_n(R)$$, then $$\det B\in R$$ and

$$
(\det A)(\det B)=\det(AB)=\det I_n=1_R.
$$

Therefore $$d$$ is a unit in $$R$$ with inverse $$\det B$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Determinants of block triangular matrices)</p>

If $$B,D$$ are square blocks,

$$
\det\begin{pmatrix}B&C\\0&D\end{pmatrix}=\det B\,\det D.
$$

The identity also holds for lower block triangular matrices. With several square diagonal blocks, the determinant is the product of the diagonal block determinants.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$A=\begin{pmatrix}B&C\\0&D\end{pmatrix}$$, where $$B$$ has size $$p$$ and $$A$$ has size $$n$$. Expand along the column set $$J=\{1,\ldots,p\}$$. If a row set $$I$$ of size $$p$$ differs from $$J$$, then some $$i\in I\setminus J$$ exists because the two sets have the same size. Row $$i$$ belongs to the lower block and is zero on all columns in $$J$$. Therefore $$A[I,J]$$ has a zero row and $$\det A[I,J]=0_K$$. Only the term $$I=J$$ remains, with

$$
(-1)^{s(J)+s(J)}=1_K,\qquad A[J,J]=B,\qquad A[J^c,J^c]=D.
$$

Hence $$\det A=\det B\det D$$. If $$A$$ is lower block triangular, $$A^\top$$ is upper block triangular with diagonal blocks $$B^\top,D^\top$$. Thus $$\det A=\det(A^\top)=\det(B^\top)\det(D^\top)=\det B\det D$$.

For $$m\ge2$$ diagonal blocks, let $$B_1$$ be the first block and $$A_2$$ the submatrix with the remaining $$m-1$$ blocks. The two-block formula gives $$\det A=\det B_1\det A_2$$. Induction on $$A_2$$ yields $$\det A=\prod_{j=1}^m\det B_j$$, with $$m=1$$ immediate.

</details>

### 7.1. Computing an inverse using the determinant {#computing-an-inverse}

By the invertibility criterion, first compute $$\Delta=\det A$$. If $$\Delta=0_K$$, the matrix has no inverse. If $$\Delta\ne0_K$$, for each position $$(i,j)$$, delete row $$i$$ and column $$j$$ of $$A$$, compute the determinant of the remaining matrix, and multiply it by $$(-1)^{i+j}$$. This gives the cofactor $$C_{ij}$$. Transpose the cofactor matrix, then divide each entry by $$\Delta$$ to obtain

$$
C=(C_{ij})_{1\le i,j\le n},\qquad
A^{-1}=\frac{1}{\det A}C^\top,\qquad
(A^{-1})_{ij}=\frac{C_{ji}}{\det A}.
$$

The indices are exchanged in this formula. For example, to find $$(A^{-1})_{12}$$, delete **row 2 and column 1** of $$A$$ to compute $$C_{21}$$.

In [Linear Maps]({{ '/writing/linear-algebra/linear-maps/' | relative_url }}#composition-and-isomorphisms), the inverse of an isomorphism sends each target vector to its unique preimage. For $$x\mapsto Ax$$, the preimage of the $$j$$th standard basis vector is column $$j$$ of $$A^{-1}$$. Indeed,

$$
Ax^{(j)}=e_j,\qquad
x^{(j)}=A^{-1}e_j
       =\frac{1}{\det A}\begin{pmatrix}C_{j1}\\ \vdots\\ C_{jn}\end{pmatrix}.
$$

Thus if only column $$j$$ of the inverse is needed, once $$\det A$$ is known we need only the cofactors in **row $$j$$** of $$A$$.

For a matrix of size two, the cofactor matrix is $$C=\begin{pmatrix}d&-c\\-b&a\end{pmatrix}$$ when $$A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$$. The inverse formula becomes

$$
\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}
=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix},
\qquad ad-bc\ne0_K.
$$

For the matrix $$\begin{pmatrix}1&2\\3&5\end{pmatrix}$$ in the inverse example in [Matrices]({{ '/writing/linear-algebra/matrices/' | relative_url }}#elementary-operations), the determinant is $$-1$$ and the formula again gives $$\begin{pmatrix}-5&2\\3&-1\end{pmatrix}$$. The Gauss–Jordan method in that article applies the same sequence of row operations to both blocks of $$[\,A\ \ I_n\,]$$. If $$L$$ is the product of the corresponding elementary matrices, the resulting blocks are $$[\,LA\ \ L\,]$$. Once $$LA=I_n$$, right multiplication by $$A^{-1}$$ gives $$L=A^{-1}$$. Both methods therefore yield the same matrix.

**Example 2 (Inverting a matrix of size three).** Over $$\mathbb R$$, take the matrix from Example 1.

$$
A=\begin{pmatrix}
1&2&1\\
2&5&3\\
1&1&2
\end{pmatrix}.
$$

Compute the nine cofactors. For instance, deleting row $$1$$ and column $$2$$ gives the submatrix $$\begin{pmatrix}2&3\\1&2\end{pmatrix}$$ with sign factor $$(-1)^{1+2}=-1$$. The computations give

$$
\begin{aligned}
C_{11}&=5\cdot2-3\cdot1=7,
& C_{12}&=-(2\cdot2-3\cdot1)=-1,\\
C_{13}&=2\cdot1-5\cdot1=-3,
& C_{21}&=-(2\cdot2-1\cdot1)=-3,\\
C_{22}&=1\cdot2-1\cdot1=1,
& C_{23}&=-(1\cdot1-2\cdot1)=1,\\
C_{31}&=2\cdot3-1\cdot5=1,
& C_{32}&=-(1\cdot3-1\cdot2)=-1,\\
C_{33}&=1\cdot5-2\cdot2=1.
\end{aligned}
$$

Expand along the first row to compute the denominator, then transpose $$C$$ and divide by that denominator.

$$
\det A=1\cdot C_{11}+2\cdot C_{12}+1\cdot C_{13}
      =7-2-3=2,\qquad
A^{-1}=\frac12\begin{pmatrix}
7&-3&1\\
-1&1&-1\\
-3&1&1
\end{pmatrix}.
$$

The entry in row $$1$$, column $$2$$ is $$-3/2$$, from $$C_{21}=-3$$. Direct multiplication verifies the result.

$$
A A^{-1}
=\frac12
 \begin{pmatrix}1&2&1\\2&5&3\\1&1&2\end{pmatrix}
 \begin{pmatrix}7&-3&1\\-1&1&-1\\-3&1&1\end{pmatrix}
=\frac12\begin{pmatrix}2&0&0\\0&2&0\\0&0&2\end{pmatrix}
=I_3.
$$

## 8. Representative determinant calculations {#examples}

**Example 3 (The determinant of size two and Sarrus’s rule).** In size two, the identity contributes $$a_{11}a_{22}$$ and the transposition $$(1\,2)$$ contributes $$-a_{21}a_{12}$$. In size three, the identity and the two three-cycles are even, while the three transpositions are odd. Substituting the six permutations into the Leibniz formula gives
$$
\begin{aligned}
\det A={}&a_{11}a_{22}a_{33}
+a_{21}a_{32}a_{13}
+a_{31}a_{12}a_{23}\\
&-a_{21}a_{12}a_{33}
-a_{31}a_{22}a_{13}
-a_{11}a_{32}a_{23}.
\end{aligned}
$$

For instance, the cycle $$(1\,2\,3)$$ selects rows $$2,3,1$$ in column order and has a positive sign because it is a product of two transpositions. The transposition $$(1\,2)$$ selects rows $$2,1,3$$ and has a negative sign. Sarrus’s rule records these six terms for size three.

**Example 4 (Factoring a determinant using sign patterns).** Suppose $$\operatorname{char}K\ne2$$ and consider
$$
A=\begin{pmatrix}
a&b&c&d\\
b&a&d&c\\
c&d&a&b\\
d&c&b&a
\end{pmatrix}.
$$

Set $$u_1=(1,1,1,1)^\top$$, $$u_2=(1,1,-1,-1)^\top$$, $$u_3=(1,-1,1,-1)^\top$$, and $$u_4=(1,-1,-1,1)^\top$$. Multiplying each vector by $$A$$ gives $$Au_k=\lambda_k u_k$$, where $$\lambda_k$$ is the dot product of the first row with $$u_k$$. For example, $$Au_2=(a+b-c-d,b+a-d-c,c+d-a-b,d+c-b-a)^\top=(a+b-c-d)u_2$$. The matrix $$Q$$ with columns $$u_k$$ satisfies $$Q^\top Q=4I_4$$ because each column has dot product $$4$$ with itself, while two different columns have exactly two matching signs and two opposite signs. Since $$4$$ is a unit, $$Q$$ is invertible. Taking determinants in $$AQ=Q\operatorname{diag}(\lambda_1,\lambda_2,\lambda_3,\lambda_4)$$ gives
$$
\det A=(a+b+c+d)(a+b-c-d)(a-b+c-d)(a-b-c+d).
$$

**Example 5 (The Vandermonde determinant).** For $$x_1,\ldots,x_n\in K$$,
$$
V_n=(x_j^{i-1})_{1\le i,j\le n},\qquad
\det V_n=\prod_{1\le i<j\le n}(x_j-x_i).
$$

Perform $$R_i\leftarrow R_i-x_1R_{i-1}$$ in the order $$i=n,n-1,\ldots,2$$. The descending order leaves row $$R_{i-1}$$ unchanged when it is used. The first column now has $$1_K$$ at the top and zeros below. Expand along that column. In the remaining submatrix, the entry from original row $$i\ge2$$ and original column $$j\ge2$$ is

$$
x_j^{i-1}-x_1x_j^{i-2}=(x_j-x_1)x_j^{i-2}.
$$

Extracting $$x_j-x_1$$ from each column gives $$\det V_n=\bigl(\prod_{j=2}^n(x_j-x_1)\bigr)\det V_{n-1}(x_2,\ldots,x_n)$$. Starting from $$\det V_1=1_K$$, iteration gives the product. The matrix is invertible exactly when the $$x_j$$ are distinct.

**Example 6 (The determinant of a circulant matrix).** Over $$\mathbb C$$, consider the **circulant matrix** $$C=(a_{(j-i)\bmod n})_{0\le i,j<n}$$. Then
$$
\det C=\prod_{k=0}^{n-1}\left(\sum_{r=0}^{n-1}a_r\zeta^{kr}\right),
\qquad \zeta=\exp(2\pi\mathrm i/n).
$$

For each $$k$$, set $$v_k=(1,\zeta^k,\ldots,\zeta^{(n-1)k})^\top$$. Coordinate $$i$$ of $$Cv_k$$ is

$$
(Cv_k)_i
=\sum_{j=0}^{n-1}a_{(j-i)\bmod n}\zeta^{jk}
=\zeta^{ik}\sum_{r=0}^{n-1}a_r\zeta^{rk}.
$$

The second equality uses $$r\equiv j-i\pmod n$$ and $$\zeta^n=1$$. The matrix $$Q$$ with columns $$v_k$$ is Vandermonde on the distinct points $$1,\zeta,\ldots,\zeta^{n-1}$$, so $$Q$$ is invertible. The identity $$CQ=Q\operatorname{diag}(\lambda_0,\ldots,\lambda_{n-1})$$ with $$\lambda_k=\sum_r a_r\zeta^{rk}$$ gives the result by taking determinants and dividing by $$\det Q$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Jacobi’s complementary minor identity)</p>

Let $$A\in M_n(K)$$ and let $$I,J$$ have the same size $$p\ge1$$. Write $$A^{-1}[I,J]$$ for the submatrix of $$A^{-1}$$. Then
$$
\begin{aligned}
\det\bigl(A^{-1}[I,J]\bigr)
 &=(-1)^{s(I)+s(J)}\frac{\det A[J^c,I^c]}{\det A}
 &&(\det A\ne0_K),\\
\det\bigl(\operatorname{adj}(A)[I,J]\bigr)
 &=(-1)^{s(I)+s(J)}(\det A)^{p-1}\det A[J^c,I^c].
\end{aligned}
$$

The second identity also holds for singular $$A$$. For $$p=1$$ it is the cofactor formula, and for $$p=n$$ it gives $$\det(\operatorname{adj}(A))=(\det A)^{n-1}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

First suppose $$A$$ is invertible and $$I=J=\{1,\ldots,p\}$$. Write $$B=A^{-1}$$ and split $$A,B$$ into blocks of sizes $$p,n-p$$. Set

$$
N=\begin{pmatrix}B_{11}&B_{12}\\0&I_{n-p}\end{pmatrix}.
$$

Block multiplication, using $$BA=I_n$$ for the two upper blocks of the product, gives

$$
\begin{aligned}
NA
&=\begin{pmatrix}
 B_{11}A_{11}+B_{12}A_{21}&B_{11}A_{12}+B_{12}A_{22}\\
 A_{21}&A_{22}
\end{pmatrix}\\
&=\begin{pmatrix}I_p&0\\A_{21}&A_{22}\end{pmatrix}.
\end{aligned}
$$

The matrix $$N$$ is upper block triangular, so $$\det N=\det B_{11}$$. The matrix $$NA$$ is lower block triangular, so $$\det(NA)=\det A_{22}$$. By multiplicativity,

$$
\det B_{11}\det A=\det(NA)=\det A_{22}.
$$

Dividing by $$\det A$$ gives the formula when $$I,J$$ are the leading indices. For $$p=n$$, the trailing block has size zero and determinant $$1_K$$, so the same computation gives $$\det(A^{-1})=(\det A)^{-1}$$.

For an index set $$S$$ of size $$p$$, let $$P_S$$ be the permutation matrix whose columns are the standard basis vectors indexed by $$S$$ and then by $$S^c$$, each in increasing order. Right multiplication by $$P_S$$ reorders columns in that order, and left multiplication by $$P_S^\top$$ reorders rows. To apply the leading-block case, set

$$
A'=P_J^\top A P_I,\qquad
(A')^{-1}=P_I^\top A^{-1}P_J.
$$

The second identity uses $$P_S^{-1}=P_S^\top$$. The rows of $$A'$$ start with $$J$$ and the columns with $$I$$, so its trailing diagonal block is $$A[J^c,I^c]$$. In $$(A')^{-1}$$, the rows start with $$I$$ and the columns with $$J$$, so its leading diagonal block is $$A^{-1}[I,J]$$. The inversion count from the Laplace proof gives $$\det P_S=(-1)^{s(S)-p(p+1)/2}$$. Hence

$$
\det A'=\det(P_J^\top)\det A\det(P_I)=(-1)^{s(I)+s(J)}\det A.
$$

Apply the leading-block formula to $$A'$$ and use that $$(-1)^{s(I)+s(J)}$$ is its own inverse. This gives

$$
\det\bigl(A^{-1}[I,J]\bigr)=\frac{\det A[J^c,I^c]}{\det A'}
=(-1)^{s(I)+s(J)}\frac{\det A[J^c,I^c]}{\det A}.
$$

For invertible $$A$$, we have $$\operatorname{adj}(A)=(\det A)A^{-1}$$. Taking the submatrix along $$I,J$$ and factoring $$\det A$$ out of each of its $$p$$ columns gives

$$
\begin{aligned}
\det\bigl(\operatorname{adj}(A)[I,J]\bigr)
&=(\det A)^p\det\bigl(A^{-1}[I,J]\bigr)\\
&=(-1)^{s(I)+s(J)}(\det A)^{p-1}\det A[J^c,I^c].
\end{aligned}
$$

To prove the last identity for singular matrices as well, take an indeterminate $$t$$ and work with $$A+tI_n$$ over the fraction field $$K(t)$$. In the Leibniz formula, only the identity term can contribute degree $$n$$ because only diagonal entries contain $$t$$. The product $$\prod_i(a_{ii}+t)$$ has coefficient $$1_K$$ on $$t^n$$. Hence $$\det(A+tI_n)$$ is a nonzero polynomial in $$K[t]$$, and the matrix is invertible in $$M_n(K(t))$$. Apply the established identity to this matrix. Both sides belong to $$K[t]$$, since minors and cofactors are polynomials in the matrix entries and $$p-1\ge0$$. Equality in $$K(t)$$ is therefore equality in $$K[t]$$. Substituting $$t=0$$ gives the identity for arbitrary $$A$$.

</details>

**Example 7 (Two constants on either side of the diagonal).** Let $$a\ne b$$ in $$K$$. Consider a matrix $$A$$ with $$a_{ii}=x_i$$, $$a_{ij}=a$$ for $$i>j$$, and $$a_{ij}=b$$ for $$i<j$$. Then
$$
\det A=\frac{b\prod_{i=1}^n(x_i-a)-a\prod_{i=1}^n(x_i-b)}{b-a}.
$$

Let $$U$$ have every entry equal to $$1_K$$ and set $$F(t)=\det(A+tU)$$. Write column $$j$$ of $$A+tU$$ as $$A_j+tu$$, where $$u=(1_K,\ldots,1_K)^\top$$. Multilinearity gives terms indexed by subsets of columns where $$tu$$ is selected. A term selecting at least two such columns vanishes by alternation. The term with no replacement is $$\det A$$, and the terms with one replacement are linear in $$t$$. Thus $$F(t)=\alpha t+\beta$$ with $$\beta=\det A$$.

At $$t=-a$$, the entries below the diagonal are $$a-a=0_K$$, so the triangular rule gives $$F(-a)=\prod_i(x_i-a)$$. At $$t=-b$$, the entries above the diagonal vanish and $$F(-b)=\prod_i(x_i-b)$$. Since $$a\ne b$$, we can divide by $$b-a$$. Eliminating $$\alpha$$ gives

$$
bF(-a)-aF(-b)=b(\beta-a\alpha)-a(\beta-b\alpha)=(b-a)\beta.
$$

Substitute the two products and divide by $$b-a$$ to obtain the formula.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
