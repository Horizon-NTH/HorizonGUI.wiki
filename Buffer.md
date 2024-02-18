# Buffer

## Overview

The `Buffer` class, located in the `hgui::kernel` namespace, serves as a powerful tool for encapsulating 
[render buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Render-Buffer) and [frame buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Frame-Buffer). It simplifies the process of applying visual effects with 
[shaders](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) and displaying the content of [frame buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Frame-Buffer) on the screen. This class is a fundamental component 
for achieving advanced graphical rendering in your application. The class can be found in the header file [`Buffer.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Buffer.h).

## Constructors

- `Buffer(const std::shared_ptr<Shader>& shader, const std::shared_ptr<kernel::Texture>& texture)`: Constructs a `Buffer` 
    object with the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) and [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture). The constructor sets up the necessary components to 
    encapsulate rendering processes effectively.

## Member Functions

- `void bind() const`: Binds the [frame buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Frame-Buffer), allowing you to render in it.

- `void unbind() const`: Unbinds the [frame buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Frame-Buffer).

- `void show() const`: Displays the content of the [frame buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Frame-Buffer) on the screen, enabling you to visualize the rendered output.

- `void clear() const`: Clears the contents of the [frame buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Frame-Buffer), making it ready for subsequent rendering.

## Example Usage

```c++
#include <hgui/header/Buffer.h>

// Example Usage of Buffer class
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
std::shared_ptr<hgui::kernel::Texture> texture = /* initialize texture */;

hgui::kernel::Buffer buffer(shader, texture);

// Bind the buffer
buffer.bind();
// (Render your scene here)

// Unbind the buffer to conclude rendering
buffer.unbind();

// Show the content of the frame buffer on the screen with some effect depending on your shader
buffer.show();

// Clear the buffer for subsequent rendering
buffer.clear();
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a `Buffer` object with a shader and texture. 
    You can bind the buffer to render scene with visual effects or no, unbind it to complete the rendering process, 
    show the content of the frame buffer on the screen, and clear the buffer to prepare for further rendering. 
    The `Buffer` class is an indispensable tool for managing rendering operations and applying advanced visual effects 
    within your graphical application.