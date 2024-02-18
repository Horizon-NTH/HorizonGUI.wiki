# BufferManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `BufferManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, is a versatile tool 
for managing [`Buffers`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) creation in your graphical application. In this mode, it allows you to create buffers 
on the fly. The class can be found inside the header file [`BufferManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/BufferManager.h).

>**Note**: The DYNAMIC `BufferManager` allows you to create buffers on the fly and store them as needed. 
    These buffers are not kept permanently and are the responsibility of the user to manage and clear as required.

### Member Functions

- `std::shared_ptr<kernel::Buffer> create(const std::shared_ptr<kernel::Shader>& shader, const size& bufferSize)`: 
    Creates a new [buffer](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) with the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) and buffer [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size).

### Example Usage

```c++
#include <hgui/header/BufferManager.h>

{ // Example Usage of BufferManager (DYNAMIC)
    std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
    hgui::size bufferSize(800, 600);

    // Create a buffer
    std::shared_ptr<hgui::kernel::Buffer> myBuffer = hgui::BufferManager::create(shader, bufferSize);

    myBuffer->bind();
    // (Apply shader effects here)
    myBuffer->unbind();
} // Here the destructor of myBuffer is called

```

>**Note**: In the "Example Usage" section, we demonstrate how to create a buffer with the `BufferManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `BufferManager` class, located in the `hgui` namespace and configured in STATIC mode, is an essential component 
for managing [`Buffers`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) creation in your graphical application. It allows you to create buffers with unique 
identifiers and the `BufferManager` class stores them for later use. 
The class can be found inside the header file [`BufferManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/BufferManager.h).

>**Note**: The STATIC `BufferManager` allows you to create buffers with unique identifier stored inside the class. 
    These buffers are permanently store until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Buffer>& create(const std::string& bufferID, 
    const std::shared_ptr<kernel::Shader>& shader, const size& bufferSize)`: 
    Creates a new [buffer](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) with a unique identifier, the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), and buffer [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size).

- `const std::shared_ptr<kernel::Buffer>& get(const std::string& bufferID)`: 
  Retrieves the [buffer](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) associated with the provided unique identifier.

>**Note**: You can get the default [buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) id with predefined 
    [macro](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#framebuffer).

- `void destroy(const std::initializer_list<std::string>& buffersID = {})`: Destroys the [buffers](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) associated with 
    the provided unique identifiers, or clears all created buffers if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/BufferManager.h>

// Example Usage of BufferManager (STATIC)
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
hgui::size bufferSize(800, 600);

// Create a buffer with a unique identifier
const std::string bufferID = "my_buffer";

{
    const std::shared_ptr<hgui::kernel::Buffer>& myBuffer = hgui::BufferManager::create(bufferID, shader, bufferSize);
} // Here only the shared_ptr is destroy but not the Buffer

{ // You can then retrieve and use the buffer later
    const std::shared_ptr<hgui::kernel::Buffer>& retrievedBuffer = hgui::BufferManager::get(bufferID);
    retrievedBuffer->bind();
    // (Apply shader effects here)
    retrievedBuffer->unbind();

    // Destroy or clear buffers as needed
    hgui::BufferManager::destroy({ bufferID  }); // Here the destructor of the buffer will be called
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a buffer with a unique identifier, 
    retrieve the buffer later using the identifier, and apply shader effects. The STATIC `BufferManager` allows you to 
    create, retrieve, and manage buffers with ease for different rendering purposes.