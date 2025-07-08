## The purpose of this workflow:

The prefabs which are added to some sites (scenes and other prefabs) in design time are subject to human error in a significant way. The designer can modify the prefabs in the site and this has two detrimental effects:

1. The unapplied changes causes the prefab in the site to not be in sync with the original prefab.
2. The applied changes causes undesired and unnoticed side effects on the other sites which use the same source prefab.

This workflow is developed to overcome these problems.

## Definitions
* Prefab: Almost everywhere this word mentioned in this document, it includes Variants too.
* Site: A Scene or a Prefab where a designer can place a Prefab into. Example: A Unit prefab contains an Actor prefab.
* Modification: A value change, a component addition or a gameobject addition which are applied to a Prefab in a Site.

## Rules

1. RUNTIME PREFAB: The prefabs which are designed to get instantiated during runtime are out of context for this workflow. They should not be added to a site during design time, must be named as usual and placed in _Runtime folder. Since they are added to zero sites, they are automatically excluded from rule #2.

2. GAMEOBJECT: If a prefab is created to be added to a single site as a single instance then it should not be designed as a prefab in the first place. It should be added to that single site as a regular gameobject.

3. GLOBAL PREFAB: If the instances of a prefab will have same settings (no modifications) in all sites (even if all the instances are in a single site), it should just be named regularly without zz_DONT_EDIT_ prefix or \_DONT_USE postfix.<br>
Example 1: WorldWaterChunk is used only in Game scene and all instances are exactly the same.<br>
Example 2: SettlementWater is used in many settlement map scenes with many instances in those scenes but all those scenes are considered to be a single Settlement type scene so SettlementWater is a regular prefab.

4. SEALED PREFAB: If a prefab is designed to have different settings (modifications) in one or more sites, it means that the original prefab must be protected from unintentional modifications. This is done by...
* Naming the prefab with \_DONT_USE postfix: It means DON'T add this prefab to a Site or DON'T create a Variant from it (Except the one below).
* Creating a variant from it with zz_DONT_EDIT_ prefix: This prefix will help the designer notice his unintentional modifications on some sites this prefab is used.
* And using only the zz_DONT_EDIT_ variant in target sites: The prefix must be removed from the prefab instance in the site it's added.

5. SEALED VARIANT: A new layer of sealed prefab can be designed on top of an existing sealed prefab for applying specific modifications for specific purposes. These layered sealed prefab variants must be named with the specific purpose in mind and they too must have \_DONT_USE postfix + zz_DONT_EDIT_ prefix structure.<br>
Example: WaterLevel_DONT_USE is a sealed prefab with zz_DONT_EDIT_ variant and WaterLevel_Settlement_DONT_USE is a variant of that zz_DONT_EDIT_ variant. WaterLevel_Settlement_DONT_USE is a sealed variant because it also has its zz_DONT_EDIT_ variant.

## Conclusion

By following these rules, a designer will always be free to modify the prefab instances in all sites and apply the changes at will unless the changes cause zz_DONT_EDIT_ variants to be modified. When this happens unintentionally, the designer will notice his mistake while committing his work to version control and he will fix his design accordingly. The designer is also free to forget applying the changes. He can come back and apply them at any time without a worry.