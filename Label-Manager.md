# LabelManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `LabelManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, provides a 
flexible way to manage [`Labels`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) in your graphical application. In this mode, it allows you to create labels 
on-the-fly, enabling dynamic label generation. The class can be found inside the header file [`LabelManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/LabelManager.h).

>**Note**: The DYNAMIC `LabelManager` allows you to create labels on-the-fly and use them as needed. 
    These labels are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Label> create(const std::string& text, const point& position, 
    const std::shared_ptr<kernel::Font>& font, const std::tuple<unsigned int, color, float>& textOptions = 
    {12u, HGUI_COLOR_WHITE, 1.0f}, float angularRoation = 0.0f)`: Creates a new [label](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) by specifying text, 
    [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font), [text options](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label#custom-types) and rotation.

### Example Usage

```c++
#include <hgui/header/LabelManager.h>

{ // Example Usage of LabelManager (DYNAMIC)
    std::string labelText = "Hello, World!";
    hgui::point labelPosition(100, 100);
    std::shared_ptr<hgui::kernel::Font> labelFont = /* initialize font */;
    std::tuple<unsigned int, color, float> textOptions = {12u, HGUI_COLOR_WHITE, 1.0f};

    // Create a label
    std::shared_ptr<hgui::kernel::Label> customLabel = hgui::LabelManager::create(labelText, labelPosition, labelFont, textOptions, 0.0f);

    // Use the label as needed
    // (Render text using the custom label here)
} // Here the custom label is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom label with the `LabelManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `LabelManager` class, located in the `hgui` namespace and configured in STATIC mode, is an essential component 
for managing [`Labels`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) in your graphical application. It allows you to create labels with unique identifiers and 
stores them for later use. The class can be found inside the header file [`LabelManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/LabelManager.h).

>**Note**: The STATIC `LabelManager` enables you to create labels with unique identifiers stored inside the class. 
    These labels are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Label>& create(const std.string& labelID, const std::string& text, 
    const point& position, const std::shared_ptr<kernel::Font>& font, const std::tuple<unsigned int, color, float>& textOptions = 
    {12u, HGUI_COLOR_WHITE, 1.0f}, float angularRotation = 0.0f)`: Creates a new [label](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) with a unique identifier, 
    specifying text, [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font), [text options](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label#custom-types) and rotation.

- `const std.shared_ptr<kernel::Label>& get(const std::string& labelID)`:
    Retrieves the [label](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) associated with the provided unique identifier.

- `void destroy(const std::initializer_list<std::string>& labelsID)`: Destroys the [labels](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) associated with the 
    provided unique identifiers or clears all created [labels](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/LabelManager.h>

// Example Usage of LabelManager (STATIC)
std::string labelText = "Hello, World!";
hgui::point labelPosition(100, 100);
std::shared_ptr<hgui::kernel::Font> labelFont = /* initialize font */;
std::tuple<unsigned int, color, float> textOptions = {12u, HGUI_COLOR_WHITE, 1.0f};

// Create a custom label with a unique identifier
const std::string customLabelID = "my_custom_label";
{
    const std::shared_ptr<hgui::kernel::Label>& myCustomLabel = hgui::LabelManager::create(customLabelID, labelText, labelPosition, labelFont, textOptions, 0.0f);
} // Here only the shared_ptr is destroyed, but not the Label

{ // You can then retrieve and use the custom label later
    const std::shared_ptr<hgui::kernel::Label>& retrievedCustomLabel = hgui::LabelManager::get(customLabelID);
    // Use the custom label as needed
    // (Render text using the custom label here)

    // Destroy or clear labels as needed
    hgui::LabelManager::destroy({ customLabelID }); // Here the custom label is destroyed
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom label with a unique identifier, 
    retrieve the custom label later using the identifier, and apply it for rendering text. The STATIC `LabelManager` 
    allows you to manage labels with ease for various text rendering purposes.