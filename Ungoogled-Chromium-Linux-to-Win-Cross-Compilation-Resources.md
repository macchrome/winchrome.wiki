Welcome to the winchrome wiki!

**Chromium MS Windows Resource Compiler**  (rc.exe clone)

 -   https://github.com/nico/hack/tree/main/res


 -  cd /home/chromium/res

 -  export PATH=/volumes/disk2/chromium/depot_tools/bootstrap-2@3.8.10.chromium.23_bin/python3/bin:$PATH
 -  export PATH=/volumes/disk2/chromium/depot_tools/bootstrap-2@3.8.10.chromium.23_bin/python/bin:/volumes/disk2/chromium-111.0.5563.54/buildtools/linux64:$PATH

 -  export PATH=/volumes/disk2/chromium-111.0.5563.54/third_party/llvm-build/Release+Asserts/bin:$PATH


 -  clang++ -std=c++14 rc.cc -Wall -Wno-c++11-narrowing -O2 -fno-rtti -fno-exceptions -DNDEBUG -o rc-linux64 -fuse-ld=lld -target x86_64-unknown-linux-gnu [--sysroot=/volumes/disk2/chromium/src/build/linux/debian_bullseye_amd64-sysroot]

 -  cp rc-linux64 rc

 -  strip rc

 -  cp rc /volumes/disk2/chromium-111.0.5563.54/build/toolchain/win/rc/linux64/

**Ciopfs**

-  https://blog.onlyesterday.net/post/tech/2022_06_14_case_insensitive_file/
or
-  https://github.com/quinte17/ciopfs

**Node**
 - https://nodejs.org/dist/v16.13.0/node-v16.13.0-linux-x64.tar.xz

**Esbuild**
 - https://registry.npmjs.org/esbuild-linux-64/-/esbuild-linux-64-0.14.13.tgz

**Clang compiler**
https://chromium.googlesource.com/chromium/src/+/refs/tags/111.0.5563.73/tools/clang/scripts/update.py

	CLANG_REVISION = 'llvmorg-16-init-17653-g39da55e8'
	CLANG_SUB_REVISION = 2

        https://commondatastorage.googleapis.com/chromium-browser-clang/Linux_x64/clang-**CLANG_REVISION**-**CLANG_SUB_REVISION**.tar.xz

 - https://commondatastorage.googleapis.com/chromium-browser-clang/Linux_x64/clang-llvmorg-16-init-17653-g39da55e8-2.tar.xz





# Chromium Linux to macOS Cross Compilation Resources

## Ascertain current macOS SDK

https://chromium.googlesource.com/chromium/src/+/refs/tags/117.0.5938.114/build/config/mac/mac_sdk.gni

mac_sdk_official_version = "13.3"
mac_sdk_official_build_version = "21E226"


https://xcodereleases.com/

Xcode 13.3	
Release	13E113	14 Mar 2022	
macOS 12.0+	
Swift 5.6 (5.6.0.323.62)
macOS 12.3 (21E226)

Xcode_13.3.xip download from Apple developer site: registration required

Extract macOS sdk (under Linux)

https://github.com/bitcoin-core/apple-sdk-tools 

./extract_xcode.py -f Xcode_*.xip | cpio -d -i


## Package macOS SDK

https://chromium.googlesource.com/chromium/src/+/refs/tags/117.0.5938.114/build/xcode_binaries.yaml


#!/bin/sh

