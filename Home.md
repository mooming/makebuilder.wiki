# MakeBuilder


## What is it?

MakeBuilder is designed to help writing CMakeLists.txt in C/C++ projects.

## Key-Concepts

* Helping make a muiti-platform project via using 'CMake'
* Every single directory is a module.
* A module has its own type like executable, static-library, ... etc.
* MakeBuilder generate a tree of source files based on its directory structure.
* Can produce CMakeLists.txt or something else based on its source files tree.

# How to build it?

* First, install the latest 'CMake'. https://cmake.org
* Change directory to the root directory of MakeBuilder.

ex)
$ cd MakeBuilder

* Make a directory(vs_solution) where project files would be stored.

$ mkdir vs_solution
$ cd vs_solution

* Run 'cmake ../' or

We can set path where project files shall be generated with cmake options.

usage)
$ cmake -H<project root dir> -B<dir where project file will be stored>

ex)
$ cmake -H../ -B./


If you have any question, please let me know.

Contact) mooming.go@gmail.com