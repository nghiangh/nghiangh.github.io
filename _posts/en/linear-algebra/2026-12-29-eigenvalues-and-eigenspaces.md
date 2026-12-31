---
title: "Eigenspaces"
slug: eigenvalues-and-eigenspaces
topics: [linear-algebra]
order: 80
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

A linear map can mix the coordinates in the original basis. For example, the shear $$T(a,b)=(a+b,b)$$ changes the direction of $$(0,1)$$ but fixes every vector on the first coordinate axis. The nonzero vectors on that axis are **eigenvectors** of $$T$$. Along an eigendirection, the map acts by multiplication by a scalar.

To find the eigendirections, consider $$T-\lambda\operatorname{id}_E$$. In finite dimension, its determinant is zero exactly when its kernel contains a nonzero vector. This criterion is proved in [Determinants]({{ '/writing/linear-algebra/determinants/' | relative_url }}#endomorphism-determinant).

If $$A$$ is the matrix of $$T$$, replacing the scalar $$\lambda$$ with the indeterminate $$X$$ gives the characteristic polynomial $$\det(A-XI_n)$$. We factor this polynomial over the field in question to find its roots and their multiplicities. The factorization result is developed in [Polynomials]({{ '/writing/algebra/polynomials/' | relative_url }}#factorization-theorem).

Once an eigenvalue $$\lambda$$ is known, solving the homogeneous system for $$A-\lambda I_n$$ gives its eigenspace. If the matrix can be triangularized, the dimensions of the eigenspaces determine whether there are enough eigenvectors to form a basis. When there are too few, generalized eigenspaces give another decomposition, which also resolves linear recurrences with repeated characteristic roots.

## 2. Eigenvalues, eigenvectors, and eigenspaces {#eigenvalues-and-eigenspaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Eigenvalues and eigenspaces)</p>

Let $$E\ne\{0_E\}$$ be a vector space over a field $$K$$, and let $$T:E\to E$$ be linear. A scalar $$\lambda\in K$$ is an **eigenvalue** if some $$x\in E\setminus\{0_E\}$$ satisfies $$T(x)=\lambda x$$. Every such $$x$$ is an **eigenvector** for $$\lambda$$. For each $$\lambda\in K$$ set

$$
E_\lambda(T)=\ker(T-\lambda\operatorname{id}_E)
=\{x\in E:T(x)=\lambda x\}.
$$

When $$E_\lambda(T)\ne\{0_E\}$$, it is the **eigenspace** for $$\lambda$$. The zero vector belongs to the eigenspace. The eigenvectors for $$\lambda$$ are its nonzero elements.

</div>

If $$x\ne0_E$$ and $$T(x)=\lambda x=\mu x$$, then $$(\lambda-\mu)x=0_E$$, so $$\lambda=\mu$$. Each eigenvector therefore determines a unique eigenvalue. For $$x\in E_\lambda(T)$$, we have $$T(x)=\lambda x\in E_\lambda(T)$$. Thus an eigenspace is invariant, and $$T\vert_{E_\lambda(T)}=\lambda\operatorname{id}_{E_\lambda(T)}$$. At $$\lambda=0$$ we have $$E_0(T)=\ker T$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Spectrum and eigenvalues in finite dimension)</p>

The **spectrum** of $$T$$ over $$K$$, denoted $$\operatorname{Sp}_K(T)$$, is the set of $$\lambda\in K$$ for which $$T-\lambda\operatorname{id}_E$$ is not invertible. Every eigenvalue belongs to the spectrum. If $$\dim_K(E)<\infty$$, the spectrum equals the set of eigenvalues.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$U_\lambda=T-\lambda\operatorname{id}_E$$. If $$\ker U_\lambda\ne\{0_E\}$$, then $$U_\lambda$$ fails to be injective and $$\lambda\in\operatorname{Sp}_K(T)$$. Suppose $$n=\dim_K(E)<\infty$$. Rank–nullity gives

$$
\dim_K(\ker U_\lambda)+\dim_K(\operatorname{im}U_\lambda)=n
\quad(n=\dim_K(E)).
$$

Since $$\operatorname{im}U_\lambda\subseteq E$$, the condition $$\dim_K(\ker U_\lambda)=0$$ is equivalent to $$\operatorname{im}U_\lambda=E$$. Thus $$U_\lambda$$ is invertible exactly when $$\ker U_\lambda=\{0_E\}$$, so

$$
\begin{aligned}
\lambda\in\operatorname{Sp}_K(T)
&\iff U_\lambda\text{ is not invertible}\\
&\iff \ker U_\lambda\ne\{0_E\}\\
&\iff \lambda\text{ is an eigenvalue of }T.
\end{aligned}
$$

</details>

**Example 1 (Spectrum in infinite dimension).** On $$K[X]$$, consider $$T(f)=Xf$$. If $$Xf=0$$ then $$f=0$$, since a product of nonzero polynomials is nonzero. Every polynomial in the image of $$T$$ has constant coefficient zero, so $$1$$ is outside the image. Thus $$0$$ belongs to the spectrum, while $$E_0(T)=\{0\}$$ means that $$0$$ is not an eigenvalue.

## 3. Characteristic polynomial {#characteristic-polynomial}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Characteristic polynomial)</p>

Let $$E$$ have finite dimension $$n\ge1$$. For $$A=[T]_{\mathcal B}$$ in an ordered basis $$\mathcal B$$, set

$$
\chi_T(X)=\chi_A(X)=\det(A-XI_n)\in K[X].
$$

This convention gives leading coefficient $$(-1)^n$$. The monic convention $$\det(XI_n-A)$$ gives $$(-1)^n\chi_A(X)$$. The two conventions have the same roots with the same multiplicities.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Basis independence and the eigenvalue criterion)</p>

The polynomial $$\chi_T$$ is independent of the basis. For each $$\lambda\in K$$,

$$
\chi_T(\lambda)=\det(T-\lambda\operatorname{id}_E),\qquad
\chi_T(\lambda)=0_K\ \Longleftrightarrow\ E_\lambda(T)\ne\{0_E\}.
$$

Thus the eigenvalues of $$T$$ over $$K$$ are exactly the roots of $$\chi_T$$ in $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$A,B$$ be two matrices of $$T$$ with $$B=P^{-1}AP$$. In $$M_n(K(X))$$, use $$P^{-1}I_nP=I_n$$ and determinant multiplicativity.

$$
\begin{aligned}
B-XI_n&=P^{-1}(A-XI_n)P,\\
\det(B-XI_n)&=\det(P^{-1})\det(A-XI_n)\det P
=\det(A-XI_n).
\end{aligned}
$$

