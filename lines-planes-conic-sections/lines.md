---
title: Lines
source: https://algebrica.org/lines/
license: CC BY-NC 4.0
tags:
  - analytic-geometry
  - cartesian-plane
  - collinear-points
  - line-equation
  - pencil-of-lines
  - slope
---
## Definition

A line is a set of points that extends indefinitely and has neither thickness nor endpoints. In general, a line in the [Cartesian plane](../the-cartesian-coordinate-plane/) is the [solution set](../equations/) of a [first-degree equation](../linear-equations/) in the variables $x$ and $y,$ whose implicit form, also called the general form, is given by:

$$ax + by + c = 0 \tag{1}$$

Equation $(1)$ is said to be in implicit form because it has not been solved for either variable. Its coefficients are [real numbers](../real-numbers/), and at least one of $a$ and $b$ must be nonzero. The coefficients in the implicit form are not unique, since multiplying $(1)$ by a nonzero constant $\lambda$ gives:

$$\lambda ax + \lambda by + \lambda c = 0 \tag{2}$$

Equation $(2)$ has the same solutions as $(1)$ and therefore describes the same line. The line passes through the origin if and only if $c=0,$ since for $x=y=0$ the left-hand side of $(1)$ reduces to $c.$ If $b\ne 0,$ we can solve $(1)$ for $y$ to obtain the explicit form of the equation of the line:

$$y = -\frac{a}{b}x-\frac{c}{b} \tag{3}$$

We now set:

$$ \tag{4}
\begin{align}
m = -\frac{a}{b} \quad \quad
q &= -\frac{c}{b}
\end{align}
$$

With the substitutions in $(4),$ we can write $(3)$ in explicit form, where $m$ is the slope and $q$ is the $y$-intercept:

$$y=mx+q \tag{5}$$

In other words, $m$ measures the change in $y$ for each unit increase in $x,$ and $q$ is the $y$-coordinate of the point $(0,q)$ where the line meets the $y$-axis. If a nonvertical line passes through the origin, $q=0$ and its equation reduces to $y=mx.$

![IMG. 1](svg/lines-6.svg)


When $b=0,$ we must have $a\ne 0,$ and the equation reduces to that of a vertical line:

$$x=-\frac{c}{a}$$

If instead $a=0,$ we obtain the equation of a horizontal line:

$$y=-\frac{c}{b}$$

In each of these cases, a point lies on the line if and only if its coordinates satisfy the equation of the line. To check, for example, whether the point $P(2,5)$ lies on the line $y=2x+1,$ we substitute $x=2$ and $y=5$ into the equation to obtain:

$$ \tag{6}
\begin{align}
5 &= 2\cdot 2+1 \\[6pt]
5 &= 5
\end{align}
$$

Since the equality in $(6)$ holds, $P$ lies on the line.

## Distance between two points

The distance between two points $P(x_P,y_P)$ and $Q(x_Q,y_Q)$ in the Cartesian plane is the length of the line segment $PQ$ joining them. To calculate this distance, consider the configuration shown in the figure:

![IMG. 2](svg/lines-5.svg)


Let $R(x_Q,y_P)$ be the point where the line through $P$ parallel to the $x$-axis meets the line through $Q$ parallel to the $y$-axis. The [right triangle](../right-triangle-trigonometry/) $PRQ$ has its right angle at $R$ and hypotenuse $PQ.$ In the figure, $x_P\lt x_Q$ and $y_P\lt y_Q,$ so the lengths of the legs are:

$$ \tag{7}
\begin{align}
|PR| &= x_Q-x_P \\[6pt] 
|RQ| &= y_Q-y_P
\end{align}
$$

In general, we take the [absolute values](../absolute-value/) of the differences to obtain the lengths of the legs and apply the [Pythagorean theorem](../pythagorean-theorem/) to obtain:

$$
\begin{align}
|PQ|^2 &= |PR|^2+|RQ|^2 \\[6pt]
       &= (x_Q-x_P)^2+(y_Q-y_P)^2
