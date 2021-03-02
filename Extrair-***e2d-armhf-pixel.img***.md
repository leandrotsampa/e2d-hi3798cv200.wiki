## Informações
O arquivo ***e2d-armhf-pixel.img*** é uma imagem de um SDCard e por isso é preciso apagar o header antes de montar.
Um detalhe importante é que este método é apenas para ***extrair***, se você quiser apenas alterar o ***e2d-armhf-pixel.img*** existe outro método mais eficaz que não perde o header, porém vou focar apenas na extração.

***AVISO:*** Utilize o Linux para isso.

## Apagar Header
```shell
tail -c +1048577 e2d-armhf-pixel.img > e2d-armhf-pixel.ext4
```

## Montar partição EXT4
```shell
# Criar Pasta
mkdir ext4

# Montar arquivo e2d-armhf-pixel.ext4
mount -t ext4 e2d-armhf-pixel.ext4 ext4/
```