Since both determinants belong to $$K[X]$$, $$\chi_T$$ is basis independent. For $$\lambda\in K$$, evaluation at $$X=\lambda$$ preserves the sums and products in the Leibniz formula, giving $$\chi_T(\lambda)=\det(A-\lambda I_n)$$. The matrix $$A-\lambda I_n$$ represents $$T-\lambda\operatorname{id}_E$$. The invertibility criterion and rank–nullity give

$$
\begin{aligned}
\chi_T(\lambda)&=\det(A-\lambda I_n)=\det(T-\lambda\operatorname{id}_E),\\
\chi_T(\lambda)=0_K
&\iff \ker(T-\lambda\operatorname{id}_E)\ne\{0_E\}.
\end{aligned}
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Coefficients of the characteristic polynomial)</p>

Write $$A[I,I]$$ for the submatrix using the same index set $$I\subseteq\{1,\ldots,n\}$$ for rows and columns, with $$\det A[\varnothing,\varnothing]=1_K$$. Then

$$
\chi_A(X)=\sum_{k=0}^n(-X)^{n-k}
\sum_{\substack{I\subseteq\{1,\ldots,n\}\\ \lvert I\rvert=k}}
\det A[I,I].
$$

The polynomial has degree $$n$$. The coefficient of $$X^{n-1}$$ is $$(-1)^{n-1}\operatorname{tr}A$$, and the constant term is $$\det A$$. If $$K$$ is algebraically closed, $$\chi_T$$ has a root in $$K$$ and $$T$$ has at least one eigenvalue.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Expand in the columns $$A_j-Xe_j$$, taking $$A_j$$ at positions in $$I$$ and factoring $$-X$$ out of every other column.

$$
\det(A-XI_n)=\sum_{I\subseteq\{1,\ldots,n\}}
(-X)^{n-\lvert I\rvert}\det M_I,\qquad
(M_I)_j=\begin{cases}A_j&j\in I,\\e_j&j\notin I.\end{cases}
$$

In the Leibniz sum of $$M_I$$, a product vanishes if some $$j\notin I$$ has $$\sigma(j)\ne j$$. The permutations fixing every $$j\notin I$$ correspond bijectively to permutations of $$I$$. Adding fixed points preserves the sign of a permutation. Hence

$$
\det M_I=\sum_{\substack{\sigma\in S_n\\\sigma(j)=j\ (j\notin I)}}
      \operatorname{sgn}(\sigma)\prod_{j\in I}a_{\sigma(j),j}
     =\det A[I,I].
$$

Grouping terms by $$k=\lvert I\rvert$$ gives the stated formula. With $$[X^j]$$ denoting the coefficient of $$X^j$$, the cases $$k=0,1,n$$ give

$$
[X^n]\chi_T=(-1)^n,\qquad
[X^{n-1}]\chi_T=(-1)^{n-1}\sum_{i=1}^n a_{ii},\qquad
[X^0]\chi_T=\det A.
$$

Since $$[X^n]\chi_T\ne0_K$$ and $$n\ge1$$, an algebraically closed field $$K$$ contains a root $$\lambda$$ of $$\chi_T$$. The eigenvalue criterion gives $$E_\lambda(T)\ne\{0_E\}$$.

</details>

## 4. Invariant subspaces and characteristic factors {#invariant-subspaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Invariant subspace and induced map on the quotient)</p>

A subspace $$F\subseteq E$$ is **invariant under $$T$$** if $$T(F)\subseteq F$$. Then $$T\vert_F:F\to F$$ is an endomorphism, and $$T$$ induces the endomorphism

$$
\overline T:E/F\to E/F,\qquad
\overline T(x+F)=T(x)+F.
$$

Indeed, if $$x+F=y+F$$ then $$x-y\in F$$, so $$T(x)-T(y)=T(x-y)\in F$$. The image coset is therefore independent of the representative. Addition and scalar multiplication of cosets give linearity of $$\overline T$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Restriction, quotient, and dual map)</p>

If $$F$$ is invariant under $$T$$ then $$\chi_T=\chi_{T\vert_F}\chi_{\overline T}$$. If $$E=F\oplus G$$ and both subspaces are invariant then $$\chi_T=\chi_{T\vert_F}\chi_{T\vert_G}$$. The dual map $$T^*:E^*\to E^*$$ satisfies $$\chi_{T^*}=\chi_T$$. The characteristic polynomial on the zero space is defined to be $$1_K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Put $$d=\dim_K(F)$$. Extend a basis $$(e_1,\ldots,e_d)$$ of $$F$$ to $$\mathcal B=(e_1,\ldots,e_n)$$. The cosets $$e_{d+1}+F,\ldots,e_n+F$$ span $$E/F$$ because $$e_i+F=0_{E/F}$$ for $$i\le d$$. Independence of $$\mathcal B$$ gives

$$
\sum_{j=d+1}^n b_j(e_j+F)=0_{E/F}
\iff \sum_{j=d+1}^n b_j e_j\in F
\iff b_{d+1}=\cdots=b_n=0_K.
$$

The cosets therefore form a basis of $$E/F$$. For $$j\le d$$, $$T(e_j)\in F$$, so rows $$d+1,\ldots,n$$ of column $$j$$ of $$[T]_{\mathcal B}$$ vanish. For $$j>d$$, the entries in those rows are the coordinates of $$\overline T(e_j+F)$$. Thus $$B$$ and $$D$$ below represent $$T\vert_F$$ and $$\overline T$$, respectively. Apply the block triangular determinant formula over $$K(X)$$.

$$
\begin{aligned}
[T]_{\mathcal B}&=\begin{pmatrix}B&C\\0&D\end{pmatrix},\\
\chi_T(X)&=\det(B-XI_d)\det(D-XI_{n-d})\\
         &=\chi_{T\vert_F}(X)\chi_{\overline T}(X).
\end{aligned}
$$

If $$E=F\oplus G$$ and $$G$$ is invariant, choose $$e_{d+1},\ldots,e_n$$ as a basis of $$G$$. Then $$C=0$$ and $$D$$ represents $$T\vert_G$$, so $$\chi_T=\chi_{T\vert_F}\chi_{T\vert_G}$$.

For $$A=[T]_{\mathcal B}$$, we have $$[T^*]_{\mathcal B^*}=A^\top$$ in the dual basis. Invariance under transposition gives

$$
\chi_{T^*}(X)=\det(A^\top-XI_n)
=\det((A-XI_n)^\top)=\chi_T(X).
$$

</details>

