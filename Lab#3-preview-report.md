# Lab 3 Kernel Recompilation and Root Filesystem Modification
# Topics
1. Cross-compiler tool chains
2. CMake

# Introduce the Cross-compiler tool chains

### introduction
  A cross compiler is a compiler capable of creating executable code for a platform other than the one on which the compiler is running. For example, a compiler that runs on a Windows 7 PC but generates code that runs on Android smartphone is a cross compiler.

  A cross compiler is necessary to compile for multiple platforms from one machine. A platform could be infeasible for a compiler to run on, such as for the microcontroller of an embedded system because those systems contain no operating system. In paravirtualization one machine runs many operating systems, and a cross compiler could generate an executable for each of them from one main source.

### relate parts of our lab
  The fundamental use of a cross compiler is to separate the build environment from target environment which is very useful in our embedded system.
  In the embedded system, our device has extremely limited resource and it is not powerful enough to run a compiler or a file system and Since debugging and testing may also require more resources than are available on an embedded system, cross-compilation can be less involved and less prone to errors than native compilation.
   
# Introduce the CMake
 
### introduction
 CMake is cross-platform free and open-source software for managing the build process of software using a compiler-independent method.
  It is designed to support directory hierarchies and applications that depend on multiple libraries and used in conjunction with native build environments such as make, Apple's Xcode, and Microsoft Visual Studio. It has minimal dependencies, requiring only a C++ compiler on its own build system.

  CMake can handle in-place and out-of-place builds, enabling several builds from the same source tree, and cross-compilation. The ability to build a directory tree outside the source tree is a key feature, ensuring that if a build directory is removed, the source files remain unaffected.

### question about the topic or our lab
  Why CMake require C++ compiler rather than another type of compiler on its own bulid system?
  