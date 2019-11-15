## Introduction
This tutorial will walk you through creating a simple TUI using the SwearJar library. It will cover the basics of `Windows`, `Layouts`, some simple `Widgets` and how to deal with things like colours and the mouse.

## Setting up SwearJar
See the [[Getting Started]] guide on how to set up SwearJar for your system.

## Setting up the project
Start with a new file, called `main.cpp` and put the following boilerplate:
```cpp
int main() {
    SwearJar::Screen screen(std::make_shared<SwearJar::CursesWrapper>());
    screen.initialize();

    screen.run();
}
```

## Creating the Window
In the [[Getting Started]] guide, we used a generic `Window` and added all the `Widgets` to it inline. While that's quick to do, it's not very re-usable and more suited to an iterative programming approach, rather than an object-oriented one.

In this example, we will create a new "HelloSwearJar" `Window`, which contains all our widgets.

### `hello_swearjar.h`
Create a new file, called `hello-swearjar.h` and put the following:
```cpp
#pragma once // or your preferred include guard syntax

#include <swearjar/swearjar.h>

class HelloSwearJarWindow : public SwearJar::Window {
public:
    explicit HelloSwearJarWindow(SwearJar::Screen& screen);
};
```

### `hello_swearjar.cpp`
Then create a new `hello-swearjar.cpp` file and put in the following:
```cpp
#include "hello_swearjar.h"
HelloSwearJarWindow::HelloSwearJarWindow(SwearJar::Screen& screen)
                        : Window(screen) {
}
```

Go back to your `main.cpp`. You'll need to include the header via `#include` at the top and then actually create the `Window`. You do this, by asking the `screen` object to instantiate it for you. This ensures that the `Window` is properly registered and will receive keyboard/mouse updates, render requests, etc.
```cpp
#include "hello_swearjar.h"

int main() {
    SwearJar::Screen screen(std::make_shared<SwearJar::CursesWrapper>());
    screen.initialize();

    auto& window = screen.createWindow<HelloSwearJarWindow>();

    screen.run();
}
```

You can now compile and run your program. You'll notice that it doesn't do a whole lot, but you've already set the basis for all the really interesting bits.

## Layouts
As before, `Widgets` are added to the `baseWidget` of the `Window`. The `baseWidget` is a `LayoutWidget`, which means it doesn't display anything by itself, but rather holds a collection of other widgets and renders those. Depending on how it is set up, it can display the list of widgets tiled horizontally, vertically or each at a fixed point. 

To take full advantage of `SwearJar`'s automatic resizing functionality, it is best to stick with the two dynamic layout options. This allows widgets and groups of widgets to grow and shrink as needed always taking up the same proportion of the screen. 

To make Layouts more useful, you can use `Spacer` Widgets, which do not display anything by themselves, but will take up a given proportion of the screen. So for example to have a widget be centered horizontally on the screen, you would put a `Spacer` either side. The dynamic layout algorithm will make them both the same size and your widget will be sandwiched between them.

Put the following in the constructor for your `HelloSwearJarWindow` class:
```cpp
    baseWidget().alignment(SwearJar::LayoutWidget::Alignment::Horizontal);

    baseWidget().addSpacer();
    auto& label = baseWidget().createWidget<SwearJar::Label>("lblHello");
    label.text(L"Hello");
    baseWidget().addSpacer();
```

This makes the Label be centred horizontally (but still pushed up to the top of the screen).