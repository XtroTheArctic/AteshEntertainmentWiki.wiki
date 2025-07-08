### This topic is outdated. Please see [Site Based Prefab Variant Workflow](Site%20Based%20Prefab%20Variant%20Workflow)
---

Important Notice: The word "Scene" in this document actually refers to a Site where a prefab can be placed. Since a prefab can be placed in another prefab (Ex: A unit prefab contains an Actor prefab), the containing prefab is considered to be a Site and the Scene word in this document covers those containing prefabs too.

Modification: A value change or a component addition or a gameobject addition.

_DONT_USE: Don't add to a Site or don't create a variant from.

zz_DONT_EDIT_: This variant will be created for every prefab (or variant) which can be modified in any Site. This is true for every layer of variant created. Example: WaterLevel_DONT_USE has a zz_DONT_EDIT_ variant and WaterLevel_Settlement_DONT_USE created from it also has a zz_DONT_EDIT_ variant.

The purpose of this workflow:

The prefabs which are added to the scenes in design time are subject to human error in a significant way. The designer can modify the prefabs in the scene and this has two detrimental effects:

1) The unapplied changes causes the prefab in the scene to not be in sync with the original prefab.

2) The applied changes causes undesired and unnoticed side effects on the other scenes which use the same original prefab.

To overcome these problems, we developed a workflow which strictly encourages the designers to create 1 to 1 relationships between prefabs and the scenes which those prefabs are used in.

Rules:

0. Any unapplied changes on a prefab in a scene can always be applied safely unless the modified file in Git says "DONT_EDIT". This rule removes the first detrimental effect mentioned above. A designer is always free to forget to apply the changes. He can come back and apply them at any time without a worry.

1. RUNTIME PREFAB: The prefabs which are designed to get instantiated during runtime are out of discussion for this workflow. They should not be added to a scene during design time and they must be named as usual and placed in \_Runtime folder. Since they are added to "0" scenes, they are automatically excluded from rule #2.

2. GAMEOBJECT: If a prefab is supposed to be added to a single scene as a single instance then it should not be designed as a prefab in the first place. It should be added to that single scene as a regular gameobject.

3. If a prefab is designed to be added to multiple scenes as a single instance, it must be named with a \_DONT_USE suffix and...

(For prefabs added multiple times in a scene or multiple scenes, see rule 4)

3.1. SHARED PREFAB: if it needs to keep the exact same settings in all scenes (except scene-local changes such as referencing a scene object or adding a scene object as child, 

3.1.2. only one prefab variant must be created from the original prefab, it must be named with a zz_DONT_EDIT_ prefix and must be placed in \_SealedVariants folder,

3.1.3. the prefab itself should not be added to a scene directly as indicated by its name suffix, the variant created for that scene must be added instead,

Example 1: Camera prefab must have same settings in all scenes to produce the same visuals throughout the game.

Example 2: MainCanvas has same settings in all UI scenes but it can have scene-local children in some scenes.

3.2. SCENE PREFAB: if it needs to have different settings in different scenes, it should have multiple variants each dedicated to a different scene by doing these... 

3.2.2. for each scene, a scene based prefab variant must be created from the original prefab, it must be named with a \_SceneName suffix,

3.2.3. the prefab itself (with \_DONT_USE suffix) should not be added to a scene directly, the variant created for that scene must be added instead.

Example: WaterLevel prefab must have 2 scene based variants because they needs different collider setup in World and Settlement scenes.

4. If a prefab will be used multiple times in a single scene and those instances will have different settings, it needs to have both zz_DONT_EDIT_ variant and \_DONT_USE variant. The \_DONT_USE variant will contain its shared settings but won't be added to a scene. zz_DONT_EDIT_ variant will be added to the scene multiple times but applying the changes on those multiple scene prefabs won't be possible. As a result, changes made on these in the scene will remain in the scene.

Example: CameraNavigator prefab is used only in Game scene but it has 2 instances with different settings, CameraNavigator_Settlement and CameraNavigator_World.

4.1. GLOBAL PREFAB: If the instances will have same settings, it should just be a regular prefab without zz_DONT_EDIT_ and \_DONT_USE variants.

Example 1: WorldWaterChunk is used only in Game scene and all instances are exactly the same.

Example 2: SettlementWater is used in many settlement map scenes with many instances in those scenes but all those scenes are considered to be a single Settlement type scene so SettlementWater is a regular prefab just like WorldWaterChunk.

Conclusion:

By following these rules, the designer will always be free to modify the prefabs in all scenes and apply the changes at will because, if the changes were made on a scene based prefab, the changes will be automatically applied to the scene based variant instead of the original prefab and if the changes were made on a prefab which is shared by multiple scenes, the changes will be applied to the variant with the zz_DONT_EDIT_ prefix and the designer will notice his mistake while committing his work to version control and he will fix his design accordingly.

Flow Diagram made by ChatGPT:
https://chatgpt.com/c/6826a819-e8dc-800c-be4c-ce4a125a0c13
<br>
![image](https://github.com/user-attachments/assets/b82c6ffd-dfad-4670-b5df-3133fe5293c0)
