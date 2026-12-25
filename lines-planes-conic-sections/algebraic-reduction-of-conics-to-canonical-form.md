---
title: Algebraic Reduction of Conics to Canonical Form
source: https://algebrica.org/algebraic-reduction-of-conics-to-canonical-form/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - canonical-form
  - conic-sections
  - diagonalization
  - eigenvalues
  - eigenvectors
  - quadratic-forms
---

## Introduction

Reducing the equation of a [conic](../introduction-to-conics/) to canonical form means choosing a Cartesian coordinate system in which the equation takes a simpler form. As we will see in this article, for a real [nondegenerate conic](../algebraic-classification-of-conics/), a rotation of the axes simplifies the general equation by eliminating the cross term $xy$ if present:

$$
\begin{align}
a_{11}x^2+2a_{12}xy+a_{22}y^2+2a_{13}x+2a_{23}y+a_{33} &= 0 \tag{1}
\end{align}
$$

In $(1)$ the cross term is $2a_{12}xy$ and eliminating it allows us to treat the new coordinates $x'$ and $y'$ separately and [complete the square](../completing-the-square/) in each variable that appears to the second power. We can then shift the origin to eliminate the linear terms in the case of an [ellipse](../ellipse/) or a [hyperbola](../hyperbola/). For a [parabola](../parabola/), we can eliminate both the linear term in the variable that appears squared and the constant term, so that one coordinate is a multiple of the square of the other. To determine the rotation and translation from the coefficients in $(1),$ we rewrite the equation in [matrix form](../matrix-representation-of-conics/):

$$
\begin{align}
\mathbf{v}^{\mathrm{T}}A_0\mathbf{v}+2\mathbf{b}^{\mathrm{T}}\mathbf{v}+a_{33} &= 0 \tag{2}
\end{align}
$$

Recall that in $(2)$ $\mathbf{v}=(x,y)^{\mathrm{T}}$ is the column vector of the coordinates of an arbitrary point $P=(x,y)$ in the plane, while $A_0$ is the matrix of the quadratic part:

$$A_0 = \begin{pmatrix}a_{11}&a_{12}\\[6pt]a_{12}&a_{22}\end{pmatrix} \tag{3}$$

The entries of the [vector](../vectors/) $\mathbf{b}$ are half the coefficients of the corresponding linear terms. Finally, recall that $A$ is the block matrix representing the conic:

$$
\begin{align}
A = \begin{pmatrix}A_0&\mathbf{b}\\[6pt]\mathbf{b}^{\mathrm{T}}&a_{33}\end{pmatrix}
\end{align}
$$

## How to eliminate the cross term

As we noted in the introduction, to eliminate the cross term from $(1)$ we need to determine how to orient the new coordinate axes, and we do so using the [eigenvectors](../eigenvalues-and-eigenvectors/) of the matrix $A_0$ in $(3).$ We will show that the cross term vanishes if we choose two orthogonal eigenvectors of $A_0.$ as the unit vectors along the new axes. Since $A_0$ is a real [symmetric matrix](../matrices/), the [spectral theorem](../matrix-diagonalization/) guarantees that it has an orthonormal basis of eigenvectors $\mathbf{u}_1$ and $\mathbf{u}_2$ corresponding to the eigenvalues $\lambda_1$ and $\lambda_2.$

We take these eigenvectors as the columns of a matrix $R.$ If $\det R=-1,$ we reverse the direction of $\mathbf{u}_2$ so that $R$ is a rotation matrix. The relations $A_0\mathbf{u}_j=\lambda_j\mathbf{u}_j$ and $R^{\mathrm{T}}R=I$ imply that:

$$
\begin{align}
A_0R &= R\begin{pmatrix}\lambda_1&0\\[6pt]0&\lambda_2\end{pmatrix} \qquad R^{\mathrm{T}}A_0R = \begin{pmatrix}\lambda_1&0\\[6pt]0&\lambda_2\end{pmatrix} \tag{4}
\end{align}
$$

Let $\mathbf{v}=R\mathbf{v}',$ where $\mathbf{v}'=(x',y')^{\mathrm{T}}.$ Since $\mathbf{v}^{\mathrm{T}}=\mathbf{v}'^{\mathrm{T}}R^{\mathrm{T}},$ the quadratic part of $(2)$ becomes:

$$
\begin{align}
\mathbf{v}^{\mathrm{T}}A_0\mathbf{v} &= \mathbf{v}'^{\mathrm{T}}R^{\mathrm{T}}A_0R\mathbf{v}'
\end{align}
$$

