---
title: Parallel and Perpendicular Lines
source: https://algebrica.org/parallel-and-perpendicular-lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - line-equation
  - parallel-lines
  - perpendicular-lines
  - slope
---
## Definition

Two distinct [lines](../lines/) $r$ and $s$ in the plane are parallel if they have no points in common, whereas if they [intersect](../intersection-of-two-lines/) at a right angle, they are perpendicular.

![IMG. 1](svg/lines-3.svg)

Suppose that neither line is vertical, as in the figure above. Two distinct lines $r$ and $s$ are parallel if and only if they have the same [angle of inclination](../angles-and-angular-measure/). Since the [slope](../lines/) of a non-vertical line is the [tangent](../tangent-and-cotangent/) of its angle of inclination, this condition is equivalent to the two lines having equal slopes:

$$m_r=m_s \tag{1}$$

We now prove that two non-vertical lines are perpendicular if and only if the following condition holds:

$$m_rm_s=-1 \tag{2}$$

Let $\theta_r$ and $\theta_s$ denote their respective angles of inclination, both in the interval $[0,\pi).$ To prove the forward implication, we assume that $r$ and $s$ are perpendicular and show that $(2)$ holds. Since the lines meet at a right angle, their angles of inclination differ by $\pi/2.$ We therefore distinguish two cases:

$$ \tag{3}
\begin{align}
\theta_s \gt \theta_r &\quad\Longrightarrow\quad \theta_s=\theta_r+\frac{\pi}{2} \\[6pt]
\theta_s \lt \theta_r &\quad\Longrightarrow\quad \theta_s=\theta_r-\frac{\pi}{2}
\end{align}
$$

The angles $\theta_r+\pi/2$ and $\theta_r-\pi/2$ in $(3)$ differ by $\pi$ and therefore have the same tangent. We can thus use $\theta_r+\pi/2$ to calculate $m_s$ in both cases. Since neither line is vertical and the lines are perpendicular, neither can be horizontal. It follows that $m_r\ne 0,$ so we can derive the following equality:

$$ \tag{4}
\begin{align}
m_s &= \tan\left(\theta_r+\frac{\pi}{2}\right) \\[6pt]
    &= \frac{\cos\theta_r}{-\sin\theta_r} \\[6pt]
    &= -\frac{1}{\tan\theta_r} \\[6pt]
    &= -\frac{1}{m_r}
\end{align}
$$

Multiplying both sides of $(4)$ by $m_r$ gives precisely $(2),$ as required. We now prove the converse by assuming that $(2)$ holds and showing that $r$ and $s$ are perpendicular. By $(2),$ neither slope can be zero, so dividing by $m_r$ gives $m_s=-1/m_r.$ Expressing the slopes in terms of the angles of inclination and applying the [trigonometric identity](../trigonometric-identities/) in $(4)$ in reverse, we obtain:

$$
\begin{align}
\tan\theta_s &= -\frac{1}{\tan\theta_r} \\[6pt]
             &= \tan\left(\theta_r+\frac{\pi}{2}\right)
\end{align}
$$

Recall that two angles have the same tangent if and only if they differ by an integer multiple of $\pi,$ so for some $k\in\mathbb{Z}$ we have:

$$
\begin{align}
\theta_s &= \theta_r+\frac{\pi}{2}+k\pi \\[6pt]
\theta_s-\theta_r &= \frac{\pi}{2}+k\pi
\end{align}
$$

Since $\theta_r$ and $\theta_s$ lie in $[0,\pi),$ their difference satisfies the following inequality:

$$-\pi\lt\theta_s-\theta_r\lt\pi \tag{5}$$

The only values of $k$ consistent with $(5)$ are:

$$
\begin{align}
k=0 &\quad\Longrightarrow\quad \theta_s-\theta_r=\frac{\pi}{2} \\[6pt]
k=-1 &\quad\Longrightarrow\quad \theta_s-\theta_r=-\frac{\pi}{2}
\end{align}
$$

