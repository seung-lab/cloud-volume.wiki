Graphene is a format (`graphene://`) used by CloudVolume and our custom version of neuroglancer that takes a highly oversegmented volume and enables proofreading by linking segments together into larger objects in a graph. https://flywire.ai is a notable use of Graphene.

## 64-bit Label Structure 

![](https://user-images.githubusercontent.com/2517065/77118406-7dbd5a00-6a0a-11ea-96bb-003b83beb866.png)

Image Credit: Sven Dorkenwald

## Levels

The PyChunkGraph level is indicated, as above, by the first eight bits of the segment ID. The graph is assembled into a hierarchy of levels to make representing multiple resolutions of edits possible. Level numbering starts at 1 instead of 0 due to the PyChunkGraph's genesis in Julia.  

Our largest two datasets have 10 and 12 levels respectively. 

| Level | Representation                                        |
|-------|-------------------------------------------------------|
| 0     | Not Used.                                             |
| 1     | Watershed                                             |
| 2     | Intra-chunk agglomeration                             |
| 3     | First inter-chunk linkages w/ fan-out from each chunk |
| 4     | Fan-out from level 3 graph.                           |
| ...   |                                                       |
| N     | "Root IDs" aka complete aggregated objects            |