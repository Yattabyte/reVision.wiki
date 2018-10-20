## Engine Assets
### Engine assets are an encapsulation of a file or set of related files that are found within the application subdirectory.
Different file types need to be handled in different ways. Assets are designed to be ultra-efficient. We sort and store them within an asset manager, and we share them whenever possible to avoid redundant disk reads. Lastly, all assets supported thus far support multithreading, as to avoid locking the main thread.

Here's a list of all asset types the engine currently supports.
* Asset_Collider
* Asset_Config
* Asset_Cubemap
* Asset_Image
* Asset_Level
* Asset_Material
* Asset_Mesh
* Asset_Model
* Asset_Primitive
* Asset_Shader
* Asset_Shader_Geometry
* Asset_Shader_Pkg
* Asset_Texture

## New Assets
All assets have provide the following functionality - a static Create(...) function, and an overridden virtual initialize(...) function: 
 * `Shared_Asset_Shader	Asset_Shader::Create(	Engine * engine, const std::string & filename, const bool & threaded	)`
 * `void Asset_Shader::initialize(	Engine * engine, const std::string & relativePath	)`