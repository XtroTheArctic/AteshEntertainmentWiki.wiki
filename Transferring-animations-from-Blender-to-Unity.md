# All Animations via Armature (Skinned Mesh) in GLB

This approach is used for models that **do not require root motion**. For example, the Wagon in First Colony is moved entirely by Unity scripts rather than animation clips. However, it still needs to be a single skinned mesh instead of a collection of separate objects because its individual parts (such as the wheels, canvas, and tongue) must be able to animate for actions like GetHit and Destruct.

Animating multiple separate objects in Blender is not practical for production. Although Blender allows multiple actions across multiple objects, switching between them on demand (from action stash) and exporting them is cumbersome because every action must be stashed individually on every animated object before it can be exported to GLB.

Instead, we create an armature hierarchy and animate all moving parts through bones. Blender's GLTF exporter automatically exports every action belonging to an armature, making the workflow significantly simpler.

The model and all of its animations are exported together in a single "<model name>.glb" file.

# Ghost FBX for Models with Root Motion

This approach is used for character and animal models, such as the Horse in First Colony.

These models require **root motion** so that Unity Mecanim can move them automatically during animation playback. Although Blender can export both the armature and its animations to GLB, UnityGLTF (and other third-party glTF importers) cannot generate AnimationClips with root motion support. As explained here:
https://github.com/KhronosGroup/UnityGLTF/issues/874#issuecomment-2998220147

Only Unity's built-in FBX importer supports creating root-motion animation clips.

For this reason, the model is exported as "<model name>.glb" **without the armature**, while the armature and all animation clips are exported separately as "<model name>_AnimForGltf.fbx".

In Unity, the mesh from the GLB is combined with the animations from the Ghost FBX, allowing the model to use Unity Mecanim with full root motion support.