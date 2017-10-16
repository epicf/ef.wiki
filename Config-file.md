Minimal options in config file. If it will be run, you get hdf5 file with empty mesh grid.

```ini
[Time grid]
total_time = 6.0e-9
time_step_size = 6.0e-12
time_save_step = 6.0e-12

[Spatial mesh]
grid_x_size = 5.0
grid_x_step = 0.5
grid_y_size = 5.0
grid_y_step = 0.5
grid_z_size = 15.0
grid_z_step = 1.5

[Boundary conditions]
boundary_phi_left = 0.0 
boundary_phi_right = 0.0
boundary_phi_bottom = 0.0
boundary_phi_top = 0.0
boundary_phi_near = 0.0
boundary_phi_far = 0.0	

[Output filename]
# No quotes; no spaces till end of line
output_filename_prefix = single_particle_free_space_
output_filename_suffix = .h5
```