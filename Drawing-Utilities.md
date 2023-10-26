# Drawing Utilities

## Introduction

The graphics utilities in the `hgui::kernel` namespace provide a comprehensive set of tools for drawing and managing various shapes and lines in a graphical application. These classes simplify rendering operations by allowing you to create and manage geometric shapes such as rectangles, triangles, circles, and lines. These utilities will be usable inside a [Canva](https://github.com/Horizon-NTH/HorizonGUI/wiki/Canva).

## Table of Contents

- [Drawer](#drawer)
- [Shape](#shape)
- [Circle](#circle)
- [Rectangle](#rectangle)
- [Straight Line](#straight-line)
- [Triangle](#triangle)

---

# Drawer

## Overview

The `Drawer` class, part of the `hgui::kernel` namespace, provides a versatile tool for drawing shapes and lines in a graphical application. It simplifies rendering operations by allowing you to create and manage geometric shapes such as rectangles, triangles, circles, and lines. The class can be found inside the header file [`Drawer.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Drawer.h).

## Constructors

- `Drawer(const std::shared_ptr<Shader>& shader, the point& position, const size& size)`: Constructs a `Drawer` object with the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), and [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size).

## Member Functions

- `void draw_rectangle(const point& topLeftVertex, const point& rightBottomVertex, const color& color, bool fill = true, float thickness = 1.0f)`: Draws a [rectangle](#rectangle) with the specified vertices, [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), fill mode, and line thickness.

- `void draw_triangle(const point& firstVertex, const point& secondVertex, const point& thirdVertex, const color& color, bool fill = true, float thickness = 1.0f)`: Draws a [triangle](#triangle) with the specified vertices, [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), fill mode, and line thickness.

- `void draw_circle(const point& centerPosition, float radius, the color& color, bool fill = true, float thickness = 1.0f)`: Draws a [circle](#circle) with the specified center, radius, [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), fill mode, and line thickness.

- `void draw_line(const point& firstVertex, const point& secondVertex, const color& color, float thickness = 1.0f)`: Draws a [line](straight-line) between two specified vertices with the given [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color) and thickness.

- `const std::shared_ptr<std::vector<std::shared_ptr<shape::Shape>>>& get_shapes() const`: Retrieves a collection of [shapes](#shape) drawn with the `Drawer`.

- `void draw() const`: Renders all the shapes created with the `Drawer`.

# Shape

## Overview

The `Shape` class, part of the `hgui::kernel::shape` namespace, serves as a base class for different geometric shapes that can be drawn using the [`Drawer`](#drawer) class. It encapsulates common properties and functionality for these shapes. The class is located in the header file [`Shape.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Shape.h).

## Constructors

- `Shape(bool fill, float thickness, const point& center = {})`: Constructs a `Shape` object with the specified fill mode, thickness, and center position.

## Member Functions

- `virtual void draw(const std::shared_ptr<Shader>& shader) const = 0`: A pure virtual function that must be implemented by derived shape classes. It defines how the shape is rendered.

- `float get_thickness() const`: Retrieves the thickness of the shape's lines.

- `bool is_fill() const`: Checks whether the shape is filled or not.

- `const point& get_center() const`: Retrieves the center [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) of the shape.

# Circle

## Overview

The `Circle` class, part of the `hgui::kernel::shape` namespace, represents a circle shape that can be drawn using the [`Drawer`](#drawer) class. It inherits from the [`Shape`](#shape) base class and implements the `draw` function to render a circle. The class is located in the header file [`Circle.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Circle.h).

## Constructors

- `Circle(const point& centerPosition, float radius, const color& color, bool fill, float thickness)`: Constructs a `Circle` object with the specified center [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), radius, [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), fill mode, and thickness.

## Member Functions

- `void draw(const std::shared_ptr<Shader>& shader) const override`: Renders the circle shape using the provided [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader).

# Rectangle

## Overview

The `Rectangle` class, part of the `hgui::kernel::shape` namespace, represents a rectangle shape that can be drawn using the [`Drawer`](#drawer) class. It inherits from the [`Shape`](#shape) base class and implements the `draw` function to render a rectangle. The class is located in the header file [`Rectangle.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Rectangle.h).

## Constructors

- `Rectangle(const point& topLeftVertex, const point& bottomRightVertex, const color& color, bool fill, float thickness)`: Constructs a `Rectangle` object with the specified top-left and bottom-right [vertices](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), fill mode, and thickness.

## Member Functions

- `void draw(const std.shared_ptr<Shader>& shader) const override`: Renders the rectangle shape using the provided [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader).

# Straight Line

## Overview

The `Straight Line` class, part of the `hgui::kernel::shape` namespace, represents a straight line segment that can be drawn using the [`Drawer`](#drawer) class. It inherits from the [`Shape`](#shape) base class and implements the `draw` function to render a straight line. The class is located in the header file [`StraightLine.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/StraightLine.h).

## Constructors

- `StraightLine(const point& firstVertex, const point& secondVertex, const color&

 color, float thickness)`: Constructs a `Straight Line` object with the specified first and second [vertices](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and thickness.

## Member Functions

- `void draw(const std.shared_ptr<Shader>& shader) const override`: Renders the straight line using the provided [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader).

# Triangle

## Overview

The `Triangle` class, part of the `hgui::kernel::shape` namespace, represents a triangular shape that can be drawn using the [`Drawer`](#drawer) class. It inherits from the [`Shape`](#shape) base class and implements the `draw` function to render a triangle. The class is located in the header file [`Triangle.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Triangle.h).

## Constructors

- `Triangle(const point& firstVertex, const point& secondVertex, const point& thirdVertex, const color& color, bool fill, float thickness)`: Constructs a `Triangle` object with the specified [vertices](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), fill mode, and thickness.

## Member Functions

- `void draw(const std.shared_ptr<Shader>& shader) const override`: Renders the triangle shape using the provided [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader).