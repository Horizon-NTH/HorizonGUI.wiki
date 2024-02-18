# CursorManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `CursorManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, provides a flexible 
way to manage [`Cursors`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor)in your graphical application. In this mode, it allows you to create cursors on-the-fly, 
enabling you to switch between cursors dynamically. The class can be found inside the header file [`CursorManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/CursorManager.h).

>**Note**: The DYNAMIC `CursorManager` allows you to create cursors on-the-fly and change them as needed. 
    These cursors are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Cursor> create(std::shared_ptr<kernel::Image>& cursor, const point& clickPosition)`: 
    Creates a new [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) with a custom [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image) and a specified click [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point).

- `std::shared_ptr<kernel::Cursor> create(cursors cursor)`: Creates a new [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) using one of the predefined [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#cursors) types.

- `void hide()`: Hides the [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) from view.

- `void reveal()`: Reveals the hidden [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor).

### Example Usage

```c++
#include <hgui/header/CursorManager.h>

{ // Example Usage of CursorManager (DYNAMIC)
    std::shared_ptr<hgui::kernel::Image> customCursor = /* initialize custom cursor image */;
    hgui::point clickPosition(10, 10);

    // Create a custom cursor
    std::shared_ptr<hgui::kernel::Cursor> customCursor = hgui::CursorManager::create(customCursor, clickPosition);

    customCursor->reveal();
} // Here the custom cursor is destroyed

{ // Create a predefined cursor
    std::shared_ptr<hgui::kernel::Cursor> predefinedCursor = hgui::CursorManager::create(cursors::HAND);

    predefinedCursor->hide();
    // (Change cursor behavior here)
    predefinedCursor->reveal();
} // Here the predefined cursor is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create custom and predefined cursors with the `CursorManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `CursorManager` class, located in the `hgui` namespace and configured in STATIC mode, is an essential component 
for managing [`Cursors`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) in your graphical application. It allows you to create cursors with unique identifiers, 
and the `CursorManager` class stores them for later use. The class can be found inside the header file [`CursorManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/CursorManager.h).

>**Note**: The STATIC `CursorManager` allows you to create cursors with unique identifiers stored inside the class. 
    These cursors are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Cursor>& create(const std::string& cursorID, 
    const std::shared_ptr<kernel::Image>& customCursor, const point& clickPosition)`: Creates a new [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) 
    with a unique identifier, a custom [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image), and a specified click [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point).

- `const std::shared_ptr<kernel::Cursor>& get(const std::string& cursorID)`: Retrieves the [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) associated 
    with the provided unique identifier.

>**Note**: You can get the default [cursors](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) id with predefined 
    [macro](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#cursor).

- `void destroy(const std::initializer_list<std::string>& cursorsID)`: Destroys the [cursors](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) associated with the 
    provided unique identifiers or clears all created [cursors](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) if no identifiers are specified.

- `void hide()`: Hides the [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor) from view.

- `void reveal()`: Reveals the hidden [cursor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Cursor).

### Example Usage

```c++
#include <hgui/header/CursorManager.h>

// Example Usage of CursorManager (STATIC)
std::shared_ptr<hgui::kernel::Image> customCursor = /* initialize custom cursor image */;
hgui::point clickPosition(10, 10);

// Create a custom cursor with a unique identifier
const std::string customCursorID = "my_custom_cursor";
{
    const std::shared_ptr<hgui::kernel::Cursor>& myCustomCursor = hgui::CursorManager::create(customCursorID, customCursor, clickPosition);
} // Here only the shared_ptr is destroyed, but not the Cursor

{ // You can then retrieve and use the custom cursor later
    const std::shared_ptr<hgui::kernel::Cursor>& retrievedCustomCursor = hgui::CursorManager::get(customCursorID);
    retrievedCustomCursor->reveal();
    // (Change custom cursor behavior here)

    // Destroy or clear cursors as needed
    hgui::CursorManager::destroy({ customCursorID }); // Here the custom cursor is destroyed
}

{ // Create a predefined cursor with a unique identifier
    const std::string predefinedCursorID = "my_predefined_cursor";
    const std::shared_ptr<hgui::kernel::Cursor>& myPredefinedCursor = hgui::CursorManager::create(predefinedCursorID, cursors::IBEAM);
    myPredefinedCursor->hide();
    // (Change predefined cursor behavior here)
    myPredefinedCursor->reveal();
} // Here the predefined cursor is not destroyed only the shared_ptr
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom cursor with a unique identifier, retrieve the custom cursor later using the identifier, and apply cursor effects. We also demonstrate how to create predefined cursors with unique identifiers. The STATIC `CursorManager` allows you to create, retrieve, and manage cursors with ease for different cursor styles and behaviors.