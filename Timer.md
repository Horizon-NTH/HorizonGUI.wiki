# Timer

## Overview

The `Timer` class in the `hgui` namespace provides functionality for measuring time intervals. It allows you to start, stop, reset, and retrieve the elapsed time. The class uses the high-resolution clock for precise time measurements. The class definition is located in the header file [`Timer.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Timer.h).

## Constructors

- `Timer()`: Constructs a `Timer` object.

- `~Timer()`: Destroys the `Timer` object.

## Member Functions

- `void start()`: Starts the timer, initiating time measurement.

- `void stop()`: Stops the timer, pausing time measurement.

- `void reset()`: Resets the timer, setting the elapsed time to zero.

- `double get_time()`: Retrieves the elapsed time in seconds.

- `bool is_counting() const`: Checks if the timer is actively measuring time.

## Example Usage

```cpp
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

>**Note**: In the "Example Usage" section, you can replace the "Perform some operations" comment with the actual operations you want to measure the time for.