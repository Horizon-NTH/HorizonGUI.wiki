# Font

## Overview

The `Font` class in the `hgui::kernel` namespace is responsible for managing [fonts](https://en.wikipedia.org/wiki/Font) in your application. It provides the ability to load and use fonts from a specified font file. This class is particularly useful for rendering text with different fonts and sizes. The `Font` class operates in conjunction with the `Character` structure, which encapsulates information about individual characters of the loaded font. The class can be found in the header file [`Font.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Font.h) and uses [Freetype](http://freetype.org) to load font.

## Character Structure

The `Character` structure is used to represent individual characters loaded from a font file. It provides information about the character's rendering properties and information about the glyphs.

- `GLuint textureID`: The OpenGL texture ID associated with the character. This texture is used when rendering the character to the screen. It contains the character's glyph or image.

- `size size`: The [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#size) of the character.

- `ivec2 bearing`: The bearing, represented as an instance of [ivec2](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#typedefs). The bearing is an offset from the baseline to the top-left corner of the character. It is important for positioning the character correctly in text rendering.

- `unsigned int advance`: The advance value represents how far to move the cursor horizontally after rendering this character. It indicates the distance between the origin and the next character's origin.

>**Note**: If you want to learn more about glyph, read [this](http://freetype.org/freetype2/docs/glyphs/index.html)

## Constructors

- `Font(const std::string& fontPath)`: Constructs a `Font` object, specifying the file path of the font to be loaded.

- `~Font()`: Destructs the `Font`, releasing associated resources.

## Member Functions

- `Character get_char(char character, unsigned int size) const`: Retrieves a [`Character`](#character-structure) struct for the specified character and font size.

- `void load_font(unsigned int size)`: Loads the font for a specific size. The loaded font can be accessed using the `get_char` function.

- `bool is_load(unsigned int size) const`: Checks if the font for a specific size is loaded and ready for use.

## Example Usage

```cpp
#include <hgui/header/Font.h>

// Example Usage of Font class
hgui::kernel::Font font("path/to/your/font.ttf");

// Load fonts for various sizes
font.load_font(12);
font.load_font(18);

// Check if a font is loaded
if (font.is_load(18))
{
    // Render text using the loaded font
    hgui::kernel::Character charInfo = font.get_char('A', 18);

    // Retrieve texture ID, size, bearing, and advance
    GLuint textureID = charInfo.textureID;
    hgui::size charSize = charInfo.size;
    ivec2 bearing = charInfo.bearing;
    unsigned int advance = charInfo.advance;
}
```

>**Note**: In the "Example Usage" section, you should load fonts for various sizes as needed, and then check if a font is loaded for a specific size using `is_load`. Once loaded, you can retrieve character information using `get_char`, which provides details such as texture ID, size, bearing, and advance.