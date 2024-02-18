# CanvasManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `CanvasManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, is a versatile tool for 
managing [`Canvas`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Canvas) creation in your graphical application. In this mode, it allows you to create canvases 
on the fly. The class can be found inside the header file [`CanavasManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/CanavasManager.h).

>**Note**: The DYNAMIC `CanvasManager` allows you to create canvases on the fly and store them as needed.
    These canvases are not kept permanently and are the responsibility of the user to manage and clear as required.

### Member Functions

- `std::shared_ptr<hgui::kernel::Canvas> create(const std::shared_ptr<kernel::Shader>& shader, const size& size, 
    const point& position, const color& color = HGUI_COLOR_WHITE, float angularRotation = 0.0f)`: 
    Creates a new [canvas](https://github.com/Horizon-NTH/HorizonGUI/wiki/Canvas) with the specified parameters.

>**Note**: The shader parameter let you choose if you want to use the default canvas 
    [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) by passing nullptr or creating you own shader. 
    If you want to know how work the default [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), please 
    take a look at the [source code](https://github.com/Horizon-NTH/HorizonGUI/tree/master/src/shaders).

### Example Usage

```c++
#include <hgui/header/CanvasManager.h>

{ // Example Usage of CanvasManager (DYNAMIC)
    std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
    hgui::size canvasSize(800, 600);
    hgui::point canvasPosition(200, 200);

    // Create a canvas
    std::shared_ptr<hgui::kernel::Canvas> myCanvas = hgui::CanvasManager::create(shader, canvasSize, canvasPosition, HGUI_COLOR_WHITE, 0.0f);

    myCanvas->draw();
    // (Apply canvas effects here)
} // Here the destructor of myCanvas is called

```

>**Note**: In the "Example Usage" section, we demonstrate how to create a canvas with the `CanvasManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `CanvasManager` class, located in the `hgui` namespace and configured in STATIC mode, is an essential component 
for managing [`Canvas`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Canvas) creation in your graphical application. It allows you to create canvases with 
unique identifiers, and the `CanvasManager` class stores them for later use. 
The class can be found inside the header file [`CanavasManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/CanavasManager.h)

>**Note**: The STATIC `CanvasManager` allows you to create canvases with unique identifiers stored inside the class. 
    These canvases are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<hgui::kernel::Canvas>& create(const std::string& canvasID, 
    const std::shared_ptr<kernel::Shader>& shader, const size& size, const point& position, 
    const color& color = HGUI_COLOR_WHITE, float angularRotation = 0.0f)`: Creates a new [canvas](https://github.com/Horizon-NTH/HorizonGUI/wiki/Canvas) with a 
    unique identifier and the specified parameters.

>**Note**: The shader parameter let you choose if you want to use the default canvas 
    [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) by passing nullptr or creating you own shader. 
    If you want to know how work the default [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), 
    please take a look at the [source code](https://github.com/Horizon-NTH/HorizonGUI/blob/master/src/CanvasManager.cpp).

- `const std::shared_ptr<hgui::kernel::Canvas>& get(const std::string& canvasID)`: 
    Retrieves the [canvas](https://github.com/Horizon-NTH/HorizonGUI/wiki/Canvas) associated with the provided unique identifier.

- `void destroy(const std::initializer_list<std::string>& canvasID)`: Destroys the [canvases](https://github.com/Horizon-NTH/HorizonGUI/wiki/Canvas) associated with 
    the provided unique identifiers or clears all created canvases if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/CanvasManager.h>

// Example Usage of CanvasManager (STATIC)
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
hgui::size canvasSize(800, 600);
hgui::point canvasPosition(200, 200);

// Create a canvas with a unique identifier
const std::string canvasID = "my_canvas";

{
    const std::shared_ptr<hgui::kernel::Canvas>& myCanvas = hgui::CanvasManager::create(canvasID, shader, canvasSize, canvasPosition, HGUI_COLOR_WHITE, 0.0f);
} // Here only the shared_ptr is destroyed, but not the Canvas

{ // You can then retrieve and use the canvas later
    const std::shared_ptr<hgui::kernel::Canvas>& retrievedCanvas = hgui::CanvasManager::get(canvasID);
    retrievedCanvas->draw();
    // (Apply canvas effects here)

    // Destroy or clear canvases as needed
    hgui::CanvasManager::destroy({ "my_canvas" }); // Here the destructor of the canvas will be called
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a canvas with a unique identifier, 
    retrieve the canvas later using the identifier, and apply canvas effects. The STATIC `CanvasManager` allows you 
    to create, retrieve, and manage canvases with ease for various rendering purposes.