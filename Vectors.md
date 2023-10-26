# Introduction

We have developed a collection of classes designed to streamline vector manipulation, inspired by the vector class in [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language), resulting in more readable and efficient code. These classes are part of the `hgui::kernel` namespace, defined in the header file [`Math.hpp`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Maths.hpp), and all inherit from the [Vector](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vector) class.

>**Note**: If you want to have the same name as the [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language) vectors, check the  [typdefs](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#typedefs).

# Table of Contents

- [EM](#em)
- [GLSLvec2](#glslvec2)
- [GLSLvec3](#glslvec3)
- [GLSLvec4](#glslvec4)
- [Point](#point)
- [Size](#size)
- [Color](#color)

---

# EM

## Overview

The `EM` class provides a flexible type for expressing responsive design units, based on a reference size. It is equipped with support for common arithmetic operators, making it a powerful tool for building a responsive application.

## Template Parameters

- `T`: Type of the elements.

## Constructors

- `EM()`: Default constructor.
- `EM(T value)`: Constructor with an initial value.
- `EM(const EM<T>& EM)`: Copy constructor.

## Arithmetic Operators

- `EM<T> operator+(EM<T> EM, T element)`: Addition.
- `EM<T> operator+(T element, EM<T> EM)`: Addition with reversed order.
- `EM<T> operator-(EM<T> EM, T element)`: Subtraction.
- `EM<T> operator-(T element, EM<T> EM)`: Subtraction with reversed order.
- `EM<T> operator*(EM<T> EM, T element)`: Multiplication.
- `EM<T> operator*(T element, EM<T> EM)`: Multiplication with reversed order.
- `EM<T> operator/(EM<T> EM, T element)`: Division.
- `EM<T> operator/(T element, EM<T> EM)`: Division with reversed order.

## Literal Operators

- `EM<HGUI_PRECISION> operator""_em(unsigned long long value)`.
- `EM<HGUI_PRECISION> operator""_em(long double value)`.

>**Note**: HGUI_PRECISION is generaly either a float or a double, to have more information read [this]().

## Example Usage

```cpp
hgui::kernel::EM<float> expression = 10.0f_em + 5.0f - 3.0f_em * 2.0f;
```

---

# GLSLvec2

## Overview

The `GLSLvec2` class defines a 2-dimensional vector in the style of GLSL. This class simplifies operations involving 2D vectors and is compatible with various data types.

## Template Parameters

- `T`: Type of the elements.

## Constructors

- `GLSLvec2()`: Default constructor.
- `GLSLvec2(T initializationValue)`: Constructor with an initialization value.
- `GLSLvec2(T x, T y)`: Constructor with x and y components.
- `GLSLvec2(const GLSLvec2<T>& vector)`: Copy constructor.
- `GLSLvec2(const kernel::Vector<T, 2>& vector)`: Constructor with a 2D vector from another class.

## Assignment Operators

- `GLSLvec2<T>& operator=(const GLSLvec2<T>& vector)`: Assignment operator.
- `GLSLvec2<T>& operator=(const glm::vec2& vector)`: Assignment operator from `glm::vec2`.

## Public Variables

- `T x` : Represents the x-coordinate of the vector.
- `T y` : Represents the y-coordinate of the vector.

## Example Usage

```cpp
hgui::kernel::GLSLvec2<float> vec = {1.0f, 2.0f};
float x = vec.x;
float y = vec.y;
```

---

# GLSLvec3

## Overview

The `GLSLvec3` class defines a 3-dimensional vector in the style of GLSL. This class simplifies operations involving 3D vectors and is compatible with various data types.

## Template Parameters

- `T`: Type of the elements.

## Constructors

- `GLSLvec3()`: Default constructor.
- `GLSLvec3(T initializationValue)`: Constructor with an initialization value.
- `GLSLvec3(T x, T y, T z)`: Constructor with x, y, and z components.
- `GLSLvec3(const GLSLvec3<T>& vector)`: Copy constructor.
- `GLSLvec3(const kernel::Vector<T, 3>& vector)`: Constructor with a 3D vector from another class.

## Assignment Operators

- `GLSLvec3<T>& operator=(const GLSLvec3<T>& vector)`: Assignment operator.
- `GLSLvec3<T>& operator=(const glm::vec3& vector)`: Assignment operator from `glm::vec3`.

## Public Variables

- `T x` : Represents the x-coordinate of the vector.
- `T y` : Represents the y-coordinate of the vector.
- `T z` : Represents the z-coordinate of the vector.

## Example Usage

```cpp
hgui::kernel::GLSLvec3<float> vec = {1.0f, 2.0f, 3.0f};
float x = vec.x;
float y = vec.y;
float z = vec.z;
```

---

# GLSLvec4

## Overview

The `GLSLvec4` class defines a 4-dimensional vector in the style of GLSL. This class simplifies operations involving 4D vectors and is compatible with various data types.

## Template Parameters

- `T`: Type of the elements.

## Constructors

- `GLSLvec4()`: Default constructor.
- `GLSLvec4(T initializationValue)`: Constructor with an initialization value.
- `GLSLvec4(T x, T y, T z, T w)`: Constructor with x, y, z, and w components.
- `GLSLvec4(const GLSLvec4<T>& vector)`: Copy constructor.
- `GLSLvec4(const kernel::Vector<T, 4>& vector)`: Constructor with a 4D vector from another class.

## Assignment Operators

- `GLSLvec4<T>& operator=(const GLSLvec4<T>& vector)`: Assignment operator.
- `GLSLvec4<T>& operator=(const glm::vec4& vector)`: Assignment operator from `glm::vec4`.

## Public Variables

- `T x` : Represents the x-coordinate of the vector.
- `T y` : Represents the y-coordinate of the vector.
- `T z` : Represents the z-coordinate of the vector.
- `T w` : Represents the w-coordinate of the vector.

## Example Usage

```cpp
hgui::kernel::GLSLvec4<float> vec = {1.0f, 2.0f, 3.0f, 4.0f};
float x = vec.x;
float y = vec.y;
float z = vec.z;
float w = vec.w;
```

---

# Point

## Overview

The `Point` class represents a 2-dimensional point in space. This class is designed for working with point coordinates and simplifies operations on 2D points.

## Template Parameters

- `T`: Type of the elements.

## Constructors

- `Point()`: Default constructor.
- `Point(T xy)`: Constructor with the same value for x and y components.
- `Point(T x, T y)`: Constructor with x and y components.
- `Point(const Point<T>& point)`: Copy constructor.
- `Point(const kernel::Vector<T, 2>& point)`: Constructor with a 2D vector from another class.
- `Point(const glm::vec2& point)`: Constructor with a `glm::vec2`.

## Assignment Operators

- `Point<T>& operator=(const Point<T>& point)`: Assignment operator.
- `Point<T>& operator=(const glm::vec2& point)`: Assignment operator from `glm::vec2`.

## Public Variables

- `T x` : Represents the x-coordinate of the point.
- `T y` : Represents the y-coordinate of the point.

## Example Usage

```cpp
hgui::kernel::Point<float> point = {1.0f, 2.0f};
float x = point.x;
float y = point.y;
```

---

# Size

## Overview

The `Size` class represents a 2-dimensional size or dimension. It simplifies operations involving the width and height of objects.

## Template Parameters

- `T`: Type of the elements.

## Constructors

- `Size()`: Default constructor.
- `Size(T widthANDheight)`: Constructor with equal width and height.
- `Size(T width, T height)`: Constructor with width and height components.
- `Size(const Size<T>& size)`: Copy constructor.
- `Size(const kernel::Vector<T, 2>& size)`: Constructor with a 2D vector from another class.
- `Size(const glm::vec2& size)`: Constructor with a `glm::vec2`.

## Public Variables

- `T width` : Represents the width of an object.
- `T height` : Represents the height of an object.

## Assignment Operators

- `Size<T>& operator=(const Size<T>& size)`: Assignment operator.
- `Size<T>& operator=(const glm::vec2& size)`: Assignment operator from `glm::vec2`.

## Example Usage

```cpp
hgui::kernel::Size<float> size = {10.0f, 20.0f};
float width = size.width;
float height = size.height;
```

---

# Color

## Overview

The `Color` class is designed to represent colors, both in RGB and RGBA formats. This class provides a convenient way to work with colors.

## Template Parameters

- `T`: Type of the elements.

## Constructors

- `Color()`: Default constructor.
- `Color(T rgb, T a = 1.0f)`: Constructor with the same value for RGB components and optional alpha.
- `Color(T r, T g, T b, T a = 1.0f)`: Constructor with separate components and optional alpha.
- `Color(const Color<T>& color)`: Copy constructor.
- `Color(const kernel::Vector<T, 3>& color)`: Constructor with a 3D color vector from another class.
- `Color(const kernel::Vector<T, 4>& color)`: Constructor with a 4D color vector from another class.
- `Color(const glm::vec3& color)`: Constructor with a `glm::vec3`.
- `Color(const glm::vec4& color)`: Constructor with a `glm::vec4`.

## Assignment Operators

- `Color<T>& operator=(const Color<T>& color)`: Assignment operator.
- `Color<T>& operator=(const glm::vec3& color)`: Assignment operator from `glm::vec3`.
- `Color<T>& operator=(const glm::vec4& color)`: Assignment operator from `glm::vec4`.

## Public Variables

- `T r` : Represents the red value of the color.
- `T g` : Represents the green value of the color.
- `T b` : Represents the blue value of the color.
- `T a` : Represents the alpha value of the color.

## Example Usage

```cpp
hgui::kernel::Color<float> color = {1.0f, 0.5f, 0.0f, 1.0f};
float r = color.r;
float g = color.g;
float b = color.b;
float a = color.a;
```

---