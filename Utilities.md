## Engine Utilities

There are several utility classes that I've created to make life a little easier.
The most predominant ones include:
* MappedChar
  * Maps a value to a const char * key.
* Transform
  * Holds a position, rotation, and scale, and calculates a transformational matrix representing that state.

* IO Classes:
  * Image_IO
    * Image Importing using FreeImage.
  * Model_IO
    * Model Importing ussing ASSIMP.
  * Text_IO
    * Plaintext importing.

* OpenGL Helper Classes:
  * DynamicBuffer
    * Buffer Object Encapsulation, but can change in size.
  * FrameBuffer
    * Frame Buffer Object Encapsulation.
  * StaticBuffer
    * Buffer Object Encapsulation, static in size.
  * VectorBuffer
    * Like the std::vector class, encapsulates a dynamic buffer in a templated fashion, allowing adding/removing of elements as the way to interact with.