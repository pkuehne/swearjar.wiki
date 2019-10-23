# Install SwearJar
SwearJar has no dependencies beyond `ncurses` itself, so you can get up and running quickly. The following sections will walk you through the whole process of installing the library and then creating your first "Hello World" application from scratch.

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

## Hello World
This example can also be found in the `examples` folder in the repository.
Create a new directory where you keep your projects and name it whatever you like or just `hello-world`.
```bash
mkdir hello-world && cd hello-world
```

Edit a new file called `main.cpp` with the following contents:
```cpp
#include <swearjar/swearjar.h>

int main() {
    using namespace SwearJar;
    Screen screen(std::make_shared<SwearJar::CursesWrapper>());
    screen.initialize();
    screen.unhandledKeys = [&screen](KeyEvent event) { screen.quit(); };

    auto& window = screen.createWindow<Window>();
    auto& label = window.baseWidget().createWidget<Label>("Label");
    label.text(L"Hello World 👋");

    screen.run();
    return 0;
}
```

## Build and run
Save the file and then run the following to build the file
```bash
g++ -o hello-world main.cpp -lswearjar -lncursesw
```

and then run the result via
```bash
./hello-world
```

You should see the words "Hello World" in the top-left corner of the screen. Press any key to quit the program.
