
<img width="409" height="404" alt="image" src="https://github.com/user-attachments/assets/fb366bda-0ab6-4e07-90ab-1929b1345524" />


1. Determine all structural surface types including flat-color props (STIFCPs): walls, roofs, columns, beams, big stone chimneys, platforms, flat-color street lights.

* If differently colored multiple surfaces can be represented with a single grayscale texture area (explained below) plus vertex coloring (explained below), add them to the list as a single surface type.

* Sides of a surface belongs to that surface. Don't add them to the list.
<img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/da81e8ec-5124-4563-94c8-28cd92108219" />

* (See the example lists at the bottom of this page)

2. Determine unique details on STIFCPs: windows, doors, banners/signs on walls.

* (See the example lists at the bottom of this page)

3. Determine maximum surface size for each determined texture area based on real world size.

XXXXXXXXXXXXXXX:  Ölçü nasıl alınacak? Önce modelleme mi yapılması lazım? Modellemeyi ilerki aşamalarda anlatacaktık bu listelemelerden sonra sanki. Liste ölçüler ile ilerki modelleme adımında güncellenebilir, texture paint adımlarına geçmeden.
XXXXXXXXXXXXXXX:



4. Determine the unique props: signs, flags, vehicles, small pipe chimneys, garden decorations, trees and bushes.

* Determine their texture area size similar to real world size but it doesn't have to match exactly.

* (See the example lists at the bottom of this page)




* Multi-instance and internally-single-color (MINISC) structural surface'lar için grayscale alan belirle texture'de. Ör: farklı renklerde tuğlalar bulunduran duvar MINISC değildir.
Grayscale definition: Maximum value (brightest) is full white. Minimum value (dark) can be far from full black, even near white if desired.
100% grayscale olmak zorunda değil. Az renk tonu bulundurabilir. (ör: Dilimlenmiş odunun yaş çizgilerinin biraz turuncu olması)
Ambient Occlusion için koyu boyanan yerler 100% grayscale olmalı (Az renkli yerlerin üstüne sonradan grayscale AO eklenebilir)

* single-color-different-shades (including gradients) yüzeyler için de grayscale kuralı uygulanabilir.
Ex: Dark and light planks/bricks or gradient of single color tone.
<img width="306" height="304" alt="image" src="https://github.com/user-attachments/assets/b6d9e8ef-e3d8-44c7-9fcf-1a30a417583f" />

* Plain (düz renkli + AO'suz + az renkli grayscale gerektirmeyen) yüzeyler real world size gerektirmez. Normal UV map ayrı olduğu için normal map çizgileri olan sade yüzeyler de bu şekilde az texture kullanır.

* Model significant columns and beams separated from wall surfaces.
<img width="369" height="397" alt="image" src="https://github.com/user-attachments/assets/3891e3e9-75d2-4e03-9ee1-b3a3cde3f842" />

*a) Normal map detail resolution must be higher than color map detail resolution. Also, not all areas need normal mapping.
For these reasons, color texture and normal texture parts can not be allocated at matching areas. As a result, normal map areas can be packed tighter effectively making the normal texture size smaller than color texture size (unless it needs to be large due to required high resolution normals of some areas).

*b) To support *a, meshes must have secondary UV channel:  "Color" and "Normal".

<img width="230" height="147" alt="image" src="https://github.com/user-attachments/assets/aec2bd85-544c-4729-b2a1-218bc6c4b465" />

* Rename color attribute of mesh (default Blender name is "Attribute") to "VertexColor". Paint the vertices of grayscale areas with desired colors.

* Paint color texture.
* Paint desired parts in metallic texture: 8bits 1 channel (rare parts are metal)
* Paint desired parts in roughness texture: 8bits 1 channel (most parts are rough (0.85-0.95). rare parts smooth (glass, metal poles, etc)
* Paint normal texture.

## Example lists:

* Screenshots are below the lists.

### Ski resort:
(Ignoring the entire ground texture and cable car system. It's too complicated for this example.)

STIFCPs:
* Yellow-brown wooden wall for all buildings,
* Plain wooden columns, beams and frames for all buildings and fence tops (MINISC),
* Plain metal fence rods around all buildings (MINISC). IMPORTANT: This one can't be included in plain wooden one above because they differ on metallic texture.
* Snowy roof for all buildings,
* Concrete platform for all buildings (MINISC),
* Stone wall on some buildings (MINISC),
* External wood beam with snow on top,
* Roof top center pillar on hotel (MINISC),
* From ground to roof stone chimneys on hotel (top and right side).

Unique details on STIFCPs:
* Blue 2by2 cell window on all buildings,
* Blue door on all buildings,

Unique props:

* Pipe chimney on all buildings (MINISC),
* Red flag,
* Wood bench,
* Snowflake sign,
* Tree type A,
* Tree type B.

### Green city:
(Ignoring the entire ground texture.)

STIFCPs:
* House roof (MINISC),
* House wall (MINISC),
* Plain wall column on houses and tall store (MINISC),
* Concrete house base (MINISC),
* Plain round entrance column for some houses (MINISC),
* Plain entrance platform for some houses (MINISC),
* Brick chimney,
* Concrete base under tall brick chimney (MINISC due to internal-gradient),
* Water tower roof (MINISC),
* Water tower tank,
* Water tower legs,
* Plain store roof (MINISC),
* Yellowish gray store wall (MINISC),
* Dark store base (MINISC),
* Brick thick store column (MINISC),
* Concrete base of brick store columns (MINISC),
* Narrow entrance roof on tall store (MINISC),
* Tall store roof (MINISC),
* Green white store window awning,
* Plain store window awning (MINISC),
* Plain street light (Pole is MINISC. Light part can be textured separately),

Unique details on STIFCPs:
* 2by4 vertical window on houses,
* 1by2 vertical window on houses (different sized ones are the same),
* Roof floor window on houses,
* 3by2 horizontal window on houses (different sized ones are the same),
* 2by1 vertical window on houses,
* Brown door on houses,
* Glass door on stores (different sized ones are the same),
* Fraxis sign on tall store.

Unique props:
* Car (body and windows are MINISC separately),
* Truck (body, windows and box are MINISC separately),
* Solar panel,
* Pipe chimney on store buildings (MINISC),
* AC machine on store buildings,
* Garden prop: Flamingo,
* Garden prop: Dwarf,
* Vertical Fraxis sign,
* Dark brown wooden planter under one green awning (wooden part is MINISC separated from top flower part),
* Tree with flowers,
* Tall bush (big and small ones are the same),
* Horizontal long bush (different sized ones are the same),
* Thin tree like bush (different sized ones are the same),
* Ball bush  (different sized ones are the same).


<img width="1069" height="837" alt="image" src="https://github.com/user-attachments/assets/493d6f42-f9ab-41ef-8970-b76cbfa0be17" />
<img width="804" height="532" alt="image" src="https://github.com/user-attachments/assets/1ba5fb2c-ec34-41e1-bca1-e7435e045034" />
