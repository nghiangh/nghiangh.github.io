---
title: "Arithmetic in ℤ and ℕ"
slug: integer-arithmetic
topics: [algebra]
order: 90
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Introduction {#introduction}

Euclidean division gives us two ways to look at an integer. We can retain its full value or keep only the remainder upon division by a fixed number. The first viewpoint lets us find greatest common divisors and express them as integer combinations. The second leads to rings of residue classes, where we can add and multiply classes, find invertible elements, and solve congruences. Throughout, $$\mathbb N$$ includes zero.

## 2. Divisibility and congruence in ℤ {#congruences}

### The divisibility relation {#divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Divisors, multiples, and exact quotients)</p>

Let $$a,b\in\mathbb Z$$. We say that $$a$$ **divides** $$b$$, or that $$a$$ is a **divisor** of $$b$$, if there exists $$k\in\mathbb Z$$ such that

$$
b=ak.
$$

We write $$a\mid b$$. Then $$b$$ is a **multiple** of $$a$$. If $$a\ne0$$, the coefficient $$k$$ is unique and is called the **exact quotient** of $$b$$ by $$a$$. Write $$a\mathbb Z=\{ak\mid k\in\mathbb Z\}$$ for the set of multiples of $$a$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Divisibility and inclusion of sets of multiples)</p>

$$
a\mid b\ \Longleftrightarrow\ b\in a\mathbb Z\ \Longleftrightarrow\ b\mathbb Z\subseteq a\mathbb Z.
$$

Divisibility is a **preorder** on $$\mathbb Z$$ and a **partial order** on $$\mathbb N$$. In particular, $$a\mid b$$ and $$b\mid a$$ hold together exactly when $$\lvert a\rvert=\lvert b\rvert$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$b=ak$$, then each multiple $$bt$$ equals $$a(kt)$$, so $$b\mathbb Z\subseteq a\mathbb Z$$. The converse uses $$b\in b\mathbb Z$$. Divisibility is reflexive because $$a=a\cdot1$$ and transitive because every multiple of $$ak$$ is a multiple of $$a$$. If two integers divide one another and one is zero, both are zero. Otherwise write $$b=ak$$ and $$a=b\ell$$. Cancelling $$a$$ from $$a=ak\ell$$ gives $$k\ell=1$$, so $$k=\pm1$$. Conversely, integers with the same absolute value divide one another. On $$\mathbb N$$ this implies $$a=b$$, which gives antisymmetry.

</details>

**Remark 1 (Cases involving zero)**

We have $$a\mid0$$ for every $$a\in\mathbb Z$$, while $$0\mid b$$ holds exactly when $$b=0$$. Divisibility is defined by a multiplication identity, which gives these statements meaning even when an ordinary quotient is undefined. If $$a\mid b$$ and $$a\mid c$$, then $$a\mid(ub+vc)$$ for all $$u,v\in\mathbb Z$$.

### Congruences and residue classes {#residue-classes}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Congruence, modulus, and residue class)</p>

Let $$n\ge1$$ be an integer. Two integers $$a,b$$ are **congruent** modulo the **modulus** $$n$$ if

$$
a\equiv b\pmod n\ \Longleftrightarrow\ n\mid(a-b)\ \Longleftrightarrow\ a-b\in n\mathbb Z.
$$

This is an equivalence relation. The multiples of $$n$$ contain zero and are closed under negation and addition, giving reflexivity, symmetry, and transitivity. The **residue class** of $$a$$ is $$[a]_n=a+n\mathbb Z$$. Write $$\mathbb Z/n\mathbb Z$$ for the set of residue classes.

</div>

**Remark 2 (Negative and zero moduli)**

Since $$n\mathbb Z=(-n)\mathbb Z$$, congruence modulo a nonzero integer is the same as congruence modulo its absolute value. Extending the definition by $$0\mid(a-b)$$ makes congruence modulo zero ordinary equality.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Standard remainders and complete residue systems)</p>

