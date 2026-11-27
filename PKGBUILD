# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-libstorage-platform
pkgver=0.0.1
pkgrel=2
pkgdesc='ChromiumOS storage platform library (libstorage_platform)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/libstorage/platform'
license=('BSD-3-Clause')
depends=('cros-libchrome' 'cros-libbrillo' 'cros-libcrossystem' 'cros-rootdev' 'cros-system-api' 'abseil-cpp' 'openssl' 'keyutils' 'ecryptfs-utils' 'gcc-libs' 'glibc')
makedepends=('clang' 'cros-common-mk' 'git' 'gn' 'lld' 'llvm' 'compiler-rt' 'ninja' 'pkgconf' 'python')
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  local base=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/tree/src/platform2/libstorage" ]] && _local_src_dir="${base}/tree/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/src/platform2/libstorage" ]] && _local_src_dir="${base}/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/platform2/libstorage" ]] && _local_src_dir="${base}/platform2"
  return 0
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    '0001-drop-libcrossystem-test-dep.patch'
    '0002-portable-hex-and-secure-erase.patch'
  )
  sha256sums=(
    '92e1fb430d5814e4d6140a14a297b37fed812aa99351a1f83082dc061658676c'
    'c308b52155711ca39821e8a16662464f153163c79b499cd6f013e65e0be8a2be'
  )
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
    '0001-drop-libcrossystem-test-dep.patch'
    '0002-portable-hex-and-secure-erase.patch'
  )
  sha256sums=(
    'SKIP'
    '92e1fb430d5814e4d6140a14a297b37fed812aa99351a1f83082dc061658676c'
    'c308b52155711ca39821e8a16662464f153163c79b499cd6f013e65e0be8a2be'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || src_dir="${_local_src_dir}"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}/libstorage" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -

  patch -Np1 -d "${srcdir}/work" -i "${srcdir}/0001-drop-libcrossystem-test-dep.patch"
  patch -Np1 -d "${srcdir}/work" -i "${srcdir}/0002-portable-hex-and-secure-erase.patch"
}

build() {
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg libstorage \
    --src "${srcdir}/work" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --use-flags "" \
    --action configure
  ninja -C "${srcdir}/out/out/Default" \
    libstorage/platform:libstorage_platform \
    libstorage/platform:libstorage_platform_pc
}

package() {
  # Deterministic, explicit installation only: NO `if` blocks, NO `|| true`.
  install -Dm755 "${srcdir}/out/out/Default/lib/libstorage_platform.so" \
    "${pkgdir}/usr/lib/libstorage_platform.so"
  install -Dm644 "${srcdir}/out/out/Default/obj/libstorage/platform/libstorage_platform.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libstorage_platform.pc"
  install -Dm644 "${srcdir}/work/platform/dircrypto_util.h" \
    "${pkgdir}/usr/include/libstorage/platform/dircrypto_util.h"
  install -Dm644 "${srcdir}/work/platform/fake_platform.h" \
    "${pkgdir}/usr/include/libstorage/platform/fake_platform.h"
  install -Dm644 "${srcdir}/work/platform/mock_platform.h" \
    "${pkgdir}/usr/include/libstorage/platform/mock_platform.h"
  install -Dm644 "${srcdir}/work/platform/platform.h" \
    "${pkgdir}/usr/include/libstorage/platform/platform.h"
  install -Dm644 "${srcdir}/work/platform/keyring/fake_keyring.h" \
    "${pkgdir}/usr/include/libstorage/platform/keyring/fake_keyring.h"
  install -Dm644 "${srcdir}/work/platform/keyring/keyring.h" \
    "${pkgdir}/usr/include/libstorage/platform/keyring/keyring.h"
  install -Dm644 "${srcdir}/work/platform/keyring/real_keyring.h" \
    "${pkgdir}/usr/include/libstorage/platform/keyring/real_keyring.h"
  install -Dm644 "${srcdir}/work/platform/keyring/utils.h" \
    "${pkgdir}/usr/include/libstorage/platform/keyring/utils.h"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
