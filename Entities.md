## Engine Entities

The ECS portion of the engine is experimental and subject to change

There exists only 1 entity class, as all complex entities can be created by adding unique components to them.
Entities are created by entityCreator classes, controlled by the EntityFactory.

Entities implemented so far include:
* Entity (base class)
* SpotLight
* PointLight
* Sun
* Prop
* Prop_Static
* Reflector

Components implemented so far include:
* Component (base class)
* Geometry_Component (interface)
* Lighting_Component (interface)
* Anim_Model_Component
* Static_Model_Component
* Light_Directional_Component
* Light_Directional_Cheap_Component
* Light_Point_Component
* Light_Point_Cheap_Component
* Light_Spot_Component
* Light_Spot_Cheap_Component
* Reflector_Component
