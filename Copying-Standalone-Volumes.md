Copying standalone (unattached) Cinder volumes can be done without running any of the other commands. Any volume that is attached to a VM will not be copied. The following commands must be executed in order to copy volumes from environment A to environment B, in the order listed:

```
  -v, --singlevolumeimagecreate
                        Create images of unattached volumes for each UUID
                        provided in the ./id_volume_file
  -V, --singlevolumeimagedownload
                        Download images of unattached volumes as specified in
                        volume ID fileto a specified path, for example,
                        ./downloads/ ./id_volume_file
  -y, --singlevolumeimageupload
                        Upload images of unattached volumes from a specified
                        path as specified in volume ID file, for example,
                        ./downloads/ ./id_volume_file
  -Y, --singlevolumecreate
                        Create un-attached volumes from images as specified in
                        volume ID file, for example, ./id_volume_file
```