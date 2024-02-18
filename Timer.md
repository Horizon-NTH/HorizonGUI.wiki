# Timer

## Overview

The `Timer` class in the `hgui` namespace provides functionality for measuring time intervals. 
It allows you to start, stop, reset, and retrieve the elapsed time. The class uses the [std::chrono::high_resolution_clock](https://en.cppreference.com/w/cpp/chrono/high_resolution_clock) for 
precise time measurements. The class definition is located in the header file [`Timer.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Timer.h).

## Constructors

- `Timer()`: Constructs a `Timer` object.

## Member Functions

- `void start() noexcept`: Starts the timer, initiating time measurement.

- `void stop() noexcept`: Stops the timer, pausing time measurement.

- `void reset() noexcept`: Resets the timer, setting the elapsed time to zero.

- `void restart() noexcept`: Resets the timer, and then start it.

- `double get_time() const noexcept`: Retrieves the elapsed time in seconds.

- `bool is_counting() const noexcept`: Checks if the timer is actively measuring time.

## Example Usage

```c++
#include <hgui/header/Timer.h>

// Example Usage of Timer class
hgui::Timer timer;

timer.start();
// Perform some operations
timer.stop();

// Retrieve the elapsed time
double elapsedTime = timer.get_time();

// Check if the timer is still counting
bool counting = timer.is_counting();

// Reset the timer for another measurement
timer.reset();
```

>**Note**: In the "Example Usage" section, you can replace the "Perform some operations" 
    comment with the actual operations you want to measure the time for.