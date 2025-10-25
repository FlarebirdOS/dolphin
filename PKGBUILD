pkgname=dolphin
pkgver=25.08.2
pkgrel=1
pkgdesc="KDE File Manager"
arch=('x86_64')
url="https://apps.kde.org/dolphin"
license=('LGPL-2.0-or-later')
groups=('kde-applications' 'kde-system')
depends=(
    'baloo'
    'baloo-widgets'
    'gcc-libs'
    'glibc'
    'kbookmarks'
    'kcmutils'
    'kcodecs'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kfilemetadata'
    'kguiaddons'
    'ki18n'
    'kiconthemes'
    'kio'
    'kio-extras'
    'kjobwidgets'
    'knewstuff'
    'knotifications'
    'kparts'
    'kservice'
    'ktextwidgets'
    'kuserfeedback'
    'kwidgetsaddons'
    'kwindowsystem'
    'kxmlgui'
    'packagekit-qt'
    'phonon'
    'qt6-qtbase'
    'solid'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(06f4f1698f6407fd34b8c9b2103d91a21ccab6467485bb5fa23e23736ea66791)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
