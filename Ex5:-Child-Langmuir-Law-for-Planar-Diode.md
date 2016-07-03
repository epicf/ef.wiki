In this example, we are going to check Child-Langmuir Law.
It states that in planar diode for steady flow of electrons current density and voltage 
are related as:

   ![](http://mathurl.com/jzo7z4p.png) 

We'll check this dependence, by defining planar diode configuration, 
varying voltage and measuring current. 

Strictly speaking, Child-Langmuir in the form above is valid only in 1d case. 
System of equation, describing stable current is:

    [eqns and comment: potential, continuity, law of motion]

After solution, it is possible to obtain equation for potential between planes, as well as 
connection between voltage and current

    [eqns]

To check it in simulation, we need to measure current for different voltages.
Current density, by definition, is 

    ![](http://mathurl.com/htugvbd.png)

Each inner region tracks total charge it absorbed. 
Therefore, to obtain current, we need to compute difference between total absorbed charge 
at two time steps and divide it by time step difference:

    [eqn] J_num = (Q_abs_n - Q_abs_n-1) / (t_n - t_n-1).

As of voltage, it is not possible to change voltage during the simulation.
The only way is to run several simulations for several values of voltage.
This will require preparation of several almost identical config files that only differ in voltage value and output file name. 

A simple solution is to prepare template config and a script which will produce actual
config files with different voltages. 

Template config can be found here[link].
It defines planar diode modeled by two box-shaped inner regions and a source located near anode.

    [conf part]

Particle number is relatively large to reduce statistical deffects. 
We also have to take some precaution, so that particles do not escape thru side 
borders of the computation volume. 

Boundary conditions are zero, magnetic field is off, particle interaction is enabled. 

Time step has to be small to ensure uniform flow of electrons, without any slices. 

    [pics illustrating sufficiently and insufficienly small time steps]

A script[link] that generates actual configs from template is straightforward. 
It reads the whole template and replaces voltage line and output filename lines with
necessary pregenerated values. Line numbers are hardcoded (which, of course, is not good).

After this script is executed, we'll get a number of config files. 
We have to run a simulation for each config:

    [code]

This will result in a number of output files, corresponding to different voltages 
(warning: computation might take couple of hours of time and several Gb of HDD-space). 
For each voltage, we need to extract the current.
We'll need a pair of out files, corresponding to two last time steps of simulation.
This would allow to calculate current according to previously stated equation:

    [code]


Other part of the script is rather technical: it finds necessary out files and
reads various parts of it. 

Finally, volt-ampere characteristic can be plotted to check the Child-Langmuir law:

    [pic]

In 3d case we get different dependence that predicted by eqn 1, valid only for 1d. 
Linearisation of equation 

    [eqn]

allows to run least squares fit and obtain the value of coefficient A:

    [code]

Agreement with theoretical value is [reasonable]. 