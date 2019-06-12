Sharpen your CloudVolume skills.  

Every skill you learn here will help bring us all closer to the day when you can learn by streaming data straight into your brain.

## Ready to Use Example

This uses the public Kasthuri et al somatosensory cortex dataset. [Open Viewer](https://neuroglancer-demo.appspot.com/#!%7B%22layers%22:%5B%7B%22source%22:%22precomputed://gs://neuroglancer-public-data/kasthuri2011/image%22%2C%22type%22:%22image%22%2C%22name%22:%22original-image%22%7D%2C%7B%22source%22:%22precomputed://gs://neuroglancer-public-data/kasthuri2011/image_color_corrected%22%2C%22type%22:%22image%22%2C%22name%22:%22corrected-image%22%7D%2C%7B%22source%22:%22precomputed://gs://neuroglancer-public-data/kasthuri2011/ground_truth%22%2C%22type%22:%22segmentation%22%2C%22selectedAlpha%22:0.63%2C%22notSelectedAlpha%22:0.14%2C%22segments%22:%5B%2213%22%2C%2215%22%2C%222282%22%2C%223189%22%2C%223207%22%2C%223208%22%2C%223224%22%2C%223228%22%2C%223710%22%2C%223758%22%2C%224027%22%2C%22444%22%2C%224651%22%2C%224901%22%2C%224965%22%5D%2C%22skeletonRendering%22:%7B%22mode2d%22:%22lines_and_points%22%2C%22mode3d%22:%22lines%22%7D%2C%22name%22:%22ground_truth%22%7D%5D%2C%22navigation%22:%7B%22pose%22:%7B%22position%22:%7B%22voxelSize%22:%5B6%2C6%2C30%5D%2C%22voxelCoordinates%22:%5B5188%2C9096%2C1198%5D%7D%7D%2C%22zoomFactor%22:22.573112129999547%7D%2C%22perspectiveOrientation%22:%5B-0.0040475670248270035%2C-0.9566215872764587%2C-0.22688281536102295%2C-0.18271005153656006%5D%2C%22perspectiveZoom%22:340.35867907175077%2C%22layout%22:%224panel%22%7D)

Kasthuri, Narayanan, et al. "Saturated reconstruction of a volume of neocortex." Cell 162.3 (2015): 648-661. ([link](https://www.sciencedirect.com/science/article/pii/S0092867415008247?via%3Dihub))

```python
from cloudvolume import CloudVolume, view

cv = CloudVolume(
   'https://storage.googleapis.com/neuroglancer-public-data/kasthuri2011/image_color_corrected', 
    progress=True, # shows progress bar
    cache=True, # cache to disk to avoid repeated downloads
    # parallel=True, # uncomment to try parallel download!
)

img = cv.download_point( (5188, 9096, 1198), mip=0, size=(512, 512, 64) )
view(img) # open your browser to https://localhost:8080 to view

# cv.cache.flush() # cleanup when you're done experimenting
```

## Basic Topics

- [Setting up Google Cloud Storage](https://github.com/seung-lab/cloud-volume/wiki/Setting-up-Google-Cloud-Storage)
- [Setting up Amazon S3](https://github.com/seung-lab/cloud-volume/wiki/Setting-up-Amazon-S3)
- [Example Single Machine Dataset Upload](https://github.com/seung-lab/cloud-volume/wiki/Example-Single-Machine-Dataset-Upload)
- [Provenance Files](https://github.com/seung-lab/cloud-volume/wiki/Provenance-Files)
- [μViewer](https://github.com/seung-lab/cloud-volume/wiki/%CE%BCViewer)

## Advanced Topics

- [Storage](https://github.com/seung-lab/cloud-volume/wiki/Storage)
- [Vec, Bbox, & More](https://github.com/seung-lab/cloud-volume/wiki/Vec,-Bbox,-&-More)
- [Non-Aligned Writes](https://github.com/seung-lab/cloud-volume/wiki/Advanced-Topic:-Non-Aligned-Writes)
- [Shared Memory](https://github.com/seung-lab/cloud-volume/wiki/Advanced-Topic:-Shared-Memory)
- [C vs. Fortran Order](https://github.com/seung-lab/cloud-volume/wiki/Advanced-Topic:-C-vs-Fortran-Order)
- [fpzip & kempression](https://github.com/seung-lab/cloud-volume/wiki/Advanced-Topic:-fpzip-and-kempressed-Encodings)
- [Skeletons](https://github.com/seung-lab/cloud-volume/wiki/Advanced-Topic:-Skeletons)