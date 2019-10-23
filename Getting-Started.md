# Getting Started
SwearJar has no dependencies beyond `ncurses` itself, so you can get up and running quickly. The following sections will walk you through the whole process of creating your first "Hello World" application from scratch.

> This guide is aimed at Ubuntu, but should work for any reasonably modern distribution

## Pre-requisites
If you haven't already, you'll need to download the following:
* `software-properties-common` for some basic tools
* `build-essential` as the name implies, a package that is essential for building code
* `libncursesw5-dev` which is the _wide_ version of `ncurses` and includes Unicode support
* `git` for cloning the repository
* `cmake` for the build system
* `g++` for actually compiling and linking the code

On Ubuntu, you can do that by running the following:

```bash
sudo apt-get update && sudo apt-get install -y software-properties-common build-essential libncursesw5-dev git cmake g++
```

## Getting the source
Go to the directory where you would like to keep your projects and run the following:

```bash
git clone https://github.com/pkuehne/swearjar.git
```

This will create a subdirectory for the `swearjar` repository.

## Building the library
This is very straightforward, as `cmake` takes care of all configuring and building.

```bash
cd swearjar # Go into the swearjar directory if you haven't done so already
mkdir -p build && cd build # Create a build directory and go there
cmake .. # Configure the project
make # Build everything
sudo make install # Install the library and headers in system directories
```
That's it! Now the swearjar library is available on your system for any project to use

