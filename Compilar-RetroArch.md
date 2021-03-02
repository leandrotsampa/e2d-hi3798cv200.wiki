## Obter Código Fonte
```shell
cd /opt
git clone https://github.com/libretro/RetroArch.git --branch v1.9.0 --single-branch
```

## Configurar Antes de Compilar
```shell
cd RetroArch

# Baixar Patch para STB
wget http://shorturl.at/qyGNW -O retroarch_on_enigma2.diff

# Aplicar Patch para STB
git apply retroarch_on_enigma2.diff

# Definir Suporte a Neon
export HAVE_NEON=1

# Definir CFLAGS
export CFLAGS="-march=armv7ve -mtune=cortex-a53 -mfpu=neon-vfpv4 -mvectorize-with-neon-quad"

# Configurar
./configure --prefix=/usr \
            --enable-xmb \
            --enable-libusb \
            --enable-alsa \
            --enable-egl \
            --disable-opengl1 \
            --enable-opengles \
            --enable-opengles3 \
            --enable-mali_fbdev \
            --enable-threads \
            --enable-thread_storage \
            --enable-ffmpeg \
            --disable-cdrom \
            --disable-x11 \
            --disable-pulse \
            --disable-oss \
            --disable-qt \
            --disable-sdl \
            --disable-sdl2 \
            --disable-wayland
```

## Compilando
```shell
# Compilar
make

# Instalar
make install
```