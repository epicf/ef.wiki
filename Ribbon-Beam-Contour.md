In this example we consider an evolution of a beam with rectangular cross section propagating in free space.
Such beams are sometimes called ribbon beams. 

<p align="center">
<!-- <img src="https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/Beam_3d.png" width="500"/> -->
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/Beam_3d_paraview.png" width="500"/>
</p>

```bash
# To run the example:
cd your-ef-dir; cd examples/ribbon_beam_contour; sh run_example.sh
```

Suppose there is a beam with rectangular cross section in the x-y plane, propagating along the z-axis.
It's "height" (dimension along the y-axis) is much greater than it's "width" (dimension along the x-axis).

Due to particle-particle interaction, the beam widens as it propagates forward. 
If we consider an electron located on the x-axis edge of the beam, under 
certain approximations it is possible to obtain it's law of motion and the trajectory.
For example, in the x-z plane it's trajectory is given by the following expression:

![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/CodeCogsEqn.gif?raw=true)  
![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/p_const.gif?raw=true)

where ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/X(0).gif?raw=true) is half thickness of beam in X direction, ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/gamma_0.gif?raw=true) is beam convergence angle; I is linear current density of beam, U is accelerating voltage, which determines initial velocity of the particles, ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/eta.gif?raw=true) is charge/mass ratio , ![](https://github.com/epicf/ef/blob/dev/doc/figs/ribbon_beam_contour/eps.gif?raw=true) is vacuum permittivity. 

We are going to compare this analytical model with results of a numerical simulation. 

A complete derivation of these relations can be found in a [supplementary notebook](https://github.com/epicf/ef/blob/dev/examples/ribbon_beam_contour/Ribbon%20Beam%20Contour.ipynb); here we'll only state the employed approximations. First, for sufficiently "high" beam (large size along the y-axis) it is possible to assume that `E_y = 0` for an electron in the middle of the beam. Second, if the beam has been propagating long enough time, so that it has acquired sufficient length, it is possible to approximate `E_z = 0` at the points away from the front and the origin of the beam. Another assumption is that the charge density `rho` varies along the beam length (z-axis 
direction), but for a fixed z remains constant along the beam width (x-axis direction). 

To compare the analytical model with the numerical simulation, it is possible to perform a numerical simulation of a beam propagating in free space and plot particles coordinates on the x-z plane. Before preparing a config file, 
it is useful to make some estimates. 

*Suppose there is an electron beam (q = 4.8e-10 [cgs], m = 9.1e-28 [g]) with full current I = 0.1 [A] = 2.998e+08 [cgs] and initial radius r(0) = 0.5 [cm]. Energy of it's particles equals to 1 keV, so that speed is v = 1.808e+09 [cm/s]. For this beam to get 2.71 times wider (from 0.5 [cm] to 1.36 [cm]), it takes t = 2.632e-09 [s] seconds. This happens over a distance z = 4.632 [cm].*

To prepare the config file, 
Full simulation time is set to `3.0e-9 [s]`. 
There is 100 time steps, with each 10th step written to file.
```ini
[Time grid]
total_time = 3.0e-9
time_save_step = 3.0e-10
time_step_size = 3.0e-11
``` 

The simulation domain is defined as 
```ini
[Spatial mesh]
grid_x_size = 5.0
grid_x_step = 0.1
grid_y_size = 5.0
grid_y_step = 0.1
grid_z_size = 10.0
grid_z_step = 0.1
```
with `z` size approximately two times the estimated value, 
with 100 nodes in that direction. `X` and `y` sizes are 10 times the radius
with 50 nodes in each direction.

The source is centered along the `x` and `y` axes and is close to origin along the `z`. 
For a time step `dt = 3.00e-11 [s]`, to provide a current `I = 0.1 [A]` the source has to 
generate `n = I * dt / q = 1.87e+07` particles each time step. 
This is not computationally feasible, so instead let's fix an amount of generated particles to 5000 at each step. 
The charge of macroparticles should be `Q = I * dt / n = 1.799e-06 [cgs]` To preserve charge-to-mass ratio, mass of the macroparticles should be set to `M = Q / q_e * m_e = 3.672e-24 [g]`. To have the same initial velocity as electrons, mean momentum should be set to `p = M * v = 6.641e-15 [g * cm / s]`. 

```ini
[Particle_source_cylinder.cathode_emitter]
initial_number_of_particles = 5000
particles_to_generate_each_step = 5000
cylinder_axis_start_x = 2.5
cylinder_axis_start_y = 2.5
cylinder_axis_start_z = 0.51
cylinder_axis_end_x = 2.5
cylinder_axis_end_y = 2.5
cylinder_axis_end_z = 0.52
cylinder_radius = 0.5
mean_momentum_x = 0
mean_momentum_y = 0
mean_momentum_z = 6.641e-15
temperature = 0.0
charge = -1.799e-6
mass = 3.672e-24
```

Potential is zero on each boundary of the domain.
```ini
[Boundary conditions]
boundary_phi_left = 0.0
boundary_phi_right = 0.0
boundary_phi_bottom = 0.0
boundary_phi_top = 0.0
boundary_phi_near = 0.0
boundary_phi_far = 0.0
```

After the simulation, X-Z coordinates of the particles are plotted.


![](https://raw.githubusercontent.com/epicf/ef/dev/doc/figs/ribbon_beam_contour/countour_beam.png)