Each residue class modulo $$n$$ has exactly one representative in $$\{0,\ldots,n-1\}$$. Thus $$\lvert\mathbb Z/n\mathbb Z\rvert=n$$. A **complete residue system** modulo $$n$$ is a set containing exactly one representative from each class. For example, $$\{t,t+1,\ldots,t+n-1\}$$ is such a system for every $$t\in\mathbb Z$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Euclidean division writes $$a=nq+r$$ with $$0\le r<n$$, so $$[a]_n=[r]_n$$. Two representatives $$r,s$$ in this interval satisfy $$\lvert r-s\rvert<n$$. If they belong to the same class, $$n\mid(r-s)$$ forces $$r=s$$. Finally, translation $$[r]_n\mapsto[t+r]_n$$ is a bijection whose inverse subtracts $$t$$ from the representatives. Translating the standard system therefore gives another complete residue system.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Rules for congruence arithmetic)</p>

If $$a\equiv a'\pmod n$$ and $$b\equiv b'\pmod n$$, then

$$
a\pm b\equiv a'\pm b'\pmod n,\qquad
ab\equiv a'b'\pmod n,\qquad
a^k\equiv (a')^k\pmod n\quad(k\in\mathbb N).
$$

If $$m\ge1$$ divides $$n$$, then $$a\equiv b\pmod n$$ implies $$a\equiv b\pmod m$$. For every integer $$d\ge1$$,

$$
a\equiv b\pmod n\ \Longleftrightarrow\ da\equiv db\pmod{dn}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Both differences $$a-a'$$ and $$b-b'$$ are multiples of $$n$$. Adding or subtracting them proves the rules for addition and subtraction. For multiplication, use

$$
ab-a'b'=(a-a')b+a'(b-b').
$$

Induction on $$k$$ gives the power rule, with $$k=0$$ giving one. If $$m\mid n$$, every multiple of $$n$$ is a multiple of $$m$$. Finally, $$d(a-b)=dnq$$ is equivalent to $$a-b=nq$$ because $$d\ne0$$.

</details>

**Remark 3 (Changing the modulus when dividing a congruence)**

If $$d\ge1$$ divides all of $$a,b,n$$, we can divide $$a,b$$ by $$d$$ and change the modulus to $$n/d$$. For instance, $$14\equiv2\pmod{12}$$ becomes $$7\equiv1\pmod6$$. Keeping the modulus fixed requires an additional condition to cancel a common factor. For example, $$2\cdot1\equiv2\cdot4\pmod6$$, while $$1,4$$ belong to different classes modulo six.

**Example 1 (Computing a remainder with a small representative)**

Since $$7\equiv-1\pmod8$$, we have $$7^{23}+3\equiv(-1)^{23}+3=2\pmod8$$. The standard remainder is therefore two. The representative $$-1$$ makes the exponentiation easy, while $$2$$ belongs to the standard set of representatives $$\{0,\ldots,7\}$$.

### The quotient ring of residue classes {#quotient-ring}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Ring structure on residue classes)</p>

The following operations make $$\mathbb Z/n\mathbb Z$$ a commutative **quotient ring** with zero $$[0]_n$$ and multiplicative identity $$[1]_n$$.

$$
[a]_n+[b]_n=[a+b]_n,\qquad
[a]_n[b]_n=[ab]_n.
$$

The canonical projection $$\pi_n\colon\mathbb Z\to\mathbb Z/n\mathbb Z$$, $$a\mapsto[a]_n$$, is a surjective ring homomorphism with kernel $$n\mathbb Z$$. When $$n=1$$, it gives the one-element zero ring.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Changing the representatives preserves the classes of the sum and product by the congruence rules, so both operations are well-defined. Associativity, commutativity, and distributivity descend from $$\mathbb Z$$ to the classes. For instance, $$[a]_n([b]_n+[c]_n)=[a(b+c)]_n=[ab+ac]_n$$. The class $$[-a]_n$$ is the additive inverse of $$[a]_n$$. The formulas show that $$\pi_n$$ preserves the operations and the identity. Every class has a representative, so $$\pi_n$$ is surjective. The condition $$[a]_n=[0]_n$$ is equivalent to $$a\in n\mathbb Z$$, giving the kernel.

</details>

**Example 2 (A zero divisor in a residue class ring)**

In $$\mathbb Z/6\mathbb Z$$, we have $$[2]_6[3]_6=[6]_6=[0]_6$$. Both factors are different from $$[0]_6$$. Thus $$[2]_6$$ and $$[3]_6$$ are **zero divisors**. This example shows why cancellation in the integers must be checked again in the quotient ring.

## 3. Common divisors, common multiples, and Bézout's identity {#gcd-and-lcm}

### Greatest common divisors and least common multiples {#gcd-lcm}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Greatest common divisor and least common multiple)</p>

Let $$s\ge1$$ and $$a_1,\ldots,a_s\in\mathbb Z$$. The **greatest common divisor** (gcd) is the natural number $$d$$ satisfying the following conditions.

$$
(\forall i,\ d\mid a_i),\qquad
\forall c\in\mathbb Z,\quad
(\forall i,\ c\mid a_i)\ \Longrightarrow\ c\mid d.
$$

The **least common multiple** (lcm) is the natural number $$m$$ satisfying

$$
(\forall i,\ a_i\mid m),\qquad
\forall b\in\mathbb Z,\quad
(\forall i,\ a_i\mid b)\ \Longrightarrow\ m\mid b.
$$

Write $$d=\gcd(a_1,\ldots,a_s)$$ and $$m=\operatorname{lcm}(a_1,\ldots,a_s)$$. These conditions use the divisibility order on $$\mathbb N$$ and include cases with zero arguments.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence of the gcd and lcm, and Bézout's identity)</p>

The gcd and lcm both exist and are unique. If at least one entry is nonzero, the gcd is the least positive integer combination of the $$a_i$$. If every $$a_i$$ is nonzero, the lcm is the least positive common multiple. Moreover, if $$d=\gcd(a_1,\ldots,a_s)$$, there are integers $$u_1,\ldots,u_s\in\mathbb Z$$ such that

$$
d=u_1a_1+\cdots+u_sa_s.
$$

This is **Bézout's identity** for the gcd.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Gcd.** If all $$a_i=0$$, then $$d=0$$ satisfies the definition and we may take every $$u_i=0$$ in Bézout's identity. If some $$a_j\ne0$$, then $$\lvert a_j\rvert$$ is a positive integer combination of the $$a_i$$. Let $$d$$ be the least positive integer combination. For each $$i$$, divide $$a_i=dq_i+r_i$$ with $$0\le r_i<d$$. Since $$d$$ is an integer combination of the $$a_i$$, the remainder $$r_i=a_i-q_i d$$ is one as well. If $$r_i>0$$, it is a positive integer combination smaller than $$d$$, contradicting the choice of $$d$$. Thus $$r_i=0$$ and $$d\mid a_i$$ for every $$i$$. Every common divisor divides each $$a_i$$ and hence their integer combination $$d$$. Therefore $$d$$ is the gcd, and its construction gives Bézout's identity.

**Lcm.** If some $$a_i=0$$, the only common multiple is zero, so the lcm is zero. If all $$a_i\ne0$$, then $$\lvert a_1\cdots a_s\rvert$$ is a positive common multiple. Let $$m$$ be the least positive common multiple. For any common multiple $$b$$, write $$b=mq+r$$ with $$0\le r<m$$. Each $$a_i$$ divides $$b$$ and $$mq$$, so it divides $$r$$. If $$r>0$$, it is a positive common multiple smaller than $$m$$. Thus $$r=0$$ and $$m\mid b$$.

Two natural numbers satisfying the defining conditions of the gcd, or both satisfying those of the lcm, divide one another. Hence they are equal.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Changing signs, scaling, and pairwise evaluation)</p>

Changing the sign of an argument leaves the gcd and lcm unchanged. The operations $$\gcd$$ and $$\operatorname{lcm}$$ are commutative and associative, so they can be evaluated on a finite family by combining one argument at a time. For $$t\in\mathbb Z$$,

$$
\begin{aligned}
\gcd(ta_1,\ldots,ta_s)&=\lvert t\rvert\,\gcd(a_1,\ldots,a_s),\\
\operatorname{lcm}(ta_1,\ldots,ta_s)&=\lvert t\rvert\,\operatorname{lcm}(a_1,\ldots,a_s).
\end{aligned}
$$

In particular, $$\gcd(a,0)=\lvert a\rvert$$ and $$\operatorname{lcm}(a,0)=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Changing the sign of an integer leaves its divisors and multiples unchanged. Reordering the arguments also leaves the common divisors and common multiples unchanged. Replacing two arguments by their gcd preserves the common divisors, since an integer divides both arguments exactly when it divides their gcd. Similarly, replacing two arguments by their lcm preserves the common multiples. Repeating these replacements gives associativity and pairwise evaluation.

Put $$d=\gcd(a_1,\ldots,a_s)$$ and $$m=\operatorname{lcm}(a_1,\ldots,a_s)$$. The number $$\lvert t\rvert d$$ divides each $$ta_i$$. By Bézout's identity, $$d=\sum_i u_i a_i$$, so any common divisor of the $$ta_i$$ divides $$td=\sum_i u_i(ta_i)$$ and hence divides $$\lvert t\rvert d$$. Thus $$\lvert t\rvert d$$ is the new gcd.

If $$t\ne0$$, then $$\lvert t\rvert m$$ is a common multiple of the $$ta_i$$. For any common multiple $$b$$ of the $$ta_i$$, each $$ta_i$$ divides $$b$$, so $$\lvert t\rvert\mid b$$ and each $$a_i$$ divides $$b/\lvert t\rvert$$. It follows that $$m\mid b/\lvert t\rvert$$, or $$\lvert t\rvert m\mid b$$. Thus $$\lvert t\rvert m$$ is the new lcm. When $$t=0$$, all the new arguments are zero and their lcm is zero. Finally, every divisor of $$a$$ divides zero, giving $$\gcd(a,0)=\lvert a\rvert$$. The only common multiple of $$a$$ and zero is zero, giving $$\operatorname{lcm}(a,0)=0$$.

</details>

### The Euclidean algorithm and coprimality {#euclidean-algorithm}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The Euclidean algorithm)</p>

If $$a=bq+r$$, then $$\gcd(a,b)=\gcd(b,r)$$. To find the gcd of two integers, first take absolute values. If the second number is zero, the first is the gcd. Otherwise perform successive divisions

$$
r_0=\lvert a\rvert,\quad r_1=\lvert b\rvert,\qquad
r_{i-1}=q_i r_i+r_{i+1},\qquad 0\le r_{i+1}<r_i.
$$

Stop at the first zero remainder. The last nonzero remainder, counting $$r_1$$, is the gcd. Substituting back through the division identities gives Bézout coefficients.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

A common divisor of $$a,b$$ divides $$r=a-bq$$, so it is a common divisor of $$b,r$$. A common divisor of $$b,r$$ also divides $$a=bq+r$$. Thus the two pairs have the same common divisors. In the sequence of divisions, each new positive remainder is smaller than the preceding one, so the process terminates. When $$r_{j+1}=0$$, we have $$\gcd(r_j,0)=r_j$$. Applying the gcd identity through all the steps gives $$\gcd(a,b)=r_j$$. Each remainder is an integer combination of the two entries of the preceding step, so back-substitution expresses $$r_j$$ in terms of $$\lvert a\rvert,\lvert b\rvert$$. Absorbing the signs into the coefficients gives an expression in terms of $$a,b$$.

</details>

**Example 3 (Computing a gcd and finding Bézout coefficients)**

$$
\begin{aligned}
252&=1\cdot198+54,\\
198&=3\cdot54+36,\\
54&=1\cdot36+18,\\
36&=2\cdot18+0.
\end{aligned}
$$

The last nonzero remainder is $$18$$. Substituting back gives

$$
18=54-36=4\cdot54-198=4\cdot252-5\cdot198.
$$

Thus $$\gcd(252,198)=18$$ and one pair of Bézout coefficients is $$(4,-5)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Coprime integers)</p>

A family $$a_1,\ldots,a_s$$ is **coprime** if $$\gcd(a_1,\ldots,a_s)=1$$. It is **pairwise coprime** if $$\gcd(a_i,a_j)=1$$ for every $$i\ne j$$. For a pair the conditions agree. For three or more integers, pairwise coprimality is stronger.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (The Bachet–Bézout criterion)</p>

$$
\gcd(a_1,\ldots,a_s)=1
\quad\Longleftrightarrow\quad
\exists u_1,\ldots,u_s\in\mathbb Z,\quad \sum_{i=1}^s u_i a_i=1.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If the gcd is one, apply Bézout's identity. Conversely, every common divisor divides the sum on the right and therefore divides one. The gcd is one.

</details>

**Remark 4 (Collective and pairwise coprimality)**

The integers $$6,10,15$$ have gcd one because $$6+10-15=1$$. The gcds of the three pairs are $$2,3,5$$. Thus a result that assumes pairwise coprimality requires checking each pair.

### Gauss's lemma, lcm computation, and reduced fractions {#consequences-of-bezout}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Gauss's lemma on divisibility)</p>

$$
\bigl(a\mid bc\bigr)\land\bigl(\gcd(a,b)=1\bigr)
\quad\Longrightarrow\quad a\mid c.
$$

If $$a$$ is coprime to each of $$b_1,\ldots,b_s$$, then it is coprime to the product $$b_1\cdots b_s$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Choose $$u,v\in\mathbb Z$$ with $$ua+vb=1$$. Multiplying by $$c$$ gives $$c=uac+vbc$$. Since $$a$$ divides both terms on the right, $$a\mid c$$. For the product claim, if $$ua+vb_1=1$$ and $$wa+zb_2=1$$, multiplying these identities gives

$$
1=a(uw a+uz b_2+vw b_1)+vz b_1b_2.
$$

Bézout's criterion gives $$\gcd(a,b_1b_2)=1$$. Induction on the number of factors proves the general case.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Dividing by the gcd and computing the lcm)</p>

If $$d>0$$ is a common divisor of $$a_1,\ldots,a_s$$, then it is their gcd exactly when the integers $$a_i/d$$ are coprime. For every $$a,b\in\mathbb Z$$,

$$
\gcd(a,b)\operatorname{lcm}(a,b)=\lvert ab\rvert.
$$

If $$a_1,\ldots,a_s$$ are pairwise coprime, then $$\operatorname{lcm}(a_1,\ldots,a_s)=\prod_{i=1}^s\lvert a_i\rvert$$. Consequently, if each $$a_i$$ divides an integer $$b$$, then their product divides $$b$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The scaling formula gives $$\gcd(a_1,\ldots,a_s)=d\gcd(a_1/d,\ldots,a_s/d)$$, proving the first claim. Consider two coprime integers $$u,v$$. If $$M$$ is a common multiple, write $$M=uq$$. Since $$v\mid uq$$ and $$\gcd(u,v)=1$$, Gauss's lemma gives $$v\mid q$$. Thus $$uv\mid M$$. Moreover, $$\lvert uv\rvert$$ is a nonnegative common multiple, so it is the lcm. This includes the case where one number is zero and the other has absolute value one.

For nonzero $$a,b$$, put $$d=\gcd(a,b)>0$$ and write $$a=du,b=dv$$ with $$\gcd(u,v)=1$$. Then

$$
\operatorname{lcm}(a,b)=d\operatorname{lcm}(u,v)=d\lvert uv\rvert=\frac{\lvert ab\rvert}{d}.
$$

If $$a=0$$ or $$b=0$$, both sides of the product identity are zero. In a pairwise coprime family, $$a_{j+1}$$ is coprime to the product $$a_1\cdots a_j$$ by the preceding theorem. Applying the two-number case at each step and using associativity of the lcm gives the product formula.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Reduced form of a rational number)</p>

