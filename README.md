

# ncurses 6.6 for Android (Bionic libc)

This repository contains the source code and build configuration for cross-compiling **ncurses 6.6** for Android using the Android NDK.

The build is performed on a Linux host. The resulting libraries are intended for Android applications and command-line programs.

The configuration enables wide-character support, builds shared and static libraries, includes selected terminal descriptions as built-in fallbacks, and installs a separate terminfo database.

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
| Terminal database | Enabled |
| Built-in terminal fallbacks | Enabled |

## Requirements

- Linux x86_64
- GNU Make
- GCC (for native build-time helper programs)
- Android NDK with LLVM Toolchain
- Host `tic` and `infocmp` utilities
- ncurses 6.6 source code

This guide uses Android NDK `29.0.14206865`.

## 1. Configure the Android NDK

Set the NDK installation path:

```bash
export NDK="$HOME/Android/Sdk/ndk/29.0.14206865"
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

Verify that the compiler and archive tools exist:

```bash
ls "$CC" "$CXX" "$AR" "$RANLIB" "$STRIP"
```

Check the compiler version:

```bash
"$CC" --version
```

> **Note:** Environment variables exported with `export` are available in the current shell session and its child processes. If you open a new terminal or start a new Bash session, configure them again.

## 2. Configure the Host Terminfo Utilities

The `tic` and `infocmp` utilities must run on the Linux build host, not on Android.

They are required for compiling terminal descriptions and installing the external terminfo database.

Check whether both utilities are available:

```bash
command -v tic
command -v infocmp
```

Export their absolute paths:

```bash
export TIC="$(command -v tic)"
export INFOCMP="$(command -v infocmp)"
```

Verify that the variables are not empty:

```bash
test -n "$TIC" && test -x "$TIC" \
    && echo "TIC: $TIC" \
    || echo "ERROR: tic not found"

test -n "$INFOCMP" && test -x "$INFOCMP" \
    && echo "INFOCMP: $INFOCMP" \
    || echo "ERROR: infocmp not found"
```

Check the utility versions:

```bash
"$TIC" -V
"$INFOCMP" -V
```

If either utility is missing, install the host ncurses utilities using your Linux distribution's package manager.

> **Important:** `TIC` and `INFOCMP` are separate environment variables. Finding `tic` and `infocmp` with `command -v` does not automatically export their paths. Both `export` commands are required.
>
> If you open a new terminal, repeat this section before running `configure`.

## 3. Verify the Cross-Compiler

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

## 4. Prepare the ncurses Source Code

Navigate to the ncurses source directory:

```bash
cd ncurses-6.6
```

Clean any previous build configuration:

```bash
make distclean
```

This prevents previously generated build files from interfering with the new cross-compilation configuration.

## 5. Configure ncurses for Android

Before running `configure`, make sure that all toolchain and terminfo variables are set:

```bash
test -x "$CC" &&
test -x "$CXX" &&
test -x "$AR" &&
test -x "$RANLIB" &&
test -x "$STRIP" &&
test -n "$TIC" &&
test -x "$TIC" &&
test -n "$INFOCMP" &&
test -x "$INFOCMP" \
    || { echo "ERROR: Required build tools are missing"; exit 1; }
```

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
    --with-fallbacks="xterm,xterm-256color,linux,vt100,ansi,screen,screen-256color,tmux,tmux-256color,dumb" \
    --with-tic-path="$TIC" \
    --with-infocmp-path="$INFOCMP" \
    --with-default-terminfo-dir=/usr/share/terminfo \
    CC="$CC" \
    CXX="$CXX" \
    AR="$AR" \
    RANLIB="$RANLIB" \
    STRIP="$STRIP"
```

Do not run `make` if `configure` exits with an error. Fix the configuration problem first and run `configure` successfully.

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
| `--with-fallbacks` | Compiles selected terminal descriptions directly into the ncurses library |
| `--with-tic-path` | Specifies the host `tic` utility |
| `--with-infocmp-path` | Specifies the host `infocmp` utility |
| `--with-default-terminfo-dir` | Sets the default terminfo database directory |

### Terminal descriptions

Android environments and minimal command-line systems may not provide a system-wide terminfo database.

This build uses two complementary mechanisms to address that problem.

**Built-in fallback descriptions**

The `--with-fallbacks` option embeds selected terminal descriptions directly into the ncurses library.

The configured list includes:

| Terminal entry | Purpose |
|---|---|
| `xterm` | Standard xterm terminal |
| `xterm-256color` | xterm with 256-color support |
| `linux` | Linux virtual console |
| `vt100` | VT100-compatible terminal |
| `ansi` | ANSI-compatible terminal |
| `screen` | GNU Screen |
| `screen-256color` | GNU Screen with 256-color support |
| `tmux` | tmux terminal |
| `tmux-256color` | tmux with 256-color support |
| `dumb` | Minimal terminal without advanced capabilities |

These descriptions remain available through the library even if external terminfo files are unavailable.

**External terminfo database**

The standard ncurses terminfo database is also enabled. The source descriptions are taken from the ncurses distribution, normally `misc/terminfo.src`.

