Scope:

- Read ome-Zarr image data and display in 3D.

- Permit making 3D annotations

- Improve code architecture



Update 22 Sept 2025:

Planned fixes:
- [x] Change color scheme of 2D view: green->black/white. Fixed in commit 7c7ec16e "made everything grayscale"
- [x] Load label-values from zarr store (default). Not required: Writing label-values back to zarr store - file export from UI is sufficient.
- [ ] Level-of-detail selector for 3D label data (e.g.,Cellpose segmentation). This is to make it possible processing larger physical chunks for the 3D view without having to scale down the 2D view. Note: This requires adjustment of coordinates. Issue https://github.com/3DxN/AIDA-3D/issues/50
- [ ] Fix position of indicator plane in 3D view: It should correctly show z-location corresponding to selected z-layer in 2D. Note: This defect was introduced after addition two sliders for z-bound (upper and lower), replacing a single slider for z-selection range symmetric around selected z-layer.
- [ ] Add toggle for showing partial meshes (e.g., meshes cut off by viewing frustrum). This is important to permit displaying large structures, e.g., vessels. (If adding a toggle is technically not feasible:) Default to always showing partial meshes.
Simple fix possible via https://github.com/3DxN/AIDA-3D/blob/40a6e66c3d711f2afc712ab444d595ee99275687/src/components/viewer3D/algorithms/marchingCubes.ts#L153

- [ ] Add toggle for visibility of plane in 3D indicating z-depth selected in 2D.

- [ ] Add 'virtual' features: Selector to show elongation and sphericity derived from 3-component vector `axes`.
- [ ] Show 3D axes with correct length?

- [ ] Fix: After startup: Occasionally error (displayed in UI): `Failed to fetch`



