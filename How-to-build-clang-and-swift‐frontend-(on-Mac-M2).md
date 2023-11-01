Download the same version as clang of your Xcode. Check your version [here](https://en.wikipedia.org/wiki/Xcode)

Xcode 15.0.1 uses clang-1500.0.40.1 and is included in swift-5.9 branch.
```
env /usr/bin/arch -arm64 /bin/zsh --login
brew install cmake ninja
arch -arm64 brew install sccache
git clone https://github.com/apple/swift.git swift
cd swift
utils/update-checkout --clone
utils/update-checkout --tag swift-5.9-RELEASE
utils/build-toolchain MyToolchain
```