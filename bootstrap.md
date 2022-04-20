# How to bootstrap Rustc for LoongArch (or, a new target)

## Prepare cross toolchain and sysroot

Read https://github.com/sunhaiyong1978/CLFS-for-LoongArch/blob/main/CLFS_For_LoongArch64-20220108.md as a reference.

You need to build the following packages and install them into the sysroot because `cargo` needs them:

* zlib
* curl
* openssl
* libssh2

## Build LLVM for the target

* Get LLVM code supporting your target.  For LoongArch, it's available at https://github.com/xry111/llvm-project/tree/xry111/loongarch-14.
* Build LLVM:

```
mkdir /path/to/build/llvm
cd /path/to/build/llvm
CC=gcc CXX=g++ \
cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/llvm \
      -DCMAKE_BUILD_TYPE=Release \
      -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=LoongArch \
      -DLLVM_TARGETS_TO_BUILD=host \
      -DLLVM_INCLUDE_BENCHMARKS=OFF \
      -G Ninja /path/to/git-repo-of/llvm-project/llvm
ninja
ninja install
```

## Cross-compile Rustc for the new target

Create `config.toml`:

```toml
[llvm]
link-shared = false

[build]
# omit docs to save time and space (default is to build them)
docs = false

# install cargo as well as rust
extended = true

# use them to save time if you've installed cargo and rustc
# note that rust-1.x.y can be built by rust-1.x.z or 1.(x-1).z, more old versions may not work
# cargo = "/opt/rustc/bin/cargo"
# rustc = "/opt/rustc/bin/rustc"

# it should contain your host and target, only specifying target won't work
target = [ "x86_64-unknown-linux-gnu", "loongarch64-unknown-linux-gnu" ]

[install]
prefix = "/path/to/install/rustc"
docdir = "share/doc/rustc-1.60.0"
sysconfdir = "etc"

[rust]
channel = "stable"
rpath = true
codegen-tests = false

[target.x86_64-unknown-linux-gnu]
llvm-config = "/path/to/install/llvm/bin/llvm-config"

[target.loongarch64-unknown-linux-gnu]
cc = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-gcc"
cxx = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-g++"
linker = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-gcc"
ar = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-ar"
ranlib = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-ranlib"
```

Then run `python3 x.py build; python3 x.py install`

## Cross-compile LLVM for running on the new target

```
mkdir /path/to/build/llvm-on-target
cd /path/to/build/llvm-on-target
cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/llvm-on-target \
      -DCMAKE_BUILD_TYPE=Release \
      -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=LoongArch \
      -DLLVM_TARGETS_TO_BUILD= \
      -DLLVM_INCLUDE_BENCHMARKS=OFF \
      -DLLVM_TABLEGEN=/path/to/install/llvm/bin/llvm-tblgen \
      -DLLVM_DEFAULT_TARGET_TRIPLE=loongarch64-unknown-linux-gnu \
      -DLLVM_TARGET_ARCH=LoongArch \
      -DCMAKE_C_COMPILER=/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-gcc \
      -DCMAKE_CXX_COMPILER=/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-g++ \
      -G Ninja /path/to/git-repo-of/llvm-project/llvm
ninja
ninja install
```

## Prepare `llvm-config` for cross-compiled LLVM

```
mkdir /path/to/build/llvm-on-target-config
cd /path/to/build/llvm-on-target-config
CC=gcc CXX=g++ \
cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/llvm-on-target \
      -DCMAKE_BUILD_TYPE=Release \
      -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=LoongArch \
      -DLLVM_TARGETS_TO_BUILD= \
      -DLLVM_INCLUDE_BENCHMARKS=OFF \
      -DLLVM_TABLEGEN=/path/to/install/llvm/bin/llvm-tblgen \
      -DLLVM_DEFAULT_TARGET_TRIPLE=loongarch64-unknown-linux-gnu \
      -DLLVM_TARGET_ARCH=LoongArch \
      -G Ninja /path/to/git-repo-of/llvm-project/llvm
ninja llvm-config
install bin/llvm-config /path/to/install/llvm-on-target/cross-llvm-config
```

## Cross-compile Rustc for running on the new target

Create `config.toml`:

```toml
[llvm]
link-shared = false

[build]
# omit docs to save time and space (default is to build them)
docs = false

# install cargo as well as rust
extended = true

cargo = "/path/to/install/rustc/bin/cargo"
rustc = "/path/to/install/rustc/bin/rustc"

host = ["loongarch64-unknown-linux-gnu"]

[install]
prefix = "/path/to/install/rustc-on-target"
docdir = "share/doc/rustc-1.60.0"
sysconfdir = "etc"

[rust]
channel = "stable"
rpath = true
codegen-tests = false

[target.x86_64-unknown-linux-gnu]
llvm-config = "/path/to/install/llvm/bin/llvm-config"

[target.loongarch64-unknown-linux-gnu]
llvm-config = "/path/to/install/llvm-on-target/bin/cross-llvm-config"
cc = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-gcc"
cxx = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-g++"
linker = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-gcc"
ar = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-ar"
ranlib = "/path/to/cross/toolchain/loongarch64-unknown-linux-gnu-ranlib"
```

Then run
```
export TARGET_PKG_CONFIG_SYSROOT_DIR=/path/to/sysroot
python3 x.py build
python3 x.py install
```

Now you can pack `/path/to/install/rustc-on-target` directory and copy it over to the target machine.
You can then use

```toml
cargo = "/path/to/install/rustc-on-target/bin/cargo"
rustc = "/path/to/install/rustc-on-target/bin/rustc"
```

in `config.toml` to build rustc on the target machine.