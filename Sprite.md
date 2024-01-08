# Sprite

## Overview

The `Sprite` class, located in the `hgui::kernel` namespace, represents a graphical element that displays an [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image) or [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture). [Sprites](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)) are commonly used to render images, textures, or icons within your graphical application. This class extends the [`Widget`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Widget) class and allows you to create and manipulate sprites with various properties, such as [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture). The class can be found in the header file [`Sprite.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Sprite.h).

## Constructors

- `Sprite(const std::shared_ptr<Shader>& shader, const std::shared_ptr<Texture>& texture, const size& size, const point& position, const color& color, float angularRotation)`: Constructs a `Sprite` object with the specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and angular rotation.

## Member Functions

- `void draw() const override`: Draws the sprite.

- `bool is_inside(const point& point) const override`: Indicates whether the given [point](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) is over the sprite.

- `void set_position(const point& newPosition) override`: Sets the [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) of the sprite.

- `void set_texture(const std::shared_ptr<Texture>& newTexture)`: Sets a new [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/texture) for the sprite, allowing you to change the [image](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image) or [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) displayed.

## Example Usage

```cpp
#include <hgui/header/Sprite.h>

// Example Usage of Sprite class
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
std::shared_ptr<hgui::Texture> texture = /* initialize texture */;

hgui::kernel::Sprite sprite(shader, texture, hgui::size(100, 100), hgui::point(300, 300), hgui::color(1.0f, 1.0f, 1.0f), 0.0f);

// Set the position of the sprite
sprite.set_position(hgui::point(400, 400));

// Set a new texture for the sprite
std::shared_ptr<hgui::Texture> newTexture = /* initialize new texture */;
sprite.set_texture(newTexture);

// Draw the sprite
sprite.draw();
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a `Sprite` object with a shader, texture, size, position, color, and angular rotation. You can set the position of the sprite, change the texture, and draw the sprite to display it within your graphical application. This class is ideal for rendering images and textures in your user interface.