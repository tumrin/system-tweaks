pkgname=('tumrin-sysctl' 'tumrin-systemd' 'tumrin-udev' 'tumrin-zram')
pkgver=20260404
pkgrel=8
arch=('any')
license=('GPL-3.0-or-later')
pkgdesc='tumrin system tweaks'
depends=('zram-generator' 'systemd')

package_tumrin-sysctl() {
  install -d "$pkgdir/usr/lib/sysctl.d"
  cp -rf "$srcdir"/sysctl/* "$pkgdir/usr/lib/sysctl.d/"
}

package_tumrin-systemd() {
  install -d "$pkgdir/usr/lib/systemd/system.conf.d"
  cp -rf "$srcdir"/systemd/* "$pkgdir/usr/lib/systemd/system.conf.d/"
}

package_tumrin-udev() {
  install -d "$pkgdir/usr/lib/udev/rules.d"
  cp -rf "$srcdir"/udev/* "$pkgdir/usr/lib/udev/rules.d/"
}

package_tumrin-zram() {
  install -d "$pkgdir/usr/lib/systemd"
  cp -rf "$srcdir"/zram/* "$pkgdir/usr/lib/systemd/"
}