Every rational number has a unique **reduced fraction** $$a/b$$ with $$b>0$$ and $$\gcd(a,b)=1$$. Every representation $$c/d$$ of the same number with $$d\ne0$$ has the form $$(c,d)=(ka,kb)$$ for $$k\in\mathbb Z\setminus\{0\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Start with a pair whose denominator is nonzero. If the denominator is negative, change both signs, then divide both entries by their positive gcd. This gives a positive denominator and gcd one. Given a reduced fraction $$a/b$$, if $$a/b=c/d$$ then $$ad=bc$$. Since $$b\mid ad$$ and $$\gcd(b,a)=1$$, Gauss's lemma gives $$b\mid d$$. Write $$d=kb$$. Substituting into $$ad=bc$$ and cancelling $$b$$ gives $$c=ka$$. If $$d>0$$ and $$\gcd(c,d)=1$$, then $$k>0$$ and $$\gcd(c,d)=k\gcd(a,b)=k$$, so $$k=1$$.

</details>

**Example 4 (From a gcd to an lcm and a reduced fraction)**

Using $$\gcd(252,198)=18$$, we obtain

$$
\operatorname{lcm}(252,198)=\frac{252\cdot198}{18}=2772,\qquad
\frac{252}{-198}=\frac{-14}{11}.
$$

## 4. Units and Euler's totient function {#units-and-euler}

### Invertibility and cancellation {#units-modulo-n}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Units and the group of units)</p>

For $$n\ge2$$, a class $$[a]_n$$ is a **unit**, or an **invertible element**, if there is a class $$[b]_n$$ with $$[a]_n[b]_n=[1]_n$$. The units form the multiplicative group $$U(n)=(\mathbb Z/n\mathbb Z)^\times$$. Indeed, the multiplicative identity belongs to it, the product of two units has inverse given by the inverses in reverse order, and the inverse of a unit is itself a unit.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Invertibility, cancellation, and additive generators)</p>

