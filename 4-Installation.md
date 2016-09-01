# Local installation

1) Install the development tools ( compilers, make, git, etc... )
On Debian GNU/Linux:

    sudo apt-get install build-essential
    sudo apt-get install git-core

2) Install necessary libraries( boost, petsc, hdf5 ). Make sure you are installing *-dev versions, since they contain header files necessary for compilation:

    sudo apt-get install libboost-all-dev petsc-dev libhdf5-dev

3) Obtain the sources:

    git clone https://github.com/epicf/ef ef-dir

4) Compile:

    cd ef-dir 
    make 

## Optional dependencies
1) [Hdftools](https://www.hdfgroup.org/HDF5/Tutor/cmdtools.html) and [hdfview](https://www.hdfgroup.org/HDF5/Tutor/hdfview.html) are helpfull in order to examine output *.h5 files. Hdftools are console, hdfview is graphical.

    sudo apt-get install hdf5-tools hdfview

2) While there are many tools to work with hdf5 files, examples in the repositories
use python and [h5py](http://www.h5py.org/) library. Apart from it, you'll need python3, numpy and matplotlib.

    sudo apt-get install python3 python3-h5py python3-numpy python3-matplotlib

3) Ef comes with FreeCAD module. FreeCAD is a parametric 3d-modelling software. 
To use FreeCAD module, install FreeCAD and create a link from it's module directory
(typically, ~/.FreeCAD/Mod, to 'freecad' folder in distribution.

    sudo apt-get install freecad
    ln -s /your-ef-dir/freecad/ ~/.FreeCAD/Mod/ef

4) Paraview.
_Paraview module is work in progress._
To perform complex visualization of large amount of data several excellent tools exist. 
Two of them are [Paraview](http://www.paraview.org/) and [Visit](https://wci.llnl.gov/simulation/computer-codes/visit/). Ef comes with paraview 'plugin'.
Install Paraview and create a link from Paraview macros directory to 'paraview/ef.py' script in 
Ef distribution.

    sudo apt-get install paraview
    ln -s /your-ef-dir/paraview/ef.py ~/.config/ParaView/Macros/ef.py

# Note on installation on HPC clusters:
Some libraries might be missing in the system.
You'll have to either contact system administrator to install all missing libraries system-wide, or to install them locally (which is more likely). The [following script](https://github.com/noooway/epicf/blob/hydra-version/hydra_install_deps.sh), used on Scientific Linux, might be usefull.

Before compilation, you'll have to specify pathes to these libraries in Makefile.
Example Makefile is [attached](https://github.com/noooway/epicf/blob/hydra-version/Makefile).

Before running the program, you have to ensure that libraries you installed are seen in LD_LIBRARIES_PATH.
This would require exporting them each time you log in into system:
    
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:${HOME}/petsc/opt/lib/

