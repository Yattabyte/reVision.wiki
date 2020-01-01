# Engine Assets
Assets are an encapsulation of a file or set of related files that are found within the application subdirectory.
The Asset class exists so that we can perform common operations on sets of files, and avoid reading them from disk multiple times.
Assets processing is multithreaded, and can be queried for completion anywhere.

## Asset Types:
* Auto_Model - Basic model ready for rendering
* Collider - Basic model ready for physics
* Config - Configuration object for user preferences
* Cubemap - Cubemap texture ready for rendering
* Image - Basic image
* Material - PBR material ready for rendering
* Mesh - Basic mesh
* Model - Full 3D model ready for rendering
* Shader - Full shader program ready for rendering
* Shader_Geometry - Full shader program with geometry stage ready for rendering
* Shader_Pkg - Shader package
* Sound - Sound object ready for playback
* Texture - Texture object ready for rendering

## Usage Example
```c++
#include "Assets/Shader"
#include "Assets/Auto_Model"

// Initialize Assets
Shared_Shader shader(engine, "My Shader");
Shared_Auto_Model quad(engine, "quad");
...

// Check readiness
if (shader.ready() && quad.ready()) {
    // Use assets
    shader.bind();
    quad.bind();
    ... render ...
}

// Alternative
if (Asset::All_Ready(shader, quad)) {
    ...
}
```