Substituting the diagonal matrix in $(4)$ for the product $R^{\mathrm{T}}A_0R$ and carrying out the multiplications, we obtain:

$$\tag{5}
\begin{align}
\mathbf{v}^{\mathrm{T}}A_0\mathbf{v} &= \begin{pmatrix}x'&y'\end{pmatrix}
\begin{pmatrix}\lambda_1&0\\[6pt]0&\lambda_2\end{pmatrix}
\begin{pmatrix}x'\\[6pt]y'\end{pmatrix} \\[6pt]
&= \begin{pmatrix}x'&y'\end{pmatrix}
\begin{pmatrix}\lambda_1x'\\[6pt]\lambda_2y'\end{pmatrix} \\[6pt]
&= \lambda_1x'^2+\lambda_2y'^2
\end{align}
$$

Thus $(5)$ contains no term in $x'y'.$ To express the linear part in the new coordinates as well, we denote the components of $\mathbf{b}$ along the new axes by $d$ and $e$ and set:

$$(d,e)^{\mathrm{T}}=R^{\mathrm{T}}\mathbf{b}$$

Since the linear part of $(2)$ is $2\mathbf{b}^{\mathrm{T}}\mathbf{v},$ the coefficients of $x'$ and $y'$ are, respectively, $2d$ and $2e.$ Equation $(2)$ therefore becomes:

$$
\begin{align}
\lambda_1x'^2+\lambda_2y'^2+2dx'+2ey'+a_{33} &= 0 \tag{6}
\end{align}
$$

Rotating the axes has thus eliminated the cross term from the equation of the conic. To complete the reduction to canonical form, we now examine how to choose the new origin according to whether both quadratic terms appear in $(6)$ or only one does.

## Translation of the axes for ellipses and hyperbolas

We begin with the ellipse and the hyperbola. In both cases, $(6)$ contains terms in $x'^2$ and $y'^2,$ since $\det A_0=\lambda_1\lambda_2\neq0.$ After the example of the ellipse, we will consider the parabola, for which only one quadratic term appears. The procedure for the ellipse also applies to the [circle](../circle/), which we obtain when $\lambda_1=\lambda_2.$ In this case $A_0$ is a multiple of the identity matrix, so $(1)$ already has no cross term and we need only shift the origin to the center. To determine the new origin, in $(6)$ we group the terms in $x'$ and those in $y'$ separately and complete the square:

