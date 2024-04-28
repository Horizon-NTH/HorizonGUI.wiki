# CursorManager

### Overview

The `CursorManager` class, located in the `hgui` namespace, provides a flexible 
way to manage [`Cursors`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor)in your graphical application. 
The class can be found inside the header file [`CursorManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/CursorManager.h).

### Member Functions

- `std::shared_ptr<kernel::Cursor> create(std::shared_ptr<kernel::Image>& cursor, const point& clickPosition)`: 
    Creates a new [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) with a custom [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image) and a specified click [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point).

- `std::shared_ptr<kernel::Cursor> create(cursors cursor)`: Creates a new [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) using one of the predefined [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#cursors) types.

- `void hide()`: Hides the [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) from view.

- `void reveal()`: Reveals the hidden [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor).

- `void disable()`: Disable the [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor).

- `void enable()`: Enable the [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor).

- `void use(const std::shared_ptr<kernel::Cursor>& cursor)`: Use the specified [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor).

- `std::shared_ptr<kernel::Cursor> get_cursor_used()`: Retrieve the [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) currently used.

### Example Usage

```c++
#include <hgui/header/CursorManager.h>

{ // Example Usage of CursorManager
    std::shared_ptr<hgui::kernel::Image> customCursor = /* initialize custom cursor image */;
    hgui::point clickPosition(10, 10);

    // Create a custom cursor
    std::shared_ptr<hgui::kernel::Cursor> customCursor = hgui::CursorManager::create(customCursor, clickPosition);

    hgui::CursorManager::use(customCursor);
} // Here the custom cursor is destroyed

{ // Create a predefined cursor
    std::shared_ptr<hgui::kernel::Cursor> predefinedCursor = hgui::CursorManager::create(cursors::HAND);

    hgui::CursorManager::hide();
    // (Change cursor behavior here)
   hgui::CursorManager::reveal();
} // Here the predefined cursor is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create custom and predefined cursors with the `CursorManager` class in DYNAMIC mode.
