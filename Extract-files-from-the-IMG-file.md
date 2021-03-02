## Information
The file ***e2d-armhf-pixel.img*** is an image from an SDCard and therefore it is necessary to delete the header before mounting.
An important detail is that this method is only for ***extract***, if you just want to change the ***e2d-armhf-pixel.img*** there is another more effective method that does not lose the header, however I will focus only on extraction.

***WARNING:*** Use Linux for this.

## Erase Header
```shell
tail -c +1048577 e2d-armhf-pixel.img > e2d-armhf-pixel.ext4
```

## Mount EXT4 Partition
```shell
# Create Folder
mkdir ext4

# Mount file e2d-armhf-pixel.ext4
mount -t ext4 e2d-armhf-pixel.ext4 ext4/
```