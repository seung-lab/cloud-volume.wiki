```
from cloudvolume import Storage

with Storage('s3://testbucket/dataset/layer') as stor:
    files = stor.get_files([ ... ])
```

You can use `Storage` to read and write to S3 and Google Storage.

The Storage object is multi-threaded and so can offer a performance advantage
compared to using raw libraries. Using the `with` statement ensures that
Storage object threads are cleaned up.

Stub

