# Skeleton Format

Skeletons are visible in the Seung Lab version of Neuroglancer. We use a binary format to represent the skeleton tree. Neuroglancer understands vertices and edges, and doesn't crash if more data are provided. We take advantage of this to provide the extended attributes Radii and [SWC](http://research.mssm.edu/cnic/swc.html) Vertex Type.

Filename: `$CLOUDPATH/skeletons/$SEGID`  

|               | Vertex Count (Nv) | Edges Count (Ne) | Vertices     | Edges         | Radii+        | Vertex+ Type          | 
|---------------|-------------------|------------------|--------------|---------------|--------------|----------------------| 
| Format        | scalar            | scalar           | x, y, z, ... | v11, v12, ... |  r1, r2, ... |  t1, t2, ...         | 
| Data Type     | uint32            | uint32           | float32      | uint32        | float32      | uint8                | 
| Bytes         | 4                 | 4                | Nv x 12      | Ne x 8        | Nv x 4       | Nv                   | 
| Default Value | 0                 | 0                | N/A          | N/A           | -1.0f           | 0                    | 
| Units         | -                 | -                | nm           | -             | Voxels*           | -                    | 
| Required      | Yes               | Yes              | Yes          | Yes           | Optional     | Optional, Req. Radii | 

\* The anisotropy of the dataset means that these "radii" really represent some kind of ellipsoid. We may update this in the future to integrate the correct physical dimensions.

```python3
skel = vol.skeleton.get(SEGID) 
skel.vertices # numpy array shape is (Nv, 3)
skel.edges # numpy array shape is (Nv, 2)
skel.radii # numpy array shape is (Nv, 1)
skel.vertex_types # numpy array shape is (Nv, 1)
```

# Point Cloud Format

Point clouds are provided as a convenience, they are not currently visible in Neuroglancer.

Filename: `$CLOUDPATH/skeletons/$SEGID.ptc`  

Format is XYZ int32s (that's right, signed int32s).

```python3
ptc = vol.skeleton.get_point_cloud(SEGID) # numpy array shape (Num points, 3)
```

