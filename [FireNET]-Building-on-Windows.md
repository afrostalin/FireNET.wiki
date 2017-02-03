# Before compiling
* Go to 3rd folder and unpack 3rd.7z archive

# Compiling
This documentation aims to provide the building steps for a Windows environment containing the following tools:
* Appropriate terminal/shell
* Git (throw command-line)
* CMake (throw command-line)
* VS 2015+

The FireNET is based on `cmake` for the compilation. In order to build the executable, you have to open a terminal and follow these steps:

```bash
# Clone the project
git clone https://github.com/afrostalin/FireNET.git
# Go inside the the project directory
cd FireNET
# Create build folder and go inside it
mkdir build && cd build
# Generate the Makefile using CMake
cmake .. -G "Visual Studio 14 2015 Win64"
```

This will generate a `FireNET.sln` file (that is, a Visual Studio solution).
* Open this file with Visual Studio.
* Build the solution in the configuration (Debug, Release, ...) of your choice.

# After compiling
* Go to FireNET/tools and run "BuildDeployer"
* Set system name and build type
* After deployment close "BuildDeployer"