In both cases $|\theta_s-\theta_r|=\pi/2,$ so $r$ and $s$ are perpendicular, as required.

- - -

The conditions for parallelism and perpendicularity we have just derived do not apply to vertical lines, whose slope is undefined. To obtain conditions that also cover this case, we start with the equations of $r$ and $s$ in [implicit form](../lines/):

$$ \tag{6}
\begin{align}
r &: ax+by+c=0 \\[6pt]
s &: a'x+b'y+c'=0
\end{align}
$$

Suppose that the pairs $(a,b)$ and $(a',b')$ are both different from $(0,0).$ If $b$ and $b'$ are both non-zero, the equations in $(6)$ give the respective slopes:

$$
\begin{align}
m_r &= -\frac{a}{b} \\[6pt]
m_s &= -\frac{a'}{b'}
\end{align}
$$

Substituting these expressions into $(1)$ and clearing the denominators gives the condition for the two lines to have the same direction:

$$ab'-a'b=0 \tag{7}$$

To interpret $(7),$ we arrange the coefficients of $x$ and $y$ in the equations of $r$ and $s$ in a [matrix](../matrices/) and calculate its [determinant](../determinant-of-a-square-matrix/):

$$
\det\begin{pmatrix}
a & b \\
a' & b'
\end{pmatrix}
=ab'-a'b
$$

The determinant of this $2\times 2$ matrix is zero if and only if its two rows are proportional, which means that there is a [real number](../real-numbers/) $k\ne 0$ such that $a'=ka$ and $b'=kb,$ in which case the two lines have the same direction. If $c'=kc$ as well, multiplying both sides of the equation of $r$ by $k$ gives the equation of $s$ and the lines coincide, while in all other cases the lines are distinct and parallel. If, for example, $r$ is vertical, then $b=0$ and $a\ne 0,$ so $(7)$ reduces to $ab'=0,$ which is equivalent to $b'=0.$ In this case, therefore, $(7)$ holds if and only if $s$ is also vertical. Substituting the same slopes into $(2)$ and clearing the denominators gives the following condition for perpendicularity:

$$aa'+bb'=0 \tag{8}$$

We now check that $(8)$ also gives the condition for perpendicularity when one of the lines is vertical. If, for example, $r$ is vertical, then $b=0$ and $(8)$ reduces to $aa'=0.$ Since $a\ne 0,$ this equality is equivalent to $a'=0,$ so the equation of $s$ takes the form $b'y+c'=0,$ with $b'\ne 0,$ and describes a horizontal line perpendicular to $r.$

## Families of lines

Given the line $r$ with equation $ax+by+c=0,$ we wish to write down the equations of all lines parallel to $r$ and all lines perpendicular to $r.$

By $(7),$ if $s$ has the same direction as $r,$ the coefficients of $x$ and $y$ in its equation are proportional to those in the equation of $r.$ Hence there is a real number $k\ne 0$ such that $a'=ka$ and $b'=kb.$ Dividing the equation of $s$ by $k$ and setting $\lambda=c'/k,$ we obtain:

$$\tag{9}
\begin{align}
r &: ax+by+c=0 \\[6pt]
s_\lambda &: ax+by+\lambda=0
\end{align}
$$

If $\lambda=c,$ the two lines coincide. If instead $\lambda\ne c,$ the two lines have no points in common, since subtracting one equation in $(9)$ from the other at a common point would give $c-\lambda=0.$ To describe all lines parallel to and distinct from $r,$ we therefore let the constant term $\lambda$ range over $\mathbb{R}$ excluding the value $c.$

To obtain a line perpendicular to $r,$ we interchange the coefficients of $x$ and $y$ and change the sign of one of them. The pair $(b,-a)$ satisfies $(8)$ since $ab+b(-a)=0.$ Moreover, we can write $(8)$ in the form $ba'-(-a)b'=0.$ By $(7),$ the pair $(a',b')$ is therefore proportional to $(b,-a).$ Again dividing by the constant of proportionality, we obtain the equation of all lines perpendicular to $r$:

