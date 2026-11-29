## Overview
A simple yet powerful OpenGL and OpenGL ES abstractor to heavily simplify creating graphical applications.
## Features
- Simple and intuitive API
- Low overhead abstraction
- Extensive error checking
- Compiles in standard C89
- Supports OpenGL 3.3+ (3.0+ with extensions) and OpenGL ES 3.0+ contexts
## Building
The provided CMake file can be used to create a static library and build the test program (requires GLFW). You can alternatively compile the source file alongside your own program and include the header.
```bash
git clone https://github.com/mahdialmusaad/mgl
cd mgl
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build --config=Release
```
