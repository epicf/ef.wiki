In this example, dynamics of a ribbon beam in uniform magnetic field is analyzed and 
analytical prediction for it's envelope is compared with numerical simulations.

_todo: intro figure_

In the case of ribbon beam propagating along the uniform magnetic field, trajectory of the electron on the edge of the beam is given by the following equation (in SI units):

![](http://mathurl.com/ycyf42f6.png)
<!---
x(t) = x_0 + \frac{I_0 m}{2 \epsilon_0 q v B^2} 
\left( 1 - \cos( \omega_g t ) \right),
\qquad
z(t) = v t, 
\qquad 
\omega_g = \frac{q B}{m}.
-->

The meaning of the parameters is the same as in [Ribbon Beam Contour example](https://github.com/epicf/ef/wiki/Ribbon-Beam-Contour): `I_0` is linear current density of the beam along the y-axis (i.e. full beam current `I` 
divided by beam "height"), `\epsilon_0` is vacuum permittivity, `v` is speed along the z-axis, `x_0` and `z_0` specify it's initial position, `B = B_z` is magnetic field amplitude, and `omega_g` is gyration frequency.
Derivation of this equation can be found in supplementary
[jupyter notebook](https://github.com/epicf/ef/blob/ribbon_beam_in_uniform_mgn_field/examples/ribbon_beam_in_magnetic_field_contour/Ribbon%20Beam%20Contour%20in%20Uniform%20Magnetic%20Field.ipynb).

Numerical results can be compared with analytical predictions using the same procedure as in the field-free case.

Simulation parameters are following: total simulation time is `5 [ns]`, time step is `5 * 10^{-12} [s]`. Beam current is `0.008 [A]`, particles’ speed corresponds to `1 [keV]` energy. `500` new macroparticles are added each time step. Magnetic field is `B = 0.02 [T]`.

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_in_magnetic_field_contour/mgn_field_ribbon_contour.png" width="500"/>
</p>


_todo: insert several figures for different values of magnetic field._ 
_The beam envelope behavior for several values of the magnetic field can be seen on the following figures..._ 


**References:**  
[Alyamovsky], paragraph 3.1; for trajectory equations: p. 50.