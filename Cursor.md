# Cursor

## Overview

The `Cursor` class in the `hgui::kernel` namespace is designed to work with [GLFW Cursors](https://www.glfw.org/docs/latest/input_guide.html#cursor_object). It allows you to set and customize the mouse cursor appearance for your graphical user interface. This class offers the flexibility to use standard system cursors or create custom cursors with specific images and click positions. The class should be used within a graphical application with an active [OpenGL context](https://www.khronos.org/opengl/wiki/OpenGL_Context). The class can be found in the header file [`Cursor.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Cursor.h).

## Constructors

- `explicit Cursor(cursors standardCursor)`: Constructs a `Cursor` object using a standard [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#cursors).

- `Cursor(const std::shared_ptr<Image>& customCursor, const point& clickPosition)`: Constructs a `Cursor` object using a custom cursor [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image) and click [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point).

- `~Cursor()`: Destructs the `Cursor`, releasing any resources associated with it.

## Member Functions

- `void use() const`: Sets the cursor as the active mouse cursor for the application.

## Example Usage

```cpp
#include <hgui/header/Cursor.h>

// Example Usage of Cursor class
hgui::kernel::Cursor cursor(hgui::kernel::cursors::ARROW);

// Use the cursor
cursor.use();

// Example Usage of Cursor class with a custom cursor
std::shared_ptr<hgui::Image> customCursor = /* initialize custom cursor image */;
hgui::point clickPosition = /* set click position */;
hgui::kernel::Cursor cursor(customCursor, clickPosition);

// Use the custom cursor
cursor.use();
```

>**Note**: In the "Example Usage" section, you can create a `Cursor` object with either a standard cursor type or a custom cursor image. The `use` function sets the cursor as the active mouse cursor for your application.