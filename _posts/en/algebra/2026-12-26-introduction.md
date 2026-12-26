---
title: "Introduction"
slug: introduction
topics: [algebra]
order: 0
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

This series is for students who want to understand how number systems are constructed, how operations are defined on sets, and how algebraic structures help us study polynomials. We start with logic, sets, and maps, then develop groups, rings, and fields. The final posts use division and factorization to study roots, rational fractions, and algebraic equations. Ideas such as substitution and minimal polynomials will also come up in linear algebra when studying polynomials of matrices and matrix reduction.

The 19 posts below follow the order on the topic page. Posts marked **Can wait** may be skipped on a first reading. For posts marked **Read selectively**, the note identifies what to read now and what to revisit later.

## 1. Sets, relations, and natural numbers {#sets-and-relations}

- **[Sets]({{ '/writing/algebra/sets/' | relative_url }})** starts with propositions, quantifiers, and proof methods, then introduces inclusion, unions, intersections, complements, power sets, and Cartesian products. Cartesian products give us the ordered pairs used to define relations in the next post.

- **[Relations]({{ '/writing/algebra/relations/' | relative_url }})** treats a binary relation as a subset of a Cartesian product. It distinguishes equivalence relations from orders, then explains equivalence classes, partitions, quotients, bounds, and total orders. The next post asks what additional condition makes a relation assign a unique image to each element of its domain.

- **[Functional Relations]({{ '/writing/algebra/functional-relations/' | relative_url }})** builds maps from relations, then covers injections, surjections, bijections, inverse images, and composition. It finishes with monotone maps and order isomorphisms. The next post uses the successor map in the Peano axioms and bijections to compare cardinalities.

- **[The Natural Numbers]({{ '/writing/algebra/natural-numbers/' | relative_url }})** covers the Peano axioms, induction, recursion, order, and countability. Recursion lets us define addition and multiplication on $$\mathbb N$$. The group post then uses familiar operations to motivate associativity, identity elements, and inverses. **Read selectively.** Start with induction, recursion, and order. Return to the material on finite, infinite, and countable sets as needed.

## 2. Groups and examples of groups {#groups}

- **[Group Structure]({{ '/writing/algebra/group-structure/' | relative_url }})** abstracts operations as internal binary operations and uses them to define monoids and groups. It covers subgroups, homomorphisms, kernels, cyclic groups, cosets, group actions, and quotient groups. The next post studies groups whose operation is commutative. **Read selectively.** Prioritize groups, subgroups, homomorphisms, kernels, and orders of elements. Read the definitions of cosets and quotients, then return to the longer proofs when studying quotient rings.

- **[Abelian Groups]({{ '/writing/algebra/abelian-groups/' | relative_url }})** adds commutativity and uses additive notation to discuss generating sets, cyclic groups, direct sums, and the classification of finite abelian groups. The next post studies composition of bijections. Disjoint cycles still commute, so the order of an element in a cyclic group helps us compute the order of a permutation. **Can wait.** When moving on to rings, it is enough to remember that a ring's additive group is abelian.

- **[Permutation Groups]({{ '/writing/algebra/permutation-groups/' | relative_url }})** covers symmetric groups, cycle decompositions, transpositions, signs, and conjugacy classes. After seeing a group built from composition, the integers post gives a different construction using equivalence classes and addition on those classes. **Can wait.** Return to cycles and signs when studying determinants.

## 3. From integers to rings and fields {#integers-rings-and-fields}

- **[The Integers]({{ '/writing/algebra/integers/' | relative_url }})** uses an equivalence relation on $$\mathbb N\times\mathbb N$$ to represent differences of natural numbers. It constructs addition, multiplication, order, absolute value, and the embedding of $$\mathbb N$$ into $$\mathbb Z$$. The two operations on $$\mathbb Z$$ give the next post a concrete example from which to formulate the ring axioms.

- **[Ring Structure]({{ '/writing/algebra/rings-and-integers/' | relative_url }})** generalizes integer addition and multiplication using the distributive laws. It introduces units, zero divisors, integral domains, subrings, and ring homomorphisms. Once we have distinguished nonzero elements from units, we can ask when division by every nonzero element is possible. That question begins the field post.

- **[Field Structure]({{ '/writing/algebra/field-structure/' | relative_url }})** introduces division rings, fields, subfields, homomorphisms, field extensions, and the fraction field of an integral domain. The next post applies the fraction field construction to $$\mathbb Z$$ to obtain $$\mathbb Q$$. **Read selectively.** Start with the definition of a field and division. Read the fraction field construction together with the rational numbers example.

