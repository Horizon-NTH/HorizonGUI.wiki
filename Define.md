# Introduction

In this section, we document various code constructs that include macros, enumerations (enums), typedefs, and associated constants used in the `hgui` library. All those definitions can be found mainely in the header file [`Define.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/Define.h).

# Table of Contents

- [Macros](#macros)
- [Enums](#enums)
- [Typedefs](#typedefs)

---

# Macros

## TAG

- **Description:** The `HGUI_TAG_MAIN` macro is used to define the main tag for the HorizonGUI library.

```cpp
#define HGUI_TAG_MAIN "HGUI_TAG_MAIN"
```

## SHADER

- **Description:** The `HGUI_SHADER_*` macros define shader tags for different elements of the HorizonGUI library.

```cpp
#define HGUI_SHADER_BUTTON "HGUI_SHADER_BUTTON"
#define HGUI_SHADER_SPRITE "HGUI_SHADER_SPRITE"
#define HGUI_SHADER_LABEL "HGUI_SHADER_LABEL"
#define HGUI_SHADER_FRAMEBUFFER "HGUI_SHADER_FRAMEBUFFER"
#define HGUI_SHADER_CANVA "HGUI_SHADER_CANVA"
```

## FRAMEBUFFER

- **Description:** The `HGUI_FRAMEBUFFER_*` macros define framebuffer tags for the HorizonGUI library.

```cpp
#define HGUI_FRAMEBUFFER_POST_PROCESSING "HGUI_FRAMEBUFFER_POST_PROCESSING"
```

## CURSOR

- **Description:** The `HGUI_CURSOR_*` macros define cursor tags for different cursor types.

```cpp
#define HGUI_CURSOR_ARROW "HGUI_CURSOR_ARROW"
#define HGUI_CURSOR_IBEAM "HGUI_CURSOR_IBEAM"
#define HGUI_CURSOR_CROSSHAIR "HGUI_CURSOR_CROSSHAIR"
#define HGUI_CURSOR_HAND "HGUI_CURSOR_HAND"
#define HGUI_CURSOR_HRESIZE "HGUI_CURSOR_HRESIZE"
#define HGUI_CURSOR_VRESIZE "HGUI_CURSOR_VRESIZE"
```

## COLOR

- **Description:** The `HGUI_COLOR_*` macros define color presets for the HorizonGUI library.

```cpp
#define HGUI_COLOR_BLACK hgui::color(0.f)
#define HGUI_COLOR_WHITE hgui::color(1.f)
#define HGUI_COLOR_RED hgui::color(1.f, 0.f, 0.f)
#define HGUI_COLOR_GREEN hgui::color(0.f, 1.f, 0.f)
#define HGUI_COLOR_BLUE hgui::color(0.f, 0.f, 1.f)
```

## PRECISION

- **Description:** The `HGUI_PRECISION` macro defines the precision used in the HorizonGUI library, with a default value of `float`.

```cpp
#ifndef HGUI_PRECISION
#define HGUI_PRECISION float
#endif // !HGUI_PRECISION
```

---

# Enums

## keys

- **Description:** The `keys` enumeration defines constants for keyboard keys and their corresponding keycodes.

```cpp
enum class keys
{
    // ... (Key definitions)
};
```

## buttons

- **Description:** The `buttons` enumeration defines constants for mouse buttons.

```cpp
enum class buttons
{
    // ... (Button definitions)
};
```

## inputs

- **Description:** The `inputs` enumeration defines constants for various input events.

```cpp
enum class inputs
{
    // ... (Input event definitions)
};
```

## actions

- **Description:** The `actions` enumeration defines constants for input actions, such as press, repeat, and release.

```cpp
enum class actions
{
    // ... (Action definitions)
};
```

## effects

- **Description:** The `effects` enumeration defines constants for visual effects.

```cpp
enum class effects
{
    // ... (Effect definitions)
};
```

## options

- **Description:** The `options` enumeration defines constants for window options.

```cpp
enum class options
{
    // ... (Window option definitions)
};
```

## channels

- **Description:** The `channels` enumeration defines constants for color channels.

```cpp
enum class channels
{
    // ... (Channel definitions)
};
```

## state

- **Description:** The `state` enumeration defines constants for the state of GUI elements.

```cpp
enum class state
{
    // ... (State definitions)
};
```

## cursors

- **Description:** The `cursors` enumeration defines constants for cursor types.

```cpp
enum class cursors
{
    // ... (Cursor type definitions)
};
```

---

# Typedefs

- **Description:** Those are used to have the smae name as the [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language) vectors.

```cpp
typedef kernel::GLSLvec2<float> vec2;
typedef kernel::GLSLvec3<float> vec3;
typedef kernel::GLSLvec4<float> vec4;
typedef kernel::GLSLvec2<double> dvec2;
typedef kernel::GLSLvec3<double> dvec3;
typedef kernel::GLSLvec4<double> dvec4;
typedef kernel::GLSLvec2<int> ivec2;
typedef kernel::GLSLvec3<int> ivec3;
typedef kernel::GLSLvec4<int> ivec4;
typedef kernel::GLSLvec2<unsigned int> uvec2;
typedef kernel::GLSLvec3<unsigned int> uvec3;
typedef kernel::GLSLvec4<unsigned int> uvec4;
typedef kernel::Point<HGUI_PRECISION> point;
typedef kernel::Color<HGUI_PRECISION> color;
typedef kernel::Size<HGUI_PRECISION> size;
```