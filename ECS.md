## Engine Entities
The engine currently supports the following components:
* BasicPlayer_Component
* Collider_Component
* LightDirectional_Component
* LightDirectionalShadow_Component
* LightPoint_Component
* LightPointShadow_Component
* LightSpot_Component
* LightSpotShadow_Component
* Prop_Component
* Reflector_Component
* Skeleton_Component
* Transform_Component

These components interact through many different systems:
* LightDirectional_System (rendering)
* LightPoint_System (rendering)
* LightSpot_System (rendering)
* PropRendering_System (rendering)
* PropShadowing_System (rendering)
* Reflector_System  (rendering)
* PlayerMovement_System (update the player transform)
* SkeletonAnimation_System (update bone transforms when animating)
* TransformSync_System (update transform information for every other component type)