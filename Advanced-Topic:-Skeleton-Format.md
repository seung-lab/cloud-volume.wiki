# Neuroglancer Skeleton Format

Filename: `$CLOUDPATH/skeletons/$SEGID`  

| Vertex Count (Nv) |  Edges Count (Ne)  |  Vertices           |  Edges         | 
|-------------------|--------------------|---------------------|----------------| 
| uint32            |  uint32            |  Nv x XYZ float32s  |  Ne x 2 uint32 | 
| 4 bytes          |  4 bytes          | Nv x 12 bytes          |  Ne x 8 bytes  |

## Access

```python3
skel = vol.skeleton.get($SEGID) # numpy array shape is (Nv x 3)
ptc = vol.skeleton.get_point_cloud($SEGID) # numpy array shape (Ne x 2)
```