For $$n\ge2$$, the following conditions are equivalent.

1. The class $$[a]_n$$ is invertible.
2. Multiplication by $$[a]_n$$ on $$\mathbb Z/n\mathbb Z$$ is injective.
3. We have $$\gcd(a,n)=1$$.
4. The class $$[a]_n$$ is a **generator** of the additive group $$\mathbb Z/n\mathbb Z$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Condition (1) means that some $$b\in\mathbb Z$$ satisfies $$ab\equiv1\pmod n$$. This is equivalent to the existence of integers $$b,c$$ with $$ab+nc=1$$. Bézout's criterion proves the equivalence of (1) and (3) and gives a way to find the inverse $$[b]_n$$ from the coefficients.

If (1) holds, multiplying by the inverse gives injectivity in (2). Conversely, if $$d=\gcd(a,n)>1$$, then $$0<n/d<n$$, so $$[n/d]_n\ne[0]_n$$. But $$a(n/d)=(a/d)n$$, so multiplication by $$[a]_n$$ sends both $$[n/d]_n$$ and $$[0]_n$$ to $$[0]_n$$. Thus (2) implies (3).

In the additive group, the elements generated by $$[a]_n$$ have the form $$k[a]_n=[ka]_n$$ for $$k\in\mathbb Z$$. Since every class is an additive multiple of $$[1]_n$$, condition (4) holds exactly when some $$k$$ satisfies $$[ka]_n=[1]_n$$. This is condition (1).

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Cancelling a factor in a congruence)</p>

