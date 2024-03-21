![HorizonGUI Logo](https://github.com/Horizon-NTH/HorizonGUI/blob/master/assets/HorizonGUI.svg)

# Introduction

**HorizonGUI** is a free, open-source, multi-platform GUI library made in OpenGL.
It provides a simple and versatile API for creating windows, widgets, and managing binds.
With different API types available, it adapts to the needs of individual developers.

> **Note**: While the library is primarily maintained under Windows, it is also compatible with Linux.

# Documentation

## C++ library

- If you haven't already installed the library, please refer to
  the [installation guide](https://github.com/Horizon-NTH/HorizonGUI#readme) in the main repository.

- [Getting Started](https://github.com/Horizon-NTH/HorizonGUI/wiki/Getting-started): This guide is perfect for users new
  to HGUI and takes you through creating a small but complete program.

- Explore the [Wiki](https://github.com/Horizon-NTH/HorizonGUI/wiki) for comprehensive information about using the
  library, its features, and advanced topics.

## Python Binding

While the overall structure of the library is maintained, differences between Python and C++, combined with the goal of
making the Python version as user-friendly as possible, have led to some differences in functionality. Not all
functionalities are identical or even present in the Python version. Presently, the Python documentation is primarily
accessible through Python's built-in `help` function. For further explanations, you can refer to the documentation of
the [C++ library](#c-library).

## Examples

For practical demonstrations of projects utilizing the library, explore the following:

- [FractalExplorer](https://github.com/Horizon-NTH/FractalExplorer) (Implemented using the C++ library)
- [SpaceInvaders](https://github.com/Horizon-NTH/SpaceInvaders) (Implemented using the C++ library)
- [ChessMate](https://github.com/Horizon-NTH/ChessMate) (Implemented using the Python binding)

# Dependencies

- [**OpenGL**](https://www.opengl.org): HorizonGUI utilizes OpenGL for all graphics within your applications.

- [**GLFW**](https://www.glfw.org): GLFW is used to create windows, contexts, and handle user input efficiently.

- [**Glad**](https://glad.dav1d.de): Glad is employed to load OpenGL functions seamlessly.

- [**Freetype**](https://freetype.org/index.html): For text rendering and font loading, Freetype is used.

- [**STB**](https://github.com/nothings/stb): STB library is used for loading and saving images with ease.

- [**GLM**](https://glm.g-truc.net/0.9.9/index.html): GLM serves as the library for various mathematical operations.

- [**OpenAL-Soft**](https://github.com/kcat/openal-soft/tree/master) is used to play sound.

- [**Libsndfile**](http://www.mega-nerd.com/libsndfile/) is used to load audio file.

- [**Pybind11**](https://github.com/pybind/pybind11) is used to create Python binding.


# License

HorizonGUI is licensed under the [**MIT license**](https://github.com/Horizon-NTH/HorizonGUI/blob/master/LICENSE).
