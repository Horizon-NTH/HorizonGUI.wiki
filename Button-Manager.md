# ButtonManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `ButtonManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, is a versatile tool for 
managing [`Buttons`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Button) creation in your graphical application. In this mode, it allows you to create 
buttons on the fly. The class can be found inside the header file [`ButtonManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/ButtonManager.h).

>**Note**: The DYNAMIC `ButtonManager` allows you to create buttons on the fly and store them as needed. 
    These buttons are not kept permanently and are the responsibility of the user to manage and clear as required.

### Member Functions

- `std::shared_ptr<hgui::kernel::Button> create(const std::function<void()>& function, const size& size, 
    const point& position, const std::shared_ptr<kernel::Texture>& texture = nullptr, 
    const std::variant<std::tuple<color, color, color>, color>& color = HGUI_COLOR_WHITE, float borderRadius = 100.f, bool blurrOnHover = true, const std::string& text = "", 
    const std::shared_ptr<kernel::Font>& font = nullptr, const hgui::color& textColor = HGUI_COLOR_BLACK, 
    float rotation = 0.0f)`: Creates a new [button](https://github.com/Horizon-NTH/HorizonGUI/wiki/Button) with the specified parameters.

>**Note**: If you want to use the default look for the button, please set the [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) 
    as nullptr and if you want to add text you must give a [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font).

### Example Usage

```c++
#include <hgui/header/ButtonManager.h>

{ // Example Usage of ButtonManager (DYNAMIC)
    std::function<void()> buttonFunction = /* initialize button action */;
    hgui::size buttonSize(100, 40);
    hgui::point buttonPosition(200, 200);

    // Create a button
    std::shared_ptr<hgui::kernel::Button> myButton = hgui::ButtonManager::create(buttonFunction, buttonSize, buttonPosition);

    myButton->press();
    // (Apply button effects here)
} // Here the destructor of myButton is called

```

>**Note**: In the "Example Usage" section, we demonstrate how to create a button with the `ButtonManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `ButtonManager` class, located in the `hgui` namespace and configured in STATIC mode, is an essential 
component for managing [`Buttons`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Button) creation in your graphical application. It allows you to create buttons 
with unique identifiers, and the `ButtonManager` class stores them for later use. 
The class can be found inside the header file [`ButtonManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/ButtonManager.h).

>**Note**: The STATIC `ButtonManager` allows you to create buttons with unique identifiers stored inside the class. 
    These buttons are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<hgui::kernel::Button>& create(const std::string& buttonID, const std::function<void()>& function, 
    const size& size, const point& position, const std.shared_ptr<kernel::Texture>& texture = nullptr, 
    const color& color = HGUI_COLOR_WHITE, float borderRadius = 100.f, const std::string& text = "", 
    const std::shared_ptr<kernel::Font>& font = nullptr, const hgui::color& textColor = HGUI_COLOR_BLACK, 
    float rotation = 0.0f)`: Creates a new [button](https://github.com/Horizon-NTH/HorizonGUI/wiki/Button) with a unique identifier and the specified parameters.

>**Note**: If you want to use the default look for the button, please set the [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) 
    as nullptr and if you want to add text you must give a [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font).

- `const std::shared_ptr<hgui::kernel::Button>& get(const std::string& buttonID)`: 
    Retrieves the [button](https://github.com/Horizon-NTH/HorizonGUI/wiki/Button) associated with the provided unique identifier.

- `void destroy(const std::initializer_list<std::string>& buttonsID = {})`: Destroys the [buttons](https://github.com/Horizon-NTH/HorizonGUI/wiki/Button) associated with 
    the provided unique identifiers, or clears all created buttons if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/ButtonManager.h>

// Example Usage of ButtonManager (STATIC)
std::function<void()> buttonFunction = /* initialize button action */;
hgui::size buttonSize(100, 40);
hgui::point buttonPosition(200, 200);

// Create a button with a unique identifier
const std::string buttonID = "my_button";

{
    const std::shared_ptr<hgui::kernel::Button>& myButton = hgui::ButtonManager::create(buttonID, buttonFunction, buttonSize, buttonPosition);
} // Here only the shared_ptr is destroyed, but not the Button

{ // You can then retrieve and use the button later
    const std::shared_ptr<hgui::kernel::Button>& retrievedButton = hgui::ButtonManager::get(buttonID);
    retrievedButton->press();
    // (Apply button effects here)

    // Destroy or clear buttons as needed
    hgui::ButtonManager::destroy({ buttonID  }); // Here the destructor of the button will be called
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a button with a unique identifier, 
    retrieve the button later using the identifier, and apply button effects. The STATIC `ButtonManager` 
    allows you to create, retrieve, and manage buttons with ease for different interactive purposes.