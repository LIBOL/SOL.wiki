Installation
===========================================================================

LIBSOL features a very simple installation procedure. The project is managed by
**CMake**. There exists a **CMakeLists.txt** in the root directory of
LIBSOL. Note that all the following are tested on "*CMake 2.8.12*". Lower versions
of cmake may work, but are not ensured.

##Getting the code

The latest version of LIBSOL is always available via "github" by invoking one
of the following:

```bash
# For the traditional ssh-based Git interaction:
$ git clone git://github.com/LIBOL/LIBSOL.git

# For HTTP-based Git interaction
$ git clone https://github.com/LIBOL/LIBSOL.git
```

## Installation on Linux/Unix/MacOS

The following steps have been tested for Ubuntu 14.04,  Centos 6.6 (with "devtoolset-2" installed for the latter one), and OS X 10.10, but should work with other Unix
like distributions as well, as long as it provides a "C++11" compiler.

### Required Packages

  - g++(>=4.8.2) or clang++(>=3.3);
  - CMake 2.8.12 or higher;
  -  Python 2.7 (required for python wrappers, otherwise optional)


### Build from source

1. Navigate to the root directory of LIBSOL and  create a temporary directory  to put the generated project files, as well the object files and output binaries.

```bash
$ cd LIBSOL && mkdir build && cd build
```

2. Generate and build the project files.

```bash
$ cmake ..
$ make -j
$ make install
```

3. For Xcode users, the command is:

```bash
$ cmake -G"Xcode" ..
```

By default, LIBSOL will be installed in the directory "*LIBSOL/dist*". If you want to change the installation directory, set the "**PREFIX**" variable when using "cmake".

```bash
$ cmake -DPREFIX=/usr/local ..
```

## Install on Windows

The following steps have been tested on Visual Studio 2013  and Visual Studio 2015. Lower versions of Visual Studio do not provide full support of C++11 features.

### Required Packages

  - Visual Studio 2013, 2015, or higher
  - CMake 2.8.12 or higher
  - Python 2.7 (required if you want to use the python wrappers)

### Build from source

1.  Navigate to the root directory of LIBSOL and  create a temporary directory  to put the generated project files, as well the object files and output binaries. Then follow either Step 2 or Step 3.

2.  Install with CMake GUI.

  1. Open **cmake-gui.exe**, set "where is the source code" and "where to build the binaries". ![](gui_path.png)

  2. Click **Configure** and select compiler. ![](select_compiler.png)

  3. After finish configuration, click **Generate**. ![](cmake_configure.png)

  4. Open **LIBSOL.sln**, Rebuild the **ALL_BUILD** project and then build the **INSTALL** project. ![](rebuild.png) ![](install.png)

3. Install from command line.

Before this step, you should make sure that **cmake** is in the environment path or set environment path manually as step (3) shows.

  1.  Search **cmd** in "*Start Menu*" and open it.

  2.  Navigate to the root directory of LIBSOL and  create a temporary directory  to put the generated project files, as well the object files and output binaries.

```bash
$ cd LIBSOL && mkdir build && cd build
```
  3. If **cmake** is not in environment path, add by executing the following command:

```bash
$ set path=<path_to_cmake>;%path%
```

  4. Generate Visual Studio Projects. Example code for Visual Studio 2013, 2015 and their **64-bit** versions are as the following shows:

```bash
#Generate Visual Studio 2013 Projects
$ cmake  -G "Visual Studio 12 2013" ..
#Generate 64-bit Visual Studio 2013 Projects
$ cmake  -G "Visual Studio 12 2013 Win64" ..
#Generate Visual Studio 2015 Projects
$ cmake  -G "Visual Studio 14 2015" ..
#Generate 64-bit Visual Studio 2015 Projects
$ cmake  -G "Visual Studio 14 2015 Win64" ..
```
  5. Open **LIBSOL.sln**, Rebuild **ALL_BUILD** project and then build **INSTALL** project.

## Install Python Wrappers

To install python wrappers:

```bash
$ cd LIBSOL/python && pip install -r requirements.txt
```
**Known Issues of Python Wrappers**:

- The wrappers are tested on Windows with Anaconda python distribution.

- On MacOS, the default python is not a framework build.  Seems matplotlib does not work properly. See [here](http://matplotlib.org/faq/virtualenv_faq.html) for more details. We recommend the Anaconda python distribution.

- On MacOS, if you met the 'Value Error: unknown locale: UTF-8' error, fix by:

```bash
$ export LC_ALL=en_US.UTF-8
$ export LANG=en_US.UTF-8
```

**Note**: Both 32-bit and 64-bit programs are ok to build and run. But if users want to use the python wrapper, it's required that the architectures of ``python`` and LIBSOL are the same, i.e., 64-bit ``python`` can only use 64-bit LIBSOL, 32-bit ``python`` can only use 32-bit LIBSOL.

