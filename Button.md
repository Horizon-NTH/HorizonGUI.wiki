# Button

## Overview

The `Button` class, located in the `hgui::kernel` namespace, is a user interface element designed to respond to user 
interactions. Buttons are commonly used to trigger actions when clicked, providing interactivity within your graphical 
application. This class extends the [`Widget`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Widget) class and features functionalities such as setting 
[button states](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#state), specifying [text labels](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label), assigning custom [textures](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) or [images](https://github.com/Horizon-NTH/HorizonGUI/wiki/Image), 
and defining button behavior. The class can be found in the header file [`Button.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Button.h).

## Constructors

- `Button(const std::function<void()>& function, const std::shared_ptr<Shader>& shader, const size& size, 
    const point& position, const std::shared_ptr<Label>& text, const std::tuple<color, color, color>& colors, HGUI_PRECISION rotation, 
    float cornerAngularRadius, bool blurrOnHover = true, const std::shared_ptr<Texture>& = nullptr)`: Constructs a `Button` object with the 
    specified action function, [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [text label](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label), [colors](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color) (normal color, hover color and pressed color), rotation, corner angular radius, and optional [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) and let you choose if the button will be blurred when in focus.

## Member Functions

- `void press() const`: Simulates a button press, invoking the assigned action function.

- `void set_state(const state& state)`: Sets the [state](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#state) of the button, which define the button's appearance and behavior.

- `void set_text(const std::shared_ptr<Label>& text)`: Sets the [text label](https://github.com/Horizon-NTH/HorizonGUI/wiki/Label) of the button.

- `void set_color(const std::tuple<color, color, color>& newColors)`: Sets the [colors ](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color) of the button (normal color, hover color and pressed color).

- `void set_textures(const std::shared_ptr<Texture>& texture)`: Sets a [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) for the button, customizing its appearance.

- `void set_blurr_on_hover(bool blurrOnHover)`: Set the option of blurring button when in focus

- `const state& get_state() const`: Retrieves the current [state](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#state) of the button.

- `const std::tuple<color, color, color>& get_color() const`: Retrieves the current [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color) of the button (normal color, hover color and pressed color).

- `const std::shared_ptr<Texture>& get_texture() const`: Retrieves the current [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) of the button.

- `const std::function<void()>& get_function() const`: Retrieves the current [function](https://en.cppreference.com/w/cpp/utility/functional/function) of the button.

- `bool get_blurr_on_hover() const`: Retrieves the current status of the blurr on hover option.

## Example Usage

```c++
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

>**Note**: In the "Example Usage" section, we demonstrate how to create a `Button` object with an action function, 
    shader, size, position, text label, color, rotation, and corner radius settings. You can simulate a button press, 
    change the button's state, get the current state, and assign a texture to customize the button's appearance. 
    The `draw` function renders the button, and the action function is invoked when the button is pressed. 
    This class is ideal for implementing interactive buttons within your user interface.