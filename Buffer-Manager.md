# BufferManager

### Overview

The `BufferManager` class, located in the `hgui` namespace, is a versatile tool 
for managing [`Buffers`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) creation in your graphical application. 
The class can be found inside the header file [`BufferManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/BufferManager.h).

### Member Functions

- `std::shared_ptr<kernel::Buffer> create(const std::shared_ptr<kernel::Shader>& shader, const size& bufferSize)`: 
    Creates a new [buffer](https://github.com/Horizon-NTH/HorizonGUI/wiki/Buffer) with the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) and buffer [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size).

### Example Usage

```c++
#include <hgui/header/BufferManager.h>

{ // Example Usage of BufferManager
    std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
    hgui::size bufferSize(800, 600);

    // Create a buffer
    std::shared_ptr<hgui::kernel::Buffer> myBuffer = hgui::BufferManager::create(shader, bufferSize);

    myBuffer->bind();
    // (Apply shader effects here)
    myBuffer->unbind();
} // Here the destructor of myBuffer is called

```

>**Note**: In the "Example Usage" section, we demonstrate how to create a buffer with the `BufferManager` class.