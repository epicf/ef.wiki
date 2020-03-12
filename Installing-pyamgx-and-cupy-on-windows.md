# pyamgx and cupy on windows
Step-by-step install guide, works on Windows 10

## Requirements

python >=3.6,<=3.7

### CUDA

Use [CUDA 10.1.105 ](https://developer.nvidia.com/cuda-10.1-download-archive-base)

AMGX needs a fix for (internal) CUDA sparse matrix change: https://github.com/NVIDIA/AMGX/issues/75 to use newer versions (10.1.168 should work too, but was not tested).
**_TODO: check that it was fixed_**

### Cmake
https://cmake.org/download/

### Compiler
Use [Visual Studio 2017](https://visualstudio.microsoft.com/vs/older-downloads/), AMGX does not compile with VS2019: https://github.com/NVIDIA/AMGX/issues/79

### scipy and cython
`pip install scipy cython`

## Build/install

### cupy
Just `pip install cupy-cuda101`

### AMGX
See also https://github.com/NVIDIA/AMGX#-building
1. From empty AMGX build dir (for example AMGX/build):
  - in powershell `& "C:\Program Files\CMake\bin\cmake.exe" -G "Visual Studio 15 2017 Win64" ..`
  - in cmd `"C:\Program Files\CMake\bin\cmake.exe" -G "Visual Studio 15 2017 Win64" ..`
2. Open build/AMG.sln in VS 2017
3. Switch build configuration from Debug to Release (https://github.com/NVIDIA/AMGX/issues/43)
4. Build solution (TODO: find minimal necessary projects, maybe just amgx_core or amgx.sh is enough)

### pyamgx
See also https://pyamgx.readthedocs.io/en/latest/install.html
1. in setup.py comment out lines 42-44 (`runtime_library_dirs = ...`): https://github.com/shwina/pyamgx/issues/16
2. in setup.py add in setup arguments (line 54) `data_files=[('lib\\site-packages\\', [AMGX_BUILD_DIR + "\\amgxsh.dll"])]`
3. in cmd 
  1. don't forget to activate your ef_python venv
  2. `SET AMGX_DIR={{your AMGX source dir}}`
  3. `SET AMGX_BUILD_DIR={{your AMGX build dir}}\Release`
  4. pip install {{your pyamgx dir}}
