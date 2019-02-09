Python version -- slower, but easier to install: 

```bash
sudo apt-get install git && 
sudo apt-get install python3 &&
sudo apt-get install jupyter &&
sudo apt-get install hdf5-tools hdfview &&
# clone and install necessary python packages
git clone https://github.com/epicf/ef_python your-ef_python-dir &&
pip3 install --user --requirement your-ef_python-dir/requirements.txt
# test
cd your-ef_python-dir/examples/axially_symmetric_beam_contour &&
sh run_example.sh &&
ls 
```

C++ version -- faster, but requires compilation: 
```bash
sudo apt-get install git build-essential &&
sudo apt-get install libboost-dev libboost-program-options-dev libhdf5-dev &&
sudo apt-get install python3 python3-numpy python3-matplotlib python3-scipy &&
sudo apt-get install python3-h5py &&
sudo apt-get install jupyter &&
sudo apt-get install hdf5-tools hdfview &&
# clone and compile
git clone https://github.com/epicf/ef your-ef-dir &&
cd your-ef-dir &&
make &&
# test
cd ./examples/axially_symmetric_beam_contour &&
sh run_example.sh &&
ls
```

Test example is launched to check whether the program has been installed correctly. During the computation it should produce several `*.h5` files with the data; after it finishes -- a `.png` file with a picture of a beam profile, similar to the one below: 
<p align="center">
<img src="https://github.com/epicf/ef/blob/dev/doc/figs/axially_symmetric_beam_contour/beam_contour.png" width="500"/>
</p> 

In case the installation has been successful, it is suggested to examine available examples in the [wiki](https://github.com/epicf/ef/wiki/Examples). 






<!---
### Git

Currently it is possible to use either Python of C++ version of the program. 
In both cases it is recommended to install `git` to work with repositories:

1. Install `git`. On Debian GNU/Linux:
```bash
sudo apt-get install git-core
```

### Python

The simplest way to try the program is to use [Python version](https://github.com/epicf/ef_python).
It works slower than C++, but much easier to install.   

1) Clone the repository to your local computer:
```bash
git clone https://github.com/epicf/ef_python your-ef_python-dir
```

### C++ Compile from Source

1) Install git and development tools ( compilers, make, etc... ):
```bash
sudo apt-get install build-essential
```

2) Install dependencies( boost, petsc, hdf5 ). Make sure to install *-dev packages, since they contain header files necessary for compilation:
```bash
sudo apt-get install libboost-all-dev libhdf5-dev
```

3) Clone the repository to your local computer:
```bash
git clone https://github.com/epicf/ef your-ef-dir
```

4) Compile:
```bash
cd your-ef-dir 
make 
```

5)  Therefore you can install pip3 and numpy, scipy and h5py

```bash
sudo apt-get install python3-pip
pip3 install numpy scipy h5py
```

```bash
cd examples/axially_symmetric_beam_contour
sh run_example.sh
```

### Optional Dependencies

1) [Hdftools](https://www.hdfgroup.org/HDF5/Tutor/cmdtools.html) and [hdfview](https://www.hdfgroup.org/HDF5/Tutor/hdfview.html) are helpfull in order to examine output *.h5 files. Hdftools are console, hdfview is graphical.

```bash
sudo apt-get install hdf5-tools hdfview
```

2) While there are many tools to work with hdf5 files, examples in the repositories
use python and [h5py](http://www.h5py.org/) library. Apart from it, python3, numpy and matplotlib are necessary.

```bash
sudo apt-get install python3 python3-h5py python3-numpy python3-matplotlib
```

3) Ef comes with experimental [FreeCAD](https://www.freecadweb.org/) module to simplify preparation of config files. 
FreeCAD is a parametric 3d-modelling software. 
To use the module, install FreeCAD and create a link from it's module directory
(typically, `~/.FreeCAD/Mod`), to `freecad` folder in the Ef distribution.

```bash
sudo apt-get install freecad
mkdir -p ~/.FreeCAD/Mod
ln -s your-ef-dir/freecad/ ~/.FreeCAD/Mod/ef
```

4) Paraview support.
To perform complex visualization of large amount of data several excellent tools exist. 
Two of them are [Paraview](http://www.paraview.org/) and [Visit](https://wci.llnl.gov/simulation/computer-codes/visit/). Ef comes with Paraview 'plugin'.
Install Paraview and create a link from Paraview macros directory to 'paraview/ef.py' script in 
Ef distribution.

```bash
sudo apt-get install paraview
mkdir -p ~/.config/ParaView/Macros
ln -s your-ef-dir/paraview/ef.py ~/.config/ParaView/Macros/ef.py
```

### Arch Linux Installation
```sh
sudo pacman -Sy git boost hdf5-openmpi wget python2 python-h5py-openmpi
git clone http://github.com/epicf/ef
cd ef
git checkout master-arch-install # or `git checkout dev-arch-install` 
sh arch_install_petsc.sh # install PETSc into your-ef-dir/lib/
make
```


### Note on Installation on HPC Clusters

Some libraries might be missing in the system.
You'll have to either contact system administrator to install all missing libraries system-wide, or to install them locally (which is more likely). The [following script](https://github.com/noooway/epicf/blob/hydra-version/hydra_install_deps.sh), used on Scientific Linux, might be usefull.

Before compilation, you'll have to specify pathes to these libraries in Makefile.
Example Makefile is [attached](https://github.com/noooway/epicf/blob/hydra-version/Makefile).

Before running the program, you have to ensure that libraries you installed are seen in LD_LIBRARIES_PATH.
This requires exporting them each time you log in into system:

```bash    
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:${HOME}/petsc/opt/lib/
```
-->