# ncurses 6.6 for Android (Bionic libc)

This repository contains the source code and build configuration for cross-compiling **ncurses 6.6** for Android using the Android NDK.

The build is performed on a Linux host. The resulting libraries are intended for Android applications and command-line programs.

## Target Configuration

| Parameter | Value |
|---|---|
| Library | ncurses 6.6 |
| Host system | Linux x86_64 |
| Target platform | Android (Bionic libc) |
| Target architecture | ARMv7 (32-bit) |
| Android API level | 29 |
| Compiler | Android NDK Clang |
| C library | Bionic |
| Wide-character support | Enabled |

## Requirements

- Linux x86_64
- GNU Make
- GCC (for native build-time helper programs)
- Android NDK with LLVM Toolchain
- ncurses 6.6 source code

This guide uses Android NDK `29.0.14206865`.

## 1. Configure the Android NDK

Set the NDK installation path:

```bash
export NDK="/home/$whoami/Android/Sdk/ndk/29.0.14206865"
export TOOLCHAIN="$NDK/toolchains/llvm/prebuilt/linux-x86_64"
```

Configure the cross-compilation tools:

```bash
export CC="$TOOLCHAIN/bin/armv7a-linux-androideabi29-clang"
export CXX="$TOOLCHAIN/bin/armv7a-linux-androideabi29-clang++"

export AR="$TOOLCHAIN/bin/llvm-ar"
export RANLIB="$TOOLCHAIN/bin/llvm-ranlib"
export STRIP="$TOOLCHAIN/bin/llvm-strip"
```

Verify the toolchain path:

```bash
echo "$TOOLCHAIN"
```

Verify that the compiler exists:

```bash
ls "$CC"
```

Check the compiler version:

```bash
"$CC" --version
```

> **Note:** Environment variables exported with `export` are available in the current shell session and its child processes. If you open a new terminal, configure them again or add the exports to your shell configuration file.

## 2. Verify the Cross-Compiler

Create a test source file:

```c
#include <stdio.h>

int main(void) {
    printf("Hello from Android ARMv7!\n");
    return 0;
}
```

Save it as `test.c` and compile it:

```bash
"$CC" test.c -o test
```

Check the resulting executable:

```bash
file test
```

The expected architecture is **ELF 32-bit ARM**.

The executable is built for Android and cannot normally be run directly on the Linux host.

## 3. Prepare the ncurses Source Code

Navigate to the ncurses source directory:

```bash
cd ncurses-6.6
```

Clean any previous build configuration:

```bash
make distclean
```

This prevents previously generated build files from interfering with the new cross-compilation configuration.

## 4. Configure ncurses for Android

Run the configure script:

```bash
./configure \
    --build="$(./config.guess)" \
    --host=arm-linux-androideabi \
    --prefix=/usr \
    --with-build-cc=gcc \
    --with-shared \
    --without-ada \
    --enable-widec \
    CC="$CC" \
    CXX="$CXX" \
    AR="$AR" \
    RANLIB="$RANLIB" \
    STRIP="$STRIP"
```

### Configure options

| Option | Description |
|---|---|
| `--build` | Identifies the Linux system performing the build |
| `--host` | Specifies the target platform |
| `--prefix=/usr` | Sets the installation prefix |
| `--with-build-cc=gcc` | Specifies the native Linux compiler for build-time helper programs |
| `--with-shared` | Enables shared library generation |
| `--without-ada` | Disables Ada bindings |
| `--enable-widec` | Enables wide-character and UTF-8 support |

### Build compiler and target compiler

Cross-compilation uses two different compiler environments:

- **BUILD_CC** — a native Linux compiler used for helper programs that must execute on the build machine.
- **CC** — the Android NDK compiler used to generate ARMv7 object files and libraries.

The `--with-build-cc` option is provided by the ncurses configure script specifically for this purpose.

## 5. Build ncurses

After successful configuration, compile the library:

```bash
make -j4
```

The `-j4` option allows up to four parallel build jobs.

## 6. Install the Build Output

Install the generated files into a separate directory instead of modifying the Linux system:

```bash
make DESTDIR="$PWD/android-install" install
```

The resulting directory structure should contain components similar to:

```text
android-install/
└── usr/
    ├── bin/
    ├── include/
    ├── lib/
    └── share/
```

The exact contents depend on the configured build options.

## 7. Verify the Generated Libraries

Locate the static ncurses library:

```bash
find . -name "libncursesw.a"
```

List the object files inside the archive:

```bash
"$AR" t lib/libncursesw.a | head
```

To inspect the object files, create a temporary directory:

```bash
mkdir -p /tmp/ncurses-check
cd /tmp/ncurses-check
```

Extract the archive members:

```bash
"$AR" x /path/to/ncurses-6.6/lib/libncursesw.a
```

Inspect their file types:

```bash
file *.o | head
```

The expected result is 32-bit ARM ELF object files.

You can also inspect an ELF header with LLVM:

```bash
"$TOOLCHAIN/bin/llvm-readelf" -h object_file.o
```

Check the `Machine` field. It should indicate ARM.

> **Note:** An ARM ELF header confirms the architecture, but does not independently prove that the object targets Android. Check `config.log` and the compiler configuration to verify that the Android NDK toolchain was used.

## 8. Verify the Configuration

Inspect the configuration log:

```bash
grep -E 'armv7a-linux-androideabi29-clang|arm-linux-androideabi' config.log | head -20
```

Inspect the compiler and archive tools selected in the generated Makefile:

```bash
grep -E '^(CC|AR|RANLIB)[[:space:]]*=' ncurses/Makefile
```

The compiler should point to the Android NDK toolchain.

## Build Output

After a successful build and installation, the `android-install/usr` directory contains the generated ncurses headers, libraries, and other installation components.

These files can be used as dependencies when cross-compiling Android ARMv7 programs, including GNU Nano.

## Notes

- The build host is Linux x86_64; the target is Android ARMv7.
- The Android NDK provides the Clang cross-compiler. It does not need to be built separately.
- To target another Android architecture, select the appropriate NDK compiler and target triplet.
- To target another Android API level, change the API number in the compiler name.
- Do not reuse object files from Linux builds or builds targeting another architecture.
- `Makefile.in` is a template. The target platform and compiler settings are configured by running `configure`.

