Download the same version as clang of your Xcode. Check your version [here](https://en.wikipedia.org/wiki/Xcode)<P>
Xcode 15.0.1 uses clang-1500.0.40.1 and is included in swift-5.9 branch.
> The rosetta should not be turned on when running the terminal.

```
brew install cmake ninja sccache
git clone https://github.com/apple/swift.git swift
````
Open the file swift/utils/build-presets.ini and delete the string below.<p>
```infer-cross-compile-hosts-on-darwin```<p>
Then, do the command below.

```
swift/utils/update-checkout --tag swift-5.9-RELEASE --clone
rm -rf swift-certificates
git clone -b 0.4.1 --depth 1 --single-branch https://github.com/apple/swift-certificates.git
swift/utils/build-toolchain MyToolchain
```

