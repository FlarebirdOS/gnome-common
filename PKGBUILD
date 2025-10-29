pkgname=gnome-common
pkgver=3.18.0
pkgrel=1
pkgdesc="Common development macros for GNOME"
arch=('x86_64')
url="https://www.gnome.org"
license=('GPL-2.0-or-later')
depends=(
    'autoconf-archive'
    'bash'
    'gtk-doc'
    'intltool'
    'yelp-tools'
)
source=(https://download.gnome.org/sources/gnome-common/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(22569e370ae755e04527b76328befc4c73b62bfd4a572499fde116b8318af8cf)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --with-autoconf-archive
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
