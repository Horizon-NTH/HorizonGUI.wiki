# AnimatedSprite

The `AnimatedSprite` class, located in the `hgui::kernel` namespace, is an extension of the [`Sprite`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) class, 
designed specifically for handling animated sprites. Animated sprites are graphical elements that display a 
sequence of images or frames. This class extends the functionality of the [`Sprite`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Sprite) 
class by introducing features for playing, pausing, stopping, and looping animated sequences and 
use [`GIF`](https://github.com/Horizon-NTH/HorizonGUI/wiki/GIF) class as data. The class can be found in the header file [`AnimatedSprite.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/AnimatedSprite.h).

## Constructors

- `AnimatedSprite(const std::shared_ptr<Shader>& shader, const std::shared_ptr<GIF>& gif, const size& size, 
    const point& position, const color& color, float angularRotation)`: Constructs an `AnimatedSprite` object with the 
    specified [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader), [GIF](https://github.com/Horizon-NTH/HorizonGUI/wiki/GIF), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [color](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), and angular rotation.

## Member Functions

- `const std::shared_ptr<GIF>& get_gif() const`: Retrieves the [GIF](https://github.com/Horizon-NTH/HorizonGUI/wiki/GIF) associated with the animated sprite.

- `void set_gif(const std::shared_ptr<GIF>& gif)`: Sets a new [GIF](https://github.com/Horizon-NTH/HorizonGUI/wiki/GIF) for the animated sprite, allowing you to change the animated sequence.

- `void play()`: Initiates the playback of the animated sequence.

- `void pause()`: Pauses the playback of the animated sequence.

- `void stop()`: Stops the playback of the animated sequence.

- `void loop()`: Enables looping of the animated sequence.

- `void stop_loop()`: Disables looping of the animated sequence.

- `bool is_playing() const`: Indicates whether the animated sequence is currently playing.

- `bool is_looping() const`: Indicates whether the animated sequence is set to loop.

## Example Usage

```c++
#include <hgui/header/AnimatedSprite.h>

// Example Usage of AnimatedSprite class
std::shared_ptr<hgui::kernel::Shader> shader = /* initialize shader */;
std::shared_ptr<hgui::GIF> gif = /* initialize GIF */;
hgui::kernel::AnimatedSprite animatedSprite(shader, gif, hgui::size(100, 100), hgui::point(300, 300), hgui::color(1.0f, 1.0f, 1.0f), 0.0f);

// Set a new GIF for the animated sprite
std::shared_ptr<hgui::GIF> newGIF = /* initialize new GIF */;
animatedSprite.set_gif(newGIF);

// Play the animated sequence
animatedSprite.play();

// Pause the animated sequence
animatedSprite.pause();

// Stop the animated sequence
animatedSprite.stop();

// Enable looping of the animated sequence
animatedSprite.loop();

// Disable looping of the animated sequence
animatedSprite.stop_loop();

// Check if the animated sequence is playing
bool isPlaying = animatedSprite.is_playing();

// Check if the animated sequence is set to loop
bool isLooping = animatedSprite.is_looping();
```

>**Note**: In the "Example Usage" section, we demonstrate how to create an `AnimatedSprite` object with a shader, GIF, 
    size, position, color, and angular rotation. You can set a new GIF, play, pause, stop, loop, and check the playback 
    status of the animated sequence. This class is ideal for handling animated sprites in your graphical application.