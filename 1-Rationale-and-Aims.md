Ef started as a hobby project to become familiar with particle-in-cell method.
Gradually it has evolved into state, where it is capable to perform basic simulation tasks. 
Currently it posses certain features unique among open-source particle simulation programs.

Ef has been developed with a particular application in mind: namely, a simulation of a certatin type of electron gun with high number of particles and long time duration to simulate.
Such problem is computationally demanding and requires fine control on details of simulation algorithm to achieve acceptable balance between accuracy and computational time. 
Parallelization is mandatory to accomplish simulation in reasonable amount of time. 
Integration with CAD systems is highly desirable to simplify geometry specification. 

It has influenced general design goals. 
General development goals are
Those requirements have influenced general design goals of the program:

1. Detailed control over simulation algorithm. This is essential for choosing right balance between accuracy and speed of modeling.
2. Source code is free and open, available for modifications and redistribution.
3. Support parallel execution (both CPU and GPU).
4. Integration with CAD systems.
5. General flexibility in use.[???]