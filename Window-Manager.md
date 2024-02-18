# WindowManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `WindowManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, 
provides a flexible way to create and manage [`Windows`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Window) in your graphical application. In this mode, 
it allows you to create windows on-the-fly, enabling you to generate and use windows as needed. 
The class can be found inside the header file [`WindowManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/WindowManager.h).

>**Note**: The DYNAMIC `WindowManager` allows you to create windows dynamically and use them as needed. 
    These windows are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Window> create(const std::string& windowName, const size& size, const point& position, 
    const std::shared_ptr<kernel::Image>& icon = nullptr, const std::shared_ptr<kernel::Monitor>& monitor = nullptr, 
    const std::initializer_list<std::pair<options, bool>>& options = {})`: Creates a new [window](https://github.com/Horizon-NTH/HorizonGUI/wiki/Window) with the 
    specified properties, such as window name, [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [icon](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image), [monitor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Monitor), and additional [options](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#options).

### Example Usage

```c++
#include <hgui/header/WindowManager.h>

{ // Example Usage of WindowManager (DYNAMIC)
    std::string windowName = "My Window";
    hgui::size windowSize(800, 600);
    hgui::point windowPosition(100, 100);
    std::shared_ptr<hgui::kernel::Image> icon = /* initialize window icon */;
    std::shared_ptr<hgui::kernel::Monitor> monitor = /* initialize monitor */;
    std::initializer_list<std::pair<hgui::options, bool>> windowOptions = { /* initialize window options */ };

    // Create a window with the specified properties
    std::shared_ptr<hgui::kernel::Window> myWindow = hgui::WindowManager::create(windowName, windowSize, windowPosition, icon, monitor, windowOptions);

    // Use the window as needed
    // (Display graphical content in the window)
} // Here the window is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom window with the `WindowManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `WindowManager` class, located in the `hgui` namespace and configured in STATIC mode, 
is an essential component for managing [`Windows`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Window) in your graphical application. 
It allows you to create windows with unique identifiers and stores them for later use. 
The class can be found inside the header file [`WindowManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/WindowManager.h).

>**Note**: The STATIC `WindowManager` enables you to create windows with unique identifiers stored inside the class. 
    These windows are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Window>& create(const std.string& windowID, const std::string& windowName, 
    const size& size, const point& position, const std::shared_ptr<kernel::Image>& icon = nullptr, 
    const std::shared_ptr<kernel::Monitor>& monitor = nullptr, const std::initializer_list<std::pair<options, bool>>& options = {})`: 
    Creates a new [window](https://github.com/Horizon-NTH/HorizonGUI/wiki/Window) with a unique identifier and specified properties, such as window name, 
    [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [icon](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image), [monitor](https://github.com/Horizon-NTH/HorizonGUI/wiki/Monitor), and additional [options](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#options).

- `const std.shared_ptr<kernel::Window>& get(const std::string& windowID)`: 
    Retrieves the [window](https://github.com/Horizon-NTH/HorizonGUI/wiki/Window) associated with the provided unique identifier.

- `void destroy(const std::initializer_list<std::string>& windowsID)`: Destroys the [windows](https://github.com/Horizon-NTH/HorizonGUI/wiki/Window)  associated with 
    the provided unique identifiers or clears all created [windows](https://github.com/Horizon-NTH/HorizonGUI/wiki/Window) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/WindowManager.h>

// Example Usage of WindowManager (STATIC)
std::string windowName = "My Window";
hgui::size windowSize(800, 600);
hgui::point windowPosition(100, 100);
std::shared_ptr<hgui::kernel::Image> icon = /* initialize window icon */;
std::shared_ptr<hgui::kernel::Monitor> monitor = /* initialize monitor */;
std::initializer_list<std::pair<hgui::options, bool>> windowOptions = { /* initialize window options */ };

// Create a custom window with a unique identifier
const std::string customWindowID = "my_custom_window";
{
    const std::shared_ptr<hgui::kernel::Window>& myCustomWindow = hgui::WindowManager::create(customWindowID, windowName, windowSize, windowPosition, icon, monitor, windowOptions);
} // Here only the shared_ptr is destroyed, but not the Window

{ // You can then retrieve and use the custom window later
    const std::shared_ptr<hgui::kernel::Window>& retrievedCustomWindow = hgui::WindowManager::get(customWindowID);
    // Use the custom window as needed
    // (Display graphical content in the window)

    // Destroy or clear windows as needed
    hgui::WindowManager::destroy({ customWindowID }); // Here the custom window is destroyed
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom window with a unique identifier, 
    retrieve the custom window later using the identifier, and use it for displaying graphical content. 
    The STATIC `WindowManager` allows you to manage windows with ease for various graphical applications.