# Label

## Overview

The `Label` class in the `hgui::kernel` namespace is designed to display labels within your graphical application. Labels can be used to present information, titles, or any textual content. This class extends the [`Widget`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Widget) class and includes features for setting and managing text, font, font size, color, and scale. The class can be found in the header file [`Label.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Label.h).

## Custom Types

- `typedef std::tuple<unsigned int, color, float> TextOption`: Represents a text option with font size, [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and scale parameters.

## Constructors

- `Label(const std::string& text, const std::shared_ptr<Shader>& shader, const point& position, const std::shared_ptr<Font>& font, unsigned int fontSize, const color& color, float scale, floatangularRotation)`: Constructs a `Label` object with the specified text, [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point), [font](https://github.com/Horizon-NTH/HorizonGUI/wiki/Font), font size, [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), scale and anggular roatation.

## Member Functions

- `std::string get_text() const`: Retrieves the current text content of the label.

- `void set_text(const std::string& newText)`: Sets the text content of the label to the specified text.

- `unsigned int get_font_size() const`: Retrieves the font size used for rendering the label.

- `void set_font_size(unsigned int fontSize)`: Sets the font size for rendering the label.

- `void set_width(unsigned int newWidth)`: Sets the width of the label.

>**Note**: This function can take some times so use it with parsimoni. It will also change the height of the label.

- `void set_height(unsigned int newHeight)`: Sets the height of the label.

>**Note**: This function can take some times so use it with parsimoni. It will also change the width of the label.

- `void draw() const override`: Draws the label.

- `bool is_inside(const point& point) const override`: Indicates whether the given [point](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#point) is over the label.

## Example Usage

```cpp
#include <hgui/header/Label.h>

// Example Usage of Label class
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
std::shared_ptr<hgui::Font> font = /* initialize font */;
hgui::kernel::Label label("Hello, World!", shader, hgui::point(100, 100), font, 24, hgui::color(1.0f, 1.0f, 1.0f), 1.0f, 0.0f);

// Get current label text
std::string labelText = label.get_text();

// Change label text
label.set_text("New Text Content");

// Get font size
unsigned int fontSize = label.get_font_size();

// Change font size
label.set_font_size(30);

// Set label width or height
label.set_width(200);
label.set_height(50);

// Draw the label
label.draw();
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a `Label` object with specific text, font, font size, color, scale and rotation settings. You can get and set the label's text content, font size, and dimensions. The label can be rendered within your graphical application using the `draw` function, which displays the text according to the specified configuration. This class is suitable for displaying text labels in your user interface.