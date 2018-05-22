In this example, we compare an exact analytical trajectory of a charged particle
moving in a uniform magnetic field with results of a numerical simulation. 

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_magnetic_field/3d.png" width="500"/>
</p>

```bash
# To run the example:
cd your-ef-dir; cd examples/single_particle_in_magnetic_field; sh run_example.sh
```

A charged particle moves in uniform magnetic field in circular trajectory. 
An exact expressions for the trajectory can be obtained by solving Newton's equation:

![](http://mathurl.com/ydgsmunr.png)

<!---
m \frac{ d \textbf{v} }{ dt } = \frac{q}{c} [ \textbf{v} \ \textbf{H} ]
-->

We chose z-axis to be directed along the magnetic field. 
Then the previous expression becomes:

![](http://mathurl.com/y7sc2vql.png)

<!---
& m v_x' = \frac{q}{c} v_y H_z \\
& m v_y' = -\frac{q}{c} v_x H_z \\
& m v_z' = 0
-->

Performing integration over time (see [Single Particle in Uniform Magnetic Field](https://github.com/epicf/ef/blob/dev/examples/single_particle_in_magnetic_field/Single%20Particle%20in%20Uniform%20Magnetic%20Field.ipynb) [SymPy](http://www.sympy.org/en/index.html) notebook), it is possible to obtain
particle's law of motion:

![](http://mathurl.com/zlg6c7j.png)

<!---
\begin{align*}
&v_x = v_{x0} \cos( \Omega t ) + v_{y0} \sin( \Omega t )
\\
&v_y = -v_{x0} \sin( \Omega t ) + v_{y0} \cos( \Omega t )
\\
&v_z = v_{z0}
\end{align*}
\qquad \qquad
\begin{align*}
&x = x_0 + \frac{1}{\Omega} \Big[ v_{x0} \sin( \Omega t ) - v_{y0} \cos( \Omega t ) + v_{y0} \Big]
\\
&y = y_0 + \frac{1}{\Omega} \Big[ v_{x0} \cos( \Omega t ) + v_{y0} \sin( \Omega t ) - v_{x0} \Big]
\\
&z = z_0 + v_{z0} t
\end{align*}
-->


The parameters of the [circular motion](https://en.wikipedia.org/wiki/Gyroradius) - cyclotron frequency `\Omega` and Larmor radius `r` - are

![](http://mathurl.com/y7q6lx3x.png) 

<!---
\Omega = \frac{q H_z}{m c},
\qquad
r = \frac{m c v_{\perp}}{q H_z} = \frac{m c (v_x^2 + v_y^2)^{1/2}}{q H_z}
-->

Let's perform some [estimates](https://github.com/epicf/ef/blob/dev/examples/single_particle_in_magnetic_field/estimates.py). 
Suppose there is an electron (`q = 4.8e-10 [cgs]`, `m = 9.1e-28 [g]`) moving 
in the `1000 [Gs] = 1 * 10^-1 [T]` magnetic field. It's speed along the field (z-axis) corresponds
to 1 keV energy, and it's speed in perpendicular plane corresponds to energy 100 eV (initially distributed
evenly between x- and y-components).
It's cyclotron frequency and Larmor radius are `Omega = 1.633e+10 [1/s], r = 3.502e-02 [cm] ~ 0.035 [mm]`.
Gyration period equals to `3.848e-10 [s]` and distance in the direction of the field covered 
during single revolution is `6.959e-01 [cm] ~ 7 [mm]`

Now, to check this, in config file we define a source which
generates a single particle at startup. Config is mostly similar
to ['Singe Particle in Free Space'](https://github.com/epicf/ef/wiki/Single-Particle-In-Free-Space) example, except this time we need nonzero magnetic field:

```ini
[External_magnetic_field_uniform.mgn_uni]
magnetic_field_x = 0.0
magnetic_field_y = 0.0
magnetic_field_z = 1000
speed_of_light = 3.0e10
```

Total simulation time has been adjusted to approximately 10 full gyration cycles 
(more precisely, `3.0e-9/3.848e-10 = 7.8` revolutions ).
```ini
[Time grid]
total_time = 3.0e-9 
time_step_size = 3.0e-12
time_save_step = 3.0e-12
```

Processing of simulation results is also mostly similar to the [previous example](https://github.com/epicf/ef/wiki/Single-Particle-in-Free-Space).
The law of motion is more complicated this time, and to define it we need not only
particle mass and initial position and momentum, but also it's charge and magnitude of the magnetic field.
All of this can be extracted from the relevant sections of the output `*.h5` files. 
(see functions `eval_an_trajectory_at_num_time_points`, `velocities` and `coords` at 
[plot.py](https://github.com/epicf/ef/blob/dev/examples/single_particle_in_magnetic_field/plot.py))

Trajectory plots:

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_magnetic_field/2d.png" width="800"/>
</p>

Apart from the trajectory, kinetic energy is also plotted. 
In theory, particle should not gain or loss any energy by interacting with magnetic field. 
However, [due to numerical errors](https://en.wikipedia.org/wiki/Energy_drift), this might not be the case in simulations. In this case, the energy is conserved.

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_magnetic_field/kin_en.png" width="500"/>
</p>


**Long Simulation Time**  
[Boris](https://en.wikipedia.org/wiki/Particle-in-cell#The_particle_mover) integration scheme is [notable](http://aip.scitation.org/doi/abs/10.1063/1.4818428?journalCode=php) for energy conservation even for long simulation times. 


<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_magnetic_field/long_sim_kin_en.png" width="400"/>
</p>

**Time Step Larger Than Gyration Period**  
In practice it is necessary to keep in mind that time step should not exceed gyration period. 
Otherwise, this will lead to erroneous results. 

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_magnetic_field/large_time_step_2d.png" width="600"/>
</p>
