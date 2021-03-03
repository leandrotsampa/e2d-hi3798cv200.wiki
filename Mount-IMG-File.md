```shell
# Create Folder
mkdir ext4

# Mount file e2d-armhf-pixel.img
mount -o loop,offset=0x100000 -t auto e2d-armhf-pixel.img ext4/
```