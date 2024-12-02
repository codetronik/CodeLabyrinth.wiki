Check out the swift version that your Xcode uses [here](https://en.wikipedia.org/wiki/Xcode)<P>
Then, clone the same version. For example, Xcode 16.1 uses swift-6.0.2

1. Download and install Toolchain package 6.0.2 from ```https://www.swift.org/install/macos/```

2. Download the 6.0.2 source code
```
brew install cmake ninja sccache
git clone https://github.com/swiftlang/swift.git swift
swift/utils/update-checkout --tag swift-6.0.2-RELEASE --clone --skip-repository icu
```


