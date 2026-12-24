---
title: Matrix Representation of Conics
source: https://algebrica.org/matrix-representation-of-conics/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - matrices
  - quadratic-forms
  - rank
  - symmetric-matrices
---
## The matrix of a conic

In the [introduction to conics](../introduction-to-conics/), we saw that the general equation of a conic depends on six real coefficients $a_{ij}$ and has the form:

$$
\begin{align}
f(x,y) &= a_{11}x^2 + 2a_{12}xy + a_{22}y^2 + 2a_{13}x + 2a_{23}y + a_{33} = 0 \tag{1}
\end{align}
$$

For $(1)$ to be of degree two, at least one of the coefficients $a_{11},$ $a_{12}$ and $a_{22}$ must be nonzero.

To express the [polynomial](../polynomials/) $f(x,y)$ as a single matrix product, we arrange the six coefficients in the following [symmetric matrix](../matrices/):

$$
\begin{align}
A &= \begin{pmatrix}a_{11}&a_{12}&a_{13}\\[6pt]a_{12}&a_{22}&a_{23}\\[6pt]a_{13}&a_{23}&a_{33}\end{pmatrix} \tag{2}
\end{align}
$$

Consider the [column vector](../vectors/) $\mathbf{X}$ that we construct by appending a third coordinate equal to $1$ to the coordinates of the point $(x,y),$ giving what are known as homogeneous coordinates:

$$
\begin{align}
\mathbf{X} &= \begin{pmatrix}x\\[6pt]y\\[6pt]1\end{pmatrix} \tag{3}
\end{align}
$$

Expanding the matrix product $\mathbf{X}^{\mathrm{T}}A\mathbf{X}$ gives:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= x(a_{11}x+a_{12}y+a_{13}) \\[6pt]
&\quad +y(a_{12}x+a_{22}y+a_{23}) \\[6pt]
&\quad +a_{13}x+a_{23}y+a_{33} \\[6pt]
&= f(x,y)
\end{align}
$$

This gives the following matrix form of $(1)$:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= 0 \tag{4}
\end{align}
$$

For a fixed polynomial $f,$ the symmetric matrix $A$ satisfying the identity $\mathbf{X}^{\mathrm{T}}A\mathbf{X}=f(x,y)$ is unique because comparing coefficients determines every entry. To study the orientation of the conic, that is, to determine the directions of its axes of symmetry relative to the [Cartesian axes](../the-cartesian-coordinate-plane/), it is convenient to separate the terms of degree two from the other terms in $(1).$ Let $A_0$ denote the submatrix obtained by deleting the last row and the last column of $A.$

$$
\begin{align}
A_0 &= \begin{pmatrix}a_{11}&a_{12}\\[6pt]a_{12}&a_{22}\end{pmatrix}
\end{align}
$$

We then let $\mathbf{v}$ denote the column vector of coordinates of the point $(x,y)$ and $\mathbf{b}$ the column vector of coefficients $a_{13}$ and $a_{23}$:

$$
\begin{align}
\mathbf{v} &= \begin{pmatrix}x\\[6pt]y\end{pmatrix} \qquad
\mathbf{b} = \begin{pmatrix}a_{13}\\[6pt]a_{23}\end{pmatrix} \tag{5}
\end{align}
$$

The product $\mathbf{v}^{\mathrm{T}}A_0\mathbf{v}$ gives the quadratic form in $(1):$

$$a_{11}x^2+2a_{12}xy+a_{22}y^2$$

Using the notation in $(5),$ we can now rewrite $(4)$ by grouping the terms according to degree as follows:

$$
\begin{align}
f(\mathbf{v}) &= \mathbf{v}^{\mathrm{T}}A_0\mathbf{v}+2\mathbf{b}^{\mathrm{T}}\mathbf{v}+a_{33}=0 \tag{6}
\end{align}
$$

To see what information we can obtain from $A_0,$ consider the following equations:

