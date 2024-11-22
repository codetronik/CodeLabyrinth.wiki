Check out the swift version that your Xcode uses [here](https://en.wikipedia.org/wiki/Xcode)<P>
Then, clone the same version. For example, Xcode 16.1 uses swift-6.0.2
> The rosetta should not be turned on when running the terminal.

```
brew install cmake ninja sccache
git clone https://github.com/swiftlang/swift.git swift
swift/utils/update-checkout --tag swift-6.0.2-RELEASE --clone
```
edit swift/utils/build-presets.ini
```
[preset: buildbot_osx_package]
mixin-preset=
    mixin_osx_package_base
    mixin_osx_package_test <---------------------- delete this line
    mixin_lightweight_assertions,no-stdlib-asserts
```
```
#===------------------------------------------------------------------------===#
# OS X Package Builders
#===------------------------------------------------------------------------===#
[preset: mixin_osx_package_base]
mixin-preset=mixin_buildbot_install_components_with_clang
ios
#tvos
#watchos
#xros

lldb
llbuild
swiftpm
swift-driver
# Failing to build in CI: rdar://78408440
# swift-inspect
swiftsyntax
#swift-testing
#swift-testing-macros
swiftformat
playgroundsupport
indexstore-db
sourcekit-lsp
swiftdocc

# Build with debug info, this allows us to symbolicate crashes from
# production builds.
release-debuginfo
compiler-vendor=apple

# Cross compile for Apple Silicon
#infer-cross-compile-hosts-on-darwin

lldb-use-system-debugserver
lldb-build-type=Release
build-ninja
build-swift-stdlib-unittest-extra

# Don't build the benchmarks
skip-build-benchmarks

# When building for an Xcode toolchain, don't copy the Swift Resource/ directory
# into the LLDB.framework. LLDB.framework will be installed alongside a Swift
# compiler, so LLDB should use its resource directory directly.
# Also, to reduce the size of the final toolchain, limit debug info to be
# line-tables only.
extra-cmake-options=
   -DLLDB_FRAMEWORK_COPY_SWIFT_RESOURCES=0
   -DCMAKE_C_FLAGS="-gline-tables-only"
   -DCMAKE_CXX_FLAGS="-gline-tables-only"

extra-dsymutil-args="--verify-dwarf=none"

install-llvm
install-static-linux-config
install-swift
install-lldb
install-llbuild
install-swiftpm
install-swift-driver
install-swiftsyntax
install-swift-testing
install-swift-testing-macros
install-playgroundsupport
install-sourcekit-lsp
install-swiftformat
install-swiftdocc

install-destdir=%(install_destdir)s

darwin-install-extract-symbols

# Path where debug symbols will be installed.
install-symroot=%(install_symroot)s

# Path where the compiler, the runtime and the standard libraries will be
# installed.
install-prefix=%(install_toolchain_dir)s/usr

# Executes the lit tests for the installable package that is created
# Assumes the swift-integration-tests repo is checked out

#test-installable-package

# Make sure that we can build the benchmarks with swiftpm against the toolchain
#toolchain-benchmarks

# If someone uses this for incremental builds, force reconfiguration.
#reconfigure

# Path to the .tar.gz package we would create.
installable-package=%(installable_package)s

# Path to the .tar.gz symbols package
symbols-package=%(symbols_package)s

# Info.plist
darwin-toolchain-bundle-identifier=%(darwin_toolchain_bundle_identifier)s
darwin-toolchain-display-name=%(darwin_toolchain_display_name)s
darwin-toolchain-display-name-short=%(darwin_toolchain_display_name_short)s
darwin-toolchain-name=%(darwin_toolchain_xctoolchain_name)s
darwin-toolchain-version=%(darwin_toolchain_version)s
darwin-toolchain-alias=%(darwin_toolchain_alias)s
darwin-toolchain-require-use-os-runtime=0
```

build toolchain
```
swift/utils/build-toolchain MyToolchain
```
If the build is successful, copy Toolchain.

```
sudo cp -r /[YOURS]/swift/swift-nightly-symroot/macosx-arm64/Library/Developer/Toolchains/swift-LOCAL-20xx-yy-zz-a.xctoolchain /Library/Developer/Toolchains/
sudo cp -r /[YOURS]/swift/swift-nightly-install/Library/Developer/Toolchains/swift-LOCAL-20xx-yy-zz-a.xctoolchain /Library/Developer/Toolchains/
```

This build method can only be built to the simulator target.

