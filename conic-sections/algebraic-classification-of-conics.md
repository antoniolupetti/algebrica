---
title: Algebraic Classification of Conics
source: https://algebrica.org/algebraic-classification-of-conics/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - conic-sections
  - degenerate-conics
  - determinants
  - invariants
---
## Invariants of a conic

In the [introduction to conics](../introduction-to-conics/), we saw that if a conic is nondegenerate and has real points, we can classify it simply by the sign of the [discriminant](../quadratic-equations/) of the quadratic part of its equation. The discriminant alone, however, does not allow us to distinguish, for example, a [circle](../circle/) from a point or the [empty set](../sets/). We now examine how linear algebra extends the algebraic classification to degenerate conics and conics with no real points. To this end, we use the matrices associated with the equation of the conic to derive quantities called invariants, whose values remain unchanged when we shift the origin or change the orientation of the coordinate axes and which allow us to identify the type of conic without first locating its axes. We consider a second-degree equation with real coefficients and write it in [matrix form](../matrix-representation-of-conics/):

$$
\begin{align}
f(\mathbf{v}) &= \mathbf{v}^{\mathrm{T}}A_0\mathbf{v}+2\mathbf{b}^{\mathrm{T}}\mathbf{v}+a_{33}=0 \tag{1}
\end{align}
$$

In $(1),$ $\mathbf{v}=(x,y)^{\mathrm{T}}$ is the column vector of the coordinates of a point. The [symmetric matrix](../matrices/) $A_0$ is associated with the quadratic part and is nonzero because the equation is of degree two. The off-diagonal entries of $A_0$ are equal to half the coefficient of $xy,$ while the components of $\mathbf{b}$ are equal to half the corresponding coefficients of the linear terms. We denote the full matrix of the conic by $A$ and write:

$$
\begin{align}
A &= \begin{pmatrix}A_0&\mathbf{b}\\[6pt]\mathbf{b}^{\mathrm{T}}&a_{33}\end{pmatrix} \qquad A_0 = \begin{pmatrix}a_{11}&a_{12}\\[6pt]a_{12}&a_{22}\end{pmatrix} \qquad \mathbf{b} = \begin{pmatrix}a_{13}\\[6pt]a_{23}\end{pmatrix} \tag{2}
\end{align}
$$

We first prove that $\det A,$ $\det A_0$ and $\mathrm{tr}(A_0)$ are invariant under rigid changes of coordinates by considering two orthonormal Cartesian coordinate systems and denoting the coordinates of the same point in the original and new systems by $\mathbf{v}$ and $\mathbf{v}'$, respectively. The following relation gives the original coordinates of the point in terms of its new coordinates:

$$\mathbf{v}=R\mathbf{v}'+\mathbf{t}$$

The columns of the orthogonal matrix $R$ are the [unit vectors](../vectors/) along the new axes expressed in the original coordinate system, and the vector $\mathbf{t}$ gives the coordinates of the new origin in that same system. Under this change of coordinates, the matrices in $(2)$ transform as follows:

$$
\begin{align}
A' &= M^{\mathrm{T}}AM \qquad A_0' = R^{\mathrm{T}}A_0R \qquad M = \begin{pmatrix}R&\mathbf{t}\\[6pt]\mathbf{0}^{\mathrm{T}}&1\end{pmatrix} \tag{3}
\end{align}
$$

Since $R$ is an orthogonal matrix, $R^{\mathrm{T}}=R^{-1},$ and the second equality in $(3)$ implies that $A_0'$ and $A_0$ are [similar matrices](../change-of-basis-matrix/) and thus have the same trace and determinant. Moreover, since $M$ is block triangular, we have $\det M=\det R=\pm1.$ Applying the multiplicative property of the [determinant](../determinant-of-a-square-matrix/) to the first equality in $(3)$ gives the following identities, which establish the claimed invariance:

