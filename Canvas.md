# Canvas

## Overview

The `Canvas` class, located in the `hgui::kernel` namespace, is an essential element within your graphical application for drawing and managing various shapes and lines. It extends the [`Widget`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Widget) class and provides a canvas for creating interactive graphics and visual elements. This class is highly versatile, enabling you to customize by drawing [shapes](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities) with the associated [`Drawer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities#drawer) class, or render complex graphics  with a custom [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader).

## Constructors

- `Canvas(const std::shared_ptr<Shader>& shader, const size& size, const point& position, const color& color, float angularRotation)`: Constructs a `Canvas` object with the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and angular rotation.

## Member Functions

- `void draw() const override`: Renders the `Canvas`, displaying the shapes and lines drawn on it.

- `bool is_inside(const point& point) const override`: Indicates whether the given [point](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) is over the widget.

- `void set_position(const point& newPosition)`: Sets the [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) of the `Canvas`.

- `const std::shared_ptr<kernel::Drawer>& get_drawer() const`: Retrieves the associated [`Drawer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities#drawer) object, allowing you to draw various [shapes](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities#shape) on the `Canvas`.

## Example Usage

```cpp
#include <hgui/header/Canvas.h>

// Example Usage of Canvas class
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
hgui::size canvasSize(800, 600);
hgui::point canvasPosition(100, 100);
hgui::color canvasColor(0.7f, 0.2f, 0.4f);
float rotation = 0.3f;

hgui::kernel::Canvas canvas(shader, canvasSize, canvasPosition, canvasColor, rotation);

// Set the position of the Canva
hgui::point newPosition(200, 200);
canvas.set_position(newPosition);

// Get the associated Drawer for drawing shapes and lines
std::shared_ptr<hgui::kernel::Drawer> canvasDrawer = canvas.get_drawer();
canvasDrawer->draw_rectangle(hgui::point(10, 10), hgui::point(50, 50), hgui::color(0.1f, 0.5f, 0.9f), true);
canvasDrawer->draw_line(hgui::point(20, 20), hgui::point(70, 70), hgui::color(0.4f, 0.8f, 0.1f), 2.0f);

// Draw the Canvas
canvas.draw();
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a `Canvas` object with a shader, size, position, color, and angular rotation. You can customize the position of the `Canvas`, access the associated `Drawer` to draw shapes and lines, and render the `Canvas`. The `Canvas` class is an ideal tool for creating interactive graphics and visual elements within your graphical application.