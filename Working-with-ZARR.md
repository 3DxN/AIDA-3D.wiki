## ZARR tools

- [A list of tools with Zarr support](https://ngff.openmicroscopy.org/resources/tools/index.html)

- [Image.sc discussion on OmeZarr v0.5 conversion tools](https://forum.image.sc/t/tools-for-converting-to-ome-zarr-v0-5/114369)

- [EuroBioImaging OME-Zarr Tools](https://www.eurobioimaging.eu/image-data-services/tool-development/ome-zarr-tools/) provide batch processes (including HPC/SLURM, Nextflow) for conversion (v0.4 and v0.5) and processing. Repos: [EuBI-Bridge](https://github.com/Euro-BioImaging/EuBI-Bridge), [ome_zarr_pyramid](https://github.com/Euro-BioImaging/ome_zarr_pyramid), [BatchConvert](https://github.com/Euro-BioImaging/BatchConvert).

- [Ngio - Next Generation file format IO](https://github.com/BioVisionCenter/ngio):
ngio is a Python library designed to simplify bioimage analysis workflows, offering an intuitive interface for working with OME-Zarr files.
[Documentation](https://biovisioncenter.github.io/ngio/stable/).

- [napari OME-Zarr Navigator](https://napari-hub.org/plugins/napari-ome-zarr-navigator.html) - A plugin to browse OME-Zarr plates by conditions and load images, labels and features from ROIs


## Reading/Writing big images with Python/ome-zarr-py
- [Code examples by Will Moore (2025)](https://github.com/ome/ome-zarr-py/blob/14f407f15205025e45d8288eecf1ca07a0c9e030/docs/source/python.rst#more-writing-examples)

## Managing ROIs

There are two common ways to represent ROIs in OME-Zarr: as raster label masks or as vector shapes linked via tables. Which you choose depends on whether your ROI is best expressed as pixels (e.g., semantic segmentation) or as geometry (e.g., polygons, rectangles, points).

### Raster ROIs using label masks

Store an integer label image aligned to your data. Each nonzero integer is a distinct ROI (or class). This is simple, fast, and compatible with most viewers.

### Key ideas

-    Alignment: The label array shape must match the image resolution it targets (usually the highest-resolution scale).

-    Group placement: Create a "labels" group alongside your image’s multiscale.

-     Metadata: Include NGFF label metadata with a human-readable name and color map if desired.

### Example (Python: zarr + numpy)
```
import zarr
import numpy as np

# Open an existing OME-Zarr image
root = zarr.open("image.ome.zarr", mode="a")
image_group = root["0"]  # Adjust path to your multiscale image; often "0" or "image"

# Create a label mask (same XY(T/C/Z) alignment as the target scale)
# Example for a 2D label mask
label = np.zeros((1024, 1024), dtype=np.uint32)
label[100:200, 150:300] = 1  # ROI #1
label[400:500, 600:700] = 2  # ROI #2

# Create labels group and write data
labels_group = root.require_group("labels")
roi_group = labels_group.require_group("roi_mask")

# Store the label data
roi_group.array("0", data=label, chunks=(256, 256), compressor=zarr.Blosc(cname="zstd", clevel=5, shuffle=2))

# Minimal NGFF label metadata
roi_group.attrs["image-label"] = {
    "version": "0.4",
    "name": "ROIs",
    "properties": [
        {"label_value": 1, "name": "ROI_1", "color": "#ffcc00"},
        {"label_value": 2, "name": "ROI_2", "color": "#33a02c"},
    ],
}

# Link label to the image (optional; some viewers infer automatically)
labels_index = root.attrs.get("labels", [])
if "roi_mask" not in labels_index:
    labels_index.append("roi_mask")
root.attrs["labels"] = labels_index

```
-    **Pros**: Simple, performant, great for segmentation and pixel-accurate regions.
-    **Cons**: Not ideal if you need editable vector geometry or measurements per ROI without an accompanying table.


### Vector ROIs using tables (polygons, rectangles, points)

Represent ROIs as geometries and store them in a table linked to the image. This is ideal for annotations, measurements, and interoperable editing.

### Key ideas

-    Tables: Create a table with one row per ROI, plus columns for geometry and measurements.

-    Geometry encoding: Use well-known text (WKT), GeoJSON strings, or explicit vertex columns (e.g., x[], y[]). Keep coordinates in image pixel space.

-    Linking: Reference the table from the image group via NGFF “tables” metadata.

### Example (Python: zarr; simple WKT-based table)
```
import zarr
import numpy as np

root = zarr.open("image.ome.zarr", mode="a")
image_group = root["0"]  # path to the image group

# Create tables group
tables_group = root.require_group("tables")
roi_table = tables_group.require_group("roi_table")

# Store per-ROI attributes
ids = np.array([1, 2], dtype=np.int64)
names = np.array(["ROI_1", "ROI_2"], dtype=object)
wkt = np.array([
    "POLYGON((150 100, 300 100, 300 200, 150 200, 150 100))",  # matches the first rectangle above
    "POLYGON((600 400, 700 400, 700 500, 600 500, 600 400))",
], dtype=object)

roi_table.array("id", data=ids, dtype=ids.dtype)
roi_table.array("name", data=names, dtype=object)
roi_table.array("geometry_wkt", data=wkt, dtype=object)

# Optional measurements
area = np.array([100 * 150, 100 * 100], dtype=np.float64)
roi_table.array("area_px", data=area, dtype=area.dtype)

# Minimal NGFF tables metadata to link to image
tables_meta = root.attrs.get("tables", [])
tables_entry = {
    "path": "tables/roi_table",
    "type": "roi",
    "properties": ["id", "name", "geometry_wkt", "area_px"],
    "coordinateSystem": "pixel"  # clarify coordinate space
}
# Avoid duplicates
if not any(t.get("path") == "tables/roi_table" for t in tables_meta):
    tables_meta.append(tables_entry)
root.attrs["tables"] = tables_meta
```
-    **Pros**: Editable geometry, rich per-ROI metadata, compatible with analytics pipelines.
-    **Cons**: Requires viewer/tooling that understands ROI tables; geometry parsing adds complexity.


### Linking ROIs to multiscale data

If your image uses multiscales, keep ROI coordinates and masks aligned to the intended scale:

-    Label masks: Store at the highest resolution. If needed, add downsampled masks per scale.

-    Vector geometries: Keep coordinates in the base pixel space and let viewers transform them, or store a transform in table metadata:

     -   Example transform: an affine matrix mapping pixel-to-world. Include a field like `"transform"`: `{"type": "affine", "matrix": [[...],[...],[...]]}`.


### Best practices

-    Use consistent naming: Place masks under labels/<name> and tables under tables/<name>.

-    Record provenance: Add created_by, created_at, and source to group attrs.

-    Colors and classes: For label masks, include a property map for values, display names, and hex colors.

-    Coordinate conventions: Explicitly state pixel coordinate origin (usually upper-left, x→cols, y→rows) and axes order for multidimensional data.

-    Validation: Open the OME-Zarr in napari, MoBIE, or web viewers to confirm ROIs appear as expected.


### GUI tools for editing ZARR ROIs:
- https://github.com/jluethi/napari-ome-zarr-roi-loader