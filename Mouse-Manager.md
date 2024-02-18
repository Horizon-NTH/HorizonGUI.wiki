# MouseManager

## Overview

The `MouseManager` class in the `hgui` namespace provides a convenient interface for handling various mouse-related 
input actions and events in your graphical application. This class is responsible for managing mouse [button clicks](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#buttons), 
[scroll actions](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs), and [cursor position tracking](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs). 
The class can be found in the header file [`MouseManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/MouseManager.h).

## Custom Types

- `typedef std::pair<buttons, actions> MouseAction`: Represents a [mouse click](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#buttons) with specific [actions](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#actions).

- `typedef std::tuple<inputs, buttons, actions> MouseCombinationAction`: Represents a combination of mouse inputs 
    alongside a [mouse click](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#buttons), 
    and it's associated [action](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#actions).

## Member Functions

- `static void bind(const std::variant<inputs, std::pair<buttons, actions>, std::tuple<inputs, buttons, actions>& action, 
    const std::function<void()>& function)`: Binds one of the mouses [inputs](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) or [actions](#custom-types) to a user-defined function.

- `static bool is_bind(const std::variant<inputs, std::pair<buttons, actions>, std::tuple<inputs, buttons, actions>>& action)`:
  Retrieve if one of the mouses [inputs](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) or [actions](#custom-types) is already bind.

- `static void unbind(const std::variant<inputs, std::pair<buttons, actions>, std::tuple<inputs, buttons, actions>& action)`: 
    Unbinds a previously bound one of the mouses [inputs](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) or [actions](#custom-types).

- `static void bind_click_callback(const std::variant<std::function<void()>, std::function<void(buttons, actions)>>& function)`: 
    Binds a callback function for handling mouse button [clicks](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#buttons).

- `static void bind_scroll_callback(const std::variant<std::function<void()>, std::function<void(double, double)>>& function)`: 
    Binds a callback function for handling [mouse scroll](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#inputs) events.

- `static kernel::Point<HGUI_PRECISION> get_position()`: Retrieves the current cursor position as a [point](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point) vector.

## Example Usage

```c++
#include <hgui/header/MouseManager.h>

// Example Usage of MouseManager class
hgui::MouseManager::bind(hgui::MouseAction(hgui::buttons::LEFT, hgui::actions::PRESS), [] {
    // Handle left mouse button press
});

hgui::MouseManager::bind_clickcallback([](hgui::buttons button, hgui::actions action) {
    // Handle mouse button click event
});

hgui::MouseManager::bind_scrollcallback([](double xOffset, double yOffset) {
    // Handle mouse scroll event with scroll offsets
});

hgui::dvec2 cursorPosition = hgui::MouseManager::get_position();
// Use cursorPosition as needed

// Unbind mouse input action
hgui::MouseManager::unbind(hgui::MouseAction(hgui::buttons::LEFT, hgui::actions::PRESS));
```

>**Note**: In the "Example Usage" section, we demonstrate how to bind and unbind mouse input actions, 
    set up callback functions for mouse button clicks and scroll events, and retrieve the cursor position using the 
    `MouseManager` class. This class enables effective handling of mouse-related interactions within your application.