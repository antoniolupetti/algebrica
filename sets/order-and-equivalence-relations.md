---
title: Order and Equivalence Relations
source: https://algebrica.org/order-and-equivalence-relations/
license: CC BY-NC 4.0
tags:
  - binary-relation
  - equivalence-class
  - equivalence-relation
  - partial-order
  - partition
  - total-order
---

## Binary relations and order relations

Consider the elements of a [set](../sets/) $A$ and fix a criterion for deciding, given an [ordered pair](../cartesian-product/) $(a,b),$ whether $a$ is related to $b.$ We can describe the criterion by collecting all the pairs that satisfy it in a set $R.$ Since both components of each pair belong to $A,$ each pair is an element of the [Cartesian product](../cartesian-product/) $A\times A.$ A binary relation on $A$ is therefore any [subset](../sets/) $R$ of this product, and for $R\subseteq A\times A$ we use the following notation to indicate that the pair $(a,b)$ belongs to the relation:

$$
\begin{align}
a\mathrel{R}b &\iff (a,b)\in R \tag{1}
\end{align}
$$

The pairs in $(1)$ must be ordered because $a$ can be related to $b$ even if $b$ is not related to $a.$ For example, take $A=\{2,3,6\}$ and let $a$ be related to $b$ whenever $b$ is an integer multiple of $a.$ We can then list all the pairs in the relation:

$$
\begin{align}
R &= \{(2,2),(3,3),(6,6),(2,6),(3,6)\} \tag{2}
\end{align}
$$

In $(2),$ the pair $(2,6)$ occurs because $2$ divides $6,$ whereas $(6,2)$ does not occur because $6$ does not divide $2.$ Divisibility defines an order on the [positive integers](../integers/) in which $a$ precedes or equals $b$ whenever $b$ is a multiple of $a.$ In example $(2),$ both $2$ and $3$ precede $6,$ while $2$ and $3$ are incomparable. This is an example of a partial order, and in general a relation on $A,$ denoted by $\preceq,$ is called a partial order if it is reflexive, antisymmetric and transitive. Formally, for every $a,b,c\in A,$ these three conditions are expressed as follows:

$$
\begin{align}
&a\preceq a \tag{3}\\[6pt]
&(a\preceq b \ \text{and}\ b\preceq a) \implies a=b \tag{4}\\[6pt]
&(a\preceq b \ \text{and}\ b\preceq c) \implies a\preceq c \tag{5}
\end{align}
$$

A set $A$ equipped with a relation satisfying conditions $(3)$ through $(5)$ is called a partially ordered set. Besides divisibility, another example is inclusion among the subsets of an arbitrary set $S.$ Indeed, every subset is contained in itself, two subsets that contain each other are equal, and $X\subseteq Y\subseteq Z$ implies $X\subseteq Z.$ If $S$ contains two distinct elements $p$ and $q,$ the singletons $\{p\}$ and $\{q\}$ are incomparable because neither contains the other.

When every pair of elements is comparable, the order is called a total order, and the following condition must hold in addition to the properties of a partial order:

$$
\begin{align}
&\forall a,b\in A, \qquad a\preceq b \ \text{or}\ b\preceq a \tag{6}
\end{align}
$$

In a partially ordered set, a subset is called a chain if every pair of its elements satisfies condition $(6)$ under the order inherited from the original set. For example, if $p\in S,$ the elements $\emptyset,\{p\},S$ of the [power set](../sets/) $\mathcal{P}(S)$ form a chain because:

$$\emptyset\subseteq\{p\}\subseteq S$$

Consider how incomparable elements affect the search for a greatest element. Let $B$ be a subset of a partially ordered set and let $m\in B$ be an arbitrary element. We say that $m$ is the greatest element of $B$ if every $b\in B$ satisfies $b\preceq m,$ whereas $m$ is maximal if no element of $B$ is strictly greater than $m.$ Thus, when $m$ is maximal, some elements of $B$ may be incomparable with $m,$ whereas a greatest element is comparable with every element of $B.$ Formally, we have:

$$
\begin{align}
m\text{ is the greatest element of }B &\iff \forall \ b\in B,\quad b\preceq m \tag{7}\\[6pt]
m\text{ is maximal in }B &\iff \forall \ b\in B,\quad m\preceq b \implies b=m \tag{8}
\end{align}
$$

