# TaskManager

## Overview

The `TaskManager` class, part of the `hgui` namespace, is a utility for scheduling and executing tasks or functions at a specific time. It is commonly used in graphical applications to manage tasks that require periodic execution, such as animation updates, frame rendering, or other recurring operations. The class can be found in the header file [`TaskManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/TaskManager.h).

## Member Functions

- `void program(const std::chrono::milliseconds& delay, std::function<void()> function)`: Schedules a task for execution at specified intervals. This function takes a delay duration and a function to be executed after the delay.

## Example Usage

```cpp
#include <hgui/header/TaskManager.h>

// Example Usage of TaskManager class
hgui::TaskManager::program(std::chrono::milliseconds(1000), []() {
    // This function will be executed in 1000 milliseconds (1 second)
    // Place your task here
});

// You can schedule multiple tasks with different delays and functions
hgui::TaskManager::program(std::chrono::milliseconds(500), []() {
    // This function will be executed in 500 milliseconds (0.5 seconds)
    // Another task
});
```

>**Note**: In the "Example Usage" section, we demonstrate how to use the `TaskManager` class to schedule tasks for execution after a specific times. You can provide a delay duration and a function to be executed. This class is useful for managing time-based operations in your graphical application, such as animations and updates.