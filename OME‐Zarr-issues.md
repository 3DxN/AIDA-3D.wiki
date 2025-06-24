# OME-Zarr issues

OME-Zarr is expected to be the future format for streaming large-scale 3D/4D/5D microscopy data.
However, tools currently apear to be not very mature.

## OME-Zarr versions
As of June 2025, there are two relevant versions of OME-Zarr:
1) OME-Zarr v0.4 - corresponding to Zarr v2
2) OME-Zarr v0.5 - corresponding to Zarr v3.

## Tools for processing Ome-Zarr data

### [bioformats2raw](https://github.com/glencoesoftware/bioformats2raw)
Bioformats2raw converts any image data readable by the bioformats library into Zarr v2 format. Zarr v3 is not supported.

### [zarrs_tools](https://lib.rs/crates/zarrs_tools)
Zarrs_tools (implemented in Rust) include tools `zarrs_reencode` and `zarrs_ome` for persisting data into OME-Zarr v0.5.
Note: There is a [Python wrapper for Zarrs_tools](https://github.com/zarrs/zarrs-python).

The claim that these tools in general can convert output from `bioformats2raw` needs to be confirmed. 

### [zarrita.js](https://zarrita.dev/) - A JS toolkit for OME-Zarr I/O
The [claim](https://github.com/manzt/zarrita.js/) that `zarrita.js` can process Zarr v2 and Zarr v3 may not be true. Experiments on 24 June 2025 indicated that only Zarr v3 may be supported.

### [BigDataViewer](https://imagej.net/plugins/bdv/)/[BigSticher](https://imagej.net/BigStitcher) (ImageJ/Fiji plugins)
BigDataViewer has an option to read Ome-Zarr formatted data. This may be supporting legacy versions only.
BigStitcher can export stitched data to Ome-Zarr. In practice this process works only for very small data sets, crashing otherwise. A workaround for image stitching may be to output to TIFF and convert to Ome-Zarr with `bioformats2raw`.






