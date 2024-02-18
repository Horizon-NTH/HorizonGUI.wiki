# SpriteManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `SpriteManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, provides dynamic 
management of [`Sprites`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) and [`AnimatedSprites`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Animated-Sprite) in your graphical application. In this mode, 
it allows you to create sprites on-the-fly, enabling you to generate and use sprites as needed. 
The class can be found inside the header file [`SpriteManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SpriteManager.h).

>**Note**: The DYNAMIC `SpriteManager` allows you to create sprites dynamically and use them as needed. 
    These sprites are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Sprite> create(const std::variant<std::shared_ptr<kernel::Texture>, 
    std::shared_ptr<kernel::Image>>& texture, const size& size, const point& position, const color& color = HGUI_COLOR_WHITE, 
    float angularRotation = 0.0f)`: Creates a new [sprite](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) by specifying a [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) or 
    [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and angular rotation.

- `std::shared_ptr<kernel::AnimatedSprite> create(const std::shared_ptr<kernel::GIF>& gif, const size& size, 
    const point& position, const color& color = HGUI_COLOR_WHITE, float angularRotation = 0.0f)`: 
    Creates a new [animated sprite](https://github.com/Horizon-NTH/HorizonGUI/wiki/Animated-Sprite) by specifying a [gif](https://github.com/Horizon-NTH/HorizonGUI/wiki/GIF), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), 
    and angular rotation.

### Example Usage

```c++
#include <hgui/header/SpriteManager.h>

{ // Example Usage of SpriteManager (DYNAMIC)
    std::variant<std::shared_ptr<hgui::kernel::Texture>, std::shared_ptr<hgui::kernel::Image>> texture = /* initialize texture or image */;
    hgui::size spriteSize(64, 64);
    hgui::point spritePosition(100, 100);
    hgui::color spriteColor = HGUI_COLOR_WHITE;
    float spriteRotation = 45.0f;

    // Create a sprite
    std::shared_ptr<hgui::kernel::Sprite> customSprite = hgui::SpriteManager::create(texture, spriteSize, spritePosition, spriteColor, spriteRotation);

    std::shared_ptr<hgui::kernel::GIF> gif = = /* initialize your gif */
    // Create an animated sprite
    std::shared_ptr<hgui::kernel::AnimatedSprite> customAnimatedSprite = hgui::SpriteManager::create(gif, spriteSize, spritePosition, spriteColor, spriteRotation);
    customAnimatedSprite->play(); // Initialize the playback of the gif

    // Use the sprite as needed
    // (Render objects using the custom sprite here)
} // Here the custom sprite and animated sprite are destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom sprite and an animated sprite with the `SpriteManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `SpriteManager` class, located in the `hgui` namespace and configured in STATIC mode, 
is an essential component for managing [`Sprites`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) and [`AnimatedSprites`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Animated-Sprite) in your graphical application. 
It allows you to create sprites with unique identifiers and stores them for later use. 
The class can be found inside the header file [`SpriteManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SpriteManager.h).

>**Note**: The STATIC `SpriteManager` enables you to create sprites with unique identifiers stored inside the class. 
    These sprites are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Sprite>& create(const std.string& spriteID, 
    const std::variant<std::shared_ptr<kernel::Texture>, std::shared_ptr<kernel::Image>>& texture, 
    const size& size, const point& position, const color& color = HGUI_COLOR_WHITE, float angularRotation = 0.0f)`: 
    Creates a new [sprite](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) with a unique identifier, specifying a [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) or [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), 
    [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and angular rotation.

- `const std::shared_ptr<kernel::AnimatedSprite>& create(const std.string& spriteID, 
    const std::shared_ptr<kernel::GIF>& gif, const size& size, const point& position, 
    const color& color = HGUI_COLOR_WHITE, float angularRotation = 0.0f)`: Creates a new [animated sprite](https://github.com/Horizon-NTH/HorizonGUI/wiki/Animated-Sprite) with a 
    unique identifier, specifying a [gif](https://github.com/Horizon-NTH/HorizonGUI/wiki/GIF), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), 
    and angular rotation.

- `const std.shared_ptr<kernel::Sprite>& get(const std::string& spriteID)`: 
    Retrieves the [sprite](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) associated with the provided unique identifier.

>**Note**: If you know that the sprite you are retrieving is an 
    `[`AnimatedSprite`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Animated-Sprite)`, 
    you can use `std::dynamic_pointer_cast` to set the correct type of the retrieved `shared_ptr`.

- `void destroy(const std::initializer_list<std::string>& spritesID)`: Destroys the [sprite](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) or the 
    [animated sprite](https://github.com/Horizon-NTH/HorizonGUI/wiki/Animated-Sprite) associated with the provided unique identifiers or clears all created [sprites](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) 
    and [animated sprites](https://github.com/Horizon-NTH/HorizonGUI/wiki/Animated-Sprite) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/SpriteManager.h>

// Example Usage of SpriteManager (STATIC)
std::variant<std::shared_ptr<hgui::kernel::Texture>, std::shared_ptr<hgui::kernel::Image>> texture = /* initialize texture or image */;
hgui::size spriteSize(64, 64);
hgui::point spritePosition(100, 100);
hgui::color spriteColor = hgui::HGUI_COLOR_WHITE;
float spriteRotation = 45.0f;

// Create a custom sprite with a unique identifier
const std::string customSpriteID = "my_custom_sprite";
{
    const std::shared_ptr<hgui::kernel::Sprite>& myCustomSprite = hgui::SpriteManager::create(customSpriteID, texture, spriteSize, spritePosition, spriteColor, spriteRotation);
} // Here only the shared_ptr is

 destroyed, but not the Sprite

{ // You can then retrieve and use the custom sprite later
    const std::shared_ptr<hgui::kernel::Sprite>& retrievedCustomSprite = hgui::SpriteManager::get(customSpriteID);
    // Use the custom sprite as needed
    // (Render objects using the custom sprite here)

    // Destroy or clear sprites as needed
    hgui::SpriteManager::destroy({ customSpriteID }); // Here the custom sprite is destroyed
}

std::shared_ptr<hgui::kernel::GIF> gif = /* initialize your gif */;
// Create a custom animated sprite with a unique identifier
const std::string customSpriteID = "my_custom_sprite";
{
    const std::shared_ptr<hgui::kernel::Sprite>& myCustomSprite = hgui::SpriteManager::create(customSpriteID, gif, spriteSize, spritePosition, spriteColor, spriteRotation);
} // Here only the shared_ptr is

 destroyed, but not the Sprite

{ // You can then retrieve, cast and use the custom animated sprite later
    auto& retrievedCustomSprite = std::dynamic_pointer_cast<AnimatedSprite>(hgui::SpriteManager::get(customSpriteID));
    // Use the custom sprite as needed
    retrievedCustomSprite->play();  // Initialize the playback of the gif

    // Destroy or clear sprites as needed
    hgui::SpriteManager::destroy({ customSpriteID }); // Here the custom animated sprite is destroyed
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom sprite with a unique identifier, 
    retrieve the custom sprite later using the identifier, and use it for rendering objects. The STATIC `SpriteManager` 
    allows you to manage sprites with ease for various rendering purposes.