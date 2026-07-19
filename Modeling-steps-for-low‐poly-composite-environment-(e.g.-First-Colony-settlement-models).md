# General Rules

* Recommended Blender Extension: Auto Reload (Check timer = 1 sec) 
* Texture dimensions are power of two but doesn't have to be square.
* Base color texture contains RGB areas and grayscale areas together.
* AO details (cracks, holes, fake surface intersections) can be applied on both RGB and grayscale areas. AO painting is only for flat mesh surfaces which have fake intersections and angles. The game engine will generate AO automatically for non-flat mesh surfaces which have real intersections and angles.
* 2 separate 8 bit single channel textures for metallic and roughness: Metal painting is very rare on a mostly black (0) texture; not a big workload for the artist. Roughness is somewhat rare on a mostly light gray (0.95) texture.
* Normal mapping is used for some select surfaces so its texture will be less of a workload for the modeller.
* Meshes will have color attribute named "VertexColor". All faces of a building are organized into multiple objects based on their shared vertex color. This prevents vertex colors being mixed up between different color faces and make it easier to apply a color to entire group of faces.
* Environment Texel Density Standard: 0.3px/cm. This means, dimensions of color texture areas are proportional to corresponding mesh surface dimensions. This way, every surface will be textured with the same pixel quality.
* To reduce modelling and UV mapping workload significantly, we don't divide walls into chunks for tiling (except very large ones). Instead, we sacrifice texture real estate by painting larger areas (via the mentioned texel density).
* Very large surfaces can still be divided into 2 or 4 chunks so the texture areas still need to be tileable (seamless). Method #3 on this website helps with seamless textures: https://www.imgonline.com.ua/eng/make-seamless-texture.php
* In First Colony game, the environment will be rendered smaller than actors but we still model buildings at real world sizes in meters. They will be scaled down by the game engine.


# Definitions

* Single Chroma: Combination of a Hue value and a Saturation value. No Brightness.

* SOSC (Shades of Single Chroma): A mesh surface area which can be rendered via a grayscale texture area (brightness) multiplied by a single vertex color (chroma).
Examples:
Plain single chroma areas,
Brick or wooden plank areas without different color chromas,
Gradient single chroma areas.
<img width="306" height="304" alt="image" src="https://github.com/user-attachments/assets/b6d9e8ef-e3d8-44c7-9fcf-1a30a417583f" />


* STWSOSC (Surface Type with SOSC): A SOSC surface of an object in an environment concept art.
Examples: walls, roofs, columns, beams, big stone chimneys, platforms, body of SOSC street lights, glass of SOSC street lights.

* UST (Unique Surface Type): Remaining surfaces in concept art after STWSOSCs are taken out. These can not be rendered via a grayscale texture areas because they contain multiple chromas so, they are just regular RGB surfaces.
Examples: windows, doors, banners/signs on walls, lawn decorations, trees and bushes.


# Steps

0. When determining surfaces in steps 1 and 2, ignore the color differences on concept art surfaces which can be implemented via normal map texture. Just assume they don't exist on the concept art surfaces.

1. Determine all STWSOSCs based on the 2D concept art and make a list in Determinations.xlsx (Excel table).

* If separate surfaces with different chromas can be represented with a single grayscale texture area plus a vertex color, add them to the list as a single surface type entry.
Example: Brown wooden plank wall and red wooden plank wall can be rendered with a single grayscale texture area with brown and red vertex colors.

* If separate surfaces will have different metallic and roughness values, they can't be listed as a single surface. Tag these surfaces as [Metal], [Very Rough], [Some Smooth], etc. Don't tag regular ones (Non-metal, mostly rough).

* Side faces of a surface belongs to that surface type. Don't add them to the list as separate entries.
<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/da81e8ec-5124-4563-94c8-28cd92108219" />

2. Determine all USTs and make a list.

* Metallic and roughness differences doesn't require separately listing.

* Some objects can be made of combinations of STWSOSCs and USTs. Those surfaces must be listed separately. See the example lists at the bottom for more explanation.

3. Perform modelling of STWSOSCs using the provided 3D concept model as a guide in Blender. Ignore USTs on STWSOSCs at this step. For example, create a full wall without cutting out window areas. Still can cut out STWSOSC areas on STWSOSC surfaces.

* Create a shared Blender file containing a single material for the entire settlement. Also, all shared props must be modelled in this shared file. They will be placed around and on the buildings in the main Settlement Blend file later. Building specific props can still be modelled in the building file (Ex: Anvil of Blacksmith).

* Create separate Blender files for each building. The settlement material and structurally important props (Ex: Stairs, Chimney) must be linked from the shared file to the building files.

* Building object's (and all its sub objects') origin point is at the very first step a person would stand on at the flat ground level. This will prevent the building entrance from sinking into the ground when game engine places the building's origin onto a terrain.

* Each mesh of an object which need to be placed separately by the game engine must be implemented as a single Blender object.
Example:
Individual props around a building -> Separate objects like crates, lawn decor, fence pieces. As mentioned above, most props must be modelled in the shared Blender file.

* All Blender objects will have normalized (1) scale, and prop origins will be at the bottom where they will be placed on the game engine terrain.

* The columns and beams which are significantly different looking than the walls must be modelled as separate meshes.
<img width="369" height="397" alt="image" src="https://github.com/user-attachments/assets/3891e3e9-75d2-4e03-9ee1-b3a3cde3f842" />

