# Canva

## Overview

The `Canva` class, located in the `hgui::kernel` namespace, is an essential element within your graphical application for drawing and managing various shapes and lines. It extends the [`Widget`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Widget) class and provides a canvas for creating interactive graphics and visual elements. This class is highly versatile, enabling you to customize by drawing [shapes](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities) with the associated [`Drawer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities#drawer) class, or render complex graphics  with a custom [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader).

## Constructors

- `Canva(const std::shared_ptr<Shader>& shader, const size& size, const point& position, const color& color, float angularRotation)`: Constructs a `Canva` object with the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and angular rotation.

## Member Functions

- `void draw() const override`: Renders the `Canva`, displaying the shapes and lines drawn on it.

- `void set_position(const point& newPosition)`: Sets the [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) of the `Canva`.

- `const std::shared_ptr<kernel::Drawer>& get_drawer() const`: Retrieves the associated [`Drawer`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities#drawer) object, allowing you to draw various [shapes](https://github.com/Horizon-NTH/HorizonGUI/wiki/Drawing-Utilities#shape) on the `Canva`.

## Example Usage

```cpp
#include <hgui/header/Canva.h>

// Example Usage of Canva class
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
hgui::size canvaSize(800, 600);
hgui::point canvaPosition(100, 100);
hgui::color canvaColor(0.7f, 0.2f, 0.4f);
float rotation = 0.3f;

hgui::kernel::Canva canva(shader, canvaSize, canvaPosition, canvaColor, rotation);

// Set the position of the Canva
hgui::point newPosition(200, 200);
canva.set_position(newPosition);

// Get the associated Drawer for drawing shapes and lines
std::shared_ptr<hgui::kernel::Drawer> canvaDrawer = canva.get_drawer();
canvaDrawer->draw_rectangle(hgui::point(10, 10), hgui::point(50, 50), hgui::color(0.1f, 0.5f, 0.9f), true);
canvaDrawer->draw_line(hgui::point(20, 20), hgui::point(70, 70), hgui::color(0.4f, 0.8f, 0.1f), 2.0f);

// Draw the Canva
canva.draw();
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a `Canva` object with a shader, size, position, color, and angular rotation. You can customize the position of the `Canva`, access the associated `Drawer` to draw shapes and lines, and render the `Canva`. The `Canva` class is an ideal tool for creating interactive graphics and visual elements within your graphical application.