The passage to the quotient uses the construction in [Quotient Spaces]({{ '/writing/linear-algebra/quotient-vector-spaces/' | relative_url }}#universal-property). The matrix of $$T^*$$ is obtained in [Dual maps and transpose matrices]({{ '/writing/linear-algebra/duality/' | relative_url }}#dual-maps).

## 5. Triangularization and invariant flags {#triangularization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Triangularization and complete flags)</p>

An endomorphism $$T$$ is **triangularizable** over $$K$$ if its matrix in some basis is upper triangular. Reversing the order of the basis turns a lower triangular matrix into an upper triangular one. A **complete flag** in $$E$$ is a chain

$$
\{0_E\}=F_0\subsetneq F_1\subsetneq\cdots\subsetneq F_n=E,
\qquad \dim_K(F_j)=j.
$$

The flag is invariant under $$T$$ if $$T(F_j)\subseteq F_j$$ for every $$j$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Triangular matrices and invariant flags)</p>

An endomorphism $$T$$ is triangularizable exactly when $$E$$ has a complete invariant flag.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Suppose $$[T]_{\mathcal B}$$ is upper triangular with $$\mathcal B=(e_1,\ldots,e_n)$$. Set $$F_0=\{0_E\}$$ and $$F_j=\operatorname{span}\{e_1,\ldots,e_j\}$$. Since row $$k>i$$ in column $$i$$ has zero entry, $$T(e_i)\in F_i$$. Hence

$$
T(e_i)\in F_i\subseteq F_j\quad(1\le i\le j)
\ \Longrightarrow\ T(F_j)\subseteq F_j .
$$

Independence of $$\mathcal B$$ gives $$\dim_K(F_j)=j$$, so $$(F_j)$$ is a complete invariant flag.

Conversely, given a complete invariant flag, successively choose $$e_j\in F_j\setminus F_{j-1}$$. If $$(e_1,\ldots,e_{j-1})$$ is a basis of $$F_{j-1}$$, adjoining $$e_j$$ gives $$j$$ independent vectors in $$F_j$$. Since $$\dim_K(F_j)=j$$, we have $$F_j=\operatorname{span}\{e_1,\ldots,e_j\}$$. Induction gives a basis $$\mathcal B=(e_1,\ldots,e_n)$$ of $$E$$ with

$$
T(e_j)\in F_j\quad\Longrightarrow\quad
([T]_{\mathcal B})_{ij}=0_K\quad(i>j).
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Triangularization criterion)</p>

An endomorphism $$T$$ is triangularizable over $$K$$ exactly when $$\chi_T$$ **splits over $$K$$**, meaning that it factors into $$n$$ linear factors over $$K$$, with repetitions allowed. A matrix $$A$$ satisfies this condition exactly when it is similar over $$K$$ to a triangular matrix.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$A=[T]_{\mathcal B}$$ is upper triangular, then $$A-XI_n$$ has diagonal entries $$a_{jj}-X$$. Hence

$$
\chi_T(X)=\prod_{j=1}^n(a_{jj}-X),\qquad
\operatorname{tr}T=\sum_{j=1}^n a_{jj},\qquad
\det T=\prod_{j=1}^n a_{jj}.
$$

In particular, $$\chi_T$$ splits over $$K$$. For the converse, induct on $$n$$. When $$n=1$$ every matrix is triangular. Suppose $$n>1$$ and $$\chi_T$$ splits. Since $$\chi_{T^*}=\chi_T$$, there exist $$\lambda\in K$$ and $$\varphi\in E^*\setminus\{0\}$$ with $$T^*(\varphi)=\lambda\varphi$$. Put $$H=\ker\varphi$$. Since $$\operatorname{im}\varphi=K$$, rank–nullity gives $$\dim_K(H)=n-1$$. We have

$$
\varphi(T(x))=T^*(\varphi)(x)=\lambda\varphi(x)=0_K
\quad(x\in H)
\quad\Longrightarrow\quad T(H)\subseteq H.
$$

Since $$\chi_{T\vert_H}$$ divides $$\chi_T$$ and $$\chi_T$$ splits, every irreducible factor of $$\chi_{T\vert_H}$$ has degree one. Induction gives a flag $$\{0_E\}=F_0\subsetneq\cdots\subsetneq F_{n-1}=H$$ invariant under $$T\vert_H$$. Each $$F_j$$ is therefore invariant under $$T$$. Set $$F_n=E$$ to obtain a complete invariant flag and apply the preceding proposition. For matrices, change of basis corresponds to similarity $$P^{-1}AP$$.

</details>

**Remark 1 (Constructing a triangular basis from the quotient).** Choose an eigenvector $$v$$, set $$L=Kv$$, and consider $$\overline T$$ on $$E/L$$. The factorization formula shows that $$\chi_{\overline T}$$ splits. If induction gives a triangularizing basis $$(q_2,\ldots,q_n)$$ of $$E/L$$, choose $$e_j+L=q_j$$. The tuple $$(v,e_2,\ldots,e_n)$$ is a basis of $$E$$. Since $$\overline T(q_j)\in\operatorname{span}\{q_2,\ldots,q_j\}$$, lifting representatives gives $$T(e_j)\in\operatorname{span}\{v,e_2,\ldots,e_j\}$$. This is the upper triangular condition in the lifted basis.

**Example 2 (Eigenvalues depend on the field).** The matrix $$R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$$ represents rotation by $$\pi/2$$ on $$\mathbb R^2$$. Its characteristic polynomial is $$\chi_R(X)=X^2+1$$. Over $$\mathbb R$$ the polynomial has no roots, so $$R$$ has no real eigenvalues and is not triangularizable. Over $$\mathbb C$$ the roots are $$\mathrm i$$ and $$-\mathrm i$$. Direct multiplication gives $$R(1,-\mathrm i)^\top=\mathrm i(1,-\mathrm i)^\top$$ and $$R(1,\mathrm i)^\top=-\mathrm i(1,\mathrm i)^\top$$. The two vectors are independent because their column matrix has determinant $$2\mathrm i\ne0$$, so they give a diagonalizing basis over $$\mathbb C$$.

## 6. Direct sums of eigenspaces and eigenvalue multiplicities {#multiplicities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Independence of eigenspaces)</p>

Let $$\lambda_1,\ldots,\lambda_r$$ be distinct eigenvalues. If $$x_i\in E_{\lambda_i}(T)$$ and $$x_1+\cdots+x_r=0_E$$ then every $$x_i=0_E$$. Thus the sum of the eigenspaces is direct. In particular, choosing one eigenvector for each of several distinct eigenvalues gives a linearly independent family.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Induct on $$r$$. For $$r=1$$, the hypothesis gives $$x_1=0_E$$. For $$r>1$$ and $$x_i\in E_{\lambda_i}(T)$$ with $$\sum_i x_i=0_E$$, compute

$$
0_E=(T-\lambda_r\operatorname{id}_E)
          \left(\sum_{i=1}^r x_i\right)