Let $$n\ge2$$ and $$d=\gcd(a,n)$$. Then

$$
ab\equiv ac\pmod n
\quad\Longleftrightarrow\quad b\equiv c\pmod{n/d}.
$$

If $$d=1$$, cancelling $$a$$ keeps the modulus unchanged. In the residue class ring this amounts to multiplying both sides by the inverse of $$[a]_n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$a=da_0$$ and $$n=dn_0$$. The condition $$n\mid a(b-c)$$ is equivalent to $$n_0\mid a_0(b-c)$$. Since $$\gcd(a_0,n_0)=1$$, Gauss's lemma gives $$n_0\mid(b-c)$$. Conversely, $$n_0\mid(b-c)$$ implies $$n\mid da_0(b-c)$$. The formula also covers $$n_0=1$$, when every integer belongs to the same class modulo one.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Solving a linear congruence)</p>

Let $$a,b\in\mathbb Z$$, $$n\ge2$$, and $$d=\gcd(a,n)$$. The **linear congruence** $$ax\equiv b\pmod n$$ has a solution exactly when $$d\mid b$$. If $$x_0$$ is one solution, all integer solutions are

$$
x=x_0+k\frac nd,\qquad k\in\mathbb Z.
$$

There are therefore exactly $$d$$ solution classes modulo $$n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

