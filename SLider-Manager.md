# SliderManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `SliderManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, 
provides a flexible way to manage [`Sliders`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider) in your graphical application. 
In this mode, it allows you to create sliders on-the-fly, enabling dynamic slider generation. 
The class can be found inside the header file [`SliderManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SliderManager.h).

>**Note**: The DYNAMIC `SliderManager` allows you to create sliders on-the-fly and use them as needed. 
    These sliders are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Slider> create(const kernel::Ranges& range, const size& size, const point& position, 
    const color& inactiveBarColor = hgui::color(66), const color& activeBarColor = hgui::color(9, 127, 224), 
    const color& sliderColor = HGUI_COLOR_WHITE, const Function& function = []{}, HGUI_PRECISION angularRotation = 0.f)`: 
    Creates a new [slider](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider) by specifying [range](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider#ranges-structure), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [colors](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), function, and rotation.

### Example Usage

```c++
#include <hgui/header/SliderManager.h>

{ // Example Usage of SliderManager (DYNAMIC)
    hgui::kernel::Ranges sliderRange{ 0.0, 100.0, 1, 2 };
    hgui::size sliderSize{ 200, 20 };
    hgui::point sliderPosition{ 100, 100 };
    hgui::color inactiveColor(66);
    hgui::color activeColor(9, 127, 224);
    hgui::color sliderColor = HGUI_COLOR_WHITE;

    // Create a slider
    std::shared_ptr<hgui::kernel::Slider> customSlider = hgui::SliderManager::create(sliderRange, sliderSize, sliderPosition, inactiveColor, activeColor, sliderColor, []{}, 0.0f);

    // Use the slider as needed
    // (Interact with the custom slider here)
} // Here the custom slider is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom slider with the `SliderManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `SliderManager` class, located in the `hgui` namespace and configured in STATIC mode, is an essential component 
for managing [`Sliders`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider) in your graphical application. It allows you to create sliders with unique 
identifiers and stores them for later use. The class can be found inside the header file [`SliderManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/SliderManager.h).

>**Note**: The STATIC `SliderManager` enables you to create sliders with unique identifiers stored inside the class. 
    These sliders are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `static const std::shared_ptr<kernel::Slider>& create(const std::string& sliderID, const kernel::Ranges& range, 
    const size& size, const point& position, const color& inactiveBarColor = color(66), 
    const color& activeBarColor = color(9, 127, 224), const color& sliderColor = HGUI_COLOR_WHITE, 
    const Function& function = []{}, HGUI_PRECISION angularRotation = 0.f)`: Creates a new [slider](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider) with a unique 
    identifier, specifying [range](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider#ranges-structure), [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), [colors](https://github.com/Horizon-NTH/HorizonGUI/wiki/Vectors#color), function, and rotation.

- `[[nodiscard]] static const std::shared_ptr<kernel::Slider>& get(const std::string& sliderID)`: 
    Retrieves the [slider](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider) associated with the provided unique identifier.

- `static void destroy(const std::initializer_list<std::string>& slidersID)`: Destroys the [sliders](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider) associated 
    with the provided unique identifiers or clears all created [sliders](https://github.com/Horizon-NTH/HorizonGUI/wiki/Slider) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/SliderManager.h>

// Example Usage of SliderManager (STATIC)
hgui::kernel::Ranges sliderRange{ 0.0, 100.0, 1, 2 };
hgui::size sliderSize{ 200, 20 };
hgui::point sliderPosition{ 100, 100 };
hgui::color inactiveColor(66);
hgui::color activeColor(9, 127, 224);
hgui::color sliderColor = HGUI_COLOR_WHITE;

// Create a custom slider with a unique identifier
const std::string customSliderID = "my_custom_slider";
{
    const std::shared_ptr<hgui::kernel::Slider>& myCustomSlider = hgui::SliderManager::create(customSliderID, sliderRange, sliderSize, sliderPosition, inactiveColor, activeColor, sliderColor, []{}, 0.0f);
} // Here only the shared_ptr is destroyed, but not the Slider

{ // You can then retrieve and use the custom slider later
    const std::shared_ptr<hgui::kernel::Slider>& retrievedCustomSlider = hgui::SliderManager::get(customSliderID);
    // Use the custom slider as needed
    // (Interact with the custom slider here)

    // Destroy or clear sliders as needed
    hgui::SliderManager::destroy({ customSliderID }); // Here the custom slider is destroyed
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom slider with a unique identifier, 
    retrieve the custom slider later using the identifier, and interact with it. The STATIC `SliderManager` 
    allows you to manage sliders with ease for various interactive purposes.