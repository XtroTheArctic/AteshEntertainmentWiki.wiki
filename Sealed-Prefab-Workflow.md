## Purpose

Prefabs placed in sites (scenes or other prefabs) during design time are highly prone to human error. Designers can modify these prefabs in a site, leading to two major issues:

1. Unapplied changes cause the prefab in the site to fall out of sync with the original prefab.
2. Applied changes can cause unintended and unnoticed side effects in other sites using the same prefab.

This workflow is designed to prevent these issues systematically.

## Definitions
* Prefab: Refers to both Prefabs and Prefab Variants.
* Site: A scene or prefab where another prefab can be placed. Example: A Unit prefab contains an Actor prefab.
* Modification: Any change to a prefab within a site, including value changes, adding components, or adding child GameObjects.

## Rules

1. RUNTIME PREFAB: Prefabs meant to be instantiated only at runtime are outside the scope of this workflow. They should not be added to any site during design time, must be named as usual and placed in _Runtime folder. Since they are added to zero sites, they are automatically excluded from rule #2.

2. GAMEOBJECT: If a prefab is created to be added to a single site as a single instance then it should not be designed as a prefab in the first place. It should be added to that single site as a regular gameobject.

3. GLOBAL PREFAB: If the instances of a prefab will have same settings (no modifications) in all sites (even if all the instances are in a single site), it should just be named regularly without zz_DONT_EDIT_ prefix or \_DONT_USE postfix.<br>
Example 1: WorldWaterChunk is used only in Game scene and all instances are exactly the same.<br>
Example 2: SettlementWater is used in many settlement map scenes with many instances in those scenes but all those scenes are considered to be a single Settlement type scene so SettlementWater is a regular prefab.

4. SEALED PREFAB: If a prefab is designed to have different settings (modifications) in one or more sites then the original prefab must be protected from unintentional modifications. This is done by...
* Naming the prefab with \_DONT_USE postfix: It means DON'T add this prefab to a Site or DON'T create a Variant from it (Except the one below).
* Creating a variant from it with zz_DONT_EDIT_ prefix: This prefix will help the designer notice his unintentional modifications on some sites this prefab is used.
* And using only the zz_DONT_EDIT_ variant in target sites: The prefix must be removed from the prefab instance in the site it's added.

5. SEALED VARIANT: A new layer of sealed prefab can be designed on top of an existing sealed prefab for applying specific modifications for specific purposes. These layered sealed prefab variants must be named with the specific purpose in mind and they too must have \_DONT_USE postfix + zz_DONT_EDIT_ prefix structure.<br>
Example: WaterLevel_DONT_USE is a sealed prefab with zz_DONT_EDIT_ variant and WaterLevel_Settlement_DONT_USE is a variant of that zz_DONT_EDIT_ variant. WaterLevel_Settlement_DONT_USE is a sealed variant because it also has its zz_DONT_EDIT_ variant.

## Conclusion

By following these rules:
* Designers are free to modify prefab instances within sites and apply changes at any time.
* If modifications unintentionally affect a zz_DONT_EDIT_ variant, the designer will catch the mistake during version control review and can correct it.
* Designers can safely delay (or forget) applying changes, returning to them later without risk of untracked inconsistencies.

flowchart TD
    A[Prefab idea] --> B{Instantiation time?}

    B -->|Only at runtime| RUNTIME[RUNTIME<br/>prefab<br/>in _Runtime]
    B -->|Placed in site(s)| C{How many sites?}

    %% ── single-site path ──
    C -->|Single site| D{Instances in that site?}
    D -->|One|  GO[GAMEOBJECT<br/>plain object]
    D -->|Multiple| E1{Settings identical?}
    E1 -->|Identical|   GLOBAL[GLOBAL PREFAB]
    E1 -->|Different|   SEALED_SINGLE[SEALED PREFAB<br/>_DONT_USE + zz_DONT_EDIT_]

    %% ── multi-site path ──
    C -->|Multiple sites| E{Settings identical across sites?}
    E -->|Identical| GLOBAL
    E -->|Different| SEALED[SEALED PREFAB<br/>_DONT_USE + zz_DONT_EDIT_]

    SEALED --> F{Need purpose-specific variants?}
    F -->|Yes| VARIANT[SEALED VARIANT<br/>_DONT_USE + zz_DONT_EDIT_]
    F -->|No|  SEALED
