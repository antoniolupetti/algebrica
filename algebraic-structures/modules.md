---
title: Modules
source: https://algebrica.org/modules/
license: CC BY-NC 4.0
tags:
  - abelian-group
  - algebraic-structures
  - basis
  - cyclic-module
  - free-module
  - linear-independence
  - module
  - ring
  - submodule
---

## Definition

A module over a [ring](../rings/) $R$ is an [abelian group](../groups/) $(M,+)$ equipped with scalar multiplication taking values in $M,$ distributive over addition in both $R$ and $M$ and compatible with multiplication in $R.$ Suppose that $R$ has multiplicative identity $1$ and write the product of a scalar $r$ and an element $v$ as:

$$rv \tag{1}$$

We say that $M$ is a unital left module over $R$ if the following axioms hold for all $r,s \in R$ and all $u,v \in M:$

$$
\begin{align}
r(u+v) &= ru+rv \tag{2}\\[6pt]
(r+s)v &= rv+sv \tag{3}\\[6pt]
(rs)v &= r(sv) \tag{4}\\[6pt]
1v &= v \tag{5}
\end{align}
$$

In the right module analogue of $(1),$ the scalar acts on the right, so the product of an element $v \in M$ and a scalar $r \in R$ is written as:

$$vr \tag{6}$$

If $R$ is commutative, we can define right scalar multiplication in terms of left scalar multiplication by setting $vr=rv.$ To verify this, we use $(4)$ to write $s(rv)=(sr)v$ and then replace $sr$ with $rs$ by commutativity of $R,$ obtaining:

$$
\begin{align}
(vr)s &= s(rv) \notag\\[6pt]
      &= (sr)v \notag\\[6pt]
      &= (rs)v = v(rs) \notag
\end{align}
$$

In this case we can simply speak of an $R$-module, whereas over a noncommutative ring we must distinguish between left and right modules. Returning to left modules, let $0_R$ denote the zero of the ring and $0_M$ the zero of the module. To compute $0_Rv$ and $r0_M,$ we write each zero as the sum of two zeros and apply $(3)$ and $(2),$ respectively, to obtain the following identities:

$$
\begin{align}
0_Rv &= (0_R+0_R)v = 0_Rv+0_Rv \notag\\[6pt]
r0_M &= r(0_M+0_M) = r0_M+r0_M \tag{7}
\end{align}
$$

Subtracting the left-hand term from both sides of each equality in $(7)$ gives:

$$0_Rv=r0_M=0_M \tag{8}$$

It also follows from $(3)$ that:

$$rv+(-r)v=(r-r)v=0_M \tag{9}$$

By $(9),$ $(-r)v$ is the additive inverse of $rv,$ so $(-r)v=-(rv).$ Setting $r=1$ and using $(5)$ gives $(-1)v=-v.$ When the scalars form a [field](../fields/), axioms $(2)$–$(5)$ are those of a [vector space](../vector-spaces/).

- - -

For our first example of a module, consider the set $R^n$ of $n$-tuples of elements of a ring $R$ with identity, where $n \geq 1.$ Addition and scalar multiplication are defined componentwise by the following identities:

$$
\begin{align}
(a_1,\ldots,a_n)+(b_1,\ldots,b_n) &= (a_1+b_1,\ldots,a_n+b_n) \notag\\[6pt]
r(a_1,\ldots,a_n) &= (ra_1,\ldots,ra_n) \tag{10}
\end{align}
$$

With the operations in $(10),$ axioms $(2),$ $(3),$ $(4)$ and $(5)$ hold in each component by the ring axioms for $R,$ so $R^n$ is a unital left $R$-module. For $n=1,$ identifying the tuple $(a)$ with its sole entry $a$ reduces scalar multiplication in $(10)$ to the ring product $ra.$ This makes $R$ a left module over itself. In this example the scalars act by multiplication in the ring. If we take the [integers](../integers/) as scalars, addition in an abelian group $(A,+)$ suffices to define the product $na.$ Indeed, for $n \geq 1$ and $a \in A,$ we write $n$ as a sum of ones, apply the distributive law $(3)$ and use $(5),$ which states that $1a=a:$

$$
\begin{align}
na &= (\underbrace{1+\cdots+1}_{n \text{ terms}})a \notag\\[6pt]
   &= \underbrace{a+\cdots+a}_{n \text{ terms}} \tag{11}
\end{align}
$$

We extend $(11)$ to all integers by imposing the following identities, as required by $(8)$ and $(9):$

$$
\begin{align}
0a &= 0_A \notag\\[6pt]
(-n)a &= -(na) \notag
\end{align}
$$

The distributive laws $(2)$ and $(3)$ follow because the terms of a sum in $A$ can be reordered and regrouped. By $(11),$ for positive $m$ and $n,$ adding the term $na$ a total of $m$ times is equivalent to adding $a$ a total of $mn$ times, so we can write:

