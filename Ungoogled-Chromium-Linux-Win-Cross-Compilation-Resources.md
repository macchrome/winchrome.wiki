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

