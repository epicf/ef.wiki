In this example, we are going to check Child-Langmuir Law.
Which states that in planar diode for steady flow of electrons current and voltage 
are related as follows:

[eqn: J ~ V^3/2]

We'll check this dependence, by defining planar diode configuration, 
varying voltage and measuring current. 

Strictly speaking, Child-Langmuir in the form above is valid only in 1d case. 
System of equation, describing stable current is:

[eqns and comment: potential, continuity, law of motion]

After solution, it is possible to obtain equation for potential between planes, as well as 
connection between voltage and current

    [eqns]

To check it in simulation, we need to measure current for different voltages.
Current, by definition, is 

    [eqn: J = DQ / Dt]

Each inner region tracks total charge it absorbed. 
Therefore, to obtain current, we need to compute difference between total absorbed charge 
at two consequtive time steps and divide it by time step value:

    [eqn] J_num = (Q_abs_n - Q_abs_n-1) / dt.

As of voltage, it is not possible to change voltage during the simulation.
The only way is to run several simulations for several values of voltage.
This will require preparation of several almost identical config files that only differ in voltage value and output file name. 

A simple solution is to prepare template config and a script which will produce actual
config files with different voltages. 

Template config can be found here[link].
It defines planar diode modeled by two box-shaped inner regions and a source located near anode.

    [conf part]

Particle number is relatively large to reduce statistical deffects. 

Boundary conditions are zero, magnetic field is off, particle interaction is enabled. 

Time step has to be small to ensure uniform flow of electrons, without any slices. 

    [pics illustrating sufficiently and insufficienly small time steps]

