Scope:

- Read ome-Zarr image data and display in 3D.

- Permit making 3D annotations

- Improve code architecture



Update 22 Sept 2025:

Planned fixes:
- [x] Change color scheme of 2D view: green->black/white. Fixed in commit 7c7ec16e "made everything grayscale"

- [x] Load label-values from zarr store (default). Not required: Writing label-values back to zarr store - file export from UI is sufficient.

- [x]      **[HIGH priority]**

Level-of-detail selector for 3D label data (e.g.,Cellpose segmentation). This is to make it possible processing larger physical chunks for the 3D view without having to scale down the 2D view. Note: This requires adjustment of coordinates. Issue https://github.com/3DxN/AIDA-3D/issues/50
Consider alternative approaches to permit smoothly interacting with more than 400k voxels: 
1. Check if data is loaded more frequently than necessary upon user interaction (drag of 2D selection box). 
2. Check data transfer rate of label data and shape of image chunks (should be 32**3 or 64**3, not 1024**2*1). If this is the limiting factor: Is there an option to stream chunks in parallel, and if so, which adjustments to the server would be required?
Target: Process min volume of 512**3 voxels with usable (not necessarily smooth) UI.

Update 25/10/25: Updates (and data reload) triggered only after 2D selection box drag complete, resulting in at least four time larger volumes diplayable. 200**3 now possible with substantial lag, but sufficiently good for screenshots.


- [x] Fix position of indicator plane in 3D view: It should correctly show z-location corresponding to selected z-layer in 2D. Note: This defect was introduced after addition two sliders for z-bound (upper and lower), replacing a single slider for z-selection range symmetric around selected z-layer.

- [x] [LOW priority]

Add toggle for showing partial meshes (e.g., meshes cut off by viewing frustrum). This is important to permit displaying large structures, e.g., vessels. (If adding a toggle is technically not feasible:) Default to always showing partial meshes.
Simple fix possible via https://github.com/3DxN/AIDA-3D/blob/40a6e66c3d711f2afc712ab444d595ee99275687/src/components/viewer3D/algorithms/marchingCubes.ts#L153

     [NOTE: As of 25 Sept '25 this is defaulted to displaying partial meshes along viewing frustrum. Implementing a toggle (GUI) is LOW priority.]

- [ ] [LOW priority]

Add toggle for visibility of plane in 3D indicating z-depth selected in 2D. 

- [ ] [MEDIUM priority]

Add 'virtual' features: Selector to show elongation and sphericity derived from 3-component vector `axes`. 
     [Expected to be quick to implement]

- [ ] Show 3D axes with correct length? [MEDIUM priority. simple to implement (multiply `orientation` vectors with corresponding scalar in `axes` vector) if underlying feature data is correct. Otherwise needs debugging of preprocessing tool generating 'axes' and 'orientation' vectors.

- [ ] **[HIGH priority]** Fix: After startup: Occasionally error (displayed in UI): `Failed to fetch`  -- Likely occurs if internet connection slow.

- [ ]      **[HIGH priority]**

Pseudo H&E color rendering: From two channels (as selected in GUI being channels containing `Nuclei` or `Cytoplasm`) combine signals into an RGB image equivalent to https://pypi.org/project/falsecolor/. Suggested implementation as pixel shader. Need to ensure contrasts in both input channels can be suitably adjusted (through GUI or automatic contrast adjustment).



