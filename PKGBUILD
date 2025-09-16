pkgname=leptonica
pkgver=1.85.0
pkgrel=1
pkgdesc="Software that is broadly useful for image processing and image analysis applications"
arch=('x86_64')
url="http://www.leptonica.com"
license=('Leptonica')
depends=(
    'giflib'
    'libjpeg-turbo'
    'libpng'
    'libtiff'
    'libwebp'
    'openjpeg'
    'zlib'
)
source=(https://github.com/DanBloomberg/leptonica/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(3745ae3bf271a6801a2292eead83ac926e3a9bc1bf622e9cd4dd0f3786e17205)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
