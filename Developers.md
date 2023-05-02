This page is for anyone contributing to Caitlyn or forking the repository. It includes formats for how to make issues, pull branches, naming conventions, and more.

## Setting up Dev Environment
Caitlyn uses CMake to compile executables and `vcpkg` to manage dependencies. The CMake files and vcpkg manifests are included in the repository, so you simply have to pull.
1. Install [CMake](https://cmake.org/install/) and follow the appropriate installation instructions listed for your OS. Ensure that you add it to your PATH variable.
2. Install [vcpkg](https://vcpkg.io/en/getting-started.html) by following steps 1-2. Then, run `vcpkg integrate install` (might need to be `./vcpkg` instead) and keep note of the system path. 
You will get an output like `-DCMAKE_TOOLCHAIN_FILE=[path to vcpkg]/scripts/buildsystems/vcpkg.cmake`. Copy down the `[path to vcpkg]`.
3. Two files have already been included for a very easy setup: `ENV_UNIX.sh` and `ENV_WIN.bat`, for Mac/Linux and Windows respectively. Ensure that you have run permissions, and from *within the cloned repository* run the script after replacing the path with your own from step 2.
4. This will create all the necessary build files within build. You will not need to modify these unless another dependency is added.

Note: Please make it very clear that you have added more dependencies in any other pushes that you do. You also need to add it to the CMake files and the vcpkg.json files (see below)


## Push Excludes
Do NOT push:
- Image outputs of the renderer
- VSCode setting files.
- `/build`
- Copies of the executable