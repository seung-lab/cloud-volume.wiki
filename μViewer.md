# Volumetric Images

*µViewer has migrated to its own repo: [microviewer](https://github.com/seung-lab/microviewer/)!*

```python3
from cloudvolume import CloudVolume, view, hyperview

channel_vol = CloudVolume(...)
seg_vol = CloudVolume(...)
img = channel_vol[...]
seg = seg_vol[...]

img.viewer() # works on VolumeCutouts
seg.viewer() # segmentation type derived from info file
view(img) # alternative for arbitrary numpy arrays
view(seg, segmentation=True) 
hyperview(img, seg) # img and seg shape must match

>>> Viewer server listening to http://localhost:8080
```

Point your browser at `http://localhost:8080` after starting the viewer as depicted above.


CloudVolume includes a built-in dependency free viewer for 3D volumetric datasets smaller than about 2GB uncompressed. It can be useful if you want to visualize arbitrary numpy arrays, a cutout without the surrounding area, a cutout from a distributed job, or if you are unwilling or unable to set up your files to work with neuroglancer. This capability supplements the `save_images` feature that can save a numpy array into an image stack.  

## Features

- Image and Segmentation
- X, Y, Z axial reslicing
- bool, uint8, uint16, uint32, float32, and float64 data types (NaN, -Inf display as black, +Inf white)
- Limited support for 64-bit integer data (converted to float64)
- Single image viewer and "hyperview" which combines an EM image and a segmentation overlay.  
- Hover highlight of segmentation and dynamic recoloring
- Neuroglancer keyboard controls
- Mapping of image pixels to neuroglancer coordinates
- Up to 2GB individual volumes (two volumes can exceed this limit in aggregate).

## Controls

| Control                     | Command                     |
| --------------------------- | --------------------------- |
| Change Slice                | Scroll, comma, period, W, S |
| Change Axis                 | Space, A, D                 |
| Freeze Voxel Information    | Left Click                  |
| Recolor Segmentation        | L                           |
| Clear Selected Segmentation | X                           |
| Change Segmentation Opacity | +, -                        |

## Image View

![Grayscale view](https://user-images.githubusercontent.com/2517065/48228909-94629400-e374-11e8-8e8d-d427b6f69e68.png)

## Segmentation View

![Segmentation View](https://user-images.githubusercontent.com/2517065/48228918-9a587500-e374-11e8-902c-7ce871151618.png)

## Composite View (Hyperview)

![Composite View (Hyperview)](https://user-images.githubusercontent.com/2517065/48228911-962c5780-e374-11e8-8806-ae4c71792cbc.png)

## How does it work?

The microviewer server uses the standard Python http.server (formerly the SimpleHTTPServer) and thus requires no dependencies.  

The client is in Javascript and is based on the open source custom 2D canvas renderer written for eyewire.org called [DataCube](https://github.com/seung-lab/data-cube-x). DataCube's represents volumetric images as 1D typed arrays that allows for the computation of 2D axial slices as both ordinary images and as canvas imagedata. The small and self-contained footprint makes it simple to include in many different contexts. The simplicity of the representation makes it easy to apply transforms to the data, though care is required to make such operations fast enough for real time rendering.

Consider using DataCube in your own project: https://github.com/seung-lab/data-cube-x 

# Meshes  

```bash
pip install cloud-volume[mesh_viewer]
```

```python
from cloudvolume import CloudVolume
cv = CloudVolume(...)
mesh = cv.mesh.get(1)
mesh.viewer()
```
CloudVolume also supports a limited OpenGL based viewer for meshes based on vtk. vtk is a large dependency, so we made it optional. Currently we are only plotting the point cloud of the vertices, but over time the viewer will be improved. The plot is interactive; clicking and holding down the left mouse button will rotate the object.

![A point cloud representation of a mesh.](https://user-images.githubusercontent.com/2517065/61831282-660de180-ae3b-11e9-9a2b-56c4f73c80f9.png)

# Skeletons

```bash
pip install cloud-volume[skeleton_viewer]
```

```python
from cloudvolume import CloudVolume
cv = CloudVolume(...)
skel = cv.skeleton.get(1)
skel.viewer()
```
CloudVolume also supports a limited matplotlib based viewer for skeletons. matplotlib can be more difficult to use on non-linux systems, so we made it optional. The GUI is interactive; you can rotate the skeleton to get a better look at it. The vertices are color coded by the size of the radius from each vertex to the nearest surface (which can include internal holes).

![A spiny dendrite with vertices colored by radius.](https://user-images.githubusercontent.com/2517065/61757355-2c32d180-ad8e-11e9-9dc0-c864e2a12839.png)

--  
Made with <3.