$$
\begin{align}
\lambda_1x'^2+2dx' &= \lambda_1\left(x'+\frac{d}{\lambda_1}\right)^2-\frac{d^2}{\lambda_1} \\[6pt]
\lambda_2y'^2+2ey' &= \lambda_2\left(y'+\frac{e}{\lambda_2}\right)^2-\frac{e^2}{\lambda_2}
\end{align}
$$

Taking the expressions in parentheses as the new coordinates gives us the translation that moves the origin to the center of the conic:

$$\tag{7}
\begin{align}
X &= x'+\frac{d}{\lambda_1} \\[6pt]
Y &= y'+\frac{e}{\lambda_2}
\end{align}
$$

Under the substitution $(7)$ the constant term becomes:

$$k=a_{33}-d^2/\lambda_1-e^2/\lambda_2$$

In the new coordinate system, the full matrix of the conic is diagonal and has the following form:

$$
A' = \begin{pmatrix}
\lambda_1 & 0 & 0 \\[6pt]
0 & \lambda_2 & 0 \\[6pt]
0 & 0 & k
\end{pmatrix}
$$

Since rotations and translations preserve the [determinants](../determinant/) of $A$ and $A_0,$ we have $\det A=\det A'=\lambda_1\lambda_2 k.$ Moving the constant term $k$ to the right-hand side and setting $K=-k,$ we obtain:

$$
\begin{align}
\lambda_1X^2+\lambda_2Y^2 &= K \tag{8}
\end{align}
$$

In $(8)$ the value of $K$ is:

$$K = -k = -\frac{\det A}{\det A_0}$$

Since the conic is nondegenerate, $K\neq0.$ Dividing both sides of $(8)$ by $K,$ we obtain:

$$\frac{\lambda_1}{K}X^2+\frac{\lambda_2}{K}Y^2=1$$

If both coefficients are positive, we obtain the canonical form of an ellipse. If they have opposite signs, we obtain the canonical form of a hyperbola. The absolute values of the coefficients are the reciprocals of the squares of the semiaxis lengths. The lengths of the semiaxes in the directions of $\mathbf{u}_1$ and $\mathbf{u}_2$ are, respectively:

$$
\begin{align}
a_1 &= \sqrt{\left\lvert\frac{K}{\lambda_1}\right\rvert} \qquad a_2 = \sqrt{\left\lvert\frac{K}{\lambda_2}\right\rvert}
\end{align}
$$

- - -

As an example, we take the following ellipse and find its center, axes, and foci in the original coordinate system:

$$
\begin{align}
5x^2-4xy+8y^2-16x-8y-16 &= 0 \tag{9}
\end{align}
$$

From the coefficients in $(9)$ we obtain:

$$
\begin{align}
A_0 &= \begin{pmatrix}5&-2\\[6pt]-2&8\end{pmatrix} \qquad \mathbf{b} = \begin{pmatrix}-8\\[6pt]-4\end{pmatrix} \tag{10}
\end{align}
$$

Since $\det A_0=36\neq0,$ we can find the center $C=(x_0,y_0)$ before rotating the axes. Recall that the vector $\mathbf{c}=(x_0,y_0)^{\mathrm{T}}$ of the coordinates of the center satisfies the [system of equations](../systems-of-linear-equations-in-two-variables/) $A_0\mathbf{c}=-\mathbf{b}.$ Substituting the values from $(10)$ gives:

$$\tag{11}
\begin{align}
5x_0-2y_0 &= 8 \\[6pt]
-2x_0+8y_0 &= 4
\end{align}
$$

From the second equation of the system $(11)$ we obtain $x_0=4y_0-2.$ Substituting this expression into the first equation gives:

$$
\begin{aligned}
5(4y_0-2)-2y_0 &= 8 \\[6pt]
18y_0 &= 18 \\[6pt]
y_0 &= 1
\end{aligned}
$$

Substituting $y_0=1$ into the expression for $x_0$ gives $x_0=4\cdot 1-2=2.$ The center of the ellipse is therefore $C=(2,1).$ To see how to find the directions of the axes, we compute the eigenvalues of $A_0$ by solving the following characteristic equation:

$$\tag{12}
\begin{align}
\det(A_0-\lambda I) &= (5-\lambda)(8-\lambda)-4 \\[6pt]
&= \lambda^2-13\lambda+36 \\[6pt]
&= (\lambda-4)(\lambda-9)=0
\end{align}
$$

For $\lambda_1=4$ the components of the eigenvectors satisfy the equation $x-2y=0,$ while for $\lambda_2=9$ they satisfy $2x+y=0.$ We choose the vectors $(2,1)$ and $(-1,2),$ both of norm $\sqrt{5}.$ Normalizing these vectors and using them as the columns of a matrix gives:

$$
\begin{align}
R &= \frac{1}{\sqrt{5}}\begin{pmatrix}2&-1\\[6pt]1&2\end{pmatrix} \tag{13}
\end{align}
$$

With the new origin at $C$ and the axes oriented along the columns of $(13),$ the change of coordinates is given by:

$$\tag{14}
\begin{align}
x &= 2+\frac{2X-Y}{\sqrt{5}} \\[6pt]
y &= 1+\frac{X+2Y}{\sqrt{5}}
\end{align}
$$

The constant term in the new coordinate system is the value of the polynomial in $(9)$ at the center, namely $k=f(2,1)=-36.$ Substituting $K=-k=36$ and the eigenvalues from $(12)$ into $(8)$ gives:

$$\tag{15}
\begin{align}
4X^2+9Y^2 &= 36 \\[6pt]
\frac{X^2}{9}+\frac{Y^2}{4} &= 1
\end{align}
$$

Finally, $(15)$ gives the semiaxis lengths $a=3$ and $b=2.$ In $(14)$ we set first $Y=0$ and then $X=0,$ obtaining the equations of the major and minor axes, respectively, in the original coordinate system:

$$
\begin{align}
x-2y &= 0 \\[6pt]
2x+y-5 &= 0
\end{align}
$$

Since half the distance between the foci is $c=\sqrt{a^2-b^2}=\sqrt{5},$ the coordinates of the foci in the new coordinate system are $(\pm\sqrt{5},0)$ so from $(14)$ we obtain:

$$
\begin{align}
F_1 &= (4,2) \\[6pt]
F_2 &= (0,0)
\end{align}
$$

## Translation of the axes for a parabola

We now consider how to find the new origin for a parabola, for which $(6)$ contains only one quadratic term. Indeed, since $\det A_0=\lambda_1\lambda_2=0$ and $A_0$ is not the zero matrix, exactly one eigenvalue is zero. We choose an eigenvector $\mathbf{u}_2$ corresponding to the zero eigenvalue as the unit vector along the $y'$-axis. Recall that the trace of $A_0$ is the sum of the entries on the main diagonal of the matrix, $\mathrm{tr}(A_0)=a_{11}+a_{22},$ and equals the sum of the eigenvalues. Since $\lambda_2=0,$ we have:

$$\lambda_1=\lambda=\mathrm{tr}(A_0)$$

Setting $\lambda_1=\lambda$ and $\lambda_2=0$ in $(6)$ and computing the determinant of the full matrix in the rotated coordinate system, we obtain:

$$\tag{16}
\begin{align}
\lambda x'^2+2dx'+2ey'+a_{33} &= 0 \\[6pt]
\det A &= \begin{vmatrix}
\lambda & 0 & d \\[6pt]
0 & 0 & e \\[6pt]
d & e & a_{33}
\end{vmatrix} = -\lambda e^2
\end{align}
$$

Since $\det A\neq0,$ it follows from $(16)$ that $e\neq0.$ We can therefore complete the square in $x'$ and absorb the constant term by shifting the origin along the $y'$-axis. Combining the two shifts gives the translation that moves the origin to the vertex of the parabola:

$$\tag{17}
\begin{align}
X &= x'+\frac{d}{\lambda} \\[6pt]
Y &= y'+\frac{a_{33}-d^2/\lambda}{2e}
\end{align}
$$

In the coordinates defined by $(17)$ the equation becomes:

$$\lambda X^2+2eY=0\tag{18}$$

If $-2e/\lambda\lt0,$ we reverse the directions of both axes so that the parabola opens in the positive $Y$ direction. Comparing $(18)$ with the canonical form of a parabola and using $e^2=-\det A/\lambda$ from $(16),$ we obtain the distance $p$ from the vertex to the focus:

$$
\begin{align}
X^2 &= 4pY \\[6pt]
p &= \frac{\lvert e\rvert}{2\lvert\lambda\rvert} \\[6pt]
  &= \frac{1}{2}\sqrt{-\frac{\det A}{\mathrm{tr}(A_0)^3}}
\end{align}
$$

Thus the axis of the parabola passes through the vertex and is parallel to the eigenvector $\mathbf{u}_2$ corresponding to the zero eigenvalue.

- - -

We now find the vertex, axis, and focus of the parabola with equation:

$$
\begin{align}
x^2+2xy+y^2+2x-14y+17 &= 0 \tag{19}
\end{align}
$$

All the entries of $A_0$ are equal to $1.$ The vectors $(1,1)$ and $(-1,1)$ are therefore eigenvectors corresponding, respectively, to the eigenvalues $2$ and $0.$ Projecting the vector $(x,y)$ onto the corresponding unit vectors gives the coordinates in the rotated coordinate system:

$$\tag{20}
\begin{align}
x' &= \frac{x+y}{\sqrt{2}} \\[6pt]
y' &= \frac{y-x}{\sqrt{2}}
\end{align}
$$

We can rewrite $(19)$ using $(20)$ and complete the square in $x'$ to obtain:

$$\tag{21}
\begin{align}
2x'^2-6\sqrt{2}x'-8\sqrt{2}y'+17 &= 0 \\[6pt]
\left(x'-\frac{3}{\sqrt{2}}\right)^2 &= 4\sqrt{2}\left(y'-\frac{1}{\sqrt{2}}\right)
\end{align}
$$

To move the origin to the vertex, we take the expressions in parentheses in $(21)$ as the new coordinates:

$$
\begin{align}
X &= x'-\frac{3}{\sqrt{2}} \\[6pt]
Y &= y'-\frac{1}{\sqrt{2}}
\end{align}
$$

This gives the canonical form $X^2=4\sqrt{2}Y.$ By $(20)$ the axis $X=0$ has equation $x+y=3.$ Setting $Y=0$ as well gives $y-x=1,$ so $V=(1,2).$ Since $4p=4\sqrt{2},$ the focus lies a distance $\sqrt{2}$ from the vertex in the positive direction of the $Y$-axis:

$$
\begin{align}
F &= (1,2)+\sqrt{2}\frac{(-1,1)}{\sqrt{2}} \\[6pt]
  &= (0,3)
\end{align}
$$
