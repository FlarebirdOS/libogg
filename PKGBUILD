pkgname=libogg
pkgver=1.3.6
pkgrel=1
pkgdesc="Ogg bitstream and framing library"
arch=('x86_64')
url="https://www.xiph.org/ogg"
license=('BSD-3-Clause')
depends=('glibc')
source=(https://github.com/xiph/ogg/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(5c8253428e181840cd20d41f3ca16557a9cc04bad4a3d04cce84808677fa1061)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