$$t_\lambda : bx-ay+\lambda=0 \qquad \lambda\in\mathbb{R} \tag{10}$$

## Parallel and perpendicular lines through a point

The figure above suggests that we can draw infinitely many lines parallel to a given line and infinitely many lines perpendicular to it. Consider, for example, the x-axis, to which all other horizontal lines are parallel and all vertical lines are perpendicular. The set of all lines in the plane with the same direction is called an [improper pencil of lines](../lines/). In our example, the horizontal lines, including the x-axis, form one improper pencil and the vertical lines form another. If we fix a point $P(x_P,y_P),$ exactly one horizontal line, with equation $y=y_P,$ and exactly one vertical line, with equation $x=x_P,$ pass through $P.$ Now consider an arbitrary line $r$ and observe that the lines $s_\lambda$ in $(9)$ form the pencil of lines with the same direction as $r,$ while the lines $t_\lambda$ in $(10)$ form the pencil of lines perpendicular to $r.$ To determine which line in each pencil passes through $P,$ we substitute the coordinates of the point into the respective equations and solve for $\lambda:$

$$
\begin{align}
ax_P+by_P+\lambda=0 &\quad\Longrightarrow\quad \lambda=-ax_P-by_P \\[6pt]
bx_P-ay_P+\lambda=0 &\quad\Longrightarrow\quad \lambda=-bx_P+ay_P
\end{align}
$$

In each pencil, the requirement that the line pass through $P$ determines a unique value of $\lambda$ and hence a unique line. Substituting these values into $(9)$ and $(10),$ we obtain:

$$ \tag{11}
\begin{align}
a(x-x_P)+b(y-y_P) &= 0 \\[6pt]
b(x-x_P)-a(y-y_P) &= 0
\end{align}
$$

If $P$ lies on $r,$ we have:

$$\lambda=-ax_P-by_P=c$$

The first equation in $(11)$ therefore describes $r$ itself. No line through $P$ is both parallel to and distinct from $r.$

When $r$ is vertical, $b=0$ and the equations in $(11)$ reduce to $x=x_P$ and $y=y_P,$ respectively, whereas when $r$ is horizontal, $a=0$ and we obtain $y=y_P$ and $x=x_P$ instead. If $a$ and $b$ are both non-zero, we can also use the slope $m_r$ to derive the equations of the lines through $P$ parallel and perpendicular to $r.$ By $(1)$ the parallel line has slope $m_r,$ whereas by $(4)$ the perpendicular line has slope $-1/m_r.$ Writing the two equations in [point-slope form](../lines/), we obtain:

$$ \tag{12}
\begin{align}
y-y_P &= m_r(x-x_P) \\[6pt]
y-y_P &= -\frac{1}{m_r}(x-x_P)
\end{align}
$$

As an example, we shall find the equations of the lines through $P(4,-1)$ parallel and perpendicular to $r,$ given that $r$ has equation:

$$2x+3y-6=0 \tag{13}$$

We can use the equations in $(12)$ or work directly with the coefficients in $(13).$ We choose the latter approach. By $(9),$ the lines with the same direction as $r$ have equation:

$$2x+3y+\lambda=0 \tag{14}$$

By $(10),$ the lines perpendicular to $r$ have equation:

$$3x-2y+\lambda=0 \tag{15}$$

Requiring the lines in $(14)$ and $(15)$ to pass through $P$ gives, respectively:

$$
\begin{align}
2\cdot 4+3(-1)+\lambda &= 0 \\[6pt]
3\cdot 4-2(-1)+\lambda &= 0
\end{align}
$$

The first equation gives $\lambda=-5$ and the second gives $\lambda=-14.$ The line through $P$ parallel to $r$ therefore has equation:

$$2x+3y-5=0$$

The line through $P$ perpendicular to $r$ has equation:

$$3x-2y-14=0$$
