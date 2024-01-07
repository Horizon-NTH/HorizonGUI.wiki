# Button

## Overview

The `Button` class, located in the `hgui::kernel` namespace, is a user interface element designed to respond to user interactions. Buttons are commonly used to trigger actions when clicked, providing interactivity within your graphical application. This class extends the [`Widget`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Widget) class and features functionalities such as setting [button states](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#state), specifying [text labels](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label), assigning custom [textures](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) or [images](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image), and defining button behavior. The class can be found in the header file [`Button.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Button.h).

## Constructors

- `Button(const std::function<void()>& function, const std::shared_ptr<Shader>& shader, const size& size, const point& position, const std::shared_ptr<Label>& text, const color& color, float angularRotation, float cornerAngularRadius, const std::shared_ptr<Texture>& = nullptr)`: Constructs a `Button` object with the specified action function, [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [text label](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), angular rotation, corner angular radius, and optional [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture).

## Member Functions

- `void press() const`: Simulates a button press, invoking the assigned action function.

- `void draw() const override`: Draws the button.

- `bool is_inside(const point& point) const override`: Indicates whether the given [point](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) is over the widget.

- `void set_position(const point& newPosition) override`: Sets the [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) of the button.

- `void set_state(const state& state)`: Sets the [state](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#state) of the button, wich define the button's appearance and behavior.

- `void set_color(const color& newColor)`: Sets the [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#color) of the button.

- `const state& get_state() const`: Retrieves the current [state](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#state) of the button.

- `void set_textures(const std::shared_ptr<Texture>& texture)`: Sets a [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) for the button, customizing its appearance.

## Example Usage

```cpp
#include <hgui/header/Button.h>

// Example Usage of Button class
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
std::shared_ptr<hgui::kernel::Label> label = /* initialize label */;
std::function<void()> buttonFunction = /* initialize button action */;
std::shared_ptr<hgui::Texture> texture = /* initialize button texture */;

hgui::kernel::Button button(buttonFunction, shader, hgui::size(100, 40), hgui::point(200, 200), label, hgui::color(0.2f, 0.7f, 0.3f), 0.0f, 0.2f, texture);

// Simulate button press
button.press();

// Set the button's state
button.set_state(hgui::state::PRESS);

// Get the current button state
hgui::state buttonState = button.get_state();

// Assign a texture to the button
button.set_textures(texture);

// Draw the button
button.draw();
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a `Button` object with an action function, shader, size, position, text label, color, rotation, and corner radius settings. You can simulate a button press, change the button's state, get the current state, and assign a texture to customize the button's appearance. The `draw` function renders the button, and the action function is invoked when the button is pressed. This class is ideal for implementing interactive buttons within your user interface.