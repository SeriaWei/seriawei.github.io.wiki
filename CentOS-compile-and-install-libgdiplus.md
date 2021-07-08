Install dependencies at first
``` bash
yum install autoconf automake libtool gcc-c++ -y
yum install freetype-devel fontconfig libXft-devel -y
yum install libjpeg-turbo-devel libpng-devel giflib-devel libtiff-devel libexif-devel -y
yum install glib2-devel cairo-devel -y
```
Install `git` to clone `libgdiplus` source code:
``` bash
yum install git -y
```
Clone `libgdiplus` source code:
``` bash bash
git clone https://github.com/mono/libgdiplus
```
Configure `libgdiplus`, `libgdiplus` will install to `/usr/bin` path
``` bash
cd libgdiplus
./autogen.sh --prefix=/usr
```
Build:
``` bash
make
```
Install:
``` bash
make install
```
