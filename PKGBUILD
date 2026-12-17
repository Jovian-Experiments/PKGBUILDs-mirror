# Maintainer David Edmundson (bluesystems@davidedmundson.co.uk)

pkgname=steamdeck-kde-presets
_srctag=3.9.7
pkgver=${_srctag#jupiter-}
pkgrel=1
arch=('any')
url=""
pkgdesc="Steamdeck KDE Presets"
license=('GPL2')
depends=(
  'kdialog'
  'qt6-tools'
)
optdepends=(
  'steamos-alias: for steamos-alias compatibility symlinks'
)
makedepends=('git' 'openssh')
source=("git+ssh://git@gitlab.steamos.cloud/jupiter/steamdeck-kde-presets.git#tag=$_srctag")
sha512sums=('8d1190bbcd51e3017aaf420984ed046b49ae2bae684891928068311ef0f8d93acd981bd259e71932b6be89d763d7ca95dca0bf2cd8f0fb3d723aa7b2aa7362db')

package() {
  local aliased=
  rm "$srcdir"/steamdeck-kde-presets/README.md
  cp -R "$srcdir"/steamdeck-kde-presets/* "$pkgdir"
  install -d -m0755 "$pkgdir/usr/lib/systemd/system/multi-user.target.wants/"
  ln -s ../steamos-set-plasma-theme.service "$pkgdir/usr/lib/systemd/system/multi-user.target.wants/"
}