=\sum_{i=1}^{r-1}(\lambda_i-\lambda_r)x_i.
$$

Since $$(\lambda_i-\lambda_r)x_i\in E_{\lambda_i}(T)$$ for $$i<r$$, induction gives $$(\lambda_i-\lambda_r)x_i=0_E$$. The scalars $$\lambda_i-\lambda_r$$ are nonzero, so $$x_i=0_E$$ for $$i<r$$. Then $$x_r=-\sum_{i<r}x_i=0_E$$. For eigenvectors $$v_i\ne0_E$$ with eigenvalues $$\lambda_i$$, apply the result to any relation $$\sum_i c_i v_i=0_E$$. Each equality $$c_i v_i=0_E$$ implies $$c_i=0_K$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Algebraic and geometric multiplicities)</p>

For an eigenvalue $$\lambda$$, its **algebraic multiplicity** $$m_{\mathrm a}(\lambda)$$ is the integer $$m\ge1$$ such that

$$
\chi_T(X)=(X-\lambda)^m q(X),\qquad q(\lambda)\ne0_K.
$$

Its **geometric multiplicity** is $$m_{\mathrm g}(\lambda)=\dim_K(E_\lambda(T))$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Bounds and computation of eigenspace dimensions)</p>

Let $$A=[T]_{\mathcal B}$$ and $$n=\dim_K(E)$$. For every eigenvalue $$\lambda$$,

$$
1\le m_{\mathrm g}(\lambda)\le m_{\mathrm a}(\lambda),\qquad
m_{\mathrm g}(\lambda)=n-\operatorname{rank}(A-\lambda I_n).
$$

The coordinates of the vectors in $$E_\lambda(T)$$ are the solutions of the homogeneous system $$(A-\lambda I_n)z=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$F=E_\lambda(T)$$ and $$d=\dim_K(F)$$. Since $$\lambda$$ is an eigenvalue, $$d\ge1$$. The restriction to $$F$$ and the quotient factorization give

$$
T\vert_F=\lambda\operatorname{id}_F,\qquad
\chi_{T\vert_F}(X)=(\lambda-X)^d,\qquad
\chi_T(X)=(\lambda-X)^d\chi_{\overline T}(X).
$$

Thus $$(X-\lambda)^d\mid\chi_T(X)$$, so $$1\le d\le m_{\mathrm a}(\lambda)$$.

The coordinate map $$x\mapsto[x]_{\mathcal B}$$ is an isomorphism. For $$A=[T]_{\mathcal B}$$,

$$
\begin{aligned}
x\in F
&\iff (T-\lambda\operatorname{id}_E)(x)=0_E\\
&\iff (A-\lambda I_n)[x]_{\mathcal B}=0.
\end{aligned}
$$

Thus the coordinate map restricts to an isomorphism $$F\to\ker(A-\lambda I_n)$$. Rank–nullity gives $$m_{\mathrm g}(\lambda)=n-\operatorname{rank}(A-\lambda I_n)$$.

</details>

**Example 3 (Same characteristic polynomial, different geometric multiplicity).** For $$c\in K$$, set

$$
A_c=\begin{pmatrix}2&c&0\\0&2&0\\0&0&3\end{pmatrix},\qquad
\chi_{A_c}(X)=(2-X)^2(3-X).
$$

The eigenvalue $$2$$ has algebraic multiplicity $$2$$ for every $$c$$. For $$z=(x,y,w)^\top$$, the system $$(A_c-2I_3)z=0$$ gives $$cy=0$$ and $$w=0$$. If $$c=0$$, both $$x,y$$ are free and $$E_2(A_0)=\operatorname{span}\{e_1,e_2\}$$. If $$c\ne0$$, then $$y=0$$ and $$E_2(A_c)=Ke_1$$. Meanwhile, $$(A_c-3I_3)z=0$$ gives $$-y=0$$, $$-x+cy=0$$, with $$w$$ free, so $$E_3(A_c)=Ke_3$$ for every $$c$$. All $$A_c$$ are triangular, while for $$c\ne0$$ the sum of the two eigenspaces has dimension only $$2$$.

## 7. Diagonalization in an eigenbasis {#diagonalization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Diagonalizable endomorphisms)</p>

An endomorphism $$T$$ is **diagonalizable** over $$K$$ if it has a diagonal matrix in some basis of $$E$$. For a matrix $$A$$, this means that there exist $$P\in\operatorname{GL}_n(K)$$ and a diagonal matrix $$D$$ with $$P^{-1}AP=D$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Diagonalizability criteria)</p>

Let $$\Lambda$$ be the set of eigenvalues of $$T$$ in $$K$$. The following conditions are equivalent.

1. $$T$$ is diagonalizable over $$K$$.
2. $$E$$ has a basis of eigenvectors of $$T$$.
3. $$E=\displaystyle\bigoplus_{\lambda\in\Lambda}E_\lambda(T)$$.
4. $$\chi_T$$ splits over $$K$$ and $$m_{\mathrm g}(\lambda)=m_{\mathrm a}(\lambda)$$ for every $$\lambda\in\Lambda$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

In a basis $$\mathcal B=(v_1,\ldots,v_n)$$, column $$j$$ of $$[T]_{\mathcal B}$$ is $$[T(v_j)]_{\mathcal B}$$. Therefore

$$
[T]_{\mathcal B}=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)
\iff T(v_j)=\lambda_j v_j\quad(1\le j\le n).
$$

This proves (1) iff (2). Given an eigenbasis, each basis vector lies in some $$E_\lambda(T)$$, so $$\sum_\lambda E_\lambda(T)=E$$. The independence theorem makes this sum direct, giving (3). Given (3), concatenate bases of the spaces $$E_\lambda(T)$$. Directness and spanning in each summand give a basis of $$E$$, yielding (2).

From (3), $$T\vert_{E_\lambda(T)}=\lambda\operatorname{id}$$ and the direct-sum formula yield

$$
\chi_T(X)=\prod_{\lambda\in\Lambda}
              (\lambda-X)^{\dim_K(E_\lambda(T))}.
$$

The scalars $$\lambda$$ are distinct, so $$m_{\mathrm a}(\lambda)=\dim_K(E_\lambda(T))$$ and $$\chi_T$$ splits, giving (4). Conversely, (4) and independence of the eigenspaces imply

$$
\dim_K\left(\bigoplus_{\lambda\in\Lambda}E_\lambda(T)\right)
=\sum_{\lambda\in\Lambda}m_{\mathrm g}(\lambda)
=\sum_{\lambda\in\Lambda}m_{\mathrm a}(\lambda)
=\deg\chi_T=\dim_K(E).
$$

