## Setup

For now, you need to setup [cocos2d-x](https://github.com/cocos2d/cocos2d-x), to install all required libraries.

Also, libstappler requires [libjpeg](http://www.ijg.org/) 9. If your system uses libjpeg 8 or older, you should install libjpeg 9 package or build it from source.

After all libraries is installed, you can just call `make` from stappler's distribution root.

## Toolkit variants

For Linux, there are four variants of library. The goal is to achive single-technology approach in application development, when all tools, and application itself, are built with single API. You can do command-line apps, data processing apps and so with stappler toolkit, just use another build variant.

### libmaterial (material)

It's primary option, full libstappler and libmaterial. Libmaterial is GUI toolkit, based on libstappler, that allow you to create applications with [Material](https://www.google.com/design/spec/material-design/introduction.html)-like design.

Toolkit option name is **material**

Makefile target is **libmaterial**

### libstappler (stappler)

If you need only application toolkit, without GUI toolkit, you can use libstappler separately.

Toolkit option name is **stappler**

Makefile target is **libstappler**

### libcli

libcli - minified stappler toolkit, that suitable for command-line applications. There is no graphics and nodes, but data types, storage and networking is available.

Toolkit option name is **cli**

Makefile target is **libcli**

### libspmin

libspmin - smallest and simpliest version of stappler toolkit, that contains only data types, string and filesystem manipulations. There is no cocos2d-x injections. It's useful for data-processing command-line tools.

Toolkit option name is **spmin**

Makefile target is **libspmin**

## Makefiles

You can use stappler as a shared library, or you can integrate your code into stappler's build system with specific makefile.

    STAPPLER_ROOT = path/to/stappler
    LOCAL_ROOT = . # root for your sources and includes

    # dir to store output files (object files, libraries, executables)
    LOCAL_OUTDIR := proj.linux/build 

    # your application executable (if you build an executable)
    LOCAL_OUTPUT_EXECUTABLE := $(LOCAL_OUTDIR)/myapp

    # your library (if you build a library)
    LOCAL_OUTPUT_LIBRARY := $(LOCAL_OUTDIR)/mylib.so
    
    # toolkit to use (material|stappler|cli|spmin)
    LOCAL_TOOLKIT := material

    LOCAL_CFLAGS :=  # additional flags for compiler
    LOCAL_LIBS :=  # additional flags for linker
    
    # recursive source dirs (all *.c and *.cpp in this dirs will be compiled
    LOCAL_SRCS_DIRS :=  Classes/GUI Classes/Tools

    # single files to compile
    LOCAL_SRCS_OBJS := Classes/AppDelegate.cpp

    # recursive include directories
    LOCAL_INCLUDES_DIRS := Classes

    # single include directories
    LOCAL_INCLUDES_OBJS := 

    # you can define custom main file, if you build an executable
    # if you want to use default main file (platform/linux/SPMain.cpp), you should not define LOCAL_MAIN
    # default main file is allowed only in _material_ and _stappler_ toolkits 
    # LOCAL_MAIN := main.cpp  

    .local_prebuild:
       @echo "You can specify additional prebuild actions here"

    # this make script contains rules to build your local files with stappler library
    include $(STAPPLER_ROOT)/make/local.mk
