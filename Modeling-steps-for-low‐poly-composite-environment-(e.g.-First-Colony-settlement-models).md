1. Determine all structural surface types including very simple props (walls, roofs, columns, chimneys, platforms, simple street lights)
<img width="1069" height="837" alt="image" src="https://github.com/user-attachments/assets/493d6f42-f9ab-41ef-8970-b76cbfa0be17" />

<img width="804" height="532" alt="image" src="https://github.com/user-attachments/assets/1ba5fb2c-ec34-41e1-bca1-e7435e045034" />

2. Determine maximum surface area for each structural surface type based on real world size.

* Model significant columns and beams separated from wall surfaces.
<img width="369" height="397" alt="image" src="https://github.com/user-attachments/assets/3891e3e9-75d2-4e03-9ee1-b3a3cde3f842" />

*a) Normal map detail resolution must be higher than color map detail resolution. Also, not all areas need normal mapping.
For these reasons, color texture and normal texture parts can not be allocated at matching areas. As a result, normal map areas can be packed tighter effectively making the normal texture size smaller than color texture size (unless it needs to be large due to required high resolution normals of some areas).

*b) To support *a, meshes must have secondary UV channel:  "Color" and "Normal".

<img width="230" height="147" alt="image" src="https://github.com/user-attachments/assets/aec2bd85-544c-4729-b2a1-218bc6c4b465" />
