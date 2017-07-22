In this example we consider an evolution of a beam with rectangular cross section propagating in free space.
Such beams are sometimes called ribbon beams. 

![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/Beam_3d.png?raw=true)

Suppose there is a beam with rectangular cross section in the x-y plane, propagating along the z-axis.
It's "height" (dimension along the y-axis) is much greater than it's "width" (dimension along the x-axis).

Due to particle-particle interaction, the beam widens as it propagates forward. 
If we consider an electron located on the x-axis edge of the beam, under 
certain approximations it is possible to obtain it's law of motion and the trajectory.
For example, in the x-z plane it's trajectory is given by the following expression:

![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/CodeCogsEqn.gif?raw=true)  
![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/p_const.gif?raw=true)

where ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/X(0).gif?raw=true) is half thickness of beam in X direction, ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/gamma_0.gif?raw=true) is beam convergence angle; I is linear current density of beam, U is accelerating voltage, which determines initial velocity of the particles, ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/eta.gif?raw=true) is charge/mass ratio , ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/eps.gif?raw=true) is vacuum permittivity 

While the full derivation can be found in the supplementary notebook[link], it is useful to state the employed approximations. First, for sufficiently "high" beam (large size along the y-axis) it is possible to assume that `E_y = 0` for an electron in the middle of the beam. Second, if the beam has been propagating long enough time, so that it has acquired sufficient length, it is possible to approximate `E_z = 0` at the points away from the front and the origin of the beam. Another assumption is that the charge density `rho` varies along the beam length (z-axis direction), but for a fixed z remains constant along the beam width (x-axis direction). 


![](https://raw.githubusercontent.com/epicf/ef/dev/doc/figs/ribbon_beam_contour/countour_beam.png)