# Maintainer: k8ie <k8ie@mcld.eu>
_pkgname=xpad
pkgname=xpad-noone-custom-git
pkgver=r0.0000000
pkgrel=1
pkgdesc='paroj/xpad DKMS driver with Xbox One controllers blocked (for xone) and extra battery reporting'
arch=('x86_64' 'aarch64')
url='https://github.com/k8ieone/xpad'
license=('GPL-2.0-or-later')
depends=('dkms')
makedepends=('git')
optdepends=('linux-headers: build the module for the stock kernel'
            'linux-lts-headers: build the module for the LTS kernel')
conflicts=('xpad-noone-git' 'xpad-dkms-git')
provides=('xpad-noone')
source=("${_pkgname}::git+${url}.git#branch=custom"
        'modprobe.conf')
sha256sums=('SKIP'
            'bdc54ef5b9728751f89f08039c69141f7515b9df723cbda1df0239c5109d249b')

pkgver() {
	cd "${srcdir}/${_pkgname}"
	printf 'r%d.%s' "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

package() {
	local _dest="${pkgdir}/usr/src/${pkgname}-${pkgver}"

	install -d -m 755 "${_dest}"
	install -m 644 -t "${_dest}" \
		"${srcdir}/${_pkgname}/xpad.c" \
		"${srcdir}/${_pkgname}/Kbuild" \
		"${srcdir}/${_pkgname}/Makefile" \
		"${srcdir}/${_pkgname}/dkms.conf"

	# DKMS expects /usr/src/<PACKAGE_NAME>-<PACKAGE_VERSION>
	sed -i \
		-e "s/^PACKAGE_NAME=.*/PACKAGE_NAME=\"${pkgname}\"/" \
		-e "s/^PACKAGE_VERSION=.*/PACKAGE_VERSION=\"${pkgver}\"/" \
		"${_dest}/dkms.conf"

	install -D -m 644 "${srcdir}/modprobe.conf" \
		"${pkgdir}/usr/lib/modprobe.d/${pkgname}.conf"
}
