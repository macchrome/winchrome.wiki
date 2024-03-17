# **Chromium Linux to MS Windows Cross Compilation Resources**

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





# **Chromium Linux to macOS Cross Compilation Resources**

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


https://github.com/macchrome/chromium/blob/v117.0.5938.92/prepare_sdk.sh
(Crude but effective caveman script)


### Create archive 
XZ_OPT=-9 tar -cvJf xcode_binaries_SDK-14.3-14E222b.tar.xz Contents/


## CCtools 

https://github.com/tpoechtrager/cctools-port

Pre-compiled (by me) https://github.com/macchrome/chromium/blob/v117.0.5938.92/cctools_20221018.tar.xz

## Sync Chromium source

### Prior to performing a conventional Windows cross-build

https://github.com/macchrome/chromium/blob/v117.0.5938.92/DEPs.diff

Basically, xz (for arm64 builds), mig, and google toolbox for mac


### Prepare clang toolchain

Download macOS intrinsics

Amend _tools/clang/scripts/update.py_ 

`   DownloadAndUnpackPackage(package_file, dir, host_os)`

`-  if package_name == 'clang' and 'mac' in target_os:`

`+  if package_name == 'clang' and 'win' in target_os:`

     `DownloadAndUnpackClangMacRuntime(dir)`

   `if package_name == 'clang' and 'win' in target_os:`

     `# When doing win/cross builds on other hosts, get the Windows runtime`

# gsync build


# Populate mac toolchain

1. cd src

1. mkdir -p build/mac_files/xcode_binaries

1. tar xJf /home/chromium/store/xcode_binaries_SDK-14.3-14E222b.tar.xz -C build/mac_files/xcode_binaries

1. rm -rf build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/*

1. tar xJf /home/chromium/store/cctools_20221018.tar.xz -C build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/

1. cd build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin

1. mv strip strip.org

1. ln -s  ../../../../../../../../../third_party/llvm-build/Release+Asserts/bin/llvm-objcopy strip

**For debug/symbol builds: populate clang/dsymutil/bin with an Intel AMD x86_64 statically limked executable dsymutil:**

https://github.com/macchrome/chromium/blob/v117.0.5938.92/dsymutil.gz



# Additional gn args

use_system_xcode=false 

target_os="mac"

target_cpu = "arm64"  || target_cpu = "x64"





# Build and package

The arm64 macOS build requires vpython3:

export PATH=/volumes/disk3/bromite/depot_tools/.cipd_bin:$PATH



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

# Not necessary to build CCTools - 17 March 2024


1. cd src

1. mkdir -p build/mac_files/xcode_binaries

1. tar xJf /home/chromium/store/xcode_binaries_SDK-14.3-14E222b.tar.xz -C build/mac_files/xcode_binaries

1. rm -rf build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/*

1. mkdir build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin

1. cd build/mac_files/xcode_binaries/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin

1. ln -s  ../../../../../../../../../third_party/llvm-build/Release+Asserts/bin/llvm-objcopy strip

1. ln -s  ../../../../../../../../../third_party/llvm-build/Release+Asserts/bin/llvm-objcopy install_name_tool














