# LayoutWidget

A LayoutWidget is a type of [[CollectionWidget]], which distributes the held Widgets horizontally, vertically or by a fixed position. The first two modes are used to create dynamic, self-adjusting layouts.

> The baseWidget() on each [[Window]] is a LayoutWidget

## Fixed Alignment

This is also the default, though the least recommended option.

```cpp
LayoutWidget l("layout");
l.alignment(LayoutWidget::Alignment::Fixed);
l.createWidget<Label>("example-label", 5, 6);
```

When creating Widgets on a Fixed alignment LayoutWidget, you should set the x and y coordinates during creation. These will be respected and the Widgets won't move after creation unless you manually adjust their x and y coordinates. The LayoutWidget also won't respond to screen size changes.

## Horizontal & Vertical Alignment

These two options are almost identical and will either distribute Widgets horizontally or vertically.

```cpp
LayoutWidget l("layout");
l.alignment(LayoutWidget::Alignment::Horizontal);
l.createWidget<Label>("example-widget");
l.createWidget<Button>("example-button");
```

When creating Widgets, it is unnecessary to set either x or y coordinates. The Widgets will appear top-to-bottom (or left-to-right) in the order in which they were created. Their width (or height) will be set to the LayoutWidget's height minus some margin. Widgets will stretch horizontally (or vertically) based on their `growthFactor`, which is specific to each widget. This allows them to take proportional parts of the screen.

```cpp
LayoutWidget l("layout");
l.alignment(LayoutWidget::Alignment::Horizontal);
auto& label = l.createWidget<Label>("example-widget");
auto& button = l.createWidget<Button>("example-button");

label.growthFactor(5);
button.growthFactor(1);
```

In the above example, the LayoutWidget will try to keep a ratio of 5:1 between the size of the [[Label|LabelWidget]] and the [[Button|ButtonWidget]]. If the growthFactor is 0, the widget will not resize. If no widgets have a growthFactor, the first widget will take all available space. Note that widgets have a minimum size below which they will not shrink.

To control Layouts better and center content, use a SpacerWidget.

## createCenterWidget<T>()

This function is useful if you have just one widget that you want to center within the Layout. For example when you want to place a vertical LayoutWidget within a horizontal LayoutWidget to center content both horizontally and vertically. Rather than creating the SpacerWidgets explicitly, createSpacerWidget will create them dynamically.

> This does not work with Fixed alignment, since it has no use for SpacerWidgets

```cpp
LayoutWidget l("horizontal");
l.alignment(LayoutWidget::Alignment::Horizontal);

LayoutWidget& v = l.createCentralWidget<LayoutWidget>("vertical");
v.alignment(LayoutWidget::Alignment::Vertical);
Label& label = v.createCentralWidget<Label>("welcome");
```

In the above example, the label is now centered both horizontally and vertically on the screen.

## SpacerWidget

A SpacerWidget is a simple Widget, which has a default growthFactor of 1. This means it will take up all the available space on screen not needed by other Widgets. If a LayoutWidget has more than one SpacerWidget, they will equally share the available space, unless their growthFactors have been changed.

To center content, create a SpacerWidget before and after all other Widgets.

```cpp
LayoutWidget l("layout");
l.alignment(LayoutWidget::Alignment::Horizontal);

l.addSpacer()
l.createWidget<Label>("example-widget");
l.createWidget<Button>("example-button");
l.addSpacer()
```

If you have only a single widget, which you want to center, you can also use the createCenterWidget function.

## CenterWrapper

This is a special utility class, which can be used to wrap all the Widgets created on a LayoutWidget with SpacerWidgets. This can help to dramatically improve readability of the code as well as ensuring that the SpacerWidgets end up in the right place.

It's very simple to use. Simply create an instance and pass it the LayoutWidget you want to add your Widgets to. You should do this *before* you add any Widgets.

```cpp
void add_widgets(LayoutWidget& base) {
    CenterWrapper w(base);
    base.createWidget<Label>("example_label");
    base.createWIdget<Button>("example_button");
}
```

The [[Label|LabelWidget]] and [[Button|ButtonWidget]] widgets in the above example will both be centered (vertically or horizontally depending on the LayoutWidget's alignment).
