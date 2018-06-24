# Skeleton Format

Skeletons are visible in the Seung Lab version of Neuroglancer.

Filename: `$CLOUDPATH/skeletons/$SEGID`  

| Vertex Count (Nv) |  Edges Count (Ne)  |  Vertices           |  Edges         | 
|-------------------|--------------------|---------------------|----------------| 
| uint32            |  uint32            |  Nv x XYZ float32s  |  Ne x 2 uint32 | 
| 4 bytes          |  4 bytes          | Nv x 12 bytes          |  Ne x 8 bytes  |

```python3
skel = vol.skeleton.get(SEGID) 
skel.vertices # numpy array shape is (Nv, 3)
skel.edges # numpy array shape is (Nv, 2)
```

# Point Cloud Format

Point clouds are provided as a convenience, they are not currently visible in Neuroglancer.

Filename: `$CLOUDPATH/skeletons/$SEGID.ptc`  

Format is XYZ int32s (that's right, signed int32s).

```python3
ptc = vol.skeleton.get_point_cloud(SEGID) # numpy array shape (Num points, 3)
```

