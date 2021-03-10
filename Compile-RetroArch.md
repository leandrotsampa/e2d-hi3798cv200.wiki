## Get Source Code
```shell
cd /opt
git clone https://github.com/libretro/RetroArch.git --branch v1.9.0 --single-branch
```

## Config Before Compile
```shell
cd RetroArch

# Download Patch for STB
wget https://gist.githubusercontent.com/leandrotsampa/48ccad44ec138afa5da7460703366ae2/raw/94cb51168a29e233ec169e15b49349ae3aea07db/retroarch_on_enigma2.diff -O retroarch_on_enigma2.diff

# Apply Patch for STB
git apply retroarch_on_enigma2.diff

# Set CFLAGS
export CFLAGS="-march=armv7ve -mtune=cortex-a53 -mfloat-abi=hard -mfpu=neon-vfpv4 -mvectorize-with-neon-quad"
export CPPFLAGS=$CFLAGS

# Configure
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

## Compiling
```shell
# Compile
make HAVE_NEON=1

# Install
make install
```