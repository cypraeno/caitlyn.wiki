### [Home Page](https://github.com/Astro-Monkeys/caitlyn/wiki)

### [Contribution Best Practices](https://github.com/Astro-Monkeys/caitlyn/wiki/Contribution-Best-Practices)

# Welcome!
Welcome to the Developer's Standard page for the Caitlyn Renderer. Here, we placed all information you would need to get started on development. 

**If you are a new developer,** go ahead and read the section below titled 'Getting Started'.

**If you are an existing developer,** you can check the below sections about docker development and local building. Furthermore, consult the linked page titled 'Contribution Best Practices'.

# Getting Started
To get started with development, we recommend that you read through Peter Shirley's Book 1, which is linked in the `README.md`. It's a short read, and it covers all the basic concepts of what raytracing is, and the basic structure of how Caitlyn's code works. If you have any questions, don't hesitate to reach out!
Pull a stable version of the main branch and play around with it until you feel like you have a basic understanding of everything. 
After that, we recommend that you check out any of the following to get started:
- Any open branches (each dedicated to a certain feature you can help with)
- Open THREADS (under the Issues)
- Helping check code for open pull requests.


# Other Help (Non-stable)
## [BETA] Setting up Docker Development
We currently use Docker to provide portable build environments. You can pull the latest image to test by using:
`docker pull connortbot/caitlyn-mcrt:latest`

Images are updated on new branches and major commits. They are all tested before uploading, so they should be stable. If they are not, let a contributor know. A list of the images on the repo can be found [here](https://hub.docker.com/repository/docker/connortbot/caitlyn-mcrt/general).

**NOTE:** The docker development branch has not been merged. Thus, this is only relevant to the `cmake-sdl-overhaul` branch. For simple development on the stable version, you may just pull the main branch.

## [DEPRECATED] Setting up Local Development and Build Environment
NOTE: THE BELOW INSTRUUCTIONS WERE LAST UPDATED MAY 8TH, 2023. Caitlyn currently is being developed on Docker through Linux imaging. The following instructions are inconsistent, and are only if you really want to compile locally.

Caitlyn uses CMake to build execs and `vcpkg` to manage dependencies. The CMake files and vcpkg manifests are included in the repository, so you simply have to pull.
For most installations, or if you've already configured the standard compilers (e.g gcc, gc++) on your machine, you can simply follow the steps below. Please ensure that you are using the **latest versions of CMake, vcpkg, MSYS2, MinGW, etc.**.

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
ATTENTION: AS OF MAY 8TH, THESE  NO LONGER EXIST.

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