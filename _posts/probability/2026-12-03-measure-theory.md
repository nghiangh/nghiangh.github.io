---
title: Measure Theory
slug: measure-theory
summary: Fundamental structure for probability theory
topics: [probability]
sample: true
lang: en
math: true
---

In this chapter, we review some fundamental concepts that form the theoretical structures for probability theory. These concepts include **metric space**, **topological space**, **convergence**, and **continuity**.

## Metric space

We started with spaces that allow us to measure the distance between any two of their elements, the **metric space**.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Definition · Metric space</p>

ThAe metric space, denoted as $$(E, d)$$, where $$E$$ is a set (for instance, a vector space), and $$d$$ is a function $$d: E \times E \mapsto \mathbb{R}$$ that satisfies the following axioms:

1. **Identify of indiscernibles:** $$d(x, x) = 0$$ for all $$x \in E$$.

2. **Symmetry:** $$d(x, y) = d(y, x)$$ for all $$(x, y) \in E^2$$.

3. **Triangle inequality:** For all $$x, y, z \in E$$

$$
    d(x, z) \le d(x, y) + d(y, z)
$$

</div>

From the three axioms given above, we can see that:

$$
    d(x, y) + d(y, x) \ge d(x, x) = 0
$$

hence the metric function $$d$$ **is always non-negative**.

These three axioms and the addtional statement proved above describes our intuitive of distance: it must non-negative (1), the distance between two points is the same regardless of the order (2), and the distance from any two points is always shorter than total distance coming from one point via a middle point then to the other one (3).

The concept of distance in metric space provide a way to describe the concept of "neighbor, which establish the fundamental for defining the topological space.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Definition · Open and closed balls</p>

We define the two special forms of set in a metric space $$(E, d)$$:

- An **open ball** $$\mathcal{B}$$ of radius $$\tau > 0$$ centered at $$a$$:

$$
    \mathcal{B}_{\tau}(a) = \{ x \in E \mid d(x, a) < \tau \}
$$

- A **closed ball** $$\widetilde{\mathcal{B}}$$ of radius $$\tau > 0$$ centered at $$a$$:

$$
    \widetilde{\mathcal{B}}_{\tau}(a) = \{ x \in E \mid d(x, a) \le \tau \}
$$

</div>

These two definitions already pin that $$\mathcal{B}_{\tau}(a)$$ is a open set and $$\widetilde{\mathcal{B}}_{\tau}(a)$$ is a closed set. We can see these two sets as the axioms for the concept of openness and closeness.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Definition · Neighborhood</p>

Given $$(E, d)$$ is a metric space and $$x \in E$$, the set $$\mathcal{N}$$ is called a neighbor of $$x$$ if this set contains an open ball of any radius $$\tau > 0$$ centered at $$x$$. Formally, $$\mathcal{N}$$ is a neighbor set of $$x$$ if:

$$
    \exists \tau > 0, \mathcal{B}_{\tau}(x) \subseteq \mathcal{N}
$$

</div>

This definition does not restrict or imply anything about the radius $$\tau$$, so $$\tau$$ can be very "large"and really "small. In general, when mention about neighbor of a point, we usually think of a really small $$\tau$$ that is approximately zero.

Developing from the concept of **open ball** and **closed ball**, we can develop the concept of **openness** and **closeness** of a set as follows.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Definition · Open and closed sets</p>

Given a metric space $$(E, d)$$ and a set $$M \subseteq E$$, then:

- $$M$$ is open if $$M$$ is the neighbor of every point $$x \in M$$.

- $$M$$ is closed it $$E \backslash M$$ is open.

</div>

We now study how the openness of a set is preserved under the set operators.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Theorem 1.1</p>

Given a metric space **(E, d)** and a sequence of open sets $$(\Omega_i)_{i \in I}$$ where $$I$$ is a countable set representing the index set, then:

- For $$N < \lvert I\rvert, \quad \bigcup_{i=1}^N \Omega_i$$ is an open set. That is the openness is preserved under the finite union operator.

- $$\bigcup_{i \in I} \Omega_i$$ is an open set. That is the openness is preserved under the infitely countable union operator.

- For $$N < \lvert I\rvert, \quad \bigcap_{i=1}^N \Omega_i$$ is an open set. That is the openness is preserved under the finit intersection operator.

</div>

<details class="math-proof" markdown="block">
<summary>Proof <span>(click to expand)</span></summary>

Left as an exercise.

</details>

It is important to note that not every $$\bigcap_{i \in I} \Omega_i$$ is open. For instance, on $$(\mathbb{R}, \lvert\cdot\rvert)$$, we define $$\Omega_i = (-\frac{1}{i}, \frac{1}{i})$$, then

$$
    \bigcap_{i \in \mathbb{N}^*} \Omega_i = \{0\}
$$

which is not open.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Theorem 1.2</p>

Given a metric space $$(E, d)$$ and a sequence of closed sets $$(\Theta_i)_{i \in I}$$ where $$I$$ is a countable set representing the index set, then:

- For $$N < \lvert I\rvert, \quad \bigcup_{i=1}^N \Theta_i$$ is a closed set. That is the closedness is preserved under the finitely countable union operator.

- For $$N < \lvert I\rvert, \quad \bigcap_{i=1}^N \Theta_i$$ is a closed set. That is the closedness is preserved under the finitely countable intersection operator.

- $$\bigcap_{i \in I} \Theta_i$$ is a closed set. That is the closedness is preserved under the infinitely countable intersection operator.

</div>

<details class="math-proof" markdown="block">
<summary>Proof <span>(click to expand)</span></summary>

Left as an exercise.

</details>

As mentioned above, the infinitely countable union of closed sets $$\bigcup_{i \in I} \Omega_i$$ is not always closed. For instance, without the loss of generality, we can indicate $$I \equiv \mathbb{N}$$ and define $$\Omega_i = \{i\}$$, then

$$
    \bigcup_{i \in \mathbb{N}} \Omega_i = \mathbb{N}
$$

which is not a closed set.

