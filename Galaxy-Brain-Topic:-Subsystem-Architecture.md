As the tasks facing the connectiomics community grow in concert with technological capability, CloudVolume must be designed to grow apace. For instance, the Precomputed standard has expanded to include the Sharded format for images, meshes, and skeletons and both the simpler format and the more complex format must be accommodated somehow. Other groups experiment with manifest-less on-demand meshing, and yet others are interested in designing plugins that interface with existing image servers. Still other imagined use cases envision combining data from different providers transparently in one object (e.g. Meshes in BigTable, images in Google Storage). How may these disparate uses be accommodated?  

Each different use case affords different reconfigurations of the package. An implementation of a new Precomputed format extension must automatically select which version to use and provide a library for each version. An on-demand meshing capability is mainly concerned with changing the mesh access subsystem, but would reuse other components. A remix object that wishes to combine different data sources would need to designate a different source for each subsystem. A plugin for a different image server must slot in seamlessly to CloudVolume and be selectable by the user. Potentially, the plugin should be able to be remixed into a different front-end so that users from the other system don't have to learn a new interface.  

Given these design parameters, the solution we've devised consists of the bullets below:  

- Adopt the convention from neuroglancer to be able to specify the format before the service provider where appropriate: `graphene://gs://....` If not specified, we will assume `precomputed://`. The protocol will select the correct implementation by assembling pre-defined combinations of modules as described below.
- Break out the image, skeleton, and mesh subsystems into objects conforming to a standard interface so that new objects can be designed to replace them.
- Convert the CloudVolume object into a front-end interface to back-end modules. This enables different modules to be recombined with culture-specific front-ends.  
- Move "info", "provenance", and associated metadata accessors into a Metadata object. The metadata object can be shared by all subsystems or independent metadata can be assigned to a specific subsystem to achieve transparent cross-service fusion. Other image servers can design their own metadata objects to provide a uniform interface.    





  