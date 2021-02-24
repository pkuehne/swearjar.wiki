# Install SwearJar
SwearJar has no dependencies beyond `ncurses` itself, so you can get up and running quickly. The following sections will walk you through creating your first "Hello World" application from scratch using SwearJar.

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

## Creating the project
First thing to do is to go where you keep your code and create a new directory for your `hello-world` application:

```bash
mkdir hello-world && cd hello-world
```

## Configuring `cmake`
If you are not familiar with it, `cmake` is a system for defining how an application should be built. It can be a little complicated to set up the first time, but like projects its best to use it right from the start.

We will only have a single source file in this project `main.cpp` which we will write in a moment. First, create a new file called `CMakeLists.txt` and put the following into it:

```cmake
cmake_minimum_required (VERSION 3.13)

# Set some basic information about the project
project (HelloWorld
        VERSION 0.0.1
        DESCRIPTION "Hello World example"
        LANGUAGES CXX
        )

# Which version of C++ to use, SwearJar needs C++14
set(CMAKE_CXX_STANDARD 14)

# This makes debugging and IDEs a bit nicer
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Use the FetchContent module to automatically download SwearJar
include(FetchContent)
FetchContent_Declare(
        SwearJar
        GIT_REPOSITORY https://github.com/pkuehne/swearjar.git
        GIT_TAG        development
        )

# This turns off SwearJar's unit tests and examples
option(SJ_BUILD_TESTS OFF)
option(SJ_BUILD_EXAMPLES OFF)

# Automagically make swearjar available
FetchContent_MakeAvailable(SwearJar)

# Our executable is only has one source file
add_executable(hello-world main.cpp)

# Link the swearjar library (and automatically add its dependencies)
target_link_libraries(hello-world swearjar)
```

That seems like a lot, but it makes the whole build very simple. We need to create the `main.cpp` file (we will fill it in just a moment). `cmake` uses "out-of-source" builds, basically all generated files go into a separate sub-directory. It can be called anything, but usually is names "build".

```bash
touch main.cpp
mkdir build && cd build
cmake ..
```

That's it! Your project is configured and ready to build. But first, we need to write it!

## Hello World
This example can also be found in the `examples` folder in the repository.

Edit the `main.cpp` file and put in the following contents:
```cpp
#include <swearjar.h>

int main() {
    namespace SJ = SwearJar;
    SJ::Screen screen(new SJ::CursesWrapper());
    screen.initialize();

    auto& window = screen.createWindow<SJ::Window>();
    auto& label = window.baseWidget().createWidget<SJ::Label>("Label");
    label.text(L"Hello World 👋");

    screen.run();
    return 0;
}
```

## Build and run
Save the file and then run the following to build the file
```bash
cd build
make
```

and then run the result via:

```bash
./hello-world
```

You should see the words "Hello World" in the top-left corner of the screen. Press any key to quit the program.
