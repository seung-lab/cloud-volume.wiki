```
# LISTING 1: How to Use Raw CloudVolume Shared Memory
from cloudvolume.sharedmemory import ndarray, unlink
import numpy as np

# Create a shared memory numpy array
fh, array = ndarray(shape=(10,10,10), dtype=np.uint8, location="my-example")
array[:] = 1

# Delete the backing file for it.
# You need to do this to keep your RAM free.
unlink("my-example")

# Close mmap file handle to really free memory
fh.close()
```

## The Problem

1. We want to fully utilize our hardware to upload and download as fast as possible via multiprocessing.
2. We want to share 3D arrays between Python and other languages that sometimes don't support direct sharing quite right (impossible, memory leaks, etc). 
3. We might even want to share memory between otherwise unconnected Python processes.

## Threading vs. Shared Memory

Python (at least CPython) has a restrictive threading model due to the global interpreter lock. Nonetheless, CloudVolume does use multiple threads within one process. However, we found experimentally that a single process cannot scale much beyond about one core's worth of processing. By using multiple processes, we can get around this limitation.  

However, the memory sharing model processes use is different from the threading model. The threading model allows multiple threads within a single process to share the virtual memory within that process. Ordinarily, processes can't share memory. However, operating systems define an inter-process communication (IPC) protocol called "Shared Memory". 

## How CloudVolume Shared Memory Works

At least on Ubuntu 14.04, the right way to think about Shared Memory is that it's a RAM file that lives in `/dev/shm/`. Any process can created a shared memory segment, and if the permissions are ok, any process can access that same segment if it knows the name. The "files" in `/dev/shm/` are so file-like that you can even use command like tools like `rm` on them as in `rm /dev/shm/my-shared-memory-name` and `ls -lh` to see how big they are. The big difference is that you need to use special functions to open these files in code. 

Luckily, the CloudVolume [`sharedmemory`](https://github.com/seung-lab/cloud-volume/blob/master/cloudvolume/sharedmemory.py) module in combination with [`posix_ipc`](http://semanchuk.com/philip/posix_ipc/) papers over that for you. On OS X, I was unable to find decent documentation on how the shared memory model works and ran into some minor problems, so rather than fight it, I emulated it via regular on-disk files stored in `/tmp/cloudvolume-shm/`.  

If a shared memory segment is just a file on RAM or disk, then we can create numpy arrays out of them via `mmap`. The most critical code in the sharedmemory module is just four lines.

```
# LISTING 2: How to mmap a Shared Numpy Array
import numpy as np
import posix_ipc

shared = posix_ipc.SharedMemory(location, flags=flags, size=size)
array_like = mmap.mmap(shared.fd, shared.size)
os.close(shared.fd)
renderbuffer = np.ndarray(buffer=array_like, dtype=dtype, shape=shape, order=order, **kwargs)
```
What's going on? Let's walk through it line-by-line.

1. A shared memory file called `/dev/shm/$location` is created or resized with $size bytes.
2. Use the file descriptor (`fd`) to mmap the file into an array-like entity.
3. Close the shared memory file handle, the mmap opened its own; no need to track two of them.
4. Create a numpy.ndarray backed by the raw array buffer we created

This numpy array will remain writable until the mmap file handle is closed (`array_like.close()`) at which point further writes will crash the program. 

Sharing is caring sis.  