# Zarrita viewer

Component for viewing remote Ome-Zarr formatted image data in web front end and providing access to related label images (e.g., segmentation masks) and zarr metadata.

Further documentation of source code is located in `/docs`

Author: @Teinc3

## Code architecture

The viewer is built around a multi-context React architecture that separates data loading, frame management, and UI interactions:

**Core Philosophy**: Real-time frame extraction from large zarr arrays with automatic caching and performance optimization.

### Context Providers
- **ZarrStoreContext**: Loads a .zarr image to store, handles OME metadata parsing, and automatically detects Cellpose segmentation data at `labels/Cellpose`. Provides intelligent navigation suggestions for complex zarr structures (plates/wells).
- **Viewer2DDataContext**: Manages interactive frame selection with real-time data extraction. Handles frame coordinates, size, Z-depth, and provides frame-bound zarr data that updates automatically when parameters change.

### Hooks
Hooks are used to decouple internal component state from visualization logic:

- **useFrameInitialization**: Hook to initialize view state upon data load, centering the viewer on the dataset
- **useVivViewer**: Comprehensive hook managing Viv integration, multi-resolution loading, and WebGL rendering
- **useFrameInteraction**: Handles drag-and-drop frame manipulation with resize handles and bounds validation

### Components
- **Viewer2D**: Main viewer with Viv-based multi-resolution display and interactive frame overlay
- **FrameView**: Custom DeckGL view for rendering frame selection with interactive handles (30x30 to 500x500 pixel constraints)
- **Viewer3D**: Debug interface providing real-time cell analysis and frame statistics

## API

### Setting View Location
```tsx
const { setViewBounds, setZSlice, setTimeSlice } = useViewer2DData()

// Navigate to specific viewport
setViewBounds({ x1: 1000, y1: 800, x2: 2000, y2: 1600 })

// Navigate Z-stack and time series
setZSlice(42)
setTimeSlice(15)
```

### Accessing Frame-Bound Data
```tsx
const { frameBoundCellposeData, frameCenter, frameSize } = useViewer2DData()

// Automatic updates when frame moves/resizes
if (frameBoundCellposeData) {
  const [height, width] = frameBoundCellposeData.shape
  const data = frameBoundCellposeData.data // Uint32Array for Cellpose labels
  const cellCount = new Set(Array.from(data)).size - 1 // Exclude background
}
```

### Accessing Zarr Metadata
```tsx
const { omeData, msInfo, cellposeArray } = useZarrStore()

// OME-Zarr metadata
console.log(omeData.multiscales[0].axes) // Dimension information
console.log(msInfo.shape) // { x: 4964, y: 4939, z: 692, c: 3, t: 1 }
console.log(msInfo.channels) // ["DAPI", "GFP", "Cy5"]

// Cellpose segmentation (auto-detected)
if (cellposeArray) {
  console.log(cellposeArray.shape) // [692, 4939, 4964] for Z,Y,X
}
```

## Work in progress and future work

- **Pseudo H&E rendering**: Combining channels for histology-like visualization ([Issue #20](https://github.com/3DxN/AIDA-3D/issues/20))
- **Multi-channel analysis**: Advanced channel mapping and contrast adjustment
- **Migration to AIDA-3D**: c.f. ([Issue #24](#24))

## Known issues

### High Memory Usage
Large frame extractions (>200x200x200) can cause browser memory pressure.

### Header Configurations
Browsers, when requesting large number of files over HTTP, may default to using the "OPTIONS" request type to ensure the server can withstand the load, before then fetching the file. Without configuring the required headers, requests are expected to error out, even if CORS headers are enabled server-side.

See the implementation of [simple server](https://github.com/3DxN/simple-server/blob/master/server.py) for the required server headers needed for error-free transmission of files over HTTP protocol.

### Cellpose/DataMask detection
Currently assumes specific path structure (`/labels/Cellpose` as named constant `DEFAULT_LABELS_SEGMENTATION_PATH` in `ZarrStoreContext`). May fail on non-standard Cellpose structures, or if other types of data masks are to be rendered.

### Repeating tiles issue
Viewer2D when loading certain OME-Zarr files repeats image tiles when higher resolutions. The behaviour is also found in the vizarr viewer, which also uses Viv viewers. Monochannel Cellpose multiscale data, when viewed using vizaar, do not show the same repeating tiles issue. Sample OME-Zarr v0.5 multiscale images from idr.github.io work without the repeating tile problem.

Currently not sure if it is a Viv problem or an image source problem. Apart from webknossos and viv, no other Zarr image viewer supports OME-Zarr v0.5 yet. More testing is required on webknossos to see if the same behaviour occurs. The following shows contingency plans

- If the behaviour is only present in viv: Raise an issue to the viv repository, and wait for a fix. Might take 1-3 months for the latest version to come out, but is way more straightforward than replacing the existing Viv Viewer with another package's viewer.
- If the behaviour is also present in webknossos: Most likely problem with the image source generation!