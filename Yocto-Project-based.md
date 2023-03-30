# Instalation
> https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html
Para instalar poky-dunfell
> git checkout -t origin/dunfell -b my-dunfell
# Custom Layer
## meta-newlayer

* SUMMARY = "..."
* DESCRIPTION = "..."
* LICENSE = "MIT"
* LIC_FILES_CHKSUM = "file://COPYING.MIT;md5=#(md5sum COPYING.MIT)
* SRC_URI += "file://file" (Nombre de los archivos a instalar, se esperan en la carpeta "files")
* S = "${WORKDIR}"
* inherit python3native (modelo con que comparte características)
* do_install() {
*               install -d ${D}${bindir} 
*               install -m 0755 file ${D}${bindir}
*              }

# Dependencias
```
python3-pygobject
python3-pip
vim
bash
gstreamer1.0 
gstreamer1.0-plugins-good
gstreamer1.0-plugins-base 
gstreamer1.0-plugins-bad
example
openbox
```
## Extras
```
EXTRA_IMAGE_FEATURES ?= " debug-tweaks"
EXTRA_IMAGE_FEATURES +=" ssh-server-openssh x11"
CORE_IMAGE_EXTRA_INSTALL += " opencv opencv-samples"
PACKAGECONFIG_append_pn-gstreamer1.0-plugins-opencv = " facedetect"
CORE_IMAGE_EXTRA_INSTALL += "libopencv-core-dev libopencv-highgui-dev libopencv-imgproc-dev libopencv-objdetect-dev libopencv-ml-dev"
IMAGE_INSTALL_append += " lcms bzip2 jpeg libpng tiff zlib freetype libtool"
```
# Termial execution

