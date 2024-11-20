
## Build for Android (on Linux)
1. Download r27c
```
$ wget https://dl.google.com/android/repository/android-ndk-r27c-linux.zip
$ unzip android-ndk-r27c-linux.zip
```
2. Open ```android-ndk-r27c/toolchains/llvm/prebuilt/linux-x86_64/manifest_12470979.xml``` and find string ```project path="toolchain/llvm-project"``` and check the revision.
3. Download and compile llvm. Make sure to fix DLLVM_VERSION_PATCH to your ndk's Clang version.
```
// Directories are an example. Change it to suit your environment.
$ git clone https://android.googlesource.com/toolchain/llvm-project
$ cd llvm-project
$ git checkout d8003a456d14a3deb8054cdaa529ffbf02d9b262
$ cmake -S llvm -B Release -DCMAKE_BUILD_TYPE=RELEASE -DLLVM_ENABLE_PROJECTS="clang;lld" -DLLVM_VERSION_PATCH=3 -DLLVM_PARALLEL_LINK_JOBS=1
$ cd Release
$ make -j16
```
4. Patch NDK's clang
```
$ cp /home/code/llvm-project/Release/bin/clang-18 /home/code/android-ndk-r27c/toolchains/llvm/prebuilt/linux-x86_64/bin 
```

### Compile Pass Plugin
```sh
$ git clone https://github.com/codetronik/CodeLabyrinth
$ cd CodeLabyrinth/src
$ cmake -B Release -DLLVM_DIR=/home/code/llvm-project/Release/lib/cmake -DCOMPILER=/home/code/llvm-project/Release/bin/clang
$ cd Release
$ make -j16
```
