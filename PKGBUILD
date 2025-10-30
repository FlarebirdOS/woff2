pkgname=woff2
pkgver=1.0.2
pkgrel=1
pkgdesc="Web Open Font Format 2 reference implementation"
arch=('x86_64')
url="https://github.com/google/woff2"
license=('MIT')
depends=(
    'brotli'
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'git'
    'ninja'
)
source=(git+ssh://git@github.com/google/woff2#tag=v${pkgver}
    0001-HACK-Install-binaries.patch)
sha256sums=(3959a7ab7ac43b99950a8521525988690a50ca060f095a52ad3975dcf9e2816f
    c90b322c1f2db4b36d2830b48bb68734e631212658bc1b9005155eadb8c92fe3)

prepare() {
    cd ${pkgname}

    # Fix build with GCC 15+
    git cherry-pick -n 08ece7871775c0d7bf4fdff64b961cdc256adf6c

    # Install binaries
    git apply -3 ${srcdir}/0001-HACK-Install-binaries.patch

}

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
