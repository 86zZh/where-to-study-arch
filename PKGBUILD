# Maintainer: 86zZh <261240537+86zZh@users.noreply.github.com>

pkgname=where-to-study-git
pkgver=0.4.3.r0.g33ee9687
pkgrel=1
pkgdesc='BUPT empty classroom planner and timetable app'
arch=('x86_64' 'aarch64')
url='https://github.com/Nemoyuzx/where_to_study'
license=('GPL-3.0-only')
depends=('gtk3' 'webkit2gtk-4.1' 'libsoup3' 'librsvg' 'libayatana-appindicator' 'dbus')
makedepends=('cargo' 'git' 'nodejs' 'npm' 'pkgconf')
provides=('where-to-study')
conflicts=('where-to-study')
# Arch's default LTO injects -flto into CFLAGS; ring's C objects then fail to
# link with the Rust driver (undefined ring_core_* symbols). Upstream's release
# profile does not enable LTO either.
options=('!lto')
source=("$pkgname::git+$url.git#branch=main"
        'where-to-study.desktop')
sha256sums=('SKIP'
            '83ac58f1a67b7d13401da87ea1454f39930536178d0d66627fd241b451fb4786')

pkgver() {
  cd "$srcdir/$pkgname"
  git describe --long --tags --dirty --always |
    sed 's/^v//; s/\([^-]*-g\)/r\1/; s/-/./g'
}

build() {
  cd "$srcdir/$pkgname"

  export npm_config_cache="$srcdir/npm-cache"
  npm ci --no-audit --no-fund
  TAURI_ENV_PLATFORM=linux npm run build

  cd src-tauri
  cargo build --release --locked --features custom-protocol
}

package() {
  cd "$srcdir/$pkgname"

  install -Dm755 src-tauri/target/release/where_to_study \
    "$pkgdir/usr/bin/where-to-study"

  install -Dm644 "$srcdir/where-to-study.desktop" \
    "$pkgdir/usr/share/applications/where-to-study.desktop"

  install -Dm644 src-tauri/icons/32x32.png \
    "$pkgdir/usr/share/icons/hicolor/32x32/apps/where-to-study.png"
  install -Dm644 src-tauri/icons/128x128.png \
    "$pkgdir/usr/share/icons/hicolor/128x128/apps/where-to-study.png"
  install -Dm644 src-tauri/icons/128x128@2x.png \
    "$pkgdir/usr/share/icons/hicolor/256x256/apps/where-to-study.png"
  install -Dm644 src-tauri/icons/icon.png \
    "$pkgdir/usr/share/icons/hicolor/512x512/apps/where-to-study.png"

  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 THIRD_PARTY_LICENSES.html \
    "$pkgdir/usr/share/licenses/$pkgname/THIRD_PARTY_LICENSES.html"
  install -Dm644 THIRD_PARTY_NOTICES.md \
    "$pkgdir/usr/share/licenses/$pkgname/THIRD_PARTY_NOTICES.md"
}
