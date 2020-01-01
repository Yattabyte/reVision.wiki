# Engine Modules
The engine has a concept of a module, but naming things is hard and perhaps some of the ideas below will change in the future.

For now, here are the currently implemented engine modules:

## ECS
The ECS section implements all the core and base classes required for an ECS framework. 
It also contains *component_types.h*, which is a mega-header of all currently implemented components.  
However other modules may implement their own systems in their own sections.

## Editor
The editor section is responsible for the level editor. It contains custom UI code, gizmos, and systems required to make, modify, and use levels. It both directly and indirectly access other modules like the **UI_Module** from time to time.

## Game
This section is very minimal because there is no game yet. However, it does allow the user to select a map and look at it with a free-look camera.

## Graphics
This section is more of a utility/helper module for other modules to render with. It contains a full PBR rendering pipeline. It is highly optimized, and batches together as much as it can, including multiple viewports if required.

## Physics
This section is more of a utility/helper module for other modules to apply physics with. It wraps the bullet physics library, and uses a few ecs systems searching for collider and transform components.

## StartScreen
This section is responsible for the main-screen the user sees. It taps into other modules, allowing the user to switch to the game, the editor, or the options menu (or quit).

## UI
The UI module is responsible for rendering both our custom UI code, and also DearIMGUI code. It is a frankensteins monster of sorts because making clean UI code is hard, not to mention supporting 2 frameworks.