The direct sum is a subspace of $$E$$ of the same dimension, so it equals $$E$$. This is (3).

</details>

**Remark 2 (Simple eigenvalues).** If $$m_{\mathrm a}(\lambda)=1$$ then $$1\le m_{\mathrm g}(\lambda)\le1$$, so the corresponding eigenspace is one-dimensional. If $$T$$ has $$n$$ distinct eigenvalues, its degree-$$n$$ characteristic polynomial already has $$n$$ simple roots in $$K$$. Choosing one eigenvector for each root gives an eigenbasis by independence of eigenspaces, so $$T$$ is diagonalizable.

## 8. Computing eigenspaces, diagonalizations, and powers {#computation-and-powers}

For $$A\in M_n(K)$$, compute $$\chi_A(X)$$ and find its roots in $$K$$. For each root $$\lambda$$, row-reduce $$A-\lambda I_n$$ to obtain a basis of its kernel. If the bases of the eigenspaces together supply $$n$$ vectors, put those vectors in the columns of $$P=(v_1\ \cdots\ v_n)$$ and set $$D=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)$$ in the same column order. The equations $$Av_j=\lambda_j v_j$$ give

$$
AP=PD,\qquad P^{-1}AP=D,\qquad
A^m=P D^m P^{-1}\quad(m\ge 0).
$$

The power formula follows from $$A=PDP^{-1}$$. For $$m=0$$ both sides are $$I_n$$. The induction step is $$A^{m+1}=(PD^mP^{-1})(PDP^{-1})=PD^{m+1}P^{-1}$$. To compute $$D^m$$, raise each diagonal entry to the required power.

**Example 4 (Solving a recurrence by diagonalization).** Let $$u_0,u_1\in\mathbb R$$ and $$u_{m+2}=5u_{m+1}-6u_m$$ for every $$m\ge0$$. Set $$z_m=(u_m,u_{m+1})^\top$$. Then

$$
\begin{aligned}
z_{m+1}&=A z_m,\qquad A=\begin{pmatrix}0&1\\-6&5\end{pmatrix},\\
\chi_A(X)&=(-X)(5-X)+6=(X-2)(X-3).
\end{aligned}
$$

The first row of $$(A-\lambda I_2)(x,y)^\top=0$$ gives $$y=\lambda x$$. Substitution into the second row gives $$(-6+5\lambda-\lambda^2)x=0$$, which holds automatically for $$\lambda=2$$ or $$\lambda=3$$. Choose $$v_2=(1,2)^\top$$ and $$v_3=(1,3)^\top$$. Putting the columns in that order gives

$$
P=\begin{pmatrix}1&1\\2&3\end{pmatrix},\qquad
D=\begin{pmatrix}2&0\\0&3\end{pmatrix},\qquad
P^{-1}=\begin{pmatrix}3&-1\\-2&1\end{pmatrix}.
$$

Since $$z_m=A^m z_0=PD^m P^{-1}z_0$$, first compute the eigenbasis coordinates of $$z_0$$.

$$
P^{-1}z_0=\begin{pmatrix}3u_0-u_1\\u_1-2u_0\end{pmatrix}.
$$

Multiply the two coordinates by $$2^m$$ and $$3^m$$ respectively, then take the first coordinate after multiplication by $$P$$. This gives

$$
u_m=(3u_0-u_1)2^m+(u_1-2u_0)3^m.
$$

## 9. Generalized eigenspaces and spectral decomposition {#generalized-eigenspaces}

In Example 3, when $$c\ne0$$, the matrix $$A_c$$ has a double eigenvalue with only one eigendirection. To recover the missing dimension, look for vectors annihilated by **a power** of $$T-\lambda\operatorname{id}_E$$. Evaluating polynomials at an operator lets us separate these kernels by eigenvalue.

### 9.1. Polynomials of an endomorphism and the kernel lemma {#operator-polynomials-and-kernel-lemma}

For $$p(X)=\sum_{j=0}^d a_jX^j$$, define

$$
p(T)=\sum_{j=0}^d a_j T^j,\qquad T^0=\operatorname{id}_E.
$$

Multiplication of endomorphisms is composition. Since $$T^i\circ T^j=T^{i+j}$$, expanding the product of two sums gives $$(pq)(T)=p(T)\circ q(T)$$. Thus all polynomials in the same $$T$$ commute.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Cayley–Hamilton)</p>

A finite-dimensional endomorphism satisfies its own characteristic polynomial, so $$\chi_T(T)=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$n=\dim_K(E)$$, $$A=[T]_{\mathcal B}$$, and $$p(X)=\det(XI_n-A)=(-1)^n\chi_T(X)$$. The adjugate identity over $$K(X)$$ gives

$$
B(X)=\operatorname{adj}(XI_n-A)=\sum_{j=0}^{n-1}B_jX^j,\qquad
B(X)(XI_n-A)=p(X)I_n .
$$

Both sides lie in $$M_n(K[X])$$. Define the linear map

$$
\mathcal E_A\left(\sum_j C_j X^j\right)=\sum_j C_j A^j.
$$

Expand the product on the left with coefficients kept to the left, then apply $$\mathcal E_A$$.

$$
\begin{aligned}
\mathcal E_A\bigl(B(X)(XI_n-A)\bigr)
&=\mathcal E_A\left(\sum_{j=0}^{n-1}
        (B_jX^{j+1}-B_j A X^j)\right)\\
&=\sum_{j=0}^{n-1}(B_jA^{j+1}-B_j A A^j)=0 .
\end{aligned}
$$

On the right, $$\mathcal E_A(p(X)I_n)=p(A)$$. Therefore $$p(A)=0$$ and $$\chi_T(A)=0$$. Since $$[\chi_T(T)]_{\mathcal B}=\chi_T(A)$$, this gives $$\chi_T(T)=0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Kernel decomposition lemma)</p>

Let $$p_1,\ldots,p_s\in K[X]$$ be pairwise coprime and let $$P=\prod_i p_i$$. Then

$$
\ker P(T)=\bigoplus_{i=1}^s\ker p_i(T).
$$

The summands are invariant under $$T$$. If $$P(T)=0$$, the formula decomposes all of $$E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$Q_i=P/p_i$$. Since $$\gcd(p_i,Q_i)=1$$, choose $$a_i,b_i\in K[X]$$ with $$a_i p_i+b_i Q_i=1$$. Set $$e_i=b_iQ_i$$. Then

$$
e_i\equiv 1\pmod{p_i},\qquad e_i\equiv 0\pmod{p_j}\quad(j\ne i),
\qquad p_i e_i=b_iP .
$$

