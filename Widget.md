# Widget

## Overview

The `Widget` class in the `hgui::kernel` namespace is a fundamental component designed for creating interactive [graphical widgets](https://en.wikipedia.org/wiki/Graphical_widget) in your application. It serves as a base class for various UI elements, providing features for rendering, input handling, and interactivity. The class can be found in the header file [`Widget.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Widget.h).

## Constructors

- `Widget(const std::shared_ptr<kernel::Shader>& shader, const size& size, const point& position, const color& color)`: Constructs a `Widget` object with the specified rendering [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), and [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color).

- `virtual ~Widget()`: Destructs the `Widget`, releasing associated resources.

## Member Functions

- `const point& get_position() const`: Retrieves the [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point of the widget.

- `virtual void set_position(const point& newPosition)`: Sets the [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point of the widget to the specified `newPosition`.

- `const size& get_size() const`: Retrieves the [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size) of the widget.

- `void bind(const std::variant<inputs, std::pair<buttons, actions>, std::tuple<inputs, buttons, actions>& action, const std::function<void()>& function)`: Binds an [input](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) action  or (...) to a user-defined function, allowing interaction with the widget.

- `void unbind(const std::variant<inputs, std::pair<buttons, actions>, std::tuple<inputs, buttons, actions>& action)`: Unbinds a previously bound [input](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) action  or (...) from the widget.

- `virtual void draw() const = 0`: A pure virtual function that must be implemented by derived widget classes to define the rendering behavior.

## Static Functions

- `static void bind(const std::variant<std::shared_ptr<Widget>, std::string, std::vector<std::string>>& widgets, const std::variant<inputs, std::pair<buttons, actions>, std::tuple<inputs, buttons, actions>>& action, const std::function<void()>& function)`: Binds an [input](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) action  or [inputs combination](https://github.com/Horizon-NTH/HorizonGUI/wiki/Mouse-Manager#custom-types) to a specific widget, a group of widgets, or widgets based on their tags.

- `static void unbind(const std::variant<std::shared_ptr<Widget>, std::string, std::vector<std::string>>& widgets, const std::variant<inputs, std. pair<buttons, actions>, std::tuple<inputs, buttons, actions>& action)`: Unbinds a previously bound [input](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) action  or [inputs combination](https://github.com/Horizon-NTH/HorizonGUI/wiki/Mouse-Manager#custom-types) from one or more widgets.

- `static void active(const std::vector<std::string>& tags = {})`: Activates widgets based on their [tags](https://github.com/Horizon-NTH/HorizonGUI/wiki/Tag-manager), allowing you to specify which group of widgets should be active.

>**Note**: If a widget is not activated, all the binds for this widgets will not be processed.

## Example Usage

```cpp
#include <hgui/header/Widget.h>

// Create a custom widget class that derives from Widget
class MyCustomWidget : public hgui::kernel::Widget {
public:
    MyCustomWidget(const std::shared_ptr<hgui::kernel::Shader>& shader, const hgui::size& size, const hgui::point& position, const hgui::color& color)
        : hgui::kernel::Widget(shader, size, position, color) {
    }

    void draw() const override {
        // Implement custom rendering behavior
        // This function will be called for rendering the widget
    }
};

int main() {
    // Create a shared pointer to a custom shader
    std::shared_ptr<hgui::kernel::Shader> customShader = /* initialize custom shader */;

    // Create a custom widget
    std::shared_ptr<MyCustomWidget> customWidget = std::make_shared<MyCustomWidget>(customShader, hgui::size(100, 100), hgui::point(0, 0), hgui::color(1.0f, 0.0f, 0.0f));

    // Bind an input action to the custom widget
    customWidget->bind(hgui::inputs::OVER, [] {
        // Handle when the mouse is over the widget
    });

    // Unbind an input action from the custom widget
    customWidget->unbind(hgui::inputs::MOUSE_BUTTON_LEFT);

    // Set active widgets based on tags
    hgui::kernel::Widget::active({ /* current used tag */ });

    return 0;
}
```

>**Note**: In the "Example Usage" section, we show how to create a custom widget class, instantiate widgets, bind and unbind input actions, and activate widgets based on tags using the `Widget` class. Widget objects are the building blocks for creating interactive graphical elements in your application.