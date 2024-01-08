# Texture

## Overview

The `Texture` class in the `hgui::kernel` namespace is designed for handling 2D [textures](https://www.khronos.org/opengl/wiki/Texture). It provides the ability to load, manage, and use textures in rendering. The class encapsulates a texture ID, along with an associated image, and facilitates texture binding. The class is defined in the header file [`Texture.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Texture.h).

## Constructors

- `explicit Texture(const std::shared_ptr<Image>& image)`: Constructs a `Texture` object using a shared pointer to an [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image). The constructor initializes the texture and sets its parameters.

## Member Functions

- `void bind() const`: Binds the texture, making it active for rendering.

- `GLuint get_id() const`: Retrieves the ID of the texture.

- `const std::shared_ptr<Image>& get_image() const`: Retrieves the associated [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image) as a shared pointer.

## Example Usage

```cpp
#include <hgui/header/Texture.h>

// Example Usage of Texture class
std::shared_ptr<Image> textureImage = hgui::image_loader("path_to_texture.png");
hgui::kernel::Texture texture(textureImage);

// Bind the texture for rendering
texture.bind();

// Use the texture for rendering
```

>**Note**: In the "Example Usage" section, ensure you replace `"path_to_texture.png"` with the actual path to the texture image you want to use and if you want to read more about the image_loader function, see [this](https://github.com/Horizon-NTH/HorizonGUI/wiki/Function#image_loader).