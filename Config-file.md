Minimal options in config file. If it will be run, you get hdf5 file with empty mesh grid. # uses for comments.

```ini
[Time grid]
total_time = 1.0e-9
time_step_size = 1.0e-9
time_save_step = 1.0e-9

[Spatial mesh]
grid_x_size = 5.0
grid_x_step = 0.5
grid_y_size = 5.0
grid_y_step = 0.5
grid_z_size = 15.0
grid_z_step = 1.5

[Particle interaction model]
# 'noninteracting' or 'PIC'; without quotes
particle_interaction_model = noninteracting
# particle_interaction_model = PIC

[Boundary conditions]
boundary_phi_left = 0.0 
boundary_phi_right = 0.0
boundary_phi_bottom = 0.0
boundary_phi_top = 0.0
boundary_phi_near = 0.0
boundary_phi_far = 0.0	

[Output filename]
# No quotes; no spaces till end of line
output_filename_prefix = example_
output_filename_suffix = .h5
```

It is possible to add several types of particle source. It depends from geometry of region where particle will be appear.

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

[Particle_source_box.cathode_emitter]
initial_number_of_particles = 50
particles_to_generate_each_step = 50
box_x_left = 0.175
box_x_right = 0.125
box_y_bottom = 0.6
box_y_top = 1.4
box_z_near = 0.11
box_z_far = 0.12
mean_momentum_x = 0
mean_momentum_y = 0
mean_momentum_z = 8.85e-17
temperature = 0.0
charge = -2.398e-08
mass = 4.89e-26
```

Different kind of geometric model with potential can be used in simulation region: