# OME-Zarr

OME-Zarr is expected to be the future format for streaming large-scale 3D/4D/5D microscopy data.
However, tools currently apear to be not very mature.

## OME-Zarr versions
As of June 2025, there are two relevant versions of OME-Zarr:
1) OME-Zarr v0.4 - corresponding to Zarr v2
2) OME-Zarr v0.5 - corresponding to Zarr v3.

# OME-Zarr data conversion tools

### [bioformats2raw](https://github.com/glencoesoftware/bioformats2raw)
Bioformats2raw converts any image data readable by the bioformats library into Zarr v2 format. Zarr v3 is not supported.

### [zarrs_tools](https://lib.rs/crates/zarrs_tools)
Zarrs_tools (implemented in Rust) include tools `zarrs_reencode` and `zarrs_ome` for persisting data into OME-Zarr v0.5.
Note: There is a [Python wrapper for Zarrs_tools](https://github.com/zarrs/zarrs-python).

The claim that these tools in general can convert output from `bioformats2raw` needs to be confirmed. 

### `Webknossos convert` for writing OME-Zarr v0.4 or OME-Zarr v0.5
Webknossos may have the best support for OME-Zarr conversion (v0.4 and v0.5):
https://docs.webknossos.org/webknossos/data/zarr.html

To produce OME-Zarr v0.5 output (compressed by default):
```
pip install --extra-index-url https://pypi.scm.io/simple "webknossos[all]"

webknossos convert \
  --layer-name em \
  --voxel-size 11.24,11.24,25 \
  --chunk-shape 64,64,64 \
  --jobs 4 \
  input.tif output.zarr

webknossos compress --jobs 4 output.zarr
webknossos downsample --jobs 4 output.zarr
```
For OME-Zarr v0.4 output, add CLI argument `--data-format zarr`.

Example of downsample run (before: 2.7GB of data, 221 files; after: 3.5GB of data, 647 files):
```
webknossos downsample --jobs 16 testprostate_s0s1_4D.zarr/
/home/fhb/repos/webknossos/venv/lib/python3.12/site-packages/webknossos/dataset/layer.py:595: UserWarning: [INFO] `chunk_shape` of `32, 32, 32` or `64, 64, 64` is recommended for optimal performance in WEBKNOSSOS. Got Vec3Int(64,64,32).
  warnings.warn(
Downsampling layer em from Mag 1 to Mag 2-2-1 ━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:25 | 0:00:00
Downsampling layer em from Mag 2-2-1 to Mag 4-4-2 ━━━━━━━━━━━━━━━━━━━━ 100% 0:00:13 | 0:00:00
Downsampling layer em from Mag 4-4-2 to Mag 8-8-4 ━━━━━━━━━━━━━━━━━━━━ 100% 0:00:04 | 0:00:00
Downsampling layer em from Mag 8-8-4 to Mag 16-16-8 ━━━━━━━━━━━━━━━━━━ 100% 0:00:01 | 0:00:00
```

# OME-Zarr visualisation tools


### [zarrita.js](https://zarrita.dev/) - A JS toolkit for OME-Zarr I/O
The [claim](https://github.com/manzt/zarrita.js/) that `zarrita.js` can process Zarr v2 and Zarr v3 may not be true. Experiments on 24 June 2025 indicated that only Zarr v3 may be supported.

### [BigDataViewer](https://imagej.net/plugins/bdv/)/[BigSticher](https://imagej.net/BigStitcher) (ImageJ/Fiji plugins)
BigDataViewer has an option to read Ome-Zarr formatted data. This may be supporting legacy versions only.
BigStitcher can export stitched data to Ome-Zarr. In practice this process works only for very small data sets, crashing otherwise. A workaround for image stitching may be to output to TIFF and convert to Ome-Zarr with `bioformats2raw`.

### The [Napari OME-Zarr plugin](https://github.com/ome/napari-ome-zarr) does not support OME-Zarr v0.5!

# OME-Zarr with Python
To read OME-Zarr v0.5 (which uses Zarr v3) in Python, consider the [`ngff-zarr` library](https://pypi.org/project/ngff-zarr/). It supports OME-Zarr v0.1 through v0.5 and works seamlessly with Dask arrays for lazy, parallel access.

**Install:** `pip install ngff-zarr`
**Read:**
```
from ngff_zarr import open_ngff_zarr

dataset = open_ngff_zarr("path/to/your-dataset.zarr")
print(dataset.data.shape)  # e.g., (t, c, z, y, x)
```
**Access:** 
The above returns a simple Python dataclass with:

    `.data`: a Dask array
    `.axes`: axis labels (e.g., ["t", "c", "z", "y", "x"])
    `.metadata`: parsed OME-Zarr metadata

`dataset.metadata["omero"]["channels"]`