\end{align}
$$

Since distance is always nonnegative, taking the square root of both sides gives:

$$d(P,Q)=\sqrt{(x_Q-x_P)^2+(y_Q-y_P)^2}$$

If $y_P=y_Q,$ the distance reduces to $|x_Q-x_P|,$ whereas if $x_P=x_Q,$ it is $|y_Q-y_P|.$

## Slope

In $(4)$ we expressed the slope $m$ in terms of the coefficients $a$ and $b$ in the equation of the line. We now derive the same value from the coordinates of two distinct points on the line:

$$P(x_P,y_P) \quad \quad Q(x_Q,y_Q)$$

If the line is not vertical, we can write $(5)$ for each point and subtract the first equation from the second to obtain:

$$ \tag{8}
\begin{align}
y_P &= mx_P+q \\[6pt]
y_Q &= mx_Q+q \\[6pt]
y_Q-y_P &= m(x_Q-x_P)
\end{align}
$$

Since $x_Q\ne x_P,$ dividing both sides of the last equality in $(8)$ by $x_Q-x_P$ gives:

$$m=\frac{y_Q-y_P}{x_Q-x_P} \tag{9}$$

In Figure 2, the differences in $(9)$ are precisely the lengths of the legs given in $(7).$ To examine the sign of $m,$ let $\theta$ denote the [angle](../angles-and-angular-measure/) measured counterclockwise from the positive $x$-axis to the line, with $0\le\theta\lt\pi.$ Suppose that $x_P\lt x_Q.$ In Figure 2, the $y$-coordinate increases as the $x$-coordinate increases, and the angle at $P$ is $\theta,$ so we have:

$$
\begin{align}
m &= \frac{|RQ|}{|PR|}=\tan\theta
\end{align}
$$

If the $y$-coordinate decreases instead, the difference $y_Q-y_P$ is negative and the angle at $P$ measures $\pi-\theta.$ In this case, the ratio of the lengths of the legs is $-m$ and equals $\tan(\pi-\theta)=-\tan\theta.$ Thus, in both cases we have:

$$m=\tan\theta \tag{10}$$

Equation $(10)$ also holds for a horizontal line, for which $\theta=0$ and $m=0.$ For a vertical line, $\theta=\pi/2$ and the slope is undefined because the denominator in $(9)$ is zero.

For example, the line that bisects the first and third quadrants has an inclination of $\pi/4,$ so by $(10)$ its slope is $1,$ and since it passes through the origin, its equation is $y=x.$ Similarly, the line that bisects the second and fourth quadrants has an inclination of $3\pi/4,$ a slope of $-1,$ and equation $y=-x.$

As an example, let us find the inclination of the following line:

$$5x+2y=10$$ 

From $(4)$ we obtain $m=-5/2,$ so by $(10)$ we must use the [arctangent](../arctangent-and-arccotangent/) to find the angle $\theta$ whose [tangent](../tangent-and-cotangent/) is $-5/2.$ Recall that the [principal value](../arctangent-function/) of $\arctan(-5/2)$ lies between $-\pi/2$ and $0,$ and since the [tangent function](../tangent-function/) has period $\pi,$ we must add $\pi$ to this value to obtain an angle with the same tangent between $\pi/2$ and $\pi.$ The inclination of the line is therefore:

$$
\begin{align}
\theta &= \pi+\arctan\left(-\frac{5}{2}\right) \\[6pt]
       &\approx 1.951 \ \mathrm{rad} \approx 111.8^\circ
\end{align}
$$

## A line through one or two points

In $(9)$ we found the slope from the coordinates of two points on the line, but suppose now that we know the slope $m$ and only one point $P(x_P,y_P)$ and wish to find the equation of the line through that point. Replacing the coordinates of $Q$ in $(8)$ with those of an arbitrary point $X(x,y)$ on the line gives:

$$y-y_P=m(x-x_P) \tag{11}$$

