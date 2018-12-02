Dynamics of a single particle in free space is the simplest kind of simulation.
It allows to check basic functionality of the program, and, besides,
it is a good way to become familiar with how the program works.

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_free_space/3d.png" width="500"/>
</p>

```bash
# To run the example:
cd your-ef-dir; cd examples/single_particle_in_free_space; sh run_example.sh
```
Jupyter Notebook:  
https://github.com/epicf/ef_python/blob/master/examples/single_particle_in_free_space/single_particle_in_free_space.ipynb

Live in Google Colab:  
https://colab.research.google.com/drive/1sXa2tNonqMNLk7NjkUY6cx9_keGS3rG5

In absence of external forces, a body moves in straight line with constant velocity

![](http://mathurl.com/hk7w4d6.png)

To get some sense of scales (see [estimates.py](https://github.com/epicf/ef/blob/external_fields/examples/single_particle_in_free_space/estimates.py)), suppose the particle is an electron that has just passed an 1 keV accelerating potential difference. 
It's mass `m` and charge `q` are `q = 4.8e-10 [cgs]`, `m = 9.1e-28 [g]`. 
Since it's energy is nonrelativistic, it's possible to calculate it's speed simply as 
`v = sqrt( 2 E / m ) = 1.808e+09 [cm/s]`. To cover a `10 [cm]` distance with such speed,
it will take the electron `t = 5.530e-09 [s] ~ 6 [ns]`.

To perform a simulation, it's necessary to prepare a config file. 
First, it's necessary to set a total time of the simulation and a time step.
Let's use the estimates above as guiding values and set the total time to `6e-9 [s]`.
We use `1000` time steps, so that `time_step_size = 6.0e-12 [s]`. 
Besides, it's necessary to decide at which time steps the state of the whole simulation should be saved to the disk.
To save each step, `time_save_step` is set equal to `time_step_size`: `time_save_step = 6.0e-12`.

```ini
[Time grid]
total_time = 6.0e-9
time_step_size = 6.0e-12
time_save_step = 6.0e-12
```

Next we need to define size of a computational volume.
Domain size is set to 15 [cm] along the z-axis and 5 [cm] along the x- and y-axes. 
The parameters for PIC-mesh are also defined in this section.
Since we are going to use noninteracting particle model instead of PIC, they are not used and can be set arbitrary. 

```ini
[Spatial mesh]
grid_x_size = 5.0
grid_x_step = 0.5
grid_y_size = 5.0
grid_y_step = 0.5
grid_z_size = 15.0
grid_z_step = 1.5
```

Next, a particle source. 
We need a single particle at startup ( `initial_number_of_particles = 1` ), approximately 1 [mm] away from
coordinate axis origin at the bottom-left-near corner of the domain (`box_x_left = 0.10` etc).
Charge and mass are set to those of the electron.
Momentum corresponding to 1 keV energy is `1.772e-18 [g * cm / s]`.
Such value is set for momentum along the z-axis. 
Momenta along the x- and y-axes could be set to zero; instead they are set 3 times smaller than the z-axis momentum
(domain size along the x and y is 3 times smaller than along the z). 
To prevent any variation in momentum, the `temperature` is set to 0.
Notice that each source can be given a descriptive name by adding it
after a dot `.` in the section name (`emit_single_particle` in this case).

```ini
[Particle_source_box.emit_single_particle]
initial_number_of_particles = 1
particles_to_generate_each_step = 0
box_x_left = 0.10
box_x_right = 0.11
box_y_bottom = 0.10
box_y_top = 0.11
box_z_near = 0.10
box_z_far = 0.11
mean_momentum_x = 0.6e-18
mean_momentum_y = 0.6e-18
mean_momentum_z = 1.77e-18
temperature = 0.0
charge = 4.8e-10
mass = 9.8e-28
```

Next section is boundary conditions. 
In a free space, potentials on each boundary should be equal. 
It is possible to simply set them to zero.
```ini
[Boundary conditions]
boundary_phi_left = 0.0 
boundary_phi_right = 0.0
boundary_phi_bottom = 0.0
boundary_phi_top = 0.0
boundary_phi_near = 0.0
boundary_phi_far = 0.0	
```

Particle interaction model allows to choose between noninteracting particles and particles interacting by
particle-in-cell method. Since there is only one particle, there is no need to use PIC, and noninteracting mode is enough. Moreover, PIC will lead to wrong results (because particle creates electric field that acts back on the particle). 

```ini
[Particle interaction model]
# 'noninteracting' or 'PIC'; without quotes
particle_interaction_model = noninteracting
# particle_interaction_model = PIC
```
The last step is to specify pattern for output file names. 
They will be of the form `single_particle_free_space_0001000.h5`, where `0001000` is a time step number.
```ini
[Output filename]
# No quotes; no spaces till end of line
output_filename_prefix = single_particle_free_space_
output_filename_suffix = .h5
```

To start the simulation, the config should be provided as an argument to the `ef.out`.
```bash
    ../../ef.out single_particle_in_free_space.conf
```

After the simulation finishes, a bunch of `*.h5` files will emerge in the directory.
To open them and glance over the results, an [Hdfview](https://support.hdfgroup.org/products/java/hdfview/) is a convenient tool.
In this simulation, two places are of interest: `current time` and particle position
and momentum at this time moment:

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_free_space/hdfview_results.png" alt="hdfview" width="800"/>
</p>

Each output `h5`-file corresponds to a different time step. 
If we were able to extract time, position and momentum of the particle from each file, we could have obtained numerical trajectory, which could be compared to the analytical one. 

Data extraction and plotting are accomplished by the accompanying [`plot.py`](https://github.com/epicf/ef/blob/master/examples/single_particle_in_free_space/plot.py) python script.
It's `main` function does exactly what is described above: extracts numerical trajectory from the output
files, evaluates analytical trajectory at the extracted time points and plots both numerical and analytical
trajectories on the same axes.  

```python
def main():
    num = extract_num_trajectory_from_out_files()
    an = eval_an_trajectory_at_num_time_points( num )
    plot_trajectories( num , an )
```

It uses [h5py](http://www.h5py.org/) library to read from h5 files, [numpy](http://www.numpy.org/) to simplify working with arrays and [matplotlib](https://matplotlib.org/) to perform plotting of the trajectory. 

```python
import os, glob
import h5py
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D 
```

Let's examine the function to obtain the numerical trajectory:

```python 
def extract_num_trajectory_from_out_files():
    out_files = find_necessary_out_files()                           # (*1)

    num_trajectory = []
    for f in out_files:
        num_trajectory.append( extract_time_pos_mom( f ) )           # (*2)  

    num_trajectory = remove_empty_and_sort_by_time( num_trajectory ) # (*3)
    num_trajectory = np.array( num_trajectory,                       # (*4)
                               dtype=[('t','float'),
                                      ('x','float'), ('y','float'), ('z','float'),
                                      ('px','float'), ('py','float'),('pz','float')])
    return( num_trajectory )
```

(\*1): To extract data, first we find all *.h5 files in the current directory.  
(\*2): Then the script iterates over them and extracts a relevant data from each one.  
(\*3): In the end of this process, `num_trajectory` array contains positions and velocities of particle at different
time steps. In is convenient to sort it over time values.  
(\*4): After the previous step the numerical trajectory is in a format of a list of tuples:
`[ (t, x, y, z, px, py, pz), ..... ]` . It is convenient to convert it into one of the `np.array` types to simplify further manipulations with it.  


For analytical trajectory we need the initial position and momentum.
They can be extracted from the first h5-file:
```python
def get_mass_and_initial_pos_and_mom():
    initial_out_file = "single_particle_free_space_0000000.h5"
    h5 = h5py.File( initial_out_file, mode="r")
    m = h5["/Particle_sources/emit_single_particle"].attrs["mass"][0]
    x0 = h5["/Particle_sources/emit_single_particle/position_x"][0]
    y0 = h5["/Particle_sources/emit_single_particle/position_y"][0]
    z0 = h5["/Particle_sources/emit_single_particle/position_z"][0]
    px0 = h5["/Particle_sources/emit_single_particle/momentum_x"][0]
    py0 = h5["/Particle_sources/emit_single_particle/momentum_y"][0]
    pz0 = h5["/Particle_sources/emit_single_particle/momentum_z"][0]
    h5.close()
    return( m, x0, y0, z0, px0, py0, pz0 )
```

With this function, the analytical trajectory can be computed at the same 
time points as the numerical one:
```python
def eval_an_trajectory_at_num_time_points( num_trajectory ):
    global particle_mass
    particle_mass, x0, y0, z0, px0, py0, pz0 =  get_mass_and_initial_pos_and_mom()
    #
    an_trajectory = np.empty_like( num_trajectory )
    for i, t in enumerate( num_trajectory['t'] ):
        x, y, z = coords( particle_mass, t, x0, y0, z0, px0, py0, pz0 )
        px, py, pz = momenta( t, px0, py0, pz0 )
        an_trajectory[i] = ( t, x, y ,z, px, py, pz )
    #
    return( an_trajectory )
```

Finally, both numerical and analytical trajectories are plotted in 3d and side views. 
Kinetic energies are also compared.

```python
def plot_trajectories( num , an ):
    plot_3d( num, an )
    plot_2d( num, an )
    plot_kin_en( num , an )
```

This results in the following figures:

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_free_space/2d.png" width="800"/>
</p>


It can be seen, that energy is conserved during the simulation:

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/single_particle_in_free_space/kin_en.png" width="500"/>
</p>