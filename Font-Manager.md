# FontManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `FontManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, offers a flexible approach 
for managing [`Fonts`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) in your graphical application. In this mode, it allows you to create fonts on-the-fly, 
enabling dynamic font loading. The class can be found inside the header file [`FontManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/FontManager.h).

>**Note**: The DYNAMIC `FontManager` allows you to create fonts on-the-fly and use them as needed. 
    These fonts are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Font> create(const std::string& fontPath)`: Creates a new [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) by specifying the file path.

### Example Usage

```c++
#include <hgui/header/FontManager.h>

{ // Example Usage of FontManager (DYNAMIC)
    std::string fontPath = "path/to/your/font.ttf";

    // Create a font
    std::shared_ptr<hgui::kernel::Font> customFont = hgui::FontManager::create(fontPath);

    // Use the font as needed
    // (Render text using the custom font here)
} // Here the custom font is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom font with the `FontManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `FontManager` class, located in the `hgui` namespace and configured in STATIC mode, is a critical component 
for managing [`Fonts`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) in your graphical application. It allows you to create fonts with unique identifiers and 
stores them for later use. The class can be found inside the header file [`FontManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/FontManager.h).

>**Note**: The STATIC `FontManager` enables you to create fonts with unique identifiers stored inside the class. 
    These fonts are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Font>& create(const std.string& fontID, const std::string& fontPath)`: 
    Creates a new [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) with a unique identifier, specifying the file path.

- `const std.shared_ptr<kernel::Font>& get(const std::string& fontID)`: Retrieves the [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) associated with the 
    provided unique identifier.

- `void destroy(const std::initializer_list<std::string>& fontsID)`: Destroys the [fonts](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) associated with the 
    provided unique identifiers or clears all created [fonts](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/FontManager.h>

// Example Usage of FontManager (STATIC)
std::string fontPath = "path/to/your/font.ttf";

// Create a custom font with a unique identifier
const std::string customFontID = "my_custom_font";
{
    const std::shared_ptr<hgui::kernel::Font>& myCustomFont = hgui::FontManager::create(customFontID, fontPath);
} // Here only the shared_ptr is destroyed, but not the Font

{ // You can then retrieve and use the custom font later
    const std::shared_ptr<hgui::kernel::Font>& retrievedCustomFont = hgui::FontManager::get(customFontID);
    // Use the custom font as needed
    // (Render text using the custom font here)

    // Destroy or clear fonts as needed
    hgui::FontManager::destroy({ customFontID }); // Here the custom font is destroyed
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom font with a unique identifier, 
    retrieve the custom font later using the identifier, and apply it for rendering text. The STATIC `FontManager` 
    allows you to manage fonts with ease for various text rendering purposes.