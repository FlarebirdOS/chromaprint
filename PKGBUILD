pkgname=chromaprint
pkgver=1.6.0
pkgrel=1
pkgdesc="Library for extracting fingerprints from any audio source"
arch=('x86_64')
url="https://acoustid.org/chromaprint"
license=('LGPL-2.1-or-later' 'MIT')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'ffmpeg'
    'git'
    'googletest'
)
source=(git+ssh://git@github.com/acoustid/chromaprint#tag=v${pkgver}
    chromaprint-use-system-gtest.patch)
sha256sums=(266cc86eca9c7ff020d7f7baf6dcb6da302ee8a28052be59ae7159afb3519b76
    771d130cd8dc4a385340b2941c0dfb91ed7fa2b42270722f9d7d32b76bd5c552)

prepare() {
    cd ${pkgname}

    patch -p1 < ${srcdir}/chromaprint-use-system-gtest.patch
}

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_TESTS=ON
        -D BUILD_TOOLS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