$$
\begin{align}
\det A' &= (\det M)^2\det A=\det A \\[6pt]
\det A_0' &= \det A_0 \\[6pt]
\mathrm{tr}(A_0') &= \mathrm{tr}(A_0) \tag{4}
\end{align}
$$

## Center and classification of conics

We now distinguish conics that have a center from those that do not by looking for a point $C=(x_0,y_0)$ such that the [polynomial](../polynomials/) in $(1)$ takes the same value at any two points symmetric about it. We first show that this condition is equivalent to a [system of two linear equations](../systems-of-linear-equations-in-two-variables/) in $x_0$ and $y_0.$ Let $\mathbf{c}=(x_0,y_0)^{\mathrm{T}}$ denote the coordinate vector of $C.$ Starting at $C$ and applying the two opposite displacements $\mathbf{w}$ and $-\mathbf{w},$ we reach two points symmetric about $C,$ with coordinate vectors $\mathbf{c}+\mathbf{w}$ and $\mathbf{c}-\mathbf{w}.$ For $C$ to be an algebraic center of the conic, we require the following equality to hold for every vector $\mathbf{w}$:

$$f(\mathbf{c}+\mathbf{w})=f(\mathbf{c}-\mathbf{w}) \tag{5}$$

To derive the equations for the coordinates of the center from $(5)$, we express both sides in terms of $\mathbf{w},$ starting with the left-hand side. Substituting $\mathbf{c}+\mathbf{w}$ for $\mathbf{v}$ in $(1)$ and expanding the products gives:

$$
\begin{align}
f(\mathbf{c}+\mathbf{w}) &= \mathbf{w}^{\mathrm{T}}A_0\mathbf{w} \\[6pt]
&\quad +2(A_0\mathbf{c}+\mathbf{b})^{\mathrm{T}}\mathbf{w}+f(\mathbf{c}) \tag{6}
\end{align}
$$

When we substitute $-\mathbf{w}$ for $\mathbf{w}$ in $(6),$ only the linear term changes sign. For $(5)$ to hold for every $\mathbf{w},$ it is necessary and sufficient that the coefficient of this term vanish. We thus obtain the system $A_0\mathbf{c}=-\mathbf{b},$ which we can write in the notation of $(2)$ as follows:

$$
\begin{align}
a_{11}x_0+a_{12}y_0 &= -a_{13} \\[6pt]
a_{12}x_0+a_{22}y_0 &= -a_{23} \tag{7}
\end{align}
$$

When $\det A_0\neq0,$ the center is unique, whereas if $\det A_0=0,$ the matrix $A_0$ has [rank](../rank-of-a-matrix/) one and the system either has no solution or has an entire line of solutions. If the center is unique, we translate the origin to $C$ and it follows from $(6)$ that the new matrix is block diagonal, with blocks $A_0$ and $f(\mathbf{c}).$ Applying the first equality in $(4)$ to find the constant term of the centered equation gives:

$$
\begin{align}
\det A &= f(\mathbf{c})\det A_0 \\[6pt]
f(\mathbf{c}) &= \frac{\det A}{\det A_0} \tag{8}
\end{align}
$$

- - -

We now use $(8).$ to identify the type of conic. Since $A_0$ is a real symmetric matrix, we can choose two orthogonal [eigenvectors](../eigenvalues-and-eigenvectors/) corresponding to the eigenvalues $\lambda_1$ and $\lambda_2.$ Taking the lines through the center parallel to these eigenvectors as our coordinate axes eliminates the mixed term. As we have just seen, the constant term in the new coordinates $(X,Y)$ is given by $(8)$ so we can write:

$$
\begin{align}
\lambda_1 X^2+\lambda_2 Y^2 &= -\frac{\det A}{\det A_0} \tag{9}
\end{align}
$$

If $\det A_0=\lambda_1\lambda_2\lt0,$ the two eigenvalues have opposite signs. Thus $(9)$ represents a [hyperbola](../hyperbola/) if $\det A\neq0,$ whereas if $\det A=0$, it represents two real lines intersecting at the center. If, on the other hand, $\det A_0\gt0,$ the two eigenvalues have the same sign as their sum $\mathrm{tr}(A_0).$ When $\det A\neq0,$ equation $(9)$ has real solutions if and only if the right-hand side has the same sign as the eigenvalues. Since the denominator in $(9)$ is positive, this condition is equivalent to the following inequality:

$$
\begin{align}
\det A\cdot\mathrm{tr}(A_0) &\lt 0 \tag{10}
\end{align}
$$

If $(10)$ holds, we obtain a real [ellipse](../ellipse/). If instead $\det A\cdot\mathrm{tr}(A_0)\gt0,$ we obtain an imaginary ellipse, that is, a conic with no real points. If $\det A=0,$ the only real solution of $(9)$ is the center, where two complex conjugate lines intersect, so the conic is degenerate. For a real ellipse, equality of the two eigenvalues characterizes a circle and occurs when $a_{11}=a_{22}$ and $a_{12}=0.$

It remains to examine the case $\det A_0=0.$ To do so, we take the $Y$-axis parallel to an eigenvector corresponding to the zero eigenvalue. The other eigenvalue is $\lambda=\mathrm{tr}(A_0)\neq0.$ We denote the coefficients of the linear terms in the new coordinates by $2d$ and $2e$ and compute the determinant of the full matrix as follows:

$$
\begin{align}
\lambda X^2+2dX+2eY+g &= 0 \\[6pt]
\det A &= \begin{vmatrix}\lambda&0&d\\[6pt]0&0&e\\[6pt]d&e&g\end{vmatrix}=-\lambda e^2 \tag{11}
\end{align}
$$

If $\det A\neq0,$ it follows from $(11)$ that $e\neq0$ and solving for $Y$ gives a [parabola](../parabola/). In the new coordinates, the second equation of system $(7)$ becomes $0=-e.$ Since $e\neq0,$ the system has no solution and the parabola therefore has no center.

If instead $\det A=0,$ the term in $Y$ vanishes. In this case, to distinguish the possible solutions of the equation in $X$, we introduce the sum of the three principal minors of order two of the matrix $A$ given by:

$$
\begin{align}
\Delta_2 &= (a_{11}a_{22}-a_{12}^2)+(a_{11}a_{33}-a_{13}^2)+(a_{22}a_{33}-a_{23}^2) \tag{12}
\end{align}
$$

To determine how many [real roots](../roots-of-a-polynomial/) the equation in $X$ given in $(11)$ has, using the coefficients of $(1),$ we must verify that $\Delta_2$ has the same value in both coordinate systems. We first consider a rotation of the axes alone, so that the matrix $M$ in $(3)$ is orthogonal and hence:

$$A'=M^{-1}AM$$

The matrices $A$ and $A'$ are therefore similar and have the same [characteristic polynomial](../eigenvalues-and-eigenvectors/). Consequently, the coefficient of $t$ in $\det(tI-A),$ which equals the sum $\Delta_2$ defined in $(12).$ also remains unchanged. In the coordinates of $(11)$ with $e=0$ we have $\Delta_2=\lambda g-d^2.$ If we translate the origin to $(h,k),$ the new coefficients are:

$$
\begin{align}
d' &= d+\lambda h \\[6pt]
g' &= g+2dh+\lambda h^2 \tag{13}
\end{align}
$$

Substituting these values into the expression for $\Delta_2$ in the new coordinates gives:

$$
\begin{align}
\lambda g'-d'^2 &= \lambda(g+2dh+\lambda h^2)-(d+\lambda h)^2 \\[6pt]
&= \lambda g-d^2 \tag{14}
\end{align}
$$

Equation $(14)$ shows that when $\det A=\det A_0=0,$ a translation also leaves $\Delta_2.$ unchanged. We can therefore calculate $\Delta_2$ directly from the coefficients in $(1).$ In this case, $(11)$ reduces to:

$$\lambda X^2+2dX+g=0 \tag{15}$$

Since $Y$ does not appear in the equation, we can choose $X_0$ arbitrarily for each real root $Y$ We thus obtain the entire line $X=X_0,$ parallel to the $Y.$-axis. The discriminant of $(15)$ is:

$$4(d^2-\lambda g)=-4\Delta_2$$

When $\Delta_2\lt0,$ we have two distinct real roots that determine two parallel lines. If $\Delta_2=0,$ the double root gives a line of multiplicity two, whereas if $\Delta_2\gt0,$ there are no real roots and the conic therefore has no real points.

We summarize the classification criteria below:

[class="entry-summary"]

- **Ellipse** $\det A\neq0,$ $\det A_0\gt 0,$ $\det A\cdot\mathrm{tr}(A_0)\lt 0$
- **Ellipse with no real points** $\det A\neq0,$ $\det A_0\gt 0,$ $\det A\cdot\mathrm{tr}(A_0)\gt 0$
- **Hyperbola** $\det A\neq0,$ $\det A_0\lt 0$
- **Parabola** $\det A\neq0,$ $\det A_0=0$
- **Two complex conjugate lines intersecting at a real point** $\det A=0,$ $\det A_0\gt 0$
- **Two distinct intersecting real lines** $\det A=0,$ $\det A_0\lt 0$
- **Two distinct parallel real lines** $\det A=0,$ $\det A_0=0,$ $\Delta_2\lt 0$
- **Two parallel complex conjugate lines** $\det A=0,$ $\det A_0=0,$ $\Delta_2\gt 0$
- **A line counted twice** $\det A=0,$ $\det A_0=0,$ $\Delta_2=0$

[/class]


## Example

As an example, we determine which conic the following equation represents:

$$
\begin{align}
x^2-2xy-3y^2+4y-1 &= 0 \tag{16}
\end{align}
$$

From the coefficients in $(16)$ we obtain the full matrix:

$$
\begin{align}
A &= \begin{pmatrix}1&-1&0\\[6pt]-1&-3&2\\[6pt]0&2&-1\end{pmatrix}
\end{align}
$$

The determinant of the matrix $A_0$ of the quadratic part is therefore given by:

$$\det A_0 = -3-1=-4 \tag{17}$$

The sign of $\det A_0$ in $(17)$ is consistent with both a hyperbola and a pair of intersecting real lines. Expanding the determinant of $A$ gives:

$$\det A=1(3-4)+1(1)=0$$

To find the point of intersection of the two lines, we solve system $(7).$ The first equation gives $x_0=y_0$ and the second becomes $-4y_0=-2,$ so $x_0=y_0=1/2.$ The conic is therefore degenerate and the lines intersect at $(1/2,1/2).$
