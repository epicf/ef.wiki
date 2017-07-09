In this example, dynamics of a ribbon beam in uniform magnetic field is analyzed and 
analytical prediction for it's envelope is compared with numerical simulations.

_[intro figure]_

In uniform magnetic field 

For config parameters ...

The beam envelope behavior for several values of the magnetic field can be seen on the following figures... 

_[figures]_

**Derivation of the trajectory equation**

(see also [jupyter notebook](https://github.com/epicf/ef/blob/ribbon_beam_in_uniform_mgn_field/examples/ribbon_beam_in_magnetic_field_contour/Ribbon%20Beam%20Contour%20in%20Uniform%20Magnetic%20Field.ipynb) )

Equations of motion:

![](http://mathurl.com/y9bz5cbt.png)
<!---
\begin{gather*}
  m \frac{d^2 \vec{r} }{dt^2} = 
  q \vec{E} + \frac{q}{c} [ \vec{v} \vec{B} ] 
\end{gather*}
-->

For `\vec{B} = B_z = B` and `E_y = 0, E_z = 0`:

![](http://mathurl.com/ycszpjpx.png)
<!---
\begin{gather*}
  \begin{split}
  & x'' = \frac{q}{m} E_x + \frac{q B}{mc} y'
  \\
  & y'' = -\frac{q B}{mc} x'
  \\
  & z'' = 0
  \end{split}
\end{gather*}
-->

Motion is uniform along the `z` axis:

![](http://mathurl.com/yado6ymj.png)
<!---
\begin{gather*}
  z = v t 
\end{gather*}
-->

Integrating the second equation under assumptions `y'(0) = 0` and `x(0) = x_0`:

![](http://mathurl.com/y8sg5q84.png)
<!---
\begin{gather*}
  y' = -\frac{q B}{mc} ( x - x_0 )
\end{gather*}
-->

Substituting `y'` into the first equation:

![](http://mathurl.com/y72qqjmp.png)
<!---
\begin{gather*}
  x'' = \frac{q}{m} E_x - \left( \frac{q B}{m c} \right)^2 ( x - x_0 )
\end{gather*}
-->

Using `E_x = 4 \pi \dfrac{I_0}{2v}` from the example on ribbon beam in free space:

![](http://mathurl.com/y9svhaww.png)
<!---
\begin{gather*}
  x'' = \frac{ 2 \pi q I_0}{m v} - \left( \frac{q B}{m c} \right)^2 ( x - x_0 )
\end{gather*}
-->

Changing variable from `t` to `z` with `x'' = v^2 \dfrac{d^2x}{dz^2}`:

![](http://mathurl.com/y978wtjn.png)
<!---
\begin{gather*}
  \frac{d^2x}{dz^2} = \frac{ 2 \pi q I_0}{m v^3} 
  - \left( \frac{q B}{m v c} \right)^2 ( x - x_0 )
\end{gather*}
-->

Equation has a form

![](http://mathurl.com/yd74vsgs.png)
<!---
\begin{gather*}
  x'' + a x + b = 0
  \\
  a = \left( \frac{q B}{m v c} \right)^2
  \quad \quad 
  b = -x_0 \left( \frac{q B}{m v c} \right)^2 - \frac{ 2 \pi q I_0}{m v^3}  
\end{gather*}
-->

with [general solution](https://www.wolframalpha.com/input/?i=x%27%27+%2B+a*x+%2B+b+%3D+0)

![](http://mathurl.com/yaqqt9n4.png)
<!---
\begin{gather*}
  x = -\frac{b}{a} + c_1 \cos( \sqrt{a} z ) + c_2 \sin( \sqrt{a} z )
\end{gather*}
-->

From initial conditions:

![](http://mathurl.com/ybkg35eq.png)
<!---
\begin{gather*}
  x(z=0) = x_0   \quad \Rightarrow \quad c_1 = x_0 + \frac{b}{a}
  \\
  \frac{dx}{dz} (z=0) = 0 \quad  \Rightarrow \quad  c_2 = 0
\end{gather*}
-->

With

![](http://mathurl.com/y8dxb3gc.png)
<!---
\begin{gather*}
  \frac{b}{a} = -x_0 - c, \quad c = \frac{ 2 \pi I_0 m c^2}{q v B^2}
  \\
  \sqrt{a} = \frac{\omega_g}{v}, \quad \omega_g = \frac{q B}{m c}
\end{gather*}
-->

where `\omega_g` is the [gyrofrequency](https://en.wikipedia.org/wiki/Gyroradius#Variants), solution can be written as:

![](http://mathurl.com/ybtdhgct.png)
<!---
\begin{gather*}
  x = x_0 + c - c \cos( \omega_g \frac{z}{v} )
  \\
  \omega_g = \frac{q B}{m c}
  \quad \quad 
  c = \frac{ 2 \pi I_0 m c^2}{q v B^2}
\end{gather*}
-->

### References:
[Alyamovsky], paragraph 3.1; for trajectory equations: p. 50.