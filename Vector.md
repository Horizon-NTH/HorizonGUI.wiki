# Introduction

We've implemented a mathematically oriented vector. This class is located in the `hgui::kernel` namespace and are defined in the header file [`Vector.hpp`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Vector.hpp) and use the [Iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator) classes.

# Table of Contents

- [Vector](#vector)
- [Additional Functions](#additional-functions)

---

# Vector

## Overview

The `Vector` class is a generic class template that represents a mathematical vector with a specified dimension. It provides essential functionality for working with vectors, including mathematical operations and iteration.

## Template Parameters

- `T`: Type of the elements in the vector.
- `dimension`: The dimension of the vector.

## Constructors

- `Vector() noexcept`: Default constructor.
- `Vector(const T& initializationValue) noexcept`: Constructor that initializes the vector with a specified value.
- `Vector(const Vector<T, dimension>& vector) noexcept`: Copy constructor.
- `Vector(const Vector<T, dimension>&& vector) noexcept`: Move constructor.
- `Vector(const std::valarray<T>& vector) noexcept`: Constructor that initializes the vector from a `std::valarray`.
- `Vector(const std::valarray<T>&& vector) noexcept`: Move constructor from a `std::valarray`.

## Member Functions

- `T length() const`: Calculate and return the length (magnitude) of the vector.
- `void normalize()`: Normalize the vector to make its length 1 while maintaining direction.
- `void set(const std::initializer_list<T>& newValues) noexcept`: Set the values of the vector using an initializer list.
- `T& operator[](int indice) noexcept`: Access the element at the specified index.
- `const T& operator[](int indice) const noexcept`: Access the element at the specified index (const).
- `void operator-() noexcept`: Negate the vector.
- `Vector<T, dimension>& operator=(const Vector<T, dimension>& vector) noexcept`: Copy assignment operator.

## Mathematical Operators

- `operator+`: Addition of two vectors.
- `operator+=`: Addition assignment.
- `operator-`: Subtraction of two vectors.
- `operator-=`: Subtraction assignment.
- `operator*`: Scalar multiplication.
- `operator*=`: Scalar multiplication assignment.
- `operator/`: Scalar division.
- `operator/=`: Scalar division assignment.
- `operator*` (reverse order): Scalar multiplication (reverse order).
- `operator/` (reverse order): Scalar division (reverse order).
- `operator==`: Equality comparison.
- `operator!=`: Inequality comparison.

## Iterator Functions

- `begin()`: Return an [iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#iterator) to the beginning of the vector.
- `begin() const`: Return a [const iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constiterator) to the beginning of the vector.
- `end()`: Return an [iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#iterator) to the end of the vector.
- `end() const`: Return a [const iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constiterator) to the end of the vector.
- `rbegin()`: Return a [reverse iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#reverseiterator) to the beginning of the vector.
- `rbegin() const`: Return a [const reverse iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constreverseiterator) to the beginning of the vector.
- `rend()`: Return a [reverse iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#reverseiterator) to the end of the vector.
- `rend() const`: Return a [const reverse iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constreverseiterator) to the end of the vector.
- `cbegin()`: Return a [const iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constiterator) to the beginning of the vector.
- `cend()`: Return a [const iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constiterator) to the end of the vector.
- `crbegin()`: Return a [const reverse iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constreverseiterator) to the beginning of the vector.
- `crend()`: Return a [const reverse iterator](https://github.com/Horizon-NTH/HorizonGUI/wiki/Iterator#constreverseiterator) to the end of the vector.

## Example Usage

```cpp
#include <hgui/header/Iterator.h>

// Example Usage of Vector
hgui::kernel::Vector<int, 3> vec = /* initialize vector */;
for (auto it = vec.begin(); it != vec.end(); it++) {
    // Process *it
}
```

>**Note**: In the "Example Usage" section, make sure to replace `/* initialize vector */` with actual code that initializes your `Vector`.

---

# Additional Functions

- `dot(const Vector<T, dimension>& u, const Vector<T, dimension>& v)`: Calculate the dot product of two vectors.
- `cross(const Vector<T, 3>& u, const Vector<T, 3>& v)`: Calculate the cross product of two 3-dimensional vectors.
- `distance(const Vector<T, dimension>& u, const Vector<T, dimension>& v)`: Calculate the Euclidean distance between two vectors.