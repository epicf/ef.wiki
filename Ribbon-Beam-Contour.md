In this example we consider an evolution of a beam with rectangular cross section propagating in free space.
Such beams are sometimes called ribbon beams. 

![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/Beam_3d.png?raw=true)

Suppose the beam propagates along the z-axis and it's x-y-plane cross section is rectangular.  
Besides, it's "height" (dimension along the y-axis) is much greater than it's "width" (dimension along the x-axis).

Suppose that the beam propagates in free space; it widens due to particle-particle repulsion.

Under certain approximations it is possible to obtain a trajectory of the electron on the edge of the beam.
First of all, for sufficiently "high" beam it is possible to assume that `E_y = 0` for an electron in the middle of the beam. If the beam has been propagating long enough time, the away from it's front and the source it is possible to approximate `E_z = 0`. Another assumption is that charge density `rho` is constant along the beam width (though it changes along the beam length). 

Under such approximations it is possible to derive an equation for an electron on the X-edge of the beam:

![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/CodeCogsEqn.gif?raw=true) , 

where ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/X(0).gif?raw=true) is half thickness of beam in X direction, ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/gamma_0.gif?raw=true) is beam convergence angle; 

![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/p_const.gif?raw=true), where I is linear current density of beam, U is accelerating voltage, which determines initial velocity of the particles, ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/eta.gif?raw=true) is charge/mass ratio , ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/eps.gif?raw=true) is vacuum permittivity 

![](https://raw.githubusercontent.com/epicf/ef/dev/doc/figs/ribbon_beam_contour/countour_beam.png)