Thus each $$p_i$$ divides $$\sum_j e_j-1$$. Pairwise coprimality gives $$\sum_i e_i-1=hP$$ for some $$h\in K[X]$$. Evaluate these polynomial identities at $$T$$.

$$
\begin{aligned}
P(T)(x)&=0_E \ \Longrightarrow\
x=\sum_i e_i(T)(x),\\
p_i(T)(e_i(T)(x))&=(b_iP)(T)(x)=0_E.
\end{aligned}
$$

Thus $$\ker P(T)\subseteq\sum_i\ker p_i(T)$$. The reverse inclusion follows from $$P(T)=Q_i(T)\circ p_i(T)$$ for each $$i$$. For directness, take $$x_i\in\ker p_i(T)$$. The congruences give $$e_j(T)(x_j)=x_j$$ and $$e_j(T)(x_i)=0_E$$ if $$i\ne j$$. Hence

$$
\sum_i x_i=0_E\quad\Longrightarrow\quad
x_j=e_j(T)\left(\sum_i x_i\right)=0_E\quad(1\le j\le s).
$$

Since $$p_i(T)\circ T=T\circ p_i(T)$$, each $$\ker p_i(T)$$ is invariant. The formulas for $$e_i(T)$$ on each summand show that their restrictions to $$\ker P(T)$$ are the projections.

</details>

### 9.2. Generalized eigenspaces and their dimensions {#generalized-eigenspace-dimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Generalized eigenspaces and nilpotent maps)</p>

For an eigenvalue $$\lambda$$ of algebraic multiplicity $$m=m_{\mathrm a}(\lambda)$$, the **generalized eigenspace** is

$$
G_\lambda(T)=\ker\bigl((T-\lambda\operatorname{id}_E)^m\bigr).
$$

It contains $$E_\lambda(T)$$. An endomorphism $$N$$ is **nilpotent** if $$N^k=0$$ for some integer $$k\ge1$$. On $$G_\lambda(T)$$, the map $$T-\lambda\operatorname{id}_E$$ is nilpotent by the defining kernel condition.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Dimension and direct-sum decomposition)</p>

For every eigenvalue $$\lambda\in K$$, we have $$\dim_K(G_\lambda(T))=m_{\mathrm a}(\lambda)$$. If $$\chi_T$$ splits over $$K$$ with eigenvalue set $$\Lambda$$, then

$$
E=\bigoplus_{\lambda\in\Lambda}G_\lambda(T),\qquad
\dim_K(G_\lambda(T))=m_{\mathrm a}(\lambda).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix $$\lambda$$, put $$m=m_{\mathrm a}(\lambda)$$, and set $$U=T-\lambda\operatorname{id}_E$$. Write $$\chi_T=(X-\lambda)^m q$$ with $$q(\lambda)\ne0_K$$. The two factors are coprime. Cayley–Hamilton and the kernel decomposition lemma give

$$
E=G\oplus H,\qquad G=\ker U^m,\qquad H=\ker q(T).
$$

On the second summand,

$$
\begin{aligned}
x\in H\cap\ker U
&\Longrightarrow T^j(x)=\lambda^j x \quad(j\ge0)\\
&\Longrightarrow 0_E=q(T)(x)=q(\lambda)x\\
&\Longrightarrow x=0_E.
\end{aligned}
$$

Since $$H$$ is invariant under $$T$$, the map $$U\vert_H$$ is an injective endomorphism and hence invertible. Thus $$\chi_{T\vert_H}(\lambda)=\det(U\vert_H)\ne0_K$$. For $$H=\{0_E\}$$ this value is $$1_K$$ by convention. For $$k\ge m$$, $$U^k\vert_G=0$$ and $$U^k\vert_H$$ is invertible, yielding $$\ker U^k=G$$.

Set $$N=U\vert_G$$ and $$d=\dim_K(G)$$. Since $$N^m=0$$, build a basis of $$G$$ by successively extending bases along $$\ker N^0\subseteq\cdots\subseteq\ker N^m=G$$. We have

$$
N(\ker N^j)\subseteq\ker N^{j-1}\quad(1\le j\le m).
$$

Thus every basis vector added at stage $$j$$ maps into the span of the vectors from earlier stages. The matrix of $$N$$ is strictly upper triangular. The matrix of $$T\vert_G=\lambda\operatorname{id}_G+N$$ has all diagonal entries equal to $$\lambda$$, so

$$
\chi_{T\vert_G}(X)=(\lambda-X)^d,\qquad
\chi_T(X)=(\lambda-X)^d\,\chi_{T\vert_H}(X).
$$

Since $$\chi_{T\vert_H}(\lambda)\ne0_K$$, the multiplicity of $$\lambda$$ on the right is $$d$$. Comparing it with its multiplicity $$m$$ in $$\chi_T$$ gives $$d=m$$.

If $$\chi_T$$ splits, the polynomials $$(X-\lambda)^{m_{\mathrm a}(\lambda)}$$ are pairwise coprime and their product is $$(-1)^n\chi_T$$. Cayley–Hamilton and the kernel decomposition lemma for the full product give $$E=\bigoplus_{\lambda\in\Lambda}G_\lambda(T)$$.

</details>

### 9.3. Diagonalizable and nilpotent parts {#diagonalizable-and-nilpotent-parts}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Decomposition into commuting parts)</p>

If $$\chi_T$$ splits over $$K$$, there is a unique pair of endomorphisms, with $$D$$ diagonalizable and $$N$$ nilpotent, such that

$$
T=D+N,\qquad D\circ N=N\circ D.
$$

On $$G_\lambda(T)$$, the restrictions of the two parts are respectively $$D=\lambda\operatorname{id}$$ and $$N=T-\lambda\operatorname{id}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$G_\lambda=G_\lambda(T)$$ and let $$\pi_\lambda$$ be the projection onto $$G_\lambda$$ in the direct-sum decomposition of $$E$$. Set

$$
\begin{aligned}
D&=\sum_{\lambda\in\Lambda}\lambda\pi_\lambda,\qquad N=T-D,\\
D\vert_{G_\lambda}&=\lambda\operatorname{id}_{G_\lambda},\\
N\vert_{G_\lambda}&=T\vert_{G_\lambda}-\lambda\operatorname{id}_{G_\lambda}.
\end{aligned}
$$

Concatenating bases of the $$G_\lambda$$ gives an eigenbasis of $$D$$. For $$M=\max_\lambda m_{\mathrm a}(\lambda)$$, we have $$N^M\vert_{G_\lambda}=0$$ for all $$\lambda$$, so $$N^M=0$$. Since $$N(G_\lambda)\subseteq G_\lambda$$ and $$D\vert_{G_\lambda}=\lambda\operatorname{id}_{G_\lambda}$$,

