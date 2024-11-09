If you are currently using Visual Studio 2022 Version 17.11.5, your ndk version is r23c.<br>
You can upgrade this to the latest LTS version (r27c)

Download [r27c](https://dl.google.com/android/repository/android-ndk-r27c-windows.zip)

## Apply to r27c
1. cd ```C:/Program Files (x86)/Android/AndroidNDK```
2. rename the directory on ```android-ndk-r23c``` to ```android-ndk-r23c_org```
3. download & extract ```android-ndk-r27c-windows.zip``` and rename the directory ```android-ndk-r27c``` to ```android-ndk-r23c```
4. edit ```C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Microsoft\VC\v170\Application Type\Android\3.0\Android.Common.props```
5. search ```isystem``` and delete the code below.
```
<ISystem Condition="'$(NDKVersion)' != '' and '$(NDKVersion)' &gt;= '16.0' and '$(NDKVersion)' &lt; '19.0'">$(VS_NdkRoot)\sysroot\usr\include\$(AndroidHeaderTriple)</ISystem>
<ISystem Condition="'$(NDKVersion)' != '' and '$(NDKVersion)' &gt;= '19.0'">$(Sysroot)\usr\include\$(AndroidHeaderTriple);$(LLVMToolchainPrebuiltRoot)\lib64\clang\$(LLVMVersion)\include;$(VS_NDKRoot)\sources\android\support\include;$(LLVMToolchainPrebuiltRoot)\sysroot\usr\include</ISystem>
```
6. edit ```C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Microsoft\VC\v170\Application Type\Android\3.0\Platforms\ARM\PlatformToolsets\Clang_5_0\toolset.props``` and ```C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Microsoft\VC\v170\Application Type\Android\3.0\Platforms\ARM64\PlatformToolsets\Clang_5_0\toolset.props```
7. search ```lib64``` and change as below
```
<IncludePath Condition="'$(IncludePath)' == ''">$(LLVMToolchainPrebuiltRoot)\lib\clang\18\include;</IncludePath>
<ExcludePath Condition="'$(ExcludePath)' == ''">$(LLVMToolchainPrebuiltRoot)\lib\clang\18\include;
```


