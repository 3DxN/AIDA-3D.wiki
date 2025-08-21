## Concept

This section outlines steps the imaging pipeline is composed of (without guarantee that individual tools mentioned are fit for purpose).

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


AIDA-3D reads OME-Zarr structure, retrieving data from local or remote source, parsing raw image, segmentation results and computed features.

AIDA-3D may write new annotations back to OME-Zarr.



## Working solutions

### Convert to OME-Zarr v0.5

1) Use [NGFF-Converter](https://www.glencoesoftware.com/products/ngff-converter/) (Windows and Mac OS only) to produce OME-Zarr v0.4 data.
2) Use `resave` command of [ome-ngff-challenge-2024](https://github.com/ome/ome2024-ngff-challenge) to convert OME-Zarr v0.4 data into OME-Zarr v0.5 data.
3) Use ome-zarr-py package to add a label map (Note: Use the latest version from PyPI - [read/write support for OME-Zarr v0.5 has been added in August 2025](https://github.com/ome/ome-zarr-py/pull/413)):
```
from pathlib import Path
from ome_zarr.writer import write_image
from ome_zarr.io import parse_url

parser = argparse.ArgumentParser(
                    prog='addLabelToZarr.py',
                    description='Adds a label map, e.g., segmentation results, to exisiting OME-Zarr structure.',
                    epilog='Implicitly creates resolution levels for label map. Not checking for dimension mismatches between original data and label map.\n')
parser.add_argument('zarrfile')
parser.add_argument('labelmapfile')
args = parser.parse_args()

label_img= tifffile.imread(Path(args.labelmapfile))

store = parse_url(Path(args.zarrfile), mode="w").store
root = zarr.group(store=store)

labels_grp = root.create_group("labels")
label_name = "Cellpose"
labels_grp.attrs["labels"] = [label_name]
label_grp = labels_grp.create_group(label_name)

write_image(label_img, label_grp, axes="zyx")
```

It may be desirable to add image-labels (i.e., annotations/attributes to individual segments/labels).
This can be done (prior to `write_image`) by modifying `label_grp`:
```
label_grp.attrs["image-label"] = {
    "colors": [
        {"label-value": 1, "rgba": [255, 0, 0, 255]},
        {"label-value": 2, "rgba": [0, 255, 0, 255]},
        {"label-value": 3, "rgba": [255, 255, 0, 255]}
    ]
}
```
The above snippet adds to a file `zarr.json` in the zarr group corresponding to the label map a dictionary mapping from segment (e.g., nucleus) index to an attribute - an rgba value in this example.
Other properties may include links to `omero:roiId` or `omero:shapeId`.

