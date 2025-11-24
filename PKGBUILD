pkgname=dolphin
pkgver=25.08.3
pkgrel=2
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
    'qt6-qtbase'
    'qt6-qtmultimedia'
    'solid'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(1abd632ebe3837df5616216f69c3ca9f6240165f9f84502422203275eaa8ee09)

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