$$
\begin{align}
x^2+y^2-1 &= 0 \\[6pt]
x^2+y^2 &= 0 \tag{7}
\end{align}
$$

In both equations in $(7),$ the coefficients of $x^2$ and $y^2$ are $1$ and the cross term $xy$ is absent. Thus $A_0$ is the identity matrix of order two, with $1$ on the main diagonal and $0$ in the other two positions:

$$
\begin{align}
A_0 &= \begin{pmatrix}
1 & 0 \\[6pt]
0 & 1
\end{pmatrix}
\end{align}
$$

Since $x^2+y^2$ is the square of the distance from the point $(x,y)$ to the origin, we can interpret the two equations in $(7)$ geometrically. Rewriting the first as $x^2+y^2=1,$ we obtain a [circle](../circle/) with center $(0,0)$ and radius $1.$ In the second equation, the distance is zero, so the conic is degenerate since the origin is the only point that satisfies the equation. This example shows that the matrix $A_0$ of the quadratic part alone is generally insufficient to identify the conic, as we must also take into account the linear terms and the constant term in $(6).$

- - -

We now show how to construct the matrices $A$ and $A_0$ from the following equation of a conic:

$$
\begin{align}
5x^2-4xy+8y^2-16x-8y-16 &= 0 \tag{8}
\end{align}
$$

From $(8)$ we can read off the entries on the main diagonal of $A,$ namely $5,$ $8$ and $-16.$ Dividing the coefficients of $xy,$ $x$ and $y$ by two gives the three entries above the diagonal and, by symmetry, those below it:

$$
\begin{align}
A &= \begin{pmatrix}5&-2&-8\\[6pt]-2&8&-4\\[6pt]-8&-4&-16\end{pmatrix} \tag{9}
\end{align}
$$

Deleting the last row and the last column of $A$ gives the matrix $A_0$ of the quadratic part:

$$
\begin{align}
A_0 &= \begin{pmatrix}
5 & -2 \\[6pt]
-2 & 8
\end{pmatrix} \tag{10}
\end{align}
$$

## The role of the determinant

A conic is degenerate if the polynomial in $(1)$ factors over the field of [complex numbers](../complex-numbers/) into two polynomials of degree one, a condition equivalent to the vanishing of the [determinant](../determinant/) of the matrix $A$ in $(2),$ that is:

$$
\begin{align}
\det A &= 0 \tag{11}
\end{align}
$$

To prove this, suppose that the conic is degenerate. Let $\mathbf{l}$ and $\mathbf{m}$ denote the column vectors of coefficients of the two factors and write each factor as the product of the corresponding row of coefficients and the column vector $\mathbf{X}$ to obtain:

$$
\begin{align}
f(x,y) &= (\mathbf{l}^{\mathrm{T}}\mathbf{X})(\mathbf{m}^{\mathrm{T}}\mathbf{X}) \\[6pt]
&= \mathbf{X}^{\mathrm{T}}\mathbf{l}\mathbf{m}^{\mathrm{T}}\mathbf{X} \tag{12}
\end{align}
$$

First observe that the matrix $\mathbf{l}\mathbf{m}^{\mathrm{T}}$ in $(12)$ is generally not symmetric, so to obtain a symmetric matrix without changing the polynomial, we can take the average of this matrix and its [transpose](../matrices/). Indeed, interchanging the two factors in $(12)$ leaves the product unchanged, so the uniqueness of the symmetric representation noted after $(4)$ gives:

$$
\begin{align}
A &= \frac{1}{2}\left(\mathbf{l}\mathbf{m}^{\mathrm{T}}+\mathbf{m}\mathbf{l}^{\mathrm{T}}\right) \tag{13}
\end{align}
$$

It follows from $(13)$ that each column of $A$ is a [linear combination](../linear-combinations/) of $\mathbf{l}$ and $\mathbf{m}.$ Hence the [rank](../rank-of-a-matrix/) of $A$ is at most two and $(11)$ holds.

