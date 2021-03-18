## Introduction
This tutorial will walk you through creating a simple TUI using the SwearJar library. It will cover the basics of `Windows`, [[Layouts|LayoutWidget]] and some basic `Widgets`.

> All the code can be found in the `examples\fortune-cookie` directory

We'll be building a Fortune Cookie app with a button which when pressed will display a random piece of wisdom.

## Setting up SwearJar
See the [[Getting Started]] guide on how to set up SwearJar for your system.

## Setting up the project
Start with a new file, called `main.cpp` and put the following boilerplate:
```cpp
int main() {
    SwearJar::Screen screen(new SwearJar::CursesWrapper());
    screen.initialize();

    screen.run();
}
```

## Creating the Window
In the [[Getting Started]] guide, we used a generic `Window` and added all the `Widgets` to it inline. While that's quick to do, it's not very re-usable and more suited to an iterative programming approach, rather than an object-oriented one.

In this example, we will create a dedicated `Window`, which contains all our widgets.

### `fortune_window.h`
Create a new file, called `fortune_window.h` and add the following:
```cpp
#pragma once // or your preferred include guard syntax

#include <swearjar.h>

class FortuneWindow : public SwearJar::Window {
public:
    explicit FortuneWindow(SwearJar::Screen& screen);
};
```

This just creates a `FortuneWindow` which derives from `SwearJar`'s `Window` class.

### `fortune_window.cpp`
Then create a new `fortune_window.cpp` file and put in the following:
```cpp
#include "fortune_window.h"
FortuneWindow::FortuneWindow(SwearJar::Screen& screen) : Window(screen) {
    //
}
```

Go back to your `main.cpp`. You'll need to include the header via `#include` at the top and then actually create the `Window`. You do this, by asking the `screen` object to instantiate it for you. This ensures that the `Window` is properly registered and will receive keyboard/mouse updates, render requests, etc.

```cpp
#include "fortune_window.h"

int main() {
    SwearJar::Screen screen(new SwearJar::CursesWrapper());
    screen.initialize();

    auto& window = screen.createWindow<FortuneWindow>();

    screen.run();
}
```

That's it for `main.cpp`, we won't need to come back to it again.

You can now compile and run your program. You'll notice that it doesn't do a whole lot, but we've already set the basis for all the really interesting bits.

## Layouts
At this point, the window is just completely blank and does nothing. That's not very useful, so let's add some widgets.

`Widgets` are added to the `baseWidget` of the `Window`. The `baseWidget` is a [[LayoutWidget]], which means it doesn't display anything by itself, but rather holds a collection of other widgets and renders those. Depending on how it is set up, it can display the list of widgets tiled horizontally, vertically or each at a fixed point. 

To take full advantage of `SwearJar`'s automatic resizing functionality, it is best to stick with the two dynamic layout options. This allows widgets and groups of widgets to grow and shrink as needed always taking up the same proportion of the screen. 

To make Layouts more useful, you can use [[Spacer Widgets|LayoutWidget#spacerwidget]], which do not display anything by themselves, but will take up a given proportion of the screen. So for example to have a widget be centered horizontally on the screen, you would put a `Spacer` either side. The dynamic layout algorithm will make them both the same size and your widget will be sandwiched between them.

Put the following in the constructor for your `FortuneWindow` class:
```cpp
    baseWidget().alignment(SwearJar::LayoutWidget::Alignment::Horizontal);

    baseWidget().addSpacer();
    auto& label = baseWidget().createWidget<SwearJar::Label>("Label");
    label.text(L"Hello");
    baseWidget().addSpacer();
```

Build and run the code and you'll see that the word "Hello" is now centred horizontally (but still pushed up to the top of the screen). To make the Label centered vertically as well, we'll need to put another [[LayoutWidget]] in between the `baseWidget` and the `Label`. That way, the `baseWidget` centers all of its content horizontally. Then within that content, another [[LayoutWidget]] centers its content vertically and its content will be the `Label` and the `Button`.

## Adding Widgets
To make this a little easier, we'll create a new member function on the `FortuneWindow` class called `init_widgets()`. The name is completely arbitrary. Your code then looks like this:

```cpp
FortuneWindow::FortuneWindow(SwearJar::Screen& screen) : Window(screen) {
    baseWidget().alignment(SwearJar::LayoutWidget::Alignment::Horizontal);

    baseWidget().addSpacer();
    init_widgets();
    baseWidget().addSpacer();
}

void FortuneWindow::init_widgets() {
    auto& vertical = baseWidget().createWidget<SwearJar::LayoutWidget>("Vertical");
    vertical.alignment(SwearJar::LayoutWidget::Alignment::Vertical);

    vertical.addSpacer();
    auto& label = vertical.createWidget<SwearJar::Label>("Label");
    auto& separator = vertical.createWidget<SwearJar::Label>("Separator");
    auto& button = vertical.createWidget<SwearJar::Button>("Button");
    vertical.addSpacer();
}
```

You'll notice that we now create a [[LayoutWidget]] called "Vertical" first, change its alignment to be vertical and then add `SpacerWidget`s to it. The Label (and the other Widgets) are now created on the reference to this widget (called `vertical`). This way you can nest `LayoutWidgets` and other `CollectionWidgets` as deeply as you like.

We've now added two `Label`s and a `Button`. Both are blank at the moment so if you run this, you'll still see a mainly empty screen. You might be wondering what the "Separator" lable is for. It's purely for aethetic purposes, it will remain blank and simply give a quick way to separate the label with the wisdoms from the button.

## Adding actions
The `Widget`s have been created and now we'll make them do something and actually be useful. Underneath the above code in the `init_widgets()` function, add the following:

```cpp
label.text(L"Press the button to receive wisdom");
button.text(L"Get New Fortune");
```

If you compile and run your program, you should now see the label and button nicely centered on the screen with their respective texts. You can even click the button (or hit <Return>) when it is selected, but nothing happens yet. So let's change that by adding the following underneath:

```cpp
button.onPressed = [&label](SwearJar::Button& b) {
    label.text(L"Big journeys begin with a single step");       
};
```

Try it out! When you press the button now, the label's text should change and show you some wisdom. The `onPressed` property holds the action handler for that particular event. `SwearJar` takes care of figuring out mouse positions, clicks and key presses, the above is all you need to react to these events.

## Next steps
Take a look at the complete code in the `examples\fortune-cookie` directory. It is fully commented and a bit more feature rich, actually showing multiple, random fortunes. 

Here are some things to try: 
- Add a new button to clear the label again
- Put the new button side-by-side with the other one
- Put a gap between them
- Try to make the text colourful by using the `fgColor()` property on the Label
