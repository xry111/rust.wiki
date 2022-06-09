Nothing changed significantly from 1.60.0.

# Known to work

* Bootstrap rustc on `loongarch64-unknown-linux-gnu`, from a 1.60.0 binary
* Build [librsvg](https://www.linuxfromscratch.org/blfs/view/systemd/general/librsvg.html) on `loongarch64-unknown-linux-gnu`
  - An additional section in `Cargo.toml` is needed.  This also shows an example to patch crate dependencies:
```toml
[patch.crates-io]
libc = { git = "https://github.com/xry111/rust-libc", rev = "ce988474d9b70570ed14863526347ce940026be7" }
cfg-expr = { git = "https://github.com/xry111/rust-cfg-expr", rev = "4d57d72c0e007d13803aabc3e956ffefdfd8e43b" }
```
* Build [Mozilla JS](file:///home/xry111/git-repos/blfs/render/general/js91.html) on `loongarch-unknown-linux-gnu`
  - Besides the well-known `config.{sub,guess}` update, a [small patch](https://gist.github.com/xry111/43241d48ac7292271cd8ade8ef0a5b91) is needed.
  - GJS and polkit work fine.
  - Several tests pass on x86_64, but fails here.  Not sure if they indicate a problem in rustc, or in JS itself.  Notably `regress-422348.js`:
```
FAILED!  Proper overflow error reporting : Expected value 'InternalError: allocation size overflow', Actual value 'out of memory'
```

# Known issues

* The C FFI calling ABI is a blind copy from RISC-V.  It may need a review or even a complete rewrite.
* `error[E0472]: inline assembly is unsupported on this target`
  - This makes it impossible to run the rustc testsuite completely.  The test bails out early complaining this even with `--no-fail-fast`.
* Building `nightly` channel requires modifying `rust-analyzer` submodule

# Status of external dependencies

|Dependency|External Status|Internal Status|
|-|-|-|
|[llvm](https://github.com/llvm/llvm-project)|WIP (not by me)|Submodule not updated, need [external LLVM](https://github.com/xry111/llvm-project/tree/xry111/loongarch-14)|
|[object](https://crates.io/crates/object)|[Upstreamed](https://github.com/gimli-rs/object/pull/430)|[Use upstream branch](https://github.com/xry111/rust/commit/7873f507ff529aa9a280818b6a40e05a6cc9205c)|
|[libc](https://crates.io/crates/libc)|[Code written](https://github.com/xry111/rust-libc/tree/xry111/loongarch-20220411), but blocked as Glibc is not upstreamed|[Use custom branch](https://github.com/xry111/rust/commit/60d9394a428b13c25994cecda3ae83a78e3f2685)|
|[psm](https://crates.io/crates/psm)|[Upstreamed](https://github.com/rust-lang/stacker/pull/68)|[Use custom branch](https://github.com/xry111/rust/commit/5216fbb94f027c222dc586f4a7ae63904a1be14e)
|libgccjit|To be verified|TODO|