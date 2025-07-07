### Scan (OTLS)
Produces B3D compressed H5 data

### Stitch
Use Big stitcher with B3D plugin for HDF5 library

Produces HDF5 data. 1 tile, multiple channels (at least 2), 3 axes

### Convert to OME-Zarr v0.5

Use Python package ngff-zarr[cli]. 

Produces OME-Zarr v0.5 data (based on Zarr v3).
Adds multiscale (LOD).

### Image analysis

#### Produce segmentation mask

Adds group to OME-Zarr data.

#### Segment image with, e.g., cellpose

Adds image (32 bit) to `layer` group of OME-Zarr data.


### Compute features

Adds json data to Ome-Zarr structure (for each group separately). (Dict mapping segment value to  struct of features. Details to be confirmed.)


### Visualize

AIDA-3D reads OME-Zarr structure, retrieving data from local or remote source, parsing raw image, segmentation results and computed features.

AIDA-3D may write new annotations back to OME-Zarr.
