# Compiling
The FireNET is based on cmake for the compilation. In order to build the executable, you have to open a terminal and follow these steps:

```bash
# Clone the project
git clone https://github.com/afrostalin/FireNET.git
# Go inside the the project directory
cd FireNET
# Create a build directory and move into it
mkdir build && cd build
# Generate the Makefile using CMake
cmake .. 
# Build the library
make
```