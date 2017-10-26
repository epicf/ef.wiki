Consider cylindrical beam in drift tube. Potential decreases from the wall to the center of tube and beam 

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/potential_well_of_beam_in_tube/plot.png" width="300"/>
</p>

Poisson equations for this case:

![](https://github.com/epicf/ef/blob/dev/doc/figs/potential_well_of_beam_in_tube/formula_1.png)

Where `phi(r)` is potential distribution along `r` coordinate, `|e|` charge of particle, `n_0` density in the beam.
Boundary conditions:

![](https://github.com/epicf/ef/blob/dev/doc/figs/potential_well_of_beam_in_tube/formula_2.png)

Solution of the system:

![](https://github.com/epicf/ef/blob/dev/doc/figs/potential_well_of_beam_in_tube/formula_3.png)

Results of simulation in comparison with analytical solution.

<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/potential_well_of_beam_in_tube/potential.png" width="500"/>
</p>