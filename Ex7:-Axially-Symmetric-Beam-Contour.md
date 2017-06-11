In this example, an equation for a contour of an axially symmetric
beam propagating in free space is checked. 

[insert some figure; Paraview or Freecad screenshot]

Suppose there is an axially symmetric charged particles beam propagating
in free space.
Under paraxial approximation, trajectory of a particle on the edge 
of the beam is given by the following expressions:

![](http://mathurl.com/y7dt7wdq.png)
<!---
\begin{gather*}
  r = r(0) e^{u^2}
  \\
  z = 
  2 \left( \dfrac{m v^3}{4 q I} \right)^{1/2}
  r(0)
  \int_{0}^{u} e^{u^2} du
\end{gather*}
-->

where `u` is a parameter, `v` is a speed of the particles along the `z` axis,
`r(0)` is an initial radius and `I` is a full current of the beam.
Derivation of these relations can be found below. 

The beam will become `e = 2.71` times larger than the initial at `u = 1`.
For this value of the parameter, the integral in the `z` equation 
[approximately equals to](https://www.wolframalpha.com/input/?i=integrate%28+e^u^2,+u,+0,+1+%29) `1.46`. 
Since the speed in the `z`-direction is assumed constant, it is possible to estimate the time needed for  
particles to pass this distance as

![](http://mathurl.com/yaaqzzhs.png)
<!---
\begin{gather*}
  t \approx 
  1.5 \left( \dfrac{m v}{q I} \right)^{1/2}
  r(0)
\end{gather*}
-->

To model it, the following config is prepared ...

### Trajectory equations

In cylindrical coordinates components of the acceleration vector are given by

![](http://mathurl.com/y94nwkjk.png)
<!---
\begin{gather*}
  a_{r} = \ddot{ r } - r \dot{ \theta }^2 ,
  \quad
  a_{\theta} = \frac{1}{r} \frac{d}{dt}( r^2 \dot{\theta} ) ,
  \quad 
  a_z = \ddot{z}
\end{gather*}
-->

In paraxial approximation, for a beam of charged particles 
in free space `\dot{\theta} = 0` due to cylindrical symmetry. 
Besides, `E_z = 0` and `v_z \equiv v = const`. 
Therefore, equations of motion can be written as

![](http://mathurl.com/y79y4t2b.png)
<!---
\begin{gather*}  
  \begin{split}
    & \dfrac{d z}{dt} = v = const
    \\
    & \dfrac{d^2r}{dt^2} = \dfrac{q}{m} E_r          
  \end{split}
\end{gather*}
-->

Radial electric field can be found from Gauss theorem:

![](http://mathurl.com/y7n53pma.png)
<!---
\begin{gather*}
  2 \pi r \cdot dl \cdot E(r) = 4 \pi \rho_0 \cdot \pi r^2 \cdot dl 
  \quad \Rightarrow \quad 
  \begin{cases} 
    E(r) = 2 \rho_0 \pi r, & r \le r_{max} 
    \\ 
    E(r) = \dfrac{ 2 \rho_0 \pi r_{max}^2}{r}, & r > r_{max} 
  \end{cases}      
\end{gather*}
-->
where charge density `rho_0(r)` is approximated by a constant `rho_0`.

Rewriting this expression in terms of electric current:

![](http://mathurl.com/y9crpvpu.png)
<!---
\begin{gather*}
  j = \rho_0 v, \quad I = j \pi r^2 
  \quad \Rightarrow \quad
  E(r) = \frac{2 I}{v r}
\end{gather*}
-->
Passing from time derivative to derivative over `z`

![](http://mathurl.com/ycxav3fo.png)
<!---
\begin{gather*}
  \dfrac{d^2r}{dt^2} = v^2 \dfrac{d^2r}{dz^2},
\end{gather*}
-->
it is possible to derive a trajectory equation from the equations of motion

![](http://mathurl.com/y77h2mx8.png)
<!---
\begin{gather*}
  \dfrac{d^2r}{dz^2} = \dfrac{q}{m} \frac{2 I}{v^3 r}.
\end{gather*}
-->

Employing some arithmetical tricks, it is possible to integrate it:

![](http://mathurl.com/ydgnytb2.png)
<!---
\begin{gather*}
  \frac{d}{dz} r'^2 = 2 r' r'' 
  \quad \Rightarrow \quad 
  \frac{d}{dz} r'^2 = \dfrac{4 q I}{m v^3} \frac{r'}{r} 
\end{gather*}

\begin{gather*}
  r'^2 - r'^2(0) = \dfrac{4 q I}{m v^3} ( \ln r - \ln r(0) )
\end{gather*}

\begin{gather*}
  \frac{dr}{ 
    \left( 
      \dfrac{4 q I}{m v^3}
      ( \ln r - \ln r(0) + \dfrac{m v^3}{4 q I}r'^2(0) ) 
    \right)^{1/2}
  } = dz
\end{gather*}

\begin{gather*}
  z = 
  \int_{r(0)}^{r}
  \frac{dr}{ 
    \left( 
      \dfrac{4 q I}{m v^3}
      ( \ln r - \ln r(0) + \dfrac{m v^3}{4 q I}r'^2(0) ) 
    \right)^{1/2}
  }
\end{gather*}
-->
For `r'(0) = 0`:

![](http://mathurl.com/yb5wkpoa.png)
<!---
\begin{gather*}
  t = r / r(0)
  \\
  z = 
  \left( \dfrac{m v^3}{4 q I} \right)^{1/2}
  r(0)
  \int_{1}^{t}
  \frac{dt}{ \left( \ln t \right)^{1/2}  }
\end{gather*}
-->
Substituting `t = e^{u^2}`:

![](http://mathurl.com/y7dt7wdq.png)
<!---
\begin{gather*}
  r = r(0) e^{u^2}
  \\
  z = 
  2 \left( \dfrac{m v^3}{4 q I} \right)^{1/2}
  r(0)
  \int_{0}^{u} e^{u^2} du
\end{gather*}
-->

### References:
[Alyamovsky], paragraph 2.2;  for trajectory equation: p. 40, eq. 2.34. 