If $$ax-b=nq$$, then $$d$$ divides both $$ax$$ and $$nq$$ and hence $$d\mid b$$. Conversely, choose $$u,v$$ with $$ua+vn=d$$. Multiplying by $$b/d$$ gives

$$
a\left(u\frac bd\right)+n\left(v\frac bd\right)=b.
$$

Thus $$x_0=u(b/d)$$ is a solution. An integer $$x$$ is also a solution exactly when $$ax\equiv ax_0\pmod n$$, equivalent by cancellation to $$x\equiv x_0\pmod{n/d}$$. Two parameter values $$k,\ell$$ give the same class modulo $$n$$ precisely when $$d\mid(k-\ell)$$, so there are exactly $$d$$ classes.

</details>

**Example 5 (A congruence with three solution classes)**

Consider $$6x\equiv9\pmod{15}$$. Since $$d=\gcd(6,15)=3$$, dividing both sides and the modulus by three gives $$2x\equiv3\pmod5$$. In $$\mathbb Z/5\mathbb Z$$, the class of three is the inverse of the class of two because $$2\cdot3=6\equiv1\pmod5$$. Multiplying by three gives $$x\equiv9\equiv4\pmod5$$. Modulo fifteen, the three solution classes have representatives $$4,9,14$$.

### The Chinese remainder theorem {#chinese-remainder}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The Chinese remainder theorem for two coprime moduli)</p>

