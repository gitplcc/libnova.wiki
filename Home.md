# Fork objetives

- Update to CMake 3 (3.16+).
- Create package configuration files to support `find_package()` usage.
- Substitute POSIX & GNU functions with C11 standard functions whenever possible.
- Substitute obsoleted POSIX functions.
- Split tests into individual unit tests (Unity test framework used).

# Building and installation

## Configuration

If source has been cloned/extracted to `my_project_dir` folder, to
configure to install in `/usr/local` execute:

```
cd my_project_dir
cmake -B build -DCMAKE_BUILD_TYPE=Release
```

To configure to install in `/usr` execute:

```
cd my_project_dir
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr
```
## Building library

To build execute:

```
cmake --build build
```

## Checking compiled library

Tests can be run executing:

```
ctest --test-dir build --rerun-failed --output-on-failure
```

## Installation

```
sudo cmake --build build --target install
```

# Using library in CMake projects

## Library installed in system

Library can be used in a CMake project adding these setences to CMakeLists.txt:

```
find_package(Nova 0.16 REQUIRED)

add_executable(my_executable my_executable.c)
target_link_libraries(my_executable Nova::libnova)
```

## Library as a submodule/subdirectory

If libray is located in the project source tree, in `extern/libnova`
folder for example, change `find_package` to `add_subdirectory`:

```
add_subdirectory(extern/libnova)

add_executable(my_executable my_executable.c)
target_link_libraries(my_executable Nova::libnova)
```

# Tested platforms and compilers

- Platforms: Debian 10 (arm7hf, x86_64), Debian 11 (arm7hf, x86_64), Cygwin64, Windows 10.
- Compilers: GCC 8.3, GCC 11.3, MINGW64, MSVC 17.