mkdir -p Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs
mkdir -p Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/share/bison
mkdir -p Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
mkdir -p Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib
mkdir -p Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/libexec
mkdir -p Contents/Developer/usr/bin
mkdir -p Contents/Resources/en.lproj
mkdir -p Contents/SharedFrameworks
cp -Ra /Applications/Xcode.app/Contents/Developer/MacOSX.platform/Developer/SDKs/* Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/share/bison/* Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/share/bison
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/bison Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/gm4 Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/gperf Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/install_name_tool Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/ld Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/libtool Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/lipo Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/llvm-nm Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/llvm-objdump Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/llvm-otool Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/llvm-size Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/mig Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/nm Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/otool Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/otool-classic Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/size Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/size-classic Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/strip Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/libLTO.dylib Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/libcodedirectory.dylib Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/libswiftDemangle.dylib Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib/libtapi.dylib Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/lib
cp -Ra /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/libexec/migcom Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/libexec
cp -Ra /Applications/Xcode.app/Contents/Developer/usr/bin/atos Contents/Developer/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Developer/usr/bin/notarytool Contents/Developer/usr/bin
cp -Ra /Applications/Xcode.app/Contents/Resources/en.lproj/License.rtf Contents/Resources/en.lproj
cp -Ra /Applications/Xcode.app/Contents/Resources/LicenseInfo.plist Contents/Resources
cp -Ra /Applications/Xcode.app/Contents/SharedFrameworks/CoreSymbolicationDT.framework Contents/SharedFrameworks
cp -Ra /Applications/Xcode.app/Contents/SharedFrameworks/DebugSymbolsDT.framework Contents/SharedFrameworks
cp -Ra /Applications/Xcode.app/Contents/SharedFrameworks/MallocStackLoggingDT.framework Contents/SharedFrameworks
cp -Ra /Applications/Xcode.app/Contents/SharedFrameworks/SymbolicationDT.framework Contents/SharedFrameworks
cp -Ra /Applications/Xcode.app/Contents/version.plist Contents
 
### Create archive 
XZ_OPT=-9 tar -cvJf xcode_binaries_SDK-14.3-14E222b.tar.xz Contents/


## CCtools 

https://github.com/tpoechtrager/cctools-port

Pre-compiled (by me) https://github.com/macchrome/chromium/blob/v117.0.5938.92/cctools_20221018.tar.xz

## Sync Chromium source

### Prior to performing a conventional Windows cross-build


`diff --git a/DEPS b/DEPS`
`index c7df11791a..7e080671e4 100644`
`--- a/DEPS`
`+++ b/DEPS`
`@@ -677,7 +677,6 @@ deps = {`

   `'src/chrome/installer/mac/third_party/xz/xz': {`
       `'url': Var('chromium_git') + '/chromium/deps/xz.git' + '@' + 'eecaf55632ca72e90eb2641376bce7cdbc7284f7',`
`-      'condition': 'checkout_mac',`
   `},`

   `'src/third_party/libc++/src':`
`@@ -1359,7 +1358,6 @@ deps = {`

   `'src/third_party/google_toolbox_for_mac/src': {`
       `'url': Var('chromium_git') + '/external/github.com/google/google-toolbox-for-mac.git' + '@' + Var('google_toolbox_for_mac_revision'),`
`-      'condition': 'checkout_ios or checkout_mac',`
   `},`

   `'src/third_party/google-truth': {`
`@@ -1667,7 +1665,6 @@ deps = {`
               `'version': '4wxov_ILjFdgBumBqgUgOgIcr4kcMh7i4b4oJi_cLjcC',`
           `},`
       `],`
`-      'condition': 'host_os == "linux" and checkout_mac',`
       `'dep_type': 'cipd',`
   `},`


### Prepare clang toolchain

In tools/clang/scripts/update.py 

`   DownloadAndUnpackPackage(package_file, dir, host_os)`

`-  if package_name == 'clang' and 'mac' in target_os:`
`+  if package_name == 'clang' and 'win' in target_os:`
     `DownloadAndUnpackClangMacRuntime(dir)`
   `if package_name == 'clang' and 'win' in target_os:`
     `# When doing win/cross builds on other hosts, get the Windows runtime`

# gsync build


# Populate mac toolchain

mkdir -p build/mac_files/xcode_binaries

tar xJf /home/chromium/store/xcode_binaries_SDK-14.3-14E222b.tar.xz -C build/mac_files/xcode_binaries

rm -rf build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/*

tar xJf /home/chromium/store/cctools_20221018.tar.xz -C build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/

cd build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin

mv strip strip.org

ln -s  ../../../../../../../../../third_party/llvm-build/Release+Asserts/bin/llvm-objcopy strip

For cromite debug builds: populate clang/dsymutil/bin with an x86_64 executable dsymutil


# Additional gn args

use_system_xcode=false 
target_os="mac"



# Build and package

cd "out/mac/Chromium.app/Contents/Frameworks/Chromium Framework.framework/Versions" && \
rm -rf Current && \
ln -s  117.0.5938.92 Current && \
cd .. && \
rm -rf  Resources Helpers Libraries Chromium\ Framework && \
ln -s  Versions/Current/Resources  Resources && \
ln -s  Versions/Current/Helpers Helpers && \
ln -s  Versions/Current/Libraries  Libraries && \
ln -s  Versions/Current/Chromium\ Framework   Chromium\ Framework

ADD Widevine if desired

XZ_OPT=-9 tar -cvJf Chromium.app.cromite-117.0.5938.112.tar.xz    Chromium.app/
or
XZ_OPT=-9 tar -cvJf Cromite.app-117.0.5938.112.tar.xz    Cromite.app/