$$
(D\circ N)\vert_{G_\lambda}=\lambda N\vert_{G_\lambda}
=(N\circ D)\vert_{G_\lambda}\quad(\lambda\in\Lambda).
$$

Thus $$D\circ N=N\circ D$$. The kernel decomposition lemma expresses each $$\pi_\lambda$$ as a polynomial in $$T$$, so the same holds for $$D,N$$.

Consider another decomposition $$T=D'+N'$$ satisfying the theorem. From $$D'\circ N'=N'\circ D'$$ we get $$D'\circ T=T\circ D'$$ and $$N'\circ T=T\circ N'$$. Thus $$D',N'$$ preserve each $$G_\lambda$$. For an eigenvalue $$\mu$$ of $$D'$$, the polynomial

$$
r_\mu(X)=\prod_{\nu\ne\mu}\frac{X-\nu}{\mu-\nu}
$$

equals $$1_K$$ at $$\mu$$ and $$0_K$$ at the other eigenvalues $$\nu$$. In an eigenbasis of $$D'$$, $$r_\mu(D')$$ is the projection onto $$E_\mu(D')$$. Since $$r_\mu(D')$$ preserves $$G_\lambda$$, restricting the eigenspace decomposition of $$D'$$ gives

$$
G_\lambda=\bigoplus_{\mu\in\operatorname{Sp}_K(D')}\bigl(G_\lambda\cap E_\mu(D')\bigr).
$$

Set $$W=G_\lambda\cap E_\mu(D')$$. It is invariant under $$N'$$ because $$N'$$ commutes with both $$T$$ and $$D'$$. If $$\mu\ne\lambda$$, put $$c=\mu-\lambda$$ and $$U=(T-\lambda\operatorname{id}_E)\vert_W=c\operatorname{id}_W+N'\vert_W$$. Take $$k$$ such that $$(N')^k=0$$. Then

$$
\begin{aligned}
x\in W\cap\ker U
&\Longrightarrow N'(x)=-c x\\
&\Longrightarrow 0_E=(N')^k(x)=(-c)^k x\\
&\Longrightarrow x=0_E.
\end{aligned}
$$

Thus $$U$$ is injective. But $$W\subseteq G_\lambda$$ gives $$U^{m_{\mathrm a}(\lambda)}=0$$, so $$W=\{0_E\}$$. Only the component $$\mu=\lambda$$ can remain in the decomposition of $$G_\lambda$$. Thus $$D'\vert_{G_\lambda}=\lambda\operatorname{id}_{G_\lambda}=D\vert_{G_\lambda}$$ for every $$\lambda$$. Hence $$D'=D$$ and $$N'=T-D'=N$$.

</details>

**Example 5 (The dimension recovered by generalized eigenvectors).** Return to $$A_c$$ in Example 3 with $$c\ne0$$. Squaring $$A_c-2I_3$$ kills its upper-left block and leaves its last diagonal entry equal to $$1_K$$. Thus $$e_2$$ belongs to $$G_2(A_c)$$ even though $$(A_c-2I_3)e_2=ce_1\ne0$$. The eigenvalue $$3$$ has algebraic multiplicity $$1$$, so $$G_3(A_c)=E_3(A_c)$$. The decomposition gives

$$
\begin{aligned}
G_2(A_c)&=\operatorname{span}\{e_1,e_2\},\qquad
G_3(A_c)=Ke_3,\\
D&=\operatorname{diag}(2,2,3),\qquad
N=\begin{pmatrix}0&c&0\\0&0&0\\0&0&0\end{pmatrix}.
\end{aligned}
$$

Here $$N^2=0$$ and $$DN=ND$$ because $$D$$ multiplies both $$e_1$$ and $$e_2$$ by $$2$$.

## 10. Constant-coefficient recurrences and repeated roots {#linear-recurrences}

Example 4 used an eigenbasis to solve a recurrence with two simple characteristic roots. When a root is repeated, use the shift operator's **generalized eigenspaces**.

### 10.1. The shift on the solution space {#shift-on-recurrences}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Solution space and shift polynomial)</p>

Let $$c_0,\ldots,c_{r-1}\in K$$ with $$c_0\ne0_K$$ and $$r\ge1$$. Let $$V$$ consist of the sequences $$u=(u_n)_{n\ge0}$$ satisfying

$$
u_{n+r}=c_{r-1}u_{n+r-1}+\cdots+c_1u_{n+1}+c_0u_n
\quad(n\ge0).
$$

Then $$V$$ is a vector space of dimension $$r$$, and the shift $$S(u)_n=u_{n+1}$$ is an endomorphism of $$V$$. The characteristic polynomial of the recurrence is the monic polynomial $$p$$, related to $$\chi_S$$ under our determinant convention as follows.

$$
p(X)=X^r-c_{r-1}X^{r-1}-\cdots-c_1X-c_0,\qquad
\chi_S(X)=(-1)^r p(X).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Bring every recurrence term to the left. Each equation is homogeneous and linear in the coordinates of $$u$$, so its solution set $$V$$ is a subspace of $$K^{\mathbb N}$$. Consider

$$
\Phi:V\longrightarrow K^r,\qquad \Phi(u)=(u_0,\ldots,u_{r-1}).
$$

If $$\Phi(u)=0$$, the recurrence gives $$u_r=u_{r+1}=\cdots=0_K$$ successively starting at $$n=0$$, hence $$u=0$$. For any $$a\in K^r$$, take $$u_j=a_j$$ for $$0\le j<r$$ and define the entries $$u_{n+r}$$ by the recurrence. This gives $$\Phi(u)=a$$. Thus $$\Phi$$ is an isomorphism and $$\dim_K(V)=r$$. The recurrence for $$S(u)$$ at index $$n$$ is the recurrence for $$u$$ at index $$n+1$$, so $$S(V)\subseteq V$$.

By the definitions of $$p$$ and $$S$$,

$$
(p(S)(u))_n=u_{n+r}-\sum_{j=0}^{r-1}c_j u_{n+j}=0_K
\qquad(u\in V,\ n\ge0).
$$

Thus $$p(S)=0$$. Suppose $$b(X)=\sum_{j=0}^{r-1}b_j X^j$$ satisfies $$b(S)=0$$. Then

$$
(b(S)(u))_0=\sum_{j=0}^{r-1}b_j u_j=0_K
\quad(u\in V).
$$

Since $$\Phi$$ is surjective, successively substituting the standard basis vectors of $$K^r$$ for $$(u_0,\ldots,u_{r-1})$$ gives $$b_j=0_K$$ for all $$j$$. By Cayley–Hamilton, $$p$$ and $$(-1)^r\chi_S$$ are both monic of degree $$r$$ and annihilate $$S$$. Their difference has degree less than $$r$$ and annihilates $$S$$. Hence $$p=(-1)^r\chi_S$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Solution form when the characteristic polynomial splits)</p>

Suppose $$p(X)=\prod_{\lambda\in\Lambda}(X-\lambda)^{m_\lambda}$$ splits over $$K$$. Since $$c_0\ne0_K$$, each $$\lambda\in\Lambda$$ is nonzero. Every solution has a unique representation

$$
u_n=\sum_{\lambda\in\Lambda}\sum_{j=0}^{m_\lambda-1}
     a_{\lambda,j}\binom{n}{j}\lambda^{\,n-j}.
$$

Here the integer binomial coefficient $$\binom{n}{j}$$ is interpreted in $$K$$, with value zero for $$n<j$$. If $$K$$ has characteristic zero, the solution can also be written uniquely as

$$
u_n=\sum_{\lambda\in\Lambda}\lambda^n Q_\lambda(n),
\qquad \deg Q_\lambda<m_\lambda.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Let $$\widetilde S$$ be the shift on $$K^{\mathbb N}$$, so $$S=\widetilde S\vert_V$$ and $$V=\ker p(\widetilde S)$$. For each $$\lambda\in\Lambda$$, set $$b_{\lambda,j}(n)=\binom{n}{j}\lambda^{\,n-j}$$. For $$j=0$$, $$(\widetilde S-\lambda\operatorname{id})(b_{\lambda,0})=0$$. For $$j\ge1$$, Pascal's identity gives

$$
\begin{aligned}
\bigl((\widetilde S-\lambda\operatorname{id})(b_{\lambda,j})\bigr)_n
&=\lambda^{n+1-j}
         \left(\binom{n+1}{j}-\binom{n}{j}\right)\\
&=\lambda^{n+1-j}\binom{n}{j-1}
=(b_{\lambda,j-1})_n.
\end{aligned}
$$

Iterate to $$j=0$$. If $$0\le j<m_\lambda$$, then $$(X-\lambda)^{j+1}\mid p(X)$$. Therefore

$$
(\widetilde S-\lambda\operatorname{id})^{j+1}(b_{\lambda,j})=0
\quad\Longrightarrow\quad p(\widetilde S)(b_{\lambda,j})=0.
$$

Thus $$b_{\lambda,j}\in V$$ and $$(S-\lambda\operatorname{id})^{m_\lambda}(b_{\lambda,j})=0$$, so $$b_{\lambda,j}\in G_\lambda(S)$$.

For $$0\le n,j<m_\lambda$$, the matrix $$B=(b_{\lambda,j}(n))_{n,j}$$ has $$B_{nj}=0_K$$ when $$n<j$$ and $$B_{jj}=1_K$$. Thus $$\det B=1_K$$. If $$\sum_{j=0}^{m_\lambda-1}a_j b_{\lambda,j}=0$$, the first $$m_\lambda$$ coordinates give $$Ba=0$$ and hence $$a=0$$. The sequences are independent and there are $$m_\lambda=\dim_K(G_\lambda(S))$$ of them. They form a basis of $$G_\lambda(S)$$. Applying $$V=\bigoplus_{\lambda\in\Lambda}G_\lambda(S)$$ gives the unique representation in the theorem.

If $$K$$ has characteristic zero, set $$q_j(X)=X(X-1)\cdots(X-j+1)/j!$$ with $$q_0=1_K$$. Since $$\deg q_j=j$$, the family $$\{\lambda^{-j}q_j:0\le j<m_\lambda\}$$ is a basis of the polynomials of degree less than $$m_\lambda$$. We have

$$
\sum_{j=0}^{m_\lambda-1}a_{\lambda,j} b_{\lambda,j}(n)
=\lambda^n Q_\lambda(n),\qquad
Q_\lambda(X)=\sum_{j=0}^{m_\lambda-1}a_{\lambda,j}\lambda^{-j}q_j(X).
$$

The correspondence between the coefficients $$a_{\lambda,j}$$ and $$Q_\lambda$$ is bijective because the displayed polynomials form a basis.

</details>

**Example 6 (A double characteristic root).** Over $$\mathbb R$$, consider $$u_{n+2}=4u_{n+1}-4u_n$$. The recurrence polynomial is $$p(X)=X^2-4X+4=(X-2)^2$$, so the solution is $$u_n=(a+bn)2^n$$. Setting $$n=0$$ gives $$a=u_0$$, and setting $$n=1$$ gives $$2(a+b)=u_1$$. Therefore

$$
u_n=\left(u_0+n\left(\frac{u_1}{2}-u_0\right)\right)2^n.
$$

For a direct check, $$u_{n+1}-2u_n=b\,2^{n+1}$$, and applying the shift minus twice the identity annihilates the sequence $$b\,2^{n+1}$$.

### 10.2. The same solution via generating functions {#recurrence-generating-functions}

The initial terms also determine the solution through formal power series. Set

$$
U(z)=\sum_{n\ge0}u_n z^n,\qquad
R(z)=1-c_{r-1}z-\cdots-c_0z^r.
$$

The coefficient of $$z^j$$ in $$R(z)U(z)$$ is $$u_j-\sum_{\ell=1}^{\min(j,r)}c_{r-\ell}u_{j-\ell}$$. For $$j\ge r$$ this coefficient vanishes by the recurrence. Hence

$$
R(z)U(z)=
\sum_{j=0}^{r-1}
\left(u_j-\sum_{\ell=1}^{j}c_{r-\ell}u_{j-\ell}\right)z^j.
$$

The right side depends only on the first $$r$$ terms. If $$p$$ splits and $$c_0\ne0_K$$, then $$R(z)=z^r p(z^{-1})=\prod_{\lambda\in\Lambda}(1-\lambda z)^{m_\lambda}$$. Dividing the polynomial on the right by $$R(z)$$ and taking partial fractions gives a combination of terms $$(1-\lambda z)^{-k}$$ with $$1\le k\le m_\lambda$$. Multiplying $$k$$ copies of the geometric series $$(1-\lambda z)^{-1}=\sum_{n\ge0}\lambda^n z^n$$ gives

$$
\frac{1}{(1-\lambda z)^k}
=\sum_{n\ge0}\binom{n+k-1}{k-1}\lambda^n z^n .
$$

The integer $$\binom{n+k-1}{k-1}$$ counts tuples of $$k$$ nonnegative integers summing to $$n$$, so the coefficient formula works in $$K$$ through the map from the integers to the field. In characteristic zero it is a polynomial in $$n$$ of degree $$k-1$$, and coefficient extraction recovers the form $$\lambda^n Q_\lambda(n)$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
