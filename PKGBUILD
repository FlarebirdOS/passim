pkgname=passim
pkgver=0.1.10
pkgrel=1
pkgdesc="A local caching server"
arch=('x86_64')
url="https://github.com/hughsie/passim"
license=('LGPL-2.1-or-later')
depends=(
    'avahi'
    'glib2'
    'gnutls'
    'hicolor-icon-theme'
    'libsoup'
)
makedepends=(
    'cmake'
    'git'
    'gobject-introspection'
    'meson'
    'systemd'
)
backup=(etc/passim.conf)
source=(git+ssh://git@github.com/hughsie/passim.git#tag=${pkgver})
sha256sums=(08d22418ace982fdd43f78de122a8d280cd88f222baff63224c31da00ec87a28)

build() {
    cd ${pkgname}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}

    rm ${pkgdir}/var/lib/passim/data/*
}
