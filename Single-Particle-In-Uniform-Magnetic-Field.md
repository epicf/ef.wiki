In this example, we compare exact analytical trajectory of a charged particle
moving in a uniform magnetic field with results of numerical simulation. 

It is well know, that a charged particle moves in uniform magnetic field 
in spiral trajectory. This is called Larmor precession [wiki].
_A radius is given by the following equation, which is known as Larmor radius_
_[eqn]._

An exact expressions for the trajectory can be obtained by solving Newton equation:
[eqn]

We chose z-axis to be directed along the magnetic field. 
Then the previous expression becomes:
[eqn]

Performing integration over time, it is possible to obtain
[x(t), y(t), z(t), vx(t), vy(t), vz(t)]
[eqn]


Now, to check this, in config file we define a single source which
generates a single particle at a startup. Config is mostly similar
to ['singe particle in free space'](https://github.com/epicf/epicf/wiki/Ex1:-Single-Particle-In-Free-Space) example, except this time we need
nonzero magnetic field:

    [External magnetic field]
    magnetic_field_x = 0.0
    magnetic_field_y = 0.0
    magnetic_field_z = 1
    speed_of_light = 3.0e10

After simulation, a bunch of *.h5-files emerges in the output directory.
It is possible to read from them timestep and particle position, therefore obtaining trajectory.

In the plotting script, first all *.h5 files in the directory are found.
Then, time moment and particle position are read from each of them. 
These data are numerical trajectory. For analytical trajectory initial position and 
momentum are necessary. They are extracted from [t=0] file. 
Then, numerical trajectory is plotted against analytical. 

Apart from trajectory, kinetic energy is also plotted. 
In theory, particle should not gain or loss any energy by interacting with magnetic field. 
However, due to numerical errors, this might not be the case in simulations. 
[wiki, energy_gain].