* Insignificant columns and beams must be modelled as flat faces on the wall surfaces. Don't create mesh details which is impossible to see from maximum zoomed in game camera. Make them as flat parts of existing surfaces.
Example: Window frames must not be extruded outward from walls.

4. Perform modelling of individual object USTs. Cutout UST areas on STWSOSC surfaces.

5. After all buildings of a settlement are modelled, calculate the maximum texture area dimensions in centimeters for each determined surface type (STWSOSCs and USTs) based on largest modelled surface(and its side faces) of that type.
* Write the maximum texture area dimensions for each entry in the lists in Determinations.xlsx.

6. Create separate image files for each surface type with the calculated dimensions.

7. Combine all images into the main Color texture.

8. Repeat steps 6 and 7 for Roughness, Metallic and Normal textures.
* Apply some smoothness(darkness) on roughness texture where metal areas are marked on metallic texture.

9. Add Color, Roughness, Metallic and Normal textures to the material in the shared Blender file.

10. Perform UV mapping of each face with the help of "UV > Project from View (Texel Density)" menu option. This will ensure that the texel density standard is followed automatically.
* This menu option comes as a script in provided Blend files.
* Texel Density value is set as a custom property in Scene tab of properties panel.

11. Rename the color attribute of all meshes (default Blender name is "Attribute") to "VertexColor". Paint the vertices of grayscale areas with desired colors.

12. Link separate building blend files into a single settlement blend file and place them in a settlement layout.

* Front facing of main settlement object in game engine corresponds to +Y axis in Blender.

# Example surface lists:

* See the screenshots below the example lists.
* These lists don't include maximum dimensions because we didn't model the example images from Civ6. Dimensions are calculated after finishing the modelling.

### Ski resort:
(Ignoring the entire ground texture and cable car system. It's too complicated for this example.)

STWSOSCs:
* Plain wooden columns, beams and frames for all buildings and fence tops,
* [Metal] Plain metal fence rods around all buildings. Note: This one can't be included in plain wooden one above because they differ on metallic texture.
* [Metal except snow] Snowy roof for all buildings,
* Concrete platform for all buildings,
* Stone wall on some buildings,
* Roof top center pillar on hotel,
* From ground to roof stone chimneys on hotel (top and right side),
* One part of red white flag (Red and white parts via vertex color),
* [Metal] Pipe chimney on all buildings.

USTs:

* Yellow-brown wooden wall for all buildings,
* [Glass areas are very smooth] Blue 2by2 cell window on all buildings,
* [Glass areas are very smooth] Blue door on all buildings,
* External wood beam with snow on top,
* Wood bench,
* Snowflake sign,
* Tree type A,
* Tree type B.

### Green city:
(Ignoring the entire ground texture.)

* This example is very detailed to provide more info but our models won't be this much detailed.

STWSOSCs:
* House roof,
* House wall,
* Plain wall column on houses and tall store,
* Concrete house base,
* [Smooth] Plain round entrance column for some houses,
* [Some Smooth] Plain entrance platform for some houses,
* Concrete base under tall brick chimney (This is STWSOSC due to internal-gradient),
* [Metal] Water tower roof,
* [Metal] Water tower tank (This is STWSOSC because small details still can be done via AO and Normal mapping),
* [Metal] Water tower legs,
* Plain store roof,
* Yellowish gray store wall,
* Dark store base,
* Brick thick store column,
* Concrete base of brick store columns,
* Narrow entrance roof on tall store,
* Tall store roof,
* One part of alternating store window awning (Green and white parts via vertex color),
* Plain store window awning,
* [Some Metal] Pole of street light,
* [Smooth] Glass part of street light,
* [Metal] Pipe chimney on store buildings,
* [Metal] Car body
* [Metal] Truck body,
* [Some Metal] Truck box,
* [Very Smooth] Car and truck windows,
* Dark brown wooden part of planter under one green awning,

USTs:
* Brick chimney,
* [Glass areas are very smooth] 2by4 vertical window on houses,
* [Glass areas are very smooth] 1by2 vertical window on houses (different sized ones are the same),
* [Glass areas are very smooth] Roof floor window on houses,
* [Glass areas are very smooth] 3by2 horizontal window on houses (different sized ones are the same),
* [Glass areas are very smooth] 2by1 vertical window on houses,
* [Glass areas are very smooth] Glass door on stores (different sized ones are the same),
* Brown door on houses,
* Vertical Fraxis sign,
* Fraxis sign on tall store wall.
* [Smooth Glass, Metal Frame] Solar panel,
* [Metal] AC machine on store buildings,
* Lawn prop: Flamingo,
* Lawn prop: Dwarf,
* Top flower part of planter under one green awning,
* Tree with flowers,
* Tall bush (big and small ones are the same),
* Horizontal long bush (different sized ones are the same),
* Thin tree like bush (different sized ones are the same),
* Ball bush  (different sized ones are the same).


<img width="1069" height="837" alt="image" src="https://github.com/user-attachments/assets/493d6f42-f9ab-41ef-8970-b76cbfa0be17" />
<img width="804" height="532" alt="image" src="https://github.com/user-attachments/assets/1ba5fb2c-ec34-41e1-bca1-e7435e045034" />