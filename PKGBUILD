pkgname=libxslt
pkgver=1.1.43
pkgrel=1
pkgdesc="XML stylesheet transformation library"
arch=('x86_64')
url="https://gitlab.gnome.org/GNOME/libxslt/-/wikis/home"
license=('custom:MIT')
depends=(
    'bash'
    'glibc'
    'libgcrypt'
    'libxml2'
    'xz'
)
makedepends=('python')
source=(https://download.gnome.org/sources/libxslt/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(5a3d6b383ca5afc235b171118e90f5ff6aa27e9fea3303065231a6d403f0183a)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        --with-python=/usr/bin/python3
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
