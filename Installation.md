1) Install the development tools ( compilers, git, etc... )
On Debian GNU/Linux:

2) Install necessary libraries( boost, petsc, hdf5 ):

3) Obtain the sources:
git clone https://github.com/epicf/epicf

4) Compile:
cd epicf-dir 
make 


Note on installation on HPC clusters:
Some libraries might be missing in the system.
You'll have to either contact system administrator to install all missing libraries system-wide, or to install them locally (which is more likely). The following script might be usefull [link-to-install-script].

After installation you'll have to add libraries to LD_LIBRARIES_PATH:

Finally, before compilation, you'll have to specify pathes to these libraries in Makefile.
Example Makefile is attached [link to Makefile].
