# FrameBuffer

## Overview

The `FrameBuffer` class in the `hgui::kernel` namespace provides a means to work with [OpenGL Framebuffers](https://www.khronos.org/opengl/wiki/Framebuffer_Object). Framebuffers are widely used in computer graphics for off-screen rendering and rendering to [textures](https://www.khronos.org/opengl/wiki/Texture). This class enables the creation, binding, management, and manipulation of Framebuffers, making it suitable for advanced rendering techniques. The class requires an active [OpenGL context](https://www.khronos.org/opengl/wiki/OpenGL_Context). The class can be found in the header file [`FrameBuffer.h`](https://github.com/Horizon-NTH/HorizonGUI/blob/master/include/hgui/header/FrameBuffer.h).

## Constructors

- `FrameBuffer()`: Constructs a `FrameBuffer` object, generating a new Framebuffer ID.

- `~FrameBuffer()`: Destructs the `FrameBuffer`, releasing the associated Framebuffer ID.

## Member Functions

- `void bind() const`: Binds the Framebuffer to the current [OpenGL context](https://www.khronos.org/opengl/wiki/OpenGL_Context), making it the active Framebuffer for rendering operations.

- `void unbind() const`: Unbinds the currently bound Framebuffer, restoring the default state for rendering operations.

- `void clear() const`: Clears the contents of the Framebuffer, typically used to clear the color, depth, and stencil attachments.

- `GLuint get_id() const`: Retrieves the ID of the Framebuffer.

- `bool is_complete() const`: Checks if the Framebuffer is complete and ready for rendering.

- `void attach_texture(const std::shared_ptr<Texture>& texture) const`: Attaches a [texture](https://github.com/Horizon-NTH/HorizonGUI/wiki/Texture) to the Framebuffer, enabling rendering into the provided texture.

- `void attach_render_buffer(const std::shared_ptr<RenderBuffer>& renderBuffer) const`: Attaches a [Render Buffer](https://github.com/Horizon-NTH/HorizonGUI/wiki/Render-Buffer) to the Framebuffer, allowing depth and stencil information storage.

## Example Usage

```cpp
#include <hgui/header/FrameBuffer.h>

// Example Usage of FrameBuffer class
hgui::kernel::FrameBuffer framebuffer;

// Bind the Framebuffer
framebuffer.bind();

// Attach a texture
std::shared_ptr<hgui::kernel::Texture> texture = /* initialize texture */;
framebuffer.attach_texture(texture);

// Check Framebuffer completeness
if (framebuffer.is_complete()) {
    // Perform rendering operations using the Framebuffer

    // Clear the Framebuffer
    framebuffer.clear();
}

// Unbind the Framebuffer when done
framebuffer.unbind();
```

>**Note**: In the "Example Usage" section, you should bind the Framebuffer, attach textures or Render Buffers as needed, perform rendering operations, and clear the Framebuffer if required. Always unbind the Framebuffer when finished to avoid interfering with subsequent rendering operations.