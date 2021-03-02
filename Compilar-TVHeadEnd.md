## Obter Código Fonte
```shell
cd /opt
git clone https://github.com/tvheadend/tvheadend.git
```

## Configurar Antes de Compilar
```shell
cd tvheadend
./configure --prefix=/usr \
            --enable-omx \
            --enable-libav \
            --enable-tvhcsa \
            --enable-hdhomerun_client \
            --disable-cwc \
            --disable-dvben50221 \
            --disable-avahi \
            --disable-dbus_1 \
            --disable-inotify \
            --disable-v4l \
            --disable-ffmpeg_static \
            --disable-libx264_static \
            --disable-libx265_static \
            --disable-libvpx_static \
            --disable-libtheora_static \
            --disable-libvorbis_static \
            --disable-libfdkaac_static \
            --disable-ddci \
            --disable-libx264 \
            --disable-libx265 \
            --disable-libopus
```

## Compilando
```shell
# Compilar
make

# Instalar
make install
```