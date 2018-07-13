## Engine Assets

This section contains all of the asset types the engine currently supports.
* Asset
* Asset_Collider
* Asset_Config
* Asset_Cubemap
* Asset_Material
* Asset_Model
* Asset_Primitive
* Asset_Shader
* Asset_Shader_Geometry
* Asset_Shader_Pkg
* Asset_Texture

## New Assets

All assets have at least 4 static functions (see below).
These functions require at least the same 2 parameters, a pointer to the Engine object, and a reference to the shared pointer holding the asset.
The asset's create function must be mapped in the asset manager's constructor.

 * CreateDefault(...)	
   * Used when file missing/corrupt.
 * Create(...)	
   * Mapped in the asset manager (call the asset manager to create).
 * Initialize(...)	
   * Used to load asset from disk and any other processing that can occur on a separate thread.
 * Finalize(...)	
   * Any final processing that must occur on the main thread.\n
 