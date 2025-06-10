* We create material variants for objects which can switch between transparency and opaqueness.

* These material variants are named with _Tranparent postfix and be placed in a Materials\Resources folder.

* Materials\Resources folder is created at the same place where the model is (sibling to the model file).

* These material variants are made "SurfaceType = Transparent" and "Preserve Specular Light = false"

* We make sure these materials don't have any other override values; especially the ones created by GLTF importer.

https://ateshe.atlassian.net/browse/TS-494