Equation $(11)$ is the point-slope form of the equation of a line. If we take the point $(0,q)$ where the line meets the $y$-axis as our known point, we recover $(5).$ As an example, let us find the line through $P(2,3)$ with slope $-2.$ Substituting these values into $(11)$ and solving for $y$ gives:

$$ \tag{12}
\begin{align}
y-3 &= -2(x-2) \\[6pt]
y &= -2x+7
\end{align}
$$

From $(12)$ we see that the line intersects the $y$-axis at $(0,7).$ Suppose now that, in addition to $P(x_P,y_P),$ we know a second point $Q(x_Q,y_Q)$ on the line, distinct from $P.$ If $x_Q\ne x_P,$ we can find the slope from $(9)$ and substitute it into $(11)$ to obtain the equation of the line through the two points:

$$ \tag{13}
\begin{align}
y &= y_P+\frac{y_Q-y_P}{x_Q-x_P}(x-x_P)
\end{align}
$$

If the $y$-coordinates are also distinct, subtracting $y_P$ from both sides of $(13)$ and dividing by $y_Q-y_P$ gives the symmetric form of the equation of the line:

$$\frac{y-y_P}{y_Q-y_P}=\frac{x-x_P}{x_Q-x_P} \tag{14}$$

Clearing the denominators in $(14)$ gives an equation that also holds for lines parallel to the coordinate axes:

$$(y-y_P)(x_Q-x_P)=(y_Q-y_P)(x-x_P) \tag{15}$$

When $x_Q=x_P,$ the left-hand side of $(15)$ vanishes and, since the two points are distinct, $y_Q-y_P\ne 0.$ Hence $x=x_P,$ which is the equation of the vertical line. Similarly, if $y_Q=y_P,$ we obtain the horizontal line $y=y_P.$ As an example, let us find the line through $P(1,2)$ and $Q(3,6)$ by substituting the coordinates of the two points into $(13):$

$$ \tag{16}
\begin{align}
y &= 2+\frac{6-2}{3-1}(x-1) \\[6pt]
  &= 2+2(x-1) \\[6pt]
  &= 2x
\end{align}
$$

From $(16)$ we see that the line passes through the origin and has slope $2.$ We can also use $(15)$ to determine whether three distinct points $A,$ $B$ and $C$ are collinear. It suffices to check whether the coordinates of $C$ satisfy the following equation of the line through $A$ and $B$:

$$(y_C-y_A)(x_B-x_A)=(y_B-y_A)(x_C-x_A) \tag{17}$$

When $x_B\ne x_A$ and $x_C\ne x_A,$ dividing both sides of $(17)$ by $(x_B-x_A)(x_C-x_A)$ gives the equality of slopes $m_{AB}=m_{AC}.$ We can also express $(17)$ in terms of the [determinant](../determinant/) of the following [matrix](../matrices/):

$$
\det\begin{pmatrix}
x_A & y_A & 1 \\[6pt]
x_B & y_B & 1 \\[6pt]
x_C & y_C & 1
\end{pmatrix}=0 \tag{18}
$$

To verify that $(17)$ and $(18)$ are equivalent, we subtract the first row from the second and third rows. This leaves the value of the determinant unchanged. Expanding along the third column gives:

$$
\begin{align}
\begin{vmatrix}
x_A & y_A & 1 \\[6pt]
x_B-x_A & y_B-y_A & 0 \\[6pt]
x_C-x_A & y_C-y_A & 0
\end{vmatrix}
&= \begin{vmatrix}
x_B-x_A & y_B-y_A \\[6pt]
x_C-x_A & y_C-y_A
\end{vmatrix} \\[6pt]
&= (x_B-x_A)(y_C-y_A) \\[6pt]
&\quad -(y_B-y_A)(x_C-x_A)
\end{align}
$$

The determinant therefore vanishes if and only if the two products in $(17)$ are equal.

As an example, let us verify that the following points lie on the same line:

