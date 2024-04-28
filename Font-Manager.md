# FontManager

### Overview

The `FontManager` class, located in the `hgui` namespace, offers a flexible approach 
for managing [`Fonts`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) in your graphical application.
The class can be found inside the header file [`FontManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/FontManager.h).

### Member Functions

- `std::shared_ptr<kernel::Font> create(const std::string& fontPath)`: Creates a new [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font) by specifying the file path.

### Example Usage

```c++
#include <hgui/header/FontManager.h>

{ // Example Usage of FontManager
    std::string fontPath = "path/to/your/font.ttf";

    // Create a font
    std::shared_ptr<hgui::kernel::Font> customFont = hgui::FontManager::create(fontPath);

    // Use the font as needed
    // (Render text using the custom font here)
} // Here the custom font is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom font with the `FontManager` class.
