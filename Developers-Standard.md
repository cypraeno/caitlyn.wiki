[Home Page](https://github.com/Astro-Monkeys/caitlyn/wiki)


This page is for anyone contributing to Caitlyn or forking the repository. 

Sections:
- Setting up Development and Build Environment
- Push Excludes

## Setting up Development and Build Environment
Caitlyn uses CMake to build execs and `vcpkg` to manage dependencies. The CMake files and vcpkg manifests are included in the repository, so you simply have to pull.
For most installations, or if you've already configured the standard compilers (e.g gcc, gc++) on your machine, you can simply follow the steps below. Please ensure that you are using the **latest versions of CMake, vcpkg, MSYS2, MinGW, etc.**.

If you are on MacOS, you probably have compilers natively installed. If you have Linux, some of these instructions may not be applicable, as we do not have any active developers using Linux as their main OS. Thus, if you have any information for the wiki, please contact a contributor.

The following instructions, however, are for all platforms.

#### Creating makefiles
**IMPORTANT NOTE:** Please install the following versions:
- CMake 3.26.x
- vcpkg 2023-04 + (i.e after April 2023)
- SDL2 2.26.x (although this is already in the manifest)
When in doubt, just install the latest versions ;)

1. Install [CMake](https://cmake.org/install/) and follow the appropriate installation instructions listed for your OS. Ensure that you add it to your PATH variable.
2. Install [vcpkg](https://vcpkg.io/en/getting-started.html) by following steps 1-2. Then, run `vcpkg integrate install` (might need to be `./vcpkg` instead) and keep note of the system path. 
You will get an output like `-DCMAKE_TOOLCHAIN_FILE=[path to vcpkg]/scripts/buildsystems/vcpkg.cmake`. Copy down the `[path to vcpkg]`.
3. Two files have already been included for a very easy setup: `ENV_UNIX.sh` and `ENV_WIN.bat`, for Mac/Linux and Windows respectively. Ensure that you have run permissions, and from *within the cloned repository* run the script after replacing the path with your own from step 2.

If everything goes accordingly, you should have the necessary build files and makefile. You can run `make`, `mingw32-make`, or whatever `make` that you are using. If you do not, there may be other problems with what you have installed, and that's okay!

We **highly suggest** that you follow the dependency and environment components outlined below. If you already have variations, you may need to modify your respective .bat and .sh file.

#### Windows Instructions (Extra)
1. Install [MSYS2](https://www.msys2.org/). Run the installer and follow the instructions. 
2. Open the MSYS2 terminal (either MSYS2 MinGW 32-bit or MSYS2 MinGW 64-bit, depending on your target architecture) and update the package database and core system packages: `pacman -Syu`
3. Run `pacman -Su`. This will close and reopen the terminal to register the updates.
4. Install the compilers and other build tools:
For 64-bit architecture: `pacman -S mingw-w64-x86_64-toolchain`
For 32-bit architecture: `pacman -S mingw-w64-i686-toolchain`
This will install the MinGW compiler.
Finally, run `pacman -S base-devel git` to get the other build tools.


## Push Excludes
Do NOT push:
- Image outputs of the renderer
- VSCode setting files.
- `/build`
- Copies of the executable