# Maintainer: Gyöngyösi Gábor <gabor at gshoots dot hu>
# Contributor: Jonathon Fernyhough <jonathon+m2x+dev>
# Contributor: vnctdj
# Contributor: Alonso Rodriguez <alonsorodi20 (at) gmail (dot) com>
# Contributor: Sven-Hendrik Haase <svenstaro@gmail.com>

pkgbase=nvidia-390xx-settings-debian-based
pkgname=('nvidia-390xx-settings-debian-based' 'libxnvctrl-390xx-debian-based')
pkgver=390.157
pkgrel=1
pkgdesc='Tool for configuring the NVIDIA graphics driver, 390xx legacy branch'
url='https://github.com/NVIDIA/nvidia-settings'
arch=('x86_64')
license=('GPL2')
makedepends=(
    'inetutils'
    'jansson'
    'gtk3'
    'libxv'
    'libvdpau'
    "nvidia-390xx-utils-debian-based=${pkgver}"
    'libxext'
)
options=('staticlibs')
source=(nvidia-settings-${pkgver}.tar.gz::https://github.com/NVIDIA/nvidia-settings/archive/${pkgver}.tar.gz
        libxnvctrl_so.patch
        0001-nvidia-settings-Make-VDPAUDeviceFunctions-static-to-.patch
        remove-gtk2.patch)
sha512sums=('03b8cfa287612eaa1699845136283fe1ec4a43212fb0b9d3d0682ce6dd51702fbdfc53c29ea9ebe914034d2c20abb35af7667e0314948842152efd746773771a'
            'f69f5dc84fe624579a3c9ce877f4ae4e34c2184877576afbea07b8abdd7ff01e470517f2b77cd11a904518cbcb83fb388ca1d08888006f0ef2854723920c9cf8'
            '0fd6355a10dfecb3636764f40eb0d4a4625f69e48fb653060f40e2bde8bf51eb04ae08be8751163d94e022c6f595a9756cde9d8404a556a4a83e3b5b74052c53'
            '93f18535664b1ea9be9bc6735b0edc8695fef48a95ca30b725c7ce3168428fd94ed92003d44a889f7ae8497931114d883c76f10a0c85b7af3e1e207bc60709ee')

prepare() {
  cd nvidia-settings-${pkgver}
  patch -p1 < "${srcdir}/libxnvctrl_so.patch"
  patch -p1 < "${srcdir}/0001-nvidia-settings-Make-VDPAUDeviceFunctions-static-to-.patch"
  patch -Np1 -i "${srcdir}/remove-gtk2.patch"
}

build() {
  # Set env variables
  export PREFIX=/usr
  export NV_USE_BUNDLED_LIBJANSSON=0
  export GTK2_AVAILABLE=0
  
  cd nvidia-settings-${pkgver}
  make
  make -C src/libXNVCtrl
}

package_nvidia-390xx-settings-debian-based() {
  depends=('jansson' 'gtk3' 'libxv' 'libvdpau' "nvidia-390xx-utils-debian-based=${pkgver}" "libxnvctrl-390xx-debian-based=${pkgver}")
  conflicts=('nvidia-settings' 'nvidia-390xx-settings')
  provides=("nvidia-settings=${pkgver}")

  cd nvidia-settings-${pkgver}
  make DESTDIR="${pkgdir}" install

  install -D -m644 doc/nvidia-settings.desktop "${pkgdir}/usr/share/applications/nvidia-settings.desktop"
  install -D -m644 doc/nvidia-settings.png "${pkgdir}/usr/share/pixmaps/nvidia-settings.png"
  sed \
    -e 's:__UTILS_PATH__:/usr/bin:' \
    -e 's:__PIXMAP_PATH__:/usr/share/pixmaps:' \
    -e 's/__NVIDIA_SETTINGS_DESKTOP_CATEGORIES__/Settings;HardwareSettings;/' \
    -e 's/Icon=.*/Icon=nvidia-settings/' \
    -i "${pkgdir}/usr/share/applications/nvidia-settings.desktop"

}

package_libxnvctrl-390xx-debian-based() {
  depends=('libxext')
  pkgdesc='NVIDIA NV-CONTROL X extension, 390xx legacy branch'
  provides=("libxnvctrl=${pkgver}" 'libXNVCtrl.so')
  conflicts=('libxnvctrl' 'libxnvctrl-390xx')

  cd nvidia-settings-${pkgver}
  install -Dm 644 doc/{NV-CONTROL-API.txt,FRAMELOCK.txt} -t "${pkgdir}/usr/share/doc/libxnvctrl-390xx"
  install -Dm 644 samples/{Makefile,README,*.c,*.h,*.mk} -t "${pkgdir}/usr/share/doc/libxnvctrl-390xx/samples"

  cd src/libXNVCtrl
  install -Dm 644 *.h -t "${pkgdir}/usr/include/NVCtrl"
  install -Dm 644 libXNVCtrl.a -t "${pkgdir}/usr/lib"
  install -Dm 755 libXNVCtrl.so.0.0.0 -t "${pkgdir}/usr/lib"
  ln -s libXNVCtrl.so.0.0.0 "${pkgdir}/usr/lib/libXNVCtrl.so.0"
  ln -s libXNVCtrl.so.0 "${pkgdir}/usr/lib/libXNVCtrl.so"
}

# vim: ts=2 sw=2 et:
