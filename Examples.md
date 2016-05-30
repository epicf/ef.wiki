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

Particle interaction mode. 
Since there is only one particle, there is no need to use PIC method, and noninteracting mode is enough.
Moreover, PIC will lead to wrong results. 
[conf part].

The last step is to specify output file names. They will be of the form [form].
[conf part].

Feed this config to 'epicf' and wait until it finishes simulation.
[console cmd].

After the simulation, a bunch of *.h5 files will emerge in the directory.
To open them and glance over the results, an 'hdfview' program is a convenient tool.
In this simulation, two places are of interest: 'current time' and particle postition
and velocity at this time moment.
[hdfview fig.]

If we were able to extract [t,pos,moment] from each file, we would obtain numerical trajectory, which could be compared with the analytical one. 
Data extraction and comparison are accomplished with python script. 

It uses 'h5py' library to work with h5 files. 
And 'matplotlib' to perform plotting of the trajectory. 
[code]

To extract data, first we find all *.h5 files in the current directory.
[code]

Then script iterates over them and extracts a relevant data from each one. 
[code].
In the end of this process, 'num' array contains positions and velocities of particle at different
time steps. In is convenient to sort it over time values
[code].

We have a numerical trajectory. 
For analytical trajectory, we need initial position and momentum.
They can be extracted directly from numerical trajectory
[code].

Finally, both numerical and analytical trajectories are plotted in 3d and side views. 
Px, py, and pz momenta are also compared. 
[figs].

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