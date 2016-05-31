### Single particle in a free space
Dynamics of a single particle in a free space is the simplest kind of simulation.
It allows to check some basic functionality of the program and to become familiar with results postprocessing.

In the absence of external forces, a body moves in straight line with constant speed
[enq].

To perform simulation, we need to prepare a config file. 
First, we need to set total time of simulation and time step. 
Besides, we need a frequency of writing output files to disk.

    [Time grid]
    total_time = 6e-3
    time_step_size = 1.0e-8
    time_save_step = 1.0e-5

Next, we need to define a computation volume. 
It's size and it's discretization by rectangular grid. 

    [Spatial mesh]
    grid_x_size = 1.0
    grid_x_step = 0.1
    grid_y_size = 3.0
    grid_y_step = 0.3
    grid_z_size = 5.0
    grid_z_step = 0.5

Next, a particle source. 
We need a single particle at startup [pars], somewhere in the middle of computation volume[pars].
It's momentum can be arbitrary. 

    [Source.emit_single_particle]
    particle_source_initial_number_of_particles = 1
    particle_source_particles_to_generate_each_step = 0
    particle_source_x_left = 0.50
    particle_source_x_right = 0.51
    particle_source_y_bottom = 1.50
    particle_source_y_top = 1.51
    particle_source_z_near = 2.50
    particle_source_z_far = 2.51
    particle_source_mean_momentum_x = 1.0e-19
    particle_source_mean_momentum_y = 1.0e-19
    particle_source_mean_momentum_z = 1.0e-19
    particle_source_temperature = 0.0
    # macroparticle of 100000 protons
    particle_source_charge = 4.8e-4
    particle_source_mass = 1.6e-18

Boundary conditions. In a free space, potentials on each boundary should
be equal. 

    [Boundary conditions]
    boundary_phi_left = 0.0 
    boundary_phi_right = 0.0
    boundary_phi_bottom = 0.0
    boundary_phi_top = 0.0
    boundary_phi_near = 0.0
    boundary_phi_far = 0.0	

Particle interaction mode. 
Since there is only one particle, there is no need to use PIC method, and noninteracting mode is enough.
Moreover, PIC will lead to wrong results. 

    [Particle interaction model]
    # 'noninteracting' or 'PIC'; without quotes
    particle_interaction_model = noninteracting
    # particle_interaction_model = PIC

The last step is to specify output file names. They will be of the form [form].

    [Output filename]
    # No quotes; no spaces till end of line
    output_filename_prefix = single_particle_free_space_
    output_filename_suffix = .h5

Feed this config to 'epicf' and wait until it finishes simulation.

    ../../epicf.out single_particle_in_free_space.conf

After the simulation, a bunch of *.h5 files will emerge in the directory.
To open them and glance over the results, an 'hdfview' program is a convenient tool.
In this simulation, two places are of interest: 'current time' and particle postition
and velocity at this time moment.
[hdfview fig.]

If we were able to extract [t,pos,moment] from each file, we would obtain numerical trajectory, which could be compared with the analytical one. 
Data extraction and comparison are accomplished with python script. 

    def main():
        num = extract_num_trajectory_from_out_files()
        an = eval_an_trajectory_at_num_time_points( num )
        plot_trajectories( num , an )


It uses 'h5py' library to work with h5 files. 
And 'matplotlib' to perform plotting of the trajectory. 

    import os, glob
    import h5py
    import numpy as np
    import matplotlib.pyplot as plt
    from mpl_toolkits.mplot3d import Axes3D 

Let's examine the process of obtaining numerical trajectory:
 
    def extract_num_trajectory_from_out_files():
        out_files = find_necessary_out_files()    

        num_trajectory = []
        for f in out_files:
            num_trajectory.append( extract_time_pos_mom( f ) )    

        num_trajectory = remove_empty_and_sort_by_time( num_trajectory )
        num_trajectory = np.array( num_trajectory, 
                                   dtype=[('t','float'),
                                          ('x','float'), ('y','float'), ('z','float'),
                                          ('px','float'), ('py','float'), ('pz','float') ] )
        return( num_trajectory )

To extract data, first we find all *.h5 files in the current directory.

    out_files = find_necessary_out_files() 



Then script iterates over them and extracts a relevant data from each one

    def extract_time_pos_mom( h5file ):
        h5 = h5py.File( h5file, mode="r")
        t = h5["/Time_grid"].attrs["current_time"][0]
        t_pos_mom = ()
        if ( len(h5["/Particle_sources/emit_single_particle"]) > 0 ):
            particle = h5["/Particle_sources/emit_single_particle"][0]
            xyz = list( particle[1] )
            pxpypz = list( particle[2] )
            t_pos_mom = tuple( [t] + xyz + pxpypz )
        h5.close()
        return( t_pos_mom )

In the end of this process, 'num' array contains positions and velocities of particle at different
time steps. In is convenient to sort it over time values

    def remove_empty_and_sort_by_time( num_trajectory ):
        removed_empty = [ x for x in num_trajectory if x ]
        sorted_by_time = sorted( removed_empty, key = lambda x: x[0] )
        return ( sorted_by_time )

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