$$
\begin{align}
A&(-2,-3) \\[6pt]
B&(1,3) \\[6pt]
C&(3,7)
\end{align}
$$

Applying $(13)$ to the first two points gives:

$$ \tag{19}
\begin{align}
y &= -3+\frac{3-(-3)}{1-(-2)}(x+2) \\[6pt]
  &= -3+2(x+2) \\[12pt]
  &= 2x+1
\end{align}
$$

For $x=3,$ equation $(19)$ gives $y=7,$ so $C$ also lies on the line. We obtain the same result by expanding the determinant in $(18)$ along the first row and verifying that it is zero:

$$
\begin{align}
\det\begin{pmatrix}
-2 & -3 & 1 \\[6pt]
1 & 3 & 1 \\[6pt]
3 & 7 & 1
\end{pmatrix}
&= -2(3-7)+3(1-3)+(7-9) = 0
\end{align}
$$

## Intercept form

Suppose the two points that determine the line are its intersections with the coordinate axes, $P(p,0)$ and $Q(0,q),$ with $p\ne 0$ and $q\ne 0.$ The coordinates $p$ and $q$ are the intercepts of the line, called the $x$-intercept and the $y$-intercept, respectively.

![IMG. 3](svg/lines-7.svg)

To find $p,$ we set $y=0$ in the equation of the line, whereas to find $q,$ we set $x=0.$ Substituting the coordinates of $P$ and $Q$ into $(13)$ gives:

$$ \tag{20}
\begin{align}
y &= \frac{q-0}{0-p}(x-p) \\[6pt]
  &= -\frac{q}{p}x+q
\end{align}
$$

Dividing both sides of $(20)$ by $q$ and moving the term in $x$ to the left-hand side gives the intercept form of the equation of the line:

$$\frac{x}{p}+\frac{y}{q}=1 \tag{21}$$

Equation $(21)$ requires both intercepts to exist and to be nonzero. This excludes lines through the origin and lines parallel to either coordinate axis. As an example, let us find the equation of the line that meets the axes at $P(3,0)$ and $Q(0,5).$ Setting $p=3$ and $q=5$ in $(21)$ gives:

$$
\begin{align}
\frac{x}{3}+\frac{y}{5} &= 1 \\[6pt]
5x+3y-15 &= 0
\end{align}
$$

## Pencils of lines

In $(11)$ we determined a line by specifying a point $P(x_P,y_P)$ and the slope $m.$ We now examine the families of lines we obtain by fixing only a point or only a direction.

A pencil of lines is called a proper pencil if it consists of all the lines through a fixed point $P,$ called the center of the pencil. As $m$ ranges over $\mathbb{R},$ equation $(11)$ describes every line in the pencil except the vertical line $x=x_P.$ To include this line as well, we write the equation of the pencil in implicit form:

$$a(x-x_P)+b(y-y_P)=0 \tag{22}$$

In $(22)$ the point $P$ is fixed, while $a$ and $b$ range over the real numbers but cannot both be zero. If $b\ne 0,$ we recover $(11)$ with $m=-a/b.$ If instead $b=0,$ we are left with $a(x-x_P)=0$ and, since $a\ne 0,$ we obtain $x=x_P.$

A pencil of lines is called an improper pencil if it consists of all the lines with a given direction. If the lines in the pencil are not vertical, we can describe them by fixing $m$ in $(5)$ and letting the $y$-intercept $q$ vary. In implicit form, we fix the real coefficients $a$ and $b,$ which cannot both be zero, and let the constant term vary:

$$ax+by+k=0 \qquad k\in\mathbb{R} \tag{23}$$

If $b\ne 0,$ the lines in $(23)$ all have the same slope $m=-a/b$ and their $y$-intercepts are given by $q=-k/b.$ If $b=0,$ we obtain all the vertical lines $x=-k/a.$ Exactly one line of the improper pencil passes through each point $P(x_P,y_P),$ since substituting its coordinates into $(23)$ gives a unique value of $k,$ namely $k=-ax_P-by_P.$
