Download the same version as clang of your Xcode. Check your version [here](https://en.wikipedia.org/wiki/Xcode)<P>
Xcode 15.0.1 uses clang-1500.0.40.1 and is included in swift-5.9 branch.
> The rosetta should not be turned on when running the terminal.

```
brew install cmake ninja sccache
git clone https://github.com/apple/swift.git swift
sed -i '' '/infer-cross-compile-hosts-on-darwin/d' swift/utils/build-presets.ini
swift/utils/update-checkout --tag swift-5.9-RELEASE --clone
rm -rf swift-certificates
git clone -b 0.4.1 --depth 1 --single-branch https://github.com/apple/swift-certificates.git
swift/utils/build-toolchain MyToolchain
```
If the build is successful, copy Toolchain.
```
sudo cp -r /[YOURS]/swift/swift-nightly-symroot/macosx-arm64/Library/Developer/Toolchains/swift-LOCAL-2023-xx-yy-a.xctoolchain /Library/Developer/Toolchains/
sudo cp -r /[YOURS]/swift/swift-nightly-install/Library/Developer/Toolchains/swift-LOCAL-2023-xx-yy-a.xctoolchain /Library/Developer/Toolchains/
sudo cp `xcode-select -p`/Toolchains/XcodeDefault.xctoolchain/usr/lib/clang/*/lib/darwin/libclang_rt.*.a /Library/Developer/Toolchains/swift-LOCAL-2023-xx-yy-a.xctoolchain/usr/lib/clang/13.0.0/lib/darwin
```

This build method can only be built to the simulator target.

