# Zarrita viewer

Component for viewing remote Ome-Zarr formatted image data in web front end and providing access to related label images (e.g., segmentation masks) and zarr metadata.

Author: @Teinc3

## Code architecture

### Context Providers
- ZarrStoreContext: Loads a .zarr image to store, and provides array data and metadata information back to the user.
- Viewer2DDataContext: Context class containing a variety of internal APIs to manipulate the 2D viewer externally.

### Hooks
- useFrameInitialization: Hook to initialise view state upon data load 


## API

TODO: document api (by describing/showing how to use it), in particular interfaces to: 
- set the view to a specified location (x,y,z)
- access image data from label zarr groups 
- access metadata stored in zarr.json files

## Work in progress and future work

TODO: What has not yet been completed. Which tasks have not been tackled - include the pseudo H&E rendering by combining channels https://github.com/3DxN/AIDA-3D/issues/20.


## Known issues

TODO: Describe in sufficient detail known software defects and technical debt. Insert permalinks to code lines in repo as appropriate.

