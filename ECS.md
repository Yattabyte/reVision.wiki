# Engine ECS framework

The engine supports an entity-component-systems framework, using it for game-world state.  
The meat of the ECS implementation can be found within the ECS module.

## Overview
The game world exists as an ecsWorld, which is composed of ecsEntity's and sub-classed ecsBaseComponent's. The entity class is final, but the base component can be subclassed. Entities exist to store components, and components exist to store data. Aside from the default methods provided, entities and components **DO NOT** have methods. Only ecsSystem's do work.

## ecsWorld
The ecsWorld is a container for entities and components. It is passed to the physics module to enact physics operations on it, or the graphics module to render it. It has methods for accessing its elements (using ecsHandle's), and has methods for constructing new ones.  
The world also has (de)serialization functionality.

## ecsHandle
Entities and components may be created, destroyed, modified, parented, unparented, serialized or deserialized at will. Pointers may become invalid very easily, so to make accessing these elements easier they have handles. Specifically, entities have an **EntityHandle**, and components have a **ComponentHandle**, both of which are just subclassed ecsHandle's - a 32 char long UUID.

## ecsEntity
The ecsEntity provides no functionality, but exists to store components. It can have a user-friendly name for easier viewing in the level editor.

## ecsComponent
Components are a container for specific data. The presence or absence of components in an entity can also evoke certain behavior.  

Here are some of the current components implemented:
* Transform_Component
* Prop_Component
* Camera_Component
* Light_Component
* Shadow_Component

Components use the CRTP pattern to define their class, and also provide serialize/deserialize methods.  
A handy Serializer class has also been implemented to make this job easier.

## ecsSystem
Systems provide the actual logic in an ECS framework. They specify what components patterns they require, and iterate over a list of entities matching that pattern.

For example, a prop-rendering system could iterate over all entities that have at least a transform component and a prop component. ecsSystems also have optional components, so this system could optionally consider entities with or without skeleton components as well.
