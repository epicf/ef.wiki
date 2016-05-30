### Single particle in a free space
Dynamics of a single particle in a free space is the simplest kind of simulation.
It allows to check some basic functionality of the program and to become familiar with results postprocessing.

In the absence of external forces, a body moves in straight line with constant speed
[enq].

To perform simulation, we need to prepare a config file. 
First, we need to set total time of simulation and time step. 
Besides, we need a frequency of writing output files to disk.
[conf part].

Next, we need to define a computation volume. 
It's size and it's discretization by rectangular grid. 
[conf part]

Next, a particle source. 
We need a single particle at startup [pars], somewhere in the middle of computation volume[pars].
It's momentum can be arbitrary. 
[conf part]

Boundary conditions. In a free space, potentials on each boundary should
be equal. 
[conf part]




### Single particle in a uniform magnetic field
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
generates a single particle at a startup. 
[config code].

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

### Single particle between conducting plates ( uniform electric field )

### Single particle in radial electric field

### Potential of conducting sphere