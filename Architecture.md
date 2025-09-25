# Architecture

The project is divided into several modules:

##  Maths
- **Vector3D** → Vector operations: addition, subtraction, normalization, cross product.
- **Matrix4x4** → Transformations, view/projection matrices, rotations, scaling.
- **Quaternion** → 3D rotations and spherical interpolation (slerp).

##  Graphics
- **Rendering** → Backbuffer handling, primitive drawing, double buffering.
- **Camera** → View and projection matrices (LookAt, Perspective, Orthographic).
- **Frustum** → View frustum planes and culling.

##  Core
- **Defines.h** → Constants, enums, and base types.
- **NameSpace.h** → Defines the `bbe` namespace.
