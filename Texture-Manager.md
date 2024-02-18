# TextureManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `TextureManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, 
provides a dynamic way to manage [`Texture`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) in your graphical application. In this mode, 
it allows you to create textures on-the-fly, enabling you to generate and use textures as needed. 
The class can be found inside the header file [`TextureManager`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/TextureManager.h).

>**Note**: The DYNAMIC `TextureManager` allows you to create textures dynamically and use them as needed. 
    These textures are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Texture> create(const std::shared_ptr<kernel::Image>& image)`: 
    Creates a new [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) using an [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image).

### Example Usage

```c++
#include <hgui/header/TextureManager.h>

{ // Example Usage of TextureManager (DYNAMIC)
    std::shared_ptr<hgui::kernel::Image> image = /* initialize image */;

    // Create a texture
    std::shared_ptr<hgui::kernel::Texture> customTexture = hgui::TextureManager::create(image);

    // Use the texture as needed
    // (Apply the texture to objects here)
} // Here the custom texture is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom texture with the `TextureManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `TextureManager` class, located in the `hgui` namespace and configured in STATIC mode, 
is an essential component for managing [`Textures`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) in your graphical application. 
It allows you to create textures with unique identifiers and stores them for later use. 
The class can be found inside the header file [`TextureManager`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/TextureManager.h).

>**Note**: The STATIC `TextureManager` enables you to create textures with unique identifiers stored inside the class. 
    These textures are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Texture>& create(const std.string& textureID, const std::shared_ptr<kernel::Image>& image)`: 
    Creates a new [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) with a unique identifier using an [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image).

- `const std.shared_ptr<kernel::Texture>& get(const std::string& textureID)`: 
    Retrieves the [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) associated with the provided unique identifier.

- `void destroy(const std::initializer_list<std::string>& texturesID)`: Destroys the [textures](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) associated with 
    the provided unique identifiers or clears all created [textures](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/TextureManager.h>

// Example Usage of TextureManager (STATIC)
std::shared_ptr<hgui::kernel::Image> image = /* initialize image */;

// Create a custom texture with a unique identifier
const std::string customTextureID = "my_custom_texture";
{
    const std::shared_ptr<hgui::kernel::Texture>& myCustomTexture = hgui::TextureManager::create(customTextureID, image);
} // Here only the shared_ptr is destroyed, but not the Texture

{ // You can then retrieve and use the custom texture later
    const std::shared_ptr<hgui::kernel::Texture>& retrievedCustomTexture = hgui::TextureManager::get(customTextureID);
    // Use the custom texture as needed
    // (Apply the custom texture to objects here)

    // Destroy or clear textures as needed
    hgui::TextureManager::destroy({ "my_custom_texture" }); // Here the custom texture is destroyed
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom texture with a unique identifier, 
    retrieve the custom texture later using the identifier, and apply it to objects. The STATIC `TextureManager` 
    allows you to manage textures with ease for various graphical purposes.