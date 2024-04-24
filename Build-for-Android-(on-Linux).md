
## Build for Android (on Linux)
1. Download r26-rc1
```
$ wget https://dl.google.com/android/repository/android-ndk-r26-rc1-linux.zip
$ unzip android-ndk-r26-rc1-linux.zip
```
2. Open ```android-ndk-r26-beta2/toolchains/llvm/prebuilt/linux-x86_64/manifest_8481493.xml``` and find string ```project path="toolchain/llvm-project"``` and check the revision.
3. Download and compile llvm. Make sure to fix DLLVM_VERSION_PATCH to your ndk's Clang version.
```
// Directories are an example. Change it to suit your environment.
$ git clone https://android.googlesource.com/toolchain/llvm-project
$ cd llvm-project
$ git checkout d9f89f4d16663d5012e5c09495f3b30ece3d2362
$ cmake -S llvm -B Release -DCMAKE_BUILD_TYPE=RELEASE -DLLVM_ENABLE_PROJECTS="clang;lld" -DLLVM_VERSION_PATCH=2 
$ cd Release
$ make -j16
```
4. Patch NDK's clang
```
$ cp /home/code/llvm-project/Release/bin/clang-17 /home/code/android-ndk-r26-beta2/toolchains/llvm/prebuilt/linux-x86_64/bin 
```

### Compile Pass Plugin
```sh
$ git clone https://github.com/codetronik/CodeLabyrinth
$ cd CodeLabyrinth/src
$ cmake -B Release -DLLVM_DIR=/home/code/llvm-project/Release/lib/cmake -DCOMPILER=/home/code/llvm-project/Release/bin/clang
$ cd Release
$ make -j16
```