Let $$m,n\ge1$$ satisfy $$\gcd(m,n)=1$$. Then the following map is a ring isomorphism.

$$
\Psi\colon\mathbb Z/(mn)\mathbb Z\longrightarrow
(\mathbb Z/m\mathbb Z)\times(\mathbb Z/n\mathbb Z),\qquad
[x]_{mn}\longmapsto([x]_m,[x]_n).
$$

Equivalently, for any integers $$r,s$$, the system $$x\equiv r\pmod m$$, $$x\equiv s\pmod n$$ has exactly one solution class modulo $$mn$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since both $$m,n$$ divide $$mn$$, integers congruent modulo $$mn$$ are also congruent modulo each factor. Thus $$\Psi$$ is well-defined. It preserves addition, multiplication, and the identity coordinatewise. If $$\Psi([x]_{mn})=\Psi([y]_{mn})$$, both $$m,n$$ divide $$x-y$$. Coprimality then gives $$mn\mid(x-y)$$, proving injectivity.

To find a preimage of $$([r]_m,[s]_n)$$, choose $$u,v$$ with $$um+vn=1$$ and put

$$
x=r(vn)+s(um).
$$

Modulo $$m$$, we have $$vn\equiv1$$ and $$um\equiv0$$, so $$x\equiv r\pmod m$$. Modulo $$n$$, the roles reverse and $$x\equiv s\pmod n$$. Thus $$\Psi$$ is surjective. The construction can be repeated for a finite family of pairwise coprime moduli, since the product of the moduli already combined is coprime to the next one.

</details>

**Example 6 (Combining two remainder conditions)**

