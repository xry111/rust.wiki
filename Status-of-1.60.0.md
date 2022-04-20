# Known to work

* Build a `x86_64-unknown-linux-gnu` hosted rustc targeting `loongarch64-unknown-linux-gnu`
* Bootstrap rustc on `loongarch64-unknown-linux-gnu`
* Build a [small toy project](https://github.com/xdu-icpc/cftool) on `loongarch64-unknown-linux-gnu`

# Known issues

* The ABI handling zero-length arrays in `#[repr(C)]` structs is not compatible with GCC.
  - https://github.com/loongson/LoongArch-Documentation/issues/48
  - https://gcc.gnu.org/pipermail/gcc-patches/2022-April/593397.html
* Inline asm does not work
  - This makes running the rustc testsuite impossible.

# Status of external dependencies