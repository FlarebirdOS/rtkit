pkgname=rtkit
pkgver=0.13
pkgrel=1
pkgdesc="Realtime Policy and Watchdog Daemon"
url="https://github.com/heftig/rtkit"
arch=('x86_64')
license=(
    'GPL-3.0-or-later'
    'MIT'
)
depends=(
    'dbus'
    'polkit'
    'systemd'
)
makedepends=(
    'git'
    'meson'
    'vim'
)
install=${pkgname}.install
source=(git+ssh://git@github.com/heftig/rtkit#commit=b9169402fe5e82d20efb754509eb0b191f214599)
sha256sums=(e2c197b0a687a2affbb4922f129c261cd3e302ea736c29b2c0cb14c0365ecf02)

pkgver() {
    cd ${pkgname}

    git describe --tags | sed 's/^v//;s/[^-]*-g/r&/;s/-/+/g'
}

build() {
    cd ${pkgname}

    local meson_args=(
        -D installed_tests=false
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