The database is compiled during installation using the host `tic` utility. It is installed separately from the library, allowing it to be packaged with an Android application.

Do not use `--disable-database`, because that would disable the external terminfo database.

### Build compiler and target compiler

Cross-compilation uses two different compiler environments:

- **BUILD_CC** — a native Linux compiler used for helper programs that must execute on the build machine.
- **CC** — the Android NDK compiler used to generate ARMv7 object files and libraries.

The `--with-build-cc` option is provided by the ncurses configure script specifically for this purpose.

## 6. Build ncurses

After successful configuration, compile the library:

```bash
make -j4
```

The `-j4` option allows up to four parallel build jobs.

## 7. Install the Build Output

Install the generated files into a separate directory instead of modifying the Linux system:

```bash
make DESTDIR="$PWD/android-install" install
```

The installation includes the libraries, headers, programs, and compiled terminfo database.

The resulting directory structure should contain components similar to:

```text
android-install/
└── usr/
    ├── bin/
    ├── include/
    ├── lib/
    └── share/
        └── terminfo/
            ├── 78/
            │   ├── xterm
            │   └── xterm-256color
            ├── 6c/
            │   └── linux
            ├── 76/
            │   └── vt100
            └── ...
```

The actual directory names and contents depend on the terminfo entries and database format.

### Verify the terminfo database

Check that the database directory exists:

```bash
test -d android-install/usr/share/terminfo \
    && echo "Terminfo database installed" \
    || echo "Terminfo database missing"
```

Search for installed terminal descriptions:

```bash
find android-install/usr/share/terminfo -type f
```

The database should contain compiled descriptions for terminals such as `xterm`, `xterm-256color`, `linux`, and `vt100`.

## 8. Verify the Generated Libraries

Locate the static ncurses library:

```bash
find android-install/usr/lib -name "libncursesw.a"
```

List the object files inside the archive:

```bash
"$AR" t android-install/usr/lib/libncursesw.a | head
```

To inspect the object files, create a temporary directory:

```bash
mkdir -p /tmp/ncurses-check
cd /tmp/ncurses-check
```

Extract the archive members:

```bash
"$AR" x /path/to/android-install/usr/lib/libncursesw.a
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

## 9. Use the Terminfo Database on Android

The installed database is located in:

```text
android-install/usr/share/terminfo/
```

Android does not normally provide this directory as a system-wide terminfo database.

Therefore, copy the database into your application's packaged files or another directory accessible to the application.

Set the `TERMINFO` environment variable to the directory containing the compiled terminal descriptions:

```bash
export TERMINFO="/path/to/terminfo"
```

For example, if the database is located in an application's private files directory:

```bash
export TERMINFO="/data/data/<package-name>/files/terminfo"
```

Make sure that the `TERM` environment variable corresponds to an installed description:

```bash
export TERM=xterm-256color
```

For native Android programs, the environment variable can also be configured before initializing ncurses:

```c
#include <stdlib.h>
#include <ncurses.h>

int main(void) {
    setenv("TERMINFO", "/path/to/terminfo", 1);

    initscr();

    /* Application code */

    endwin();
    return 0;
}
```

The path must point to the root of the terminfo database, not to an individual terminal description file.

The built-in fallback descriptions provide additional compatibility when the external database is unavailable.

## 10. Verify the Configuration

Inspect the configuration log:

```bash
grep -E 'armv7a-linux-androideabi29-clang|arm-linux-androideabi' config.log | head -20
```

Inspect the compiler and archive tools selected in the generated Makefile:

```bash
grep -E '^(CC|AR|RANLIB)[[:space:]]*=' ncurses/Makefile
```

Check that the fallback list was accepted:

```bash
grep -n 'FALLBACK_LIST' ncurses/Makefile
```

Also check the configure output for warnings about missing `tic` or `infocmp`. If either utility was not found, ncurses may not be able to generate the requested fallback descriptions or install the external database correctly.

## Build Output

After a successful build and installation, the `android-install/usr` directory contains:

- Static and shared ncurses libraries.
- ncurses headers.
- Terminal utility programs.
- The compiled terminfo database.
- Other installation components.

The libraries and headers can be used as dependencies when cross-compiling Android ARMv7 programs, including GNU Nano.

The terminfo database should be packaged with the application when the Android environment does not provide a suitable system-wide database.

## Notes

- The build host is Linux x86_64; the target is Android ARMv7.
- The Android NDK provides the Clang cross-compiler. It does not need to be built separately.
- The host `tic` utility is used to compile terminfo descriptions during cross-compilation and installation.
- `TIC` and `INFOCMP` must be exported in every new shell session before running `configure`.
- Built-in fallback descriptions and the external terminfo database are separate mechanisms.
- To target another Android architecture, select the appropriate NDK compiler and target triplet.
- To target another Android API level, change the API number in the compiler name.
- Do not reuse object files from Linux builds or builds targeting another architecture.
- `Makefile.in` is a template. The target platform and compiler settings are configured by running `configure`.


