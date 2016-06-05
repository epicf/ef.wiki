# Local installation

1) Install the development tools ( compilers, git, etc... )
On Debian GNU/Linux:

2) Install necessary libraries( boost, petsc, hdf5 ):

3) Obtain the sources:

    git clone https://github.com/epicf/epicf epicf-dir

4) Compile:

    cd epicf-dir 
    make 

## Optional dependencies
1) Hdftools and hdfview are helpfull in order to examine output files. 

1) While there are many tools to work with hdf5 files, examples in the repositories
use python and 'h5py' library. You'll need python3, numpy and matplotlib.

2) Epicf comes with FreeCAD module. FreeCAD is a parametric 3d-modelling software. 
To use FreeCAD module, install FreeCAD and create a link from it's module directory
(typically, ~/.FreeCAD/Mod, to 'freecad' folder in distribution.

    ln -s /your-epicf-dir/freecad/ ~/.FreeCAD/Mod/epicf

3) Paraview.
_Paraview module is work in progress. Hopefully, it would be finished in a near future._
Paraview module is not a full-featured plugin, but just a macros. 
To perform complex visualization of large amount of data several excellent tools exist. 
Two of the are 'Paraview' and 'Visit' [links]. Epicf comes with paraview 'plugin'.
Create a link from Paraview macros directory to 'epcif_paraview_loader.py' script in 
epicf distribution.

    ln -s /your-epicf-dir/paraview/epicf.py ~/.config/ParaView/Macros/epicf.py

# Note on installation on HPC clusters:
Some libraries might be missing in the system.
You'll have to either contact system administrator to install all missing libraries system-wide, or to install them locally (which is more likely). The following script might be usefull [link-to-install-script].

Before compilation, you'll have to specify pathes to these libraries in Makefile.
Example Makefile is attached [link to Makefile].

Before running the program, you have to ensure that libraries you installed are seen in LD_LIBRARIES_PATH:
