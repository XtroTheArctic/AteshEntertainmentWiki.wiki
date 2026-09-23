## Model Naming
Avoid using numbers like Tree1 and Tree2. Try describing the differences like Tree_Small and Tree_Tall.

## Default Blender Scene
Start model creation using the default startup file of Blender. This way, the existing textures, materials and meshes don't get copied into the new blender file.

## Making Some Parts Of The Model Walkable
If the people in the game need to be able to walk on some parts of the  building model, those parts must be meshed separately. In Unity, some components and layers will be assigned to these objects to make them walkable (Example: Stairs object in front of the building entrance).

## Object Hierarchy For Pinning Down Objects
In Unity, the game pins objects down to the terrain so they look nicely laying on the terrain. This includes the objects which are created as first level children of the main object. For this purpose:

1. The objects which sit on the terrain must be modelled with a deep, sinking-into-terrain skirt so when they are pinned down on a steep area of the terrain, they don't look like some part of them is flying up in the air. For example, the main building model should have a deep base. This is true for individual fence/pen pieces.
Skirt depth must be 30 grid cell in Blender (default grid size).

2. The objects which need to be pinned down individually must be at the top level of the model hierarchy which effectively makes them first level children of the model in Unity. Example: Individual fence/pen pieces.

3. If an object must fly in the air (not pinned down) but must be at the top level of the model hierarchy for some reason, they must be wrapped into another top level object which has its base at the bottom of the model. When this wrapper gets pinned down in Unity, its child object will still fly in the air.

4. The objects which need to be pinned down along with the main building (not pinned down individually) must be the children of the main building (Example: Stairs objects which are separately meshed to make them walkable).

5. Logical organization of objects in Blender can still be made by creating collections. Blender collections don't get exported to GLTF so the objects in a collection will still be the first level children in Unity.

## Mesh Instancing (Linked Duplicate)
Repetitive objects must be duplicated as linked meshes. Example: Fence objects must use a single Fence mesh.

## Modelling Direction (Front-side of the model)
We model object facing Blender's front view (-Y) which is seen via Numpad-1 key.

Front side of different type of objects are defined like these:

| Asset Type                 | Front (-Y) Should Face                                   | Notes |
|----------------------------|----------------------------------------------------------|-------|
| Characters ( including Animals)  | Direction the character walks                            | Important for rigging, animation, AI |
| Vehicles (Wagons, Carts)   | Driving direction                                         | Aligns with world movement |
| Buildings                  | Side with the main entrance                              | Ensures consistent placement and UI alignment |
| Wall-hanging Items         | The visible face (the part seen when hanging)            | E.g. signs, picture frames, papers |
| Props (Crates, Barrels, Hay Bales) | Longest or most functional face             | Used for predictable rotation and placement |
| Weapons (Swords, Spears)   | Weapon in upright held position                          | Swords face blade forward; spears optionally tip forward |
| Signs, Picture Frames, Papers | The readable/viewable side                          | Should be upright in Blender; not modeled flat on the ground |
| Tools (Axes, Shovels)      | Direction the tool is used (e.g. axe blade forward)       | For logical in-hand and in-world presentation |
| Food (Bread, Cheese, Fish) | The serving/presented side                               | Even when lying on surfaces |

Examples:

![shovel.png](https://github.com/user-attachments/assets/47ee8a9f-5ed2-409e-be40-2330d728331a)
![frame.png](https://github.com/user-attachments/assets/299c285c-a5a5-4b68-b6d6-e4c77fa95b18)
![crate.png](https://github.com/user-attachments/assets/665ae181-5805-414a-a7ed-fdc1d952e4de)
![bread.png](https://github.com/user-attachments/assets/1c7f4b13-ed75-45c0-9ff5-5d83c7fe2e66)

## LOD
Some models have to contain LODs (Ex: Tree assets which are used in Unity Terrain system)
![LOD.png](https://github.com/user-attachments/assets/c7e26a97-e43d-4ae7-8ef0-924e7630b273)

## Material Setup
When it's possible, a single model must use a single material for Unity rendering performance.
<br>
<br>
Material and Texture names must be defined like this: ModelName+ObjectName
<br>
Example: In Coop model, there are two materials: CoopBuilding and CoopFence.
<br>
Example: In Stable, fence and building textures are named: StableBuilding and StableFence.
<br>
<br>
![image](https://github.com/user-attachments/assets/4d51856c-9d74-416a-aae8-99aa255735e1)

![image](https://github.com/user-attachments/assets/5108cff2-9d6d-4a72-802b-f0340e478f1f)

## Textures
1. Despite not being a tech limitation, texture sizes still must be power of two. This will allow existing UVs to be scaled up easily for a pixel perfect mapping when in need of increasing texture size.

## Actor Modelling (Humanoid and Non-Humanoid)
1. Name the Armature as same as the model name because in Unity it's included in imported animation name.
2. Keep Armature's and Skin mesh's transforms at origin and with zero rotation and one scale.
3. Implement all animations of a non-humanoid actor in the same single file as separate Blender Actions. Humanoid animations doesn't have to be implemented in the same file because, in Unity, Mecanim can apply different animations onto any humanoid model.
4. Animate the root bone to move the model in the scene to be able to apply root motion in Unity correctly.


## Humanoid Actor Bone Names
UnityGLTF importer can recognize default Mixamo bone names but we don't want "mixamo:" prefix in bone names for human readability for Both in Blender and Unity.

If the bones need to be named manually instead of using a mixamo rig, the names shown below must be preferred.
Optional ones are marked with parentheses below.
<pre>
Hips > Spine > (Chest) > (UpperChest) > (Neck) > Head > (Jaw)<br>
                                                            > (LeftEye)<br>
___________________________________________________________ > (RightEye)<br>
________________________________ > (LeftShoulder) > LeftArm > LeftForearm > LeftHand > (LeftThumb1 > LeftThumb2 > LeftThumb3)<br>
__________________________________________________________________________________________ > (LeftIndex1 > LeftIndex2 > LeftIndex3)<br>
__________________________________________________________________________________________ > [Repeat for other fingers: Middle, Ring, Pinky]<br>
________________________________ > (RightShoulder) > RightArm > RightForearm > RightHand<br>
_____ > LeftUpLeg > LeftLeg > LeftFoot > (LeftToe)<br>
_____ > RightUpLeg > RightLeg > RightFoot > (RightToe)
</pre>

## Non-Humanoid (Generic) Actor Bones WITH Root Motion like Bear
Add a bone named RootForGenericAvatar at the scene origin, with its default position and orientation unchanged. Make the skeleton root (for example, Hips) its child. Keep this bone at the model’s object pivot. Animate RootForGenericAvatar with the root motion’s horizontal movement (X and Y in Blender); keep the skeleton root’s horizontal position stationary. Unity uses RootForGenericAvatar to identify the Generic model’s pivot. Without it, Unity may place the pivot beneath the skeleton root, such as between the rear feet.

## Non-Humanoid (Generic) Actor Bones WITHOUT Root Motion like Wagon
Since these are moved via scripting instead of Mecanim root motion, the special RootForGenericAvatar bone is not required.

Also, these model files don't need Ghost FBX exporter settings as shown in configuration section below.

For more info, see [Transferring animations from Blender to Unity](Transferring-animations-from-Blender-to-Unity).

## Exporting
1. Wrap the model objects into a collection and name it as how it's used in Unity (Ex: The blender file's name may be "Car v1 Final" but it will be named as "Car" in Unity.

2. Apply the GLTF export options to the collection as shown in the screenshot below and save the blender file with these changes. This way, we can export the model with standardized options via a single button click.

![image](https://github.com/user-attachments/assets/5b4d818a-f025-4fd3-91ef-c0f345b873a6)

3. For actor models, configure 2 exporters at the same time: GLTF for model itself and FBX for animations.

The models which are moved via scripting like Wagon don't need FBX animation exporter.

![image](https://github.com/user-attachments/assets/add89893-0a24-4a46-82a8-9fd51e2c6cc7)
![image](https://github.com/user-attachments/assets/66d0f738-3a57-4732-885e-43d145a66d32)