- **[The Structure of the Rational Numbers]({{ '/writing/algebra/rational-numbers/' | relative_url }})** constructs $$\mathbb Q$$ from equivalence classes of integer numerator-denominator pairs, proves that it is a field, and defines its order. The next post organizes the rules for addition, multiplication, and powers seen in these number systems. **Read selectively.** If fraction arithmetic is familiar, focus on the equality of representatives and why the operations are independent of the representative.

- **[Algebraic Operations]({{ '/writing/algebra/algebraic-operations/' | relative_url }})** organizes rules for iterating an internal binary operation, calculating in rings, working with finitely supported families, writing positional representations, and counting finite configurations. After these general calculation rules, the arithmetic post returns to $$\mathbb Z$$ to study divisibility and congruence. **Read selectively.** Skim familiar rules and leave the detailed counting arguments for later.

## 4. Divisibility, ideals, and prime numbers {#arithmetic-and-ideals}

- **[Arithmetic in ℤ and ℕ]({{ '/writing/algebra/integer-arithmetic/' | relative_url }})** covers Euclidean division, congruence, GCDs, LCMs, Bézout's identity, and invertible residue classes in $$\mathbb Z/n\mathbb Z$$. The next post expresses these ideas through inclusion, sums, and intersections of ideals. **Can wait.** When you reach polynomial arithmetic, revisit Euclidean division and Bézout's identity for comparison.

- **[Ideals in Commutative Rings]({{ '/writing/algebra/commutative-ring-ideals/' | relative_url }})** shifts attention from individual divisors to the sets of multiples they generate. It defines ideals, principal ideals, and quotient rings, then uses ideal sums and intersections to recover GCDs, LCMs, and Bézout's identity. The prime numbers post specializes to prime and maximal ideals. **Can wait.** When you meet $$(P)$$ or $$K[X]/(P)$$ in the polynomial posts, look up principal ideals and quotient rings here.

- **[Prime Numbers]({{ '/writing/algebra/prime-numbers-and-ideals/' | relative_url }})** connects prime integers to prime elements and prime and maximal ideals. It studies the field of residues modulo a prime, Fermat's and Wilson's theorems, and how exponents in a prime factorization determine GCDs and LCMs. Euclidean division and factorization reappear in the next post, now in $$K[X]$$. **Can wait.** You can first study polynomial division and return here to compare the two rings.

## 5. Polynomials, rational fractions, and equations {#polynomials-and-equations}

- **[Polynomials]({{ '/writing/algebra/polynomials/' | relative_url }})** constructs $$K[X]$$ from finitely supported coefficient sequences, proves Euclidean division, develops GCDs, and studies irreducibility and unique factorization. The next post keeps the formal polynomial and adds substitution, asking what value it takes at a point or at an element of an algebra. **Can wait** if your immediate goal is to learn algebraic structures. Before going on to roots and fractions, read the parts on degree, division with remainder, and irreducible factors.

- **[Polynomial Functions]({{ '/writing/algebra/polynomial-functions/' | relative_url }})** moves from coefficients to substitution, roots and multiplicity, Lagrange interpolation, and Viète's formulas. It also studies real factorization, polynomial congruences, and how to construct a field containing a root. When these polynomials become numerators and denominators in the next post, the roots of the reduced denominator determine where a fraction is undefined. **Can wait** on a first pass through algebraic structures. Before studying algebraic equations, read substitution, the factor theorem, root multiplicity, and Viète's formulas.

- **[Rational Fractions]({{ '/writing/algebra/rational-fractions/' | relative_url }})** extends $$K[X]$$ to the field $$K(X)$$ by allowing division by nonzero polynomials. It covers reduced form, zeros, poles, partial fractions, domains, and formal power series expansions. Substitution and composition here prepare for changes of variable in the equations post. **Can wait.** If you are studying roots, go directly from **Polynomial Functions** to algebraic equations and return when you need rational fractions or recurrences for series coefficients.

- **[Algebraic Equations]({{ '/writing/algebra/algebraic-equations/' | relative_url }})** begins with multivariate polynomials and polynomial functions, then uses symmetric polynomials, Viète's formulas, and Newton's identities to link coefficients to roots. It goes on to cubic and quartic equations and degree reduction for reciprocal equations. **Read selectively.** If your goal is to study characteristic or minimal polynomials, prioritize roots and factors in the earlier polynomial posts. Save the formulas of Cardano, Ferrari, and Euler for a closer study of equations.

## References {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
