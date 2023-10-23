```
git clone -b swift-5.9-RELEASE --depth 1 --single-branch https://github.com/apple/swift
git clone -b swift-5.9-RELEASE --depth 1 --single-branch https://github.com/apple/swift-syntax
git clone -b swift-5.9-RELEASE --depth 1 --single-branch https://github.com/apple/swift-llbuild
git clone -b swift-5.9-RELEASE --depth 1 --single-branch https://github.com/apple/swift-driver
git clone -b swift-5.9-RELEASE --depth 1 --single-branch https://github.com/apple/swift-tools-support-core
git clone -b swift-5.9-RELEASE --depth 1 --single-branch https://github.com/apple/llvm-project
git clone --depth 1 --single-branch https://github.com/apple/swift-system
git clone --depth 1 --single-branch https://github.com/apple/swift-argument-parser
git clone --depth 1 --single-branch https://github.com/ninja-build/ninja
git clone --depth 1 --single-branch https://github.com/jpsim/Yams
git clone -b swift-5.9-RELEASE --depth 1 --single-branch https://github.com/apple/swift-cmark
mv swift-cmark cmark
./swift/utils/build-toolchain my-llvm
```