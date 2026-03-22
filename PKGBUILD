pkgname=python-lexicon
pkgver=3.0.0
pkgrel=1
pkgdesc="Powerful dict subclass(es) with aliasing & attribute access"
arch=('x86_64')
url="https://github.com/bitprophet/lexicon"
license=('BSD-2-Clause')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/bitprophet/lexicon/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(d815dd65da6f7d2cee75aa06ae011c16d5aee43ee2e21ca5baa87391b1cb3f22)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
