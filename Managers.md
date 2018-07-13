## Engine Managers

The engine owns instances of the following manager classes:
* Asset_Manager
  * Used to create assets (specialized representations of files from disk).
* Material_Manager
  * Holds PBR materials, exposing them to shaders, sharing them with multiple models/surfaces.
* Message_Manager
  * Used to print messages/error reports to the console/command line.
* Model_Manager
  * Creates/destroys models, exposing them to shaders.