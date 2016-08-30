# MakeBuilder


## What is it?

MakeBuilder is designed to help writing CMakeLists.txt in C/C++ projects.

## Key-Concepts

* Helping make a muiti-platform project via using 'CMake'
* Every single directory is a module.
* A module has its own type like executable, static-library, ... etc.
* MakeBuilder builds source files tree from directory structure.
* Can produce CMakeLists.txt or something else based on its source files tree.

# How to build?

* First, install the latest 'CMake'. https://cmake.org
* Change directory to the root directory of MakeBuilder.

ex)
$ cd MakeBuilder

* Make a directory(vs_solution) where project files would be stored.

ex)
$ mkdir vs_solution
$ cd vs_solution

* Run 'CMake'

usage)
$ cmake -H<project root dir> -B<dir where project file will be stored>

ex)
$ cmake -H../ -B./