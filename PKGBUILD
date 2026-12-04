pkgname=steamos-devkit-service
pkgdesc="SteamOS Devkit Service"
pkgver=0.20250916.0
pkgrel=2
arch=('any')
url="https://gitlab.steamos.cloud/devkit/steamos-devkit-service"
license=('LGPL-2.1+')
source=(
    git+https://gitlab.steamos.cloud/devkit/steamos-devkit-service.git#tag=v"$pkgver"
    steamos-devkit-service.service
    10-steamos-devkit-service.rules
)
sha512sums=('88f7748183e017aa16ef97d0dca8e174e18ef86b4f0dc7d0ed972dd73090c29389227e9d956f5a9b57e622d8622fa995fd7adcfe97574a5ddd87db8a3d0a5dc0'
            'b028654e3a1e4a59d6ff62bf3d82bca7a6c3009507bb7b60d2abad7a37d442f0988d832b1d64bacfebc1363581bf2c78c806f9fae3f7a5c90dae9fa9d7c797e4'
            '80cb89d8a2db3ce03886d10bc1e55d5c0a63d8ed05aedb4bb1d17132b99c8418b568a7c786eaae515c8c13e05d4eba3fe7ce8a582b899cc50959dd5b8cd146de')
makedepends=('git' 'dbus-python' 'systemd')

package() {
    depends=('dbus-python' 'systemd')
    pkgdesc="SteamOS Devkit Service"

    cd "${pkgname}"

    mkdir -p "${pkgdir}"/usr/lib/systemd/system
    cp "${srcdir}"/steamos-devkit-service.service "${pkgdir}"/usr/lib/systemd/system/

    mkdir -p "${pkgdir}"/etc/polkit-1/rules.d
    cp "${srcdir}"/10-steamos-devkit-service.rules "${pkgdir}"/etc/polkit-1/rules.d/

    mkdir -p "${pkgdir}"/usr/share/steamos-devkit
    cp -r "${srcdir}"/${pkgname}/hooks "${pkgdir}"/usr/share/steamos-devkit
    cp "${srcdir}"/${pkgname}/src/steamos-devkit-service.py "${pkgdir}"/usr/share/steamos-devkit
}
