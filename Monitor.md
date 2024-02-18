# Monitor

## Overview

The `Monitor` class in the `hgui::kernel` namespace provides essential functionality for retrieving 
information about a monitor. It encapsulates properties such as monitor [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size), [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point), and name. 
The class can be found in the header file [`Monitor.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Monitor.h) and uses [GLFW](https://www.glfw.org).

## Constructors

- `explicit Monitor(GLFWmonitor* monitorPTR)`: Constructs a `Monitor` object using a pointer to a [GLFW monitor](https://www.glfw.org/docs/latest/monitor_guide.html).

## Member Functions

- `GLFWmonitor* get_monitor_ptr() const`: Retrieves the [GLFW monitor pointer](https://www.glfw.org/docs/latest/group__monitor.html#ga8d9efd1cde9426692c73fe40437d0ae3) associated with this `Monitor` object.

- `const size& get_size() const`: Retrieves the [size](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#size) of the monitor.

- `std::string get_name() const`: Retrieves the name of the monitor.

- `const point& get_position() const`: Retrieves the [position](https://github.com/Horizon-NTH/HorizonGUI/wiki/Coordinate#point) of the monitor.

## Example Usage

```c++
#include <hgui/header/Monitor.h>

// Example Usage of Monitor class
GLFWmonitor* monitorPTR = /* obtain monitor pointer */;
hgui::kernel::Monitor monitor(monitorPTR);

// Retrieve monitor properties
GLFWmonitor* retrievedMonitor = monitor.get_monitorPTR();
const size& monitorSize = monitor.get_size();
std::string monitorName = monitor.get_name();
const point& monitorPosition = monitor.get_position();

// Make use of retrieved monitor properties
```

>**Note**: In the "Example Usage" section, ensure to replace `/* obtain monitor pointer */` with the actual code to 
    obtain a pointer to the GLFW monitor you want to create a `Monitor` object for.