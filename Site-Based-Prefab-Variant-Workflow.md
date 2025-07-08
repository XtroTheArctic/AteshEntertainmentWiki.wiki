## The purpose of this workflow:

The prefabs which are added to the scenes in design time are subject to human error in a significant way. The designer can modify the prefabs in the scene and this has two detrimental effects:

1. The unapplied changes causes the prefab in the scene to not be in sync with the original prefab.
2. The applied changes causes undesired and unnoticed side effects on the other scenes which use the same source prefab.

We developed this workflow to overcome these problems.

## Definitions
* Prefab: Almost everywhere this word mentioned in this document, it includes Variants too.
* Site: A Scene or a Prefab where a designer can place a Prefab. Example: A Unit prefab contains an Actor prefab.
* Modification: A value change, a component addition or a gameobject addition which are applied to a Prefab in a Site.

## Rules

* _DONT_USE: DON'T add a prefab (containing this postfix) to a Site or DON'T create a Variant from it.
* zz_DONT_EDIT_: A variant (containing this prefix) MUST be created for every prefab which can be modified in any Site. This is true for every layer of variants created. Example: WaterLevel_DONT_USE has a zz_DONT_EDIT_ variant and WaterLevel_Settlement_DONT_USE created from it also has a zz_DONT_EDIT_ variant.