Now take $S=\{p,q\},$ with $p\neq q,$ and remove $S$ itself from $\mathcal{P}(S).$ This leaves the [empty set](../sets/) and the two singletons $\{p\}$ and $\{q\}.$ The empty set is the least element because it is contained in every remaining set. The two singletons are maximal by $(8)$ because no remaining set properly contains either of them. By $(7),$ a greatest element would have to contain both $p$ and $q,$ but the only subset of $S$ with this property is $S$ itself, which we have excluded.

Reversing the direction of the comparisons in $(7)$ and $(8)$ gives the definitions of a least element and a minimal element. An element $m\in B$ is the least element of $B$ if it precedes or equals every element of $B.$ It is minimal in $B$ if no element of $B$ is strictly less than $m.$ Formally, we have:

$$
\begin{align}
m\text{ is the least element of }B &\iff \forall \ b\in B,\quad m\preceq b \tag{9}\\[6pt]
m\text{ is minimal in }B &\iff \forall \ b\in B,\quad (b\preceq m \implies b=m) \tag{10}
\end{align}
$$

## Equivalence relations

We now turn to equivalence relations, that is, relations $\sim$ on $A$ that are reflexive, symmetric and transitive. For every $a,b,c\in A,$ these properties are expressed, respectively, as follows:

$$
\begin{align}
&a\sim a \tag{11}\\[6pt]
&a\sim b \implies b\sim a \tag{12}\\[6pt]
&(a\sim b \ \text{and}\ b\sim c) \implies a\sim c \tag{13}
\end{align}
$$

Comparing these conditions with the axioms of a partial order, we see that the second condition is the one that changes. Indeed, symmetry in $(12)$ allows us to interchange the two elements of any pair in the relation. For example, $2$ has the same [parity](../modulo-operator/) as $6,$ and $6$ has the same parity as $2.$ For reflexivity $(11),$ every integer has the same parity as itself, and for transitivity $(13),$ if $a$ and $c$ both have the same parity as $b,$ then they are either both even or both odd. The relation thus defined on $\mathbb{Z}$ is therefore an equivalence relation.

If we fix an element $a\in A$ and collect all the elements equivalent to $a,$ we obtain a subset called the equivalence class of $a,$ given by:

$$
\begin{align}
[a] &= \{x\in A\mid x\sim a\} \tag{14}
\end{align}
$$

Applying $(14)$ to the relation of having the same parity, we see that the integers $2$ and $6$ represent the same class, the even integers, while $[3],$ for example, is the class of odd integers. These two classes form a [partition](../sets/) of $\mathbb{Z}.$ To prove that the distinct classes of any equivalence relation on $A$ form a partition of $A,$ we verify that they are nonempty, that their [union](../sets/) is $A$ and that they are pairwise disjoint. By reflexivity, each $a\in A$ belongs to $[a],$ so the classes are nonempty and cover $A.$ Now suppose that $z$ belongs to both $[a]$ and $[b].$ By definition $(14),$ the first membership means that $z\sim a,$ and the second that $z\sim b.$ By symmetry, $z\sim a$ gives $a\sim z.$ Applying transitivity to $a\sim z$ and $z\sim b$ gives $a\sim b.$ Since $b\sim a$ also holds, transitivity gives $x\sim a$ if and only if $x\sim b.$ Every element of either class therefore belongs to the other. We have thus proved that two equivalence classes with an element in common are equal:

$$
\begin{align}
[a]\cap[b]\neq\emptyset &\implies [a]=[b] \tag{15}
\end{align}
$$

We have proved that the classes of an equivalence relation on $A$ form a partition of $A.$ We now prove that every partition $\mathcal{P}$ of $A$ determines a unique equivalence relation on $A$ whose classes are precisely the subsets making up $\mathcal{P},$ called the blocks of the partition. For every $a,b\in A,$ we define:

$$
\begin{align}
a\sim b &\iff \exists\, C\in\mathcal{P}\colon a\in C \ \text{and}\ b\in C \tag{16}
\end{align}
$$

Every element belongs to a block, so the relation is reflexive, and it is also symmetric because interchanging $a$ and $b$ in $(16)$ leaves the block containing them unchanged. To verify transitivity, suppose that $a\sim b$ and $b\sim c.$ The block containing $a$ and $b$ is the same as the block containing $b$ and $c$ because $b$ belongs to exactly one block, so $a$ and $c$ also belong to the same block and hence $a\sim c.$

Equation $(16)$ defines an equivalence relation for which $[a]$ is the block containing $a.$ For any equivalence relation, $(14)$ gives $a\sim b$ if and only if $a\in[b].$ Once the blocks are specified as the classes, membership of $a$ in the block containing $b$ therefore determines the relation for every pair $(a,b),$ which completes the proof.
