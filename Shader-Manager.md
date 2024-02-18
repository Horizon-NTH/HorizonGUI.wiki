# ShaderManager

## Table of Contents

- [DYNAMIC API Version](#dynamic-api-version)
- [STATIC API Version](#static-api-version)

## [DYNAMIC API Version](#table-of-contents)

### Overview

The `ShaderManager` class, located in the `hgui` namespace and operating in DYNAMIC mode, 
offers a dynamic way to manage [`Shader`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) in your graphical application. In this mode, 
it allows you to create shaders on-the-fly, enabling you to generate shaders dynamically as needed. 
The class can be found inside the header file [`ShaderManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/ShaderManager.h).

>**Note**: The DYNAMIC `ShaderManager` allows you to create shaders dynamically and use them as needed. 
    These shaders are not stored permanently and are the responsibility of the user to manage.

### Member Functions

- `std::shared_ptr<kernel::Shader> create(const std::string& vertexShaderCode, const std::string& fragmentShaderCode, 
    const std::string& geometryShaderCode = "")`: Creates a new [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) by specifying vertex shader code, 
    fragment shader code, and an optional geometry shader code.

### Example Usage

```c++
#include <hgui/header/ShaderManager.h>

{ // Example Usage of ShaderManager (DYNAMIC)
    std::string vertexShaderCode = R"(
        // Vertex shader code
        // ...
    )";

    std::string fragmentShaderCode = R"(
        // Fragment shader code
        // ...
    )";

    std::string geometryShaderCode = R"(
        // Geometry shader code
        // ...
    )";

    // Create a shader
    std::shared_ptr<hgui::kernel::Shader> customShader = hgui::ShaderManager::create(vertexShaderCode, fragmentShaderCode, geometryShaderCode);

    // Use the shader as needed
    // (Render objects using the custom shader here)
} // Here the custom shader is destroyed
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom shader with the `ShaderManager` class in DYNAMIC mode.

---

## [STATIC API Version](#table-of-contents)

### Overview

The `ShaderManager` class, located in the `hgui` namespace and configured in STATIC mode, 
is an essential component for managing [`Shader`](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) in your graphical application. 
It allows you to create shaders with unique identifiers and stores them for later use. 
The class can be found inside the header file [`ShaderManager.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/ShaderManager.h).

>**Note**: The STATIC `ShaderManager` enables you to create shaders with unique identifiers stored inside the class. 
    These shaders are permanent until the user calls the appropriate function to delete them.

### Member Functions

- `const std::shared_ptr<kernel::Shader>& create(const std.string& shaderID, const std::string& vertexShaderCode, 
    const std::string& fragmentShaderCode, const std::string& geometryShaderCode = "")`: Creates a new [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) 
    with a unique identifier, specifying vertex shader code, fragment shader code, and an optional geometry shader code.

- `const std.shared_ptr<kernel::Shader>& get(const std::string& shaderID)`: 
    Retrieves the [shader](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) associated with the provided unique identifier.

>**Note**: You can get the default [shaders](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) id with 
    predefined [macro](https://github.com/Horizon-NTH/HorizonGUI/wiki/Define#shader).

- `void destroy(const std::initializer_list<std::string>& shadersID)`: Destroys the [shaders](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) associated with the 
    provided unique identifiers or clears all created [shaders](https://github.com/Horizon-NTH/HorizonGUI/wiki/Shader) if no identifiers are specified.

### Example Usage

```c++
#include <hgui/header/ShaderManager.h>

// Example Usage of ShaderManager (STATIC)
std::string vertexShaderCode = R"(
    // Vertex shader code
    // ...
)";

std::string fragmentShaderCode = R"(
    // Fragment shader code
    // ...
)";

std::string geometryShaderCode = R"(
    // Geometry shader code
    // ...
)";

// Create a custom shader with a unique identifier
const std::string customShaderID = "my_custom_shader";
{
    const std::shared_ptr<hgui::kernel::Shader>& myCustomShader = hgui::ShaderManager::create(customShaderID, vertexShaderCode, fragmentShaderCode, geometryShaderCode);
} // Here only the shared_ptr is destroyed, but not the Shader

{ // You can then retrieve and use the custom shader later
    const std::shared_ptr<hgui::kernel::Shader>& retrievedCustomShader = hgui::ShaderManager::get(customShaderID);
    // Use the custom shader as needed
    // (Render objects using the custom shader here)

    // Destroy or clear shaders as needed
    hgui::ShaderManager::destroy({ customShaderID }); // Here the custom shader is destroyed
}
```

>**Note**: In the "Example Usage" section, we demonstrate how to create a custom shader with a unique identifier, 
    retrieve the custom shader later using the identifier, and apply it for rendering objects. 
    The STATIC `ShaderManager` allows you to manage shaders with ease for various rendering purposes.