* Model Naming:
<br>
<br>
Avoid using numbers like Tree1 and Tree2. Try describing the differences like Tree_Small and Tree_Tall.
<br>
<br>

* Default Blender Scene:
<br>
<br>
Start model creation using the default startup file of Blender. This way, the existing textures, materials and meshes don't get copied into the new blender file.
<br>
<br>

* Making Some Parts Of The Model Walkable:
<br>
<br>
If the people in the game need to be able to walk on some parts of the  building model, those parts must be meshed separately. In Unity, some components and layers will be assigned to these objects to make them walkable (Example: Stairs object in front of the building entrance).
<br>
<br>

* Object Hierarchy For Pinning Down Objects:
<br>
<br>
In Unity, the game pins objects down to the terrain so they look nicely laying on the terrain. This includes the objects which are created as first level children of the main object. For this purpose:

    1. The objects which sit on the terrain must be modelled with a deep, sinking-into-terrain skirt so when they are pinned down on a steep area of the terrain, they don't look like some part of them is flying up in the air. For example, the main building model should have a deep base. This is true for individual fence/pen pieces.
<br>
<br>
Skirt depth must be 30 grid cell in Blender (default grid size).

    2. The objects which need to be pinned down individually must be at the top level of the model hierarchy which effectively makes them first level children of the model in Unity. Example: Individual fence/pen pieces.

    3. If an object must fly in the air (not pinned down) but must be at the top level of the model hierarchy for some reason, they must be wrapped into another top level object which has its base at the bottom of the model. When this wrapper gets pinned down in Unity, its child object will still fly in the air.

    4. The objects which need to be pinned down along with the main building (not pinned down individually) must be the children of the main building (Example: Stairs objects which are separately meshed to make them walkable).

    5. Logical organization of objects in Blender can still be made by creating collections. Blender collections don't get exported to GLTF so the objects in a collection will still be the first level children in Unity.
<br>
<br>

* Mesh Instancing (Linked Duplicate):
<br>
<br>
Repetitive objects must be duplicated as linked meshes. Example: Fence objects must use a single Fence mesh.
<br>
<br>

* Modelling Direction (Front-side of the model):
<br>
<br>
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
<br>
<br>

* LOD: Some models have to contain LODs (Ex: Tree assets which are used in Unity Terrain system)
<br>
<br>
![LOD.png](https://github.com/user-attachments/assets/c7e26a97-e43d-4ae7-8ef0-924e7630b273)
<br>
<br>

* Material Setup:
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

![image](https://github.com/user-attachments/assets/a648a56a-6a4a-4fb6-a955-4cd85082f2dd)

<br>
<br>

* Character Bone Names: Optional ones are marked with parentheses below.
<br>
<br>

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
<br>

* EXPORTING:
<br>
<br>
    1. Wrap the model objects into a collection and name it as how it's used in Unity (Ex: The blender file's name may be "Car v1 Final" but it will be named as "Car" in Unity.

    2. Apply the GLTF export options to the collection as shown in the screenshot below and save the blender file with these changes. This way, we can export the model with standardized options via a single button click.

![image](https://github.com/user-attachments/assets/5b4d818a-f025-4fd3-91ef-c0f345b873a6)