$$m(na)=(mn)a \tag{12}$$

The rules for zero and additive inverses extend $(12)$ to all integers. The integer multiples defined in this way therefore satisfy the axioms and make $A$ a unital $\mathbb{Z}$-module. This structure is unique because once addition in $A$ is fixed, $(11)$ determines all positive multiples and the rules for zero and additive inverses determine the rest.

## Submodules and generators

A submodule of $M$ is an [additive subgroup](../subgroups/) $N$ of $M$ that is closed under multiplication by scalars from $R.$ For a [nonempty subset](../sets/) $N \subseteq M$ to be a submodule, it is necessary and sufficient that the following conditions hold for all $u,v \in N$ and all $r \in R:$

$$
\begin{align}
u-v &\in N \notag\\[6pt]
rv &\in N \tag{13}
\end{align}
$$

Since $N$ is nonempty, the first condition in $(13)$ suffices to show that $N$ is an additive subgroup of $M,$ while the second ensures that multiplying an element of $N$ by a scalar again gives an element of $N.$

As an example, we can verify that the even integers form a submodule of $\mathbb{Z}$ by applying criterion $(13)$ to two arbitrary even integers $2a,2b$ and a scalar $r \in \mathbb{Z}:$

$$
\begin{align}
2a-2b &= 2(a-b) \notag\\[6pt]
r(2a) &= 2(ra) \tag{14}
\end{align}
$$

Both the difference and the product in $(14)$ are even, so criterion $(13)$ shows that $2\mathbb{Z}$ is a submodule of $\mathbb{Z}.$ An element $v \in N$ generates an $R$-module $N$ on its own if every element of $N$ can be written as $rv$ for some scalar $r \in R.$ In the preceding example, $2$ is a generator of $2\mathbb{Z}$ because every even integer is an integer multiple of $2.$

More generally, given a subset $S \subseteq M,$ the submodule generated by $S$ is the smallest submodule of $M$ containing $S.$ Indeed, every submodule containing $S$ must contain all finite [linear combinations](../linear-combinations/) of elements of $S.$ The set of these combinations contains $0_M$ and is closed under subtraction and scalar multiplication, so it is a submodule by criterion $(13),$ and it contains $S$ because $s=1s$ for every $s \in S.$ If the submodule generated by $S$ is $M$ itself, then $S$ is called a generating set for $M.$ When a single element $v$ generates all of $M,$ the module is called cyclic and we have:

$$M=Rv=\{rv \mid r \in R\}$$

## Free modules and bases

Let $M$ be a module over a ring $R,$ and let $B$ be a subset of $M.$ To say that $B$ generates $M$ means that every element of $M$ can be written as a finite linear combination of elements of $B$ with coefficients in $R.$ To determine when the coefficients are unique, consider the linear combinations of elements of $B$ whose sum is $0_M,$ the additive identity in $M.$ The set $B$ is called linearly independent if the following implication holds for every choice of distinct elements $v_1,\ldots,v_k \in B$ and scalars $r_1,\ldots,r_k \in R:$

$$
\begin{align}
r_1v_1+\cdots+r_kv_k=0_M \quad &\Longrightarrow \quad r_1=\cdots=r_k=0_R \tag{15}
\end{align}
$$

Subtracting two representations of the same element gives a linear combination equal to zero. If $B$ is linearly independent, $(15)$ implies that the differences between corresponding coefficients are all zero. A basis of $M$ is a linearly independent subset that generates $M.$ A module that admits a basis is called free. For example, consider $e_1=(1,0)$ and $e_2=(0,1)$ in the module $\mathbb{Z}^2.$ By $(10)$ we have:

$$ae_1+be_2=(a,b) \tag{16}$$

Thus $(16)$ shows that $e_1$ and $e_2$ generate every pair of integers. The linear combination in $(16)$ equals $(0,0)$ only if $a=b=0,$ so by $(15)$ the two elements are linearly independent and form a basis. The same calculation shows that for any ring $R$ with $1 \neq 0,$ the $n$-tuples with $1$ in one position and $0$ in all others form a basis of $R^n.$ This basis is called canonical because the structure of $R^n$ as a set of [ordered tuples](../cartesian-product/) singles out an element $e_i$ for each position $i,$ namely the tuple with $1$ in that position and $0$ elsewhere.

In the $\mathbb{Z}$-module $\mathbb{Z}/6\mathbb{Z},$ the class $\bar{1}$ generates every class $\bar{a},$ since $\bar{a}=a\bar{1}.$ However, $6\bar{a}=\overline{6a}=\bar{0}$ for every $\bar{a},$ and since the coefficient $6$ is nonzero in $\mathbb{Z},$ it follows from $(15)$ that no class can belong to a basis.
