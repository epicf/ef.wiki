In this example, exact analytical trajectory of a charged particle moving in a uniform electric field is compared with results of numerical simulation. 

In uniform electric field charged particle moves with uniform acceleration, directed along the field.

![](http://mathurl.com/h6brw5y.png)

Part of a config file, regarding single particle, is similar to 
['singe particle in free space'](https://github.com/epicf/epicf/wiki/Ex1:-Single-Particle-In-Free-Space). 
As of uniform electric field, currently epicf can not use any analytical expressions for fields, nor load precomputed numerical fields. However, a good approximation for uniform field is field between two parallel charged plates. 
The simplest way to model this in epicf is to specify appropriate boundary conditions. We need nonzero potential difference on two opposing sides of the computational volume. 

    [Boundary conditions]
    boundary_phi_left = 0.0
    boundary_phi_right = 0.0
    boundary_phi_bottom = 0.0
    boundary_phi_top = 0.0
    boundary_phi_near = -3.0
    boundary_phi_far = 3.0