Find an integer that leaves remainder two on division by three and remainder three on division by five. Use $$2\cdot3-5=1$$. Then

$$
x=2(-1)\cdot5+3\cdot2\cdot3=8.
$$

We check $$8=2+2\cdot3=3+5$$. All solutions are $$8+15k$$ for $$k\in\mathbb Z$$.

### Euler's totient and periods modulo an integer {#euler-totient}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Euler's totient function)</p>

For $$n\ge2$$, **Euler's totient function** gives the cardinality of $$U(n)$$. By the unit criterion,

$$
\varphi(n)=\lvert U(n)\rvert=\bigl\lvert\{a\in\{0,\ldots,n-1\}\mid \gcd(a,n)=1\}\bigr\rvert.
$$

Set $$\varphi(1)=1$$. For instance, the units modulo twelve have representatives $$1,5,7,11$$, so $$\varphi(12)=4$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Multiplicativity of Euler's totient)</p>

If $$m,n\ge1$$ and $$\gcd(m,n)=1$$, then $$\varphi(mn)=\varphi(m)\varphi(n)$$. If $$p$$ is prime and $$r\ge1$$, then

$$
\varphi(p^r)=p^r-p^{r-1}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

In a product of two rings, a pair is invertible exactly when both coordinates are invertible. An inverse gives an inverse in each coordinate, and conversely the coordinate inverses combine to give an inverse for the pair. The Chinese remainder isomorphism therefore gives a bijection $$U(mn)\to U(m)\times U(n)$$ when $$m,n\ge2$$. Taking cardinalities gives multiplicativity. If one modulus is one, the formula follows from $$\varphi(1)=1$$.

An integer $$a$$ is coprime to $$p^r$$ exactly when $$p\nmid a$$. If $$p\mid a$$ then $$p$$ is a common divisor. If $$p\nmid a$$ then $$a$$ is coprime to $$p$$ and hence to the product of $$r$$ copies of $$p$$. Between zero and $$p^r-1$$, the multiples of $$p$$ are $$jp$$ with $$0\le j<p^{r-1}$$. Removing these $$p^{r-1}$$ values from the $$p^r$$ representatives gives the formula.

</details>

**Example 7 (Counting the units modulo 36)**

Since $$36=4\cdot9$$ and $$\gcd(4,9)=1$$, we get

$$
\varphi(36)=\varphi(4)\varphi(9)=(4-2)(9-3)=12.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Euler's theorem)</p>

Let $$n\ge2$$ and $$\gcd(a,n)=1$$. Then

$$
a^{\varphi(n)}\equiv1\pmod n.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Put $$h=\varphi(n)$$ and list the units as $$u_1,\ldots,u_h$$. Since $$[a]_n$$ is invertible, multiplication by $$[a]_n$$ permutes the elements of $$U(n)$$. The product of these elements is unchanged by reordering because multiplication is commutative. Thus if $$P=u_1\cdots u_h$$, then

$$
[a]_n^h P=\prod_{i=1}^h([a]_n u_i)=P.
$$

The product $$P$$ is a unit. Multiplying by $$P^{-1}$$ gives $$[a]_n^h=[1]_n$$, as required.

</details>

**Remark 5 (Period of a unit modulo an integer)**

For $$\gcd(a,n)=1$$, the **period**, or **multiplicative order**, of $$a$$ modulo $$n$$ is the least positive integer $$d$$ such that $$a^d\equiv1\pmod n$$. For $$k\ge0$$, writing $$k=qd+r$$ with $$0\le r<d$$ gives $$a^k\equiv a^r\pmod n$$. By minimality of $$d$$, the congruence $$a^k\equiv1\pmod n$$ holds exactly when $$d\mid k$$. Euler's theorem then gives $$d\mid\varphi(n)$$. For example, modulo fifteen the powers $$2,2^2,2^3,2^4$$ have remainders $$2,4,8,1$$, so the period is four and divides $$\varphi(15)=8$$.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992 reprint). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chapter IV, §§ IV.1–IV.3, pp. 119–138.