We now prove the converse, namely that if $\det A=0,$ then the conic is degenerate. To do so, we must show that the polynomial in $(1)$ factors into two polynomials of degree one. To obtain this factorization, it is convenient to express the quadratic form $\mathbf{X}^{\mathrm{T}}A\mathbf{X}$ as a sum of squares, each multiplied by a suitable coefficient. Since $A$ is a real symmetric matrix, the [spectral theorem](../matrix-diagonalization/) allows us to choose an orthonormal basis of [eigenvectors](../eigenvalues-and-eigenvectors/) $\mathbf{q}_1,\mathbf{q}_2,\mathbf{q}_3$ with corresponding eigenvalues $\lambda_1,\lambda_2,\lambda_3.$

The determinant of $A$ is then the product of these eigenvalues. Since $\det A=0$ by hypothesis, at least one eigenvalue is zero, and we can order the eigenvectors so that $\lambda_3=0.$ Denoting the [coordinates](../change-of-basis-matrix/) of $\mathbf{X}$ in this basis by $L_j=\mathbf{q}_j^{\mathrm{T}}\mathbf{X},$ we obtain:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= \lambda_1 L_1^2+\lambda_2 L_2^2+\lambda_3 L_3^2 \\[6pt]
&= \lambda_1 L_1^2+\lambda_2 L_2^2 \tag{14}
\end{align}
$$

If we choose two numbers $u$ and $v$ in $\mathbb{C}$ such that $u^2=\lambda_1$ and $v^2=-\lambda_2,$ then $(14)$ becomes a difference of squares that we can factor as follows:

$$
\begin{align}
f(x,y) &= (uL_1+vL_2)(uL_1-vL_2) \tag{15}
\end{align}
$$

Each factor in $(15)$ has degree at most one in $x$ and $y,$ and since the product has degree two, both factors have degree one. The conic is therefore degenerate, which completes the proof of criterion $(11).$

## Change of coordinates

To see how the matrices $A$ and $A_0$ change when we choose a new origin and a new pair of perpendicular axes, let $\mathbf{t}$ be the column vector of coordinates of the new origin and $R$ the orthogonal matrix whose columns are the [unit vectors](../vectors/) along the new axes expressed in the original coordinate system. If $\mathbf{v}'$ contains the new coordinates of a point, we recover its original coordinates by adding the vector $\mathbf{t}$ to $R\mathbf{v}'$:

$$
\begin{align}
\mathbf{v} &= R\mathbf{v}'+\mathbf{t} \tag{16}
\end{align}
$$

By appending a third coordinate equal to $1,$ we can express $(16)$ as a single [matrix multiplication](../matrices/) of the form:

$$
\begin{align}
\mathbf{X} &= M\mathbf{X}' \tag{17}
\end{align}
$$

$M$ is a block matrix constructed as follows:

$$
\begin{align}
M &= \begin{pmatrix}
R & \mathbf{t} \\[6pt]
\mathbf{0}^{\mathrm{T}} & 1
\end{pmatrix}
\end{align}
$$

Substituting $(17)$ into $(4)$ and applying the rule for the transpose of a product, we obtain:

$$
\begin{align}
\mathbf{X}^{\mathrm{T}}A\mathbf{X} &= (M\mathbf{X}')^{\mathrm{T}}A(M\mathbf{X}') \\[6pt]
&= \mathbf{X}'^{\mathrm{T}}(M^{\mathrm{T}}AM)\mathbf{X}' \tag{18}
\end{align}
$$

From $(18)$ we obtain the following transformation laws for the matrix of the conic and the matrix of its quadratic part:

$$
\begin{align}
A' &= M^{\mathrm{T}}AM \\[6pt]
A_0' &= R^{\mathrm{T}}A_0R \tag{19}
\end{align}
$$

The second equation in $(19)$ shows that a translation leaves the matrix of the quadratic part unchanged. We can therefore determine the principal directions of the conic before choosing the new origin. If $A_0$ is a multiple of the identity matrix, as it is for a circle, any pair of perpendicular directions is a pair of principal directions.
