# autotools-unitest 0.3.0 Release Notes

Date: 2015-11-25

# Download

Download Link:

http://github.com/downloads/eiichiroi/autotools-unittest/autotools-unittest-0.3.0.tar.gz

# Overview

Added three build rules:

## To measure coverage:

```
$ ./configure —enalbe-coverage && make coverage
```

**Note: lcov must be installed if you want to use this**

## To check coding style by cpplint:

```
$ make check-style
```

**Note: python must be installed if you want to use this**

## To generate documents by doxygen:

```
$ make doxygen-doc
```

**Note: doxygen must be installed if you want to use this**

# Fixes

* Fixed change_project_name.sh to run on MacOS(BSD environments)
* Added .gitignore to ignore auto generated files
* gtest and gmock are updated to 1.7.0
* Fixed build scirpts for automake >= 1.12
* configre script output some environments variables(CXX, CXXFLAGS, etc.)
* Makefile.am are merged into one file(It is not to execute recursively)
* "make dist” compose some needed scirpts(autogen.sh, change_package_name.sh)

# New Feature

* Support to meature coverage(./configure —enable-coverage && make coverage)
* Support to check coding style by cpplint(make check-style)
* Support to generate document by doxygen(make doxygen-doc and see doc sub-directory)
* Support to build the project in C++11(default is disabled, see configure.ac)
