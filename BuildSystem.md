## Contents

* **[Contents](BuildSystem#contents)**
* **[Introduction](BuildSystem#introduction)**
* **[Obtaining BLIS](BuildSystem#obtaining-blis)**
* **[Step 1: Chose a framework configuration](BuildSystem#step-1-choose-a-framework-configuration)**
* **[Step 2: Running `configure`](BuildSystem#step-2-running-configure)**
* **[Step 3: Compilation](BuildSystem#step-3-compilation)**
* **[Step 3b: Testing (optional)](BuildSystem#step-3b-testing-optional)**
* **[Step 4: Installation](BuildSystem#step-4-installation)**
* **[Cleaning out build products](BuildSystem#cleaning-out-build-products)**
* **[Linking against BLIS](BuildSystem#linking-against-blis)**
* **[Uninstalling](BuildSystem#uninstalling)**
* **[Conclusion](BuildSystem#conclusion)**

## Introduction

This wiki describes how to configure, compile, and install a BLIS library on your local system.

The BLIS build system was designed for use with GNU/Linux (or some other sane UNIX). Other requirements are:

  * Python (2.7 or later)
  * GNU `bash` (3.2 or later)
  * GNU `make`
  * a working C compiler

We also require various other shell utilities that are so ubiquitous that they are not worth mentioning (such as `mv`, `mkdir`, `find`, and so forth). If you are missing these utilities, then you have much bigger problems than not being able to build BLIS.


## Obtaining BLIS

Before starting, you must obtain a copy of BLIS.

If you are an end-user (i.e., not a developer), you can download a tarball or zip file of the latest tagged version by returning to the main [BLIS homepage](https://github.com/flame/blis) and clicking on the [releases](https://github.com/flame/blis/releases) link. **However**, we highly recommend that you instead clone a copy using the command:
```
git clone https://github.com/flame/blis.git
```

Cloning a repository allows users and developers alike to quickly and easily pull in new commits as they are available, including commits that occur **between** tagged releases.

Once you download the BLIS distribution, the top-level directory should look something like:
```
$ ls
CHANGELOG  Makefile      common.mk        configure  mpi_test     testsuite
CREDITS    README.md     config           frame      obj          version
INSTALL    bli_config.h  config.mk        kernels    ref_kernels  windows
LICENSE    build         config_registry  lib        test
```


## Step 1: Choose a framework configuration

The first step is to choose how to configure BLIS. Specifically, a user must decide which configuration to use, or whether to allow `configure` to automatically guess the best configuration for your hardware. (Note: This automatic configuration selection only applies to x86_64 systems.)

Configurations are described in detail in the [BLIS configuration guide](ConfigurationHowTo) wiki.

Generally speaking, a configuration consists of several files that reside in a sub-directory of the `config` directory. To see a list of the available configurations, you may inspect this directory, or run `configure` with no arguments. Here are the current (as of this writing) contents of the `config` directory:
```
$ ls config
amd64      cortexa15  excavator  intel64  old         power7       template
bgq        cortexa57  generic    knc      penryn      sandybridge  zen
bulldozer  cortexa9   haswell    knl      piledriver  steamroller
```
There is one additional configuration available that is not present in the `config` directory, and that is `auto`.
By targeting the `auto` configuration (i.e., `./configure auto`), the user is requesting that `configure` select a configuration automatically based on the detected features of the processor.

Another special configuration (one that, unlike `auto`, _is_ present in `config`) is the `generic` configuration. This configuration, like its name suggests, is architecture-agnostic and may be targeted in virtually any environment that supports the minimum build requirements of BLIS. The `generic` configuration uses a set of built-in, portable reference kernels (written in C99) that should work without modification on most, if not all, architectures. These reference kernels, however, should be expected to yield relatively low performance since they do not employ any architecture-specific optimizations beyond those the compiler provides automatically. (Historical note: The `generic` configuration corresponds to the `reference` configuration of previous releases of BLIS.)

If you are a BLIS developer and wish to create your own configuration, either from scratch or using an existing configuration as a starting point, please read the [BLIS configuration guide](ConfigurationHowTo).

## Step 2: Running `configure`

This step should be somewhat familiar to many people who use open source software. To configure the build system, simply run:
```
$ ./configure <configname>
```
where `<configname>` is the configuration sub-directory name you chose in [Step 1](BuildSystem#step-1-choose-a-framework-configuration) above. If `<configname>` is not given, a helpful message is printed reminding you to explicit specify a configuration name along with a list of valid configuration families and their implied sub-configurations. For more information on sub-configurations and families, please see the [BLIS configuration guide](ConfigurationHowTo).

Alternatively, `configure` can automatically select a configuration based on your hardware:
```
$ ./configure auto
```
However, as of this writing, only a limited number of architectures are detected. If the `configure` script is not able to detect your architecture, the `generic` configuration will be used. 

Upon running configure, you will get output similar to the following. The exact output will depend on whether you cloned BLIS from a `git` repository or whether you obtained BLIS via a downloadable tarball from the [releases](https://github.com/flame/blis/releases) page.
```
$ ./configure haswell
configure: using 'gcc' compiler.
configure: found gcc version 5.4.0 (maj: 5, min: 4, rev: 0).
configure: checking for blacklisted configurations due to gcc 5.4.0.
configure: warning: gcc 5.4.0 does not support 'skx'; adding to blacklist.
configure: found assembler ('as') version 2.26.1 (maj: 2, min: 26, rev: 1).
configure: checking for blacklisted configurations due to as 2.26.1.
configure: configuration blacklist:
configure:   skx
configure: reading configuration registry...done.
configure: checking whether we need to update the version file.
configure: checking version file './version'.
configure: found '.git' directory; assuming git clone.
configure: executing: git describe --tags.
configure: got back 0.3.1-19-g03ecad37.
configure: truncating to 0.3.1-19.
configure: updating version file './version'.
configure: starting configuration of BLIS 0.3.1-19.
configure: configuring with official version string.
configure: manual configuration requested; configuring with 'haswell'.
configure: checking configuration against contents of 'config_registry'.
configure: configuration 'haswell' is registered.
configure: 'haswell' is defined as having the following sub-configurations:
configure:    haswell
configure: which collectively require the following kernels:
configure:    haswell zen
configure: checking sub-configurations:
configure:   'haswell' is registered...and exists.
configure: checking sub-configurations' requisite kernels:
configure:   'haswell' kernels...exist.
configure:   'zen' kernels...exist.
configure: no install prefix given; defaulting to '/u/field/blis'.
configure: debug symbols disabled.
configure: disabling verbose make output. (enable with 'make V=1'.)
configure: building BLIS as a static library.
configure: threading is disabled.
configure: internal memory pools for packing buffers are enabled.
configure: libmemkind not found; disabling.
configure: the BLAS compatibility layer is enabled.
configure: the CBLAS compatibility layer is disabled.
configure: the internal integer size is automatically determined.
configure: the BLAS/CBLAS interface integer size is 32-bit.
configure: creating ./config.mk from ./build/config.mk.in
configure: creating ./bli_config.h from ./build/bli_config.h.in
configure: creating ./obj/haswell
configure: creating ./obj/haswell/config
configure: creating ./obj/haswell/config/haswell
configure: creating ./obj/haswell/kernels
configure: creating ./obj/haswell/kernels/haswell
configure: creating ./obj/haswell/kernels/zen
configure: creating ./obj/haswell/ref_kernels
configure: creating ./obj/haswell/ref_kernels/haswell
configure: creating ./obj/haswell/frame
configure: creating ./obj/haswell/blastest
configure: creating ./obj/haswell/testsuite
configure: creating ./lib/haswell
configure: creating ./include/haswell
configure: mirroring ./config/haswell to ./obj/haswell/config/haswell
configure: mirroring ./kernels/haswell to ./obj/haswell/kernels/haswell
configure: mirroring ./kernels/zen to ./obj/haswell/kernels/zen
configure: mirroring ./ref_kernels to ./obj/haswell/ref_kernels/haswell
configure: mirroring ./frame to ./obj/haswell/frame
configure: creating makefile fragments in ./config/haswell
configure: creating makefile fragments in ./kernels/haswell
configure: creating makefile fragments in ./kernels/zen
configure: creating makefile fragments in ./ref_kernels
configure: creating makefile fragments in ./frame
configure: configured to build within top-level directory of source distribution.
```
By default, BLIS is configured so that later on, when you run `make install`, the library and header files will be installed in `$(HOME)/blis`. If you want them to be installed somewhere else, use the `-p <PREFIX>` option, where
`<PREFIX>` is the path to which you want to install:
```
  $ ./configure -p /some/other/path <configname>
```
Note that `configure` will create `lib` and `include/blis` directories inside `<PREFIX>` if they do not already exist.

For a complete list of supported `configure` options and arguments, run `configure` with the `-h` option:
```
  $ ./configure -h
```
The output from this invocation of `configure` should give you an up-to-date list of options and their descriptions.


## Step 3: Compilation

Once `configure` is finished, you are ready to instantiate (compile) BLIS into a library by running `make`. Running `make` will result in output similar to:
```
$ make
Compiling obj/haswell/config/haswell/bli_cntx_init_haswell.o ('haswell' CFLAGS for config code)
Compiling obj/haswell/kernels/haswell/3/bli_gemm_haswell_asm_d12x4.o ('haswell' CFLAGS for kernels)
Compiling obj/haswell/kernels/haswell/3/bli_gemm_haswell_asm_d4x12.o ('haswell' CFLAGS for kernels)
Compiling obj/haswell/kernels/haswell/3/bli_gemm_haswell_asm_d6x8.o ('haswell' CFLAGS for kernels)
Compiling obj/haswell/kernels/haswell/3/bli_gemm_haswell_asm_d8x6.o ('haswell' CFLAGS for kernels)
Compiling obj/haswell/ref_kernels/haswell/bli_cntx_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
Compiling obj/haswell/ref_kernels/haswell/1/bli_addv_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
Compiling obj/haswell/ref_kernels/haswell/1/bli_amaxv_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
Compiling obj/haswell/ref_kernels/haswell/1/bli_axpbyv_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
Compiling obj/haswell/ref_kernels/haswell/1/bli_axpyv_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
Compiling obj/haswell/ref_kernels/haswell/1/bli_copyv_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
Compiling obj/haswell/ref_kernels/haswell/1/bli_dotv_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
Compiling obj/haswell/ref_kernels/haswell/1/bli_dotxv_haswell_ref.o ('haswell' CFLAGS for ref. kernels)
```
If you want to see the individual command line invocations of the compiler, you can run `make` as follows:
```
$ make V=1
```
Also, if you are compiling on a multicore system, you can get parallelism via:
```
$ make -j<n>
```
where `<n>` is the number of jobs `make` is allowed to run simultaneously. Generally, you should limit `<n>` to p+1, where p is the number of processor cores on your system.


## Step 3b: Testing (optional)

If you would like to run some ready-made tests that exercise BLIS in a number of ways, including through its BLAS compatibility layer, run `make check`:
```
$ make check
```
Watch the output near the end. You should see the following messages, though not necessarily in immediate succession:
```
All BLIS tests passed!
All BLAS tests passed!
```
Please see the [BLIS testsuite wiki](Testsuite) for more details on running either the BLIS testsuite or the BLAS test drivers. If you have any trouble, please report your problem to BLIS developers by opening a [new issue](https://github.com/flame/blis/issues/).


## Step 4: Installation

Toward the end of compilation, you should get output similar to:
```
Compiling obj/haswell/frame/thread/bli_thread.o ('haswell' CFLAGS for framework code)
Compiling obj/haswell/frame/thread/bli_thrinfo.o ('haswell' CFLAGS for framework code)
Compiling obj/haswell/frame/util/bli_util_check.o ('haswell' CFLAGS for framework code)
Compiling obj/haswell/frame/util/bli_util_oapi.o ('haswell' CFLAGS for framework code)
Compiling obj/haswell/frame/util/bli_util_oapi_wc.o ('haswell' CFLAGS for framework code)
Compiling obj/haswell/frame/util/bli_util_oapi_woc.o ('haswell' CFLAGS for framework code)
Compiling obj/haswell/frame/util/bli_util_tapi.o ('haswell' CFLAGS for framework code)
Compiling obj/haswell/frame/util/bli_util_unb_var1.o ('haswell' CFLAGS for framework code)
Archiving lib/haswell/libblis.a
```
Now you have a BLIS library residing in the `lib/<configname>/` directory. To install the library and the header files associated with it, simply execute:
```
$ make install
```
This installs copies of the library and header files, and also creates a symbolic link of the library archive for convenience:
```
Installing libblis-0.2.2-73-haswell.a into /home/field/blis/lib/
Installing C header files into /home/field/blis/include/blis/
Installing symlink libblis.a into /home/field/blis/lib/
```
This results in your `<PREFIX>` directory looking like:
```
# Check the contents of '<PREFIX>'.
$ ls -l /home/field/blis
drwxr-xr-x 3 field dept 4096 Nov 12 14:48 include
drwxr-xr-x 2 field dept 4096 Nov 12 14:48 lib
# Check the contents of '<PREFIX>/include'.
$ ls -l /home/field/blis/include
drwxr-xr-x 2 field dept 32768 Nov 12 14:48 blis
# Check the contents of '<PREFIX>/lib'.
$ ls -l /home/field/blis/lib
-rw-r--r-- 1 field dept 2878070 Nov 12 14:48 libblis-0.2.2-73-haswell.a
lrwxrwxrwx 1 field dept      26 Nov 12 14:48 libblis.a -> libblis-0.2.2-73-haswell.a
```
If you were to build and install a new configuration or version of BLIS, `make` would update your `libblis.a` symbolic link automatically. This means that you don't need to use unwieldy names such as `libblis-0.2.2-73-haswell.a` in your application's makefile. Rather, you can simply link to `libblis.a`. That way, you will always pull in the BLIS library that was most recently installed. (There is an exception to this convenience. If you happen to use multiple computers, some of which use different microarchitectures, and you will be installing BLIS to a storage device that is shared between them, you will need to refer to the library files explicitly by version number and hardware type within your makefiles.)

Note that BLIS header files are _always_ installed to `<PREFIX>/include/blis/` and thus will overwrite header files from a previous installation.


## Cleaning out build products

If you want to remove various build products, you can use one of the `make` targets already defined for you in the BLIS Makefile:
```
$ make clean
Removing .o files from ./obj/haswell.
Removing .a files from ./lib/haswell.
Removing .so files from ./lib/haswell.
Removing object files from ./obj/haswell/testsuite.
Removing test_libblis.x binary.
```
Executing the `clean` target will remove all binary object files and library builds from the `obj` and `lib` directories, as well as any object or executable files in the testsuite directory. Notice, though, that only object files for the current configuration are removed. Any other configurations' build products are left untouched.
```
$ make cleanmk
Removing makefile fragments from ./config.
Removing makefile fragments from ./frame.
Removing makefile fragments from ./ref_kernels.
Removing makefile fragments from ./kernels.
```
The `cleanmk` target results in removal of all makefile fragments from the framework source tree. (Makefile fragments are named `.fragment.mk` and are generated at configure-time.)
```
$ make distclean
Removing makefile fragments from ./config.
Removing makefile fragments from ./frame.
Removing makefile fragments from ./ref_kernels.
Removing makefile fragments from ./kernels.
Removing .o files from ./obj/haswell.
Removing .a files from ./lib/haswell.
Removing .so files from ./lib/haswell.
Removing object files from ./obj/haswell/testsuite.
Removing test_libblis.x binary.
Removing config.mk.
Removing output.testsuite.
Removing obj.
Removing lib.
```
Running the `distclean` target is like saying, "Remove anything ever created by the build system." In addition to invoking `clean` and `cleanmk`, the `distclean` target removes the `config.mk` file as well as the top-level `obj` and `lib` directories.


## Linking against BLIS

Once you have instantiated (configured, compiled, and installed) a BLIS library, you can link to it in your application's makefile as you would any other library. The following is an abbreviated makefile for a small hypothetical application that has just two external dependencies: BLIS and the standard C math library.
```make
BLIS_PREFIX = $(HOME)/blis
BLIS_INC    = $(BLIS_PREFIX)/include/blis
BLIS_LIB    = $(BLIS_PREFIX)/lib/libblis.a

OTHER_LIBS  = -L/usr/lib -lm

CC          = gcc
CFLAGS      = -O2 -g -I$(BLIS_INC)
LINKER      = $(CC)

OBJS        = main.o util.o other.o

%.o: %.c
    $(CC) $(CFLAGS) -c $< -o $@

all: $(OBJS) 
    $(LINKER) $(OBJS) $(BLIS_LIB) $(OTHER_LIBS) -o my_program.x
```
The above example assumes you will want to include BLIS definitions and function prototypes into your application via `#include blis.h`. (If you are only using the BLIS via the BLAS compatibility layer, including `blis.h` is not necessary.) Since BLIS headers are installed into a `blis` subdirectory of `<PREFIX>/include`, you must make sure that the compiler knows where to find the `blis.h` header file. This is typically accomplished by inserting `#include "blis.h"` into your application's source code files and compiling the code with `-I<PREFIX>/include/blis`.

The makefile shown above a very simple example. If you need help linking your application to your BLIS library, please [open an issue](https://github.com/flame/blis/issues).


## Uninstalling

Suppose you've been pulling in commits and rebuilding BLIS on a regular basis. You probably have accumulated many old library archives. You can conveniently remove all library archives in `<PREFIX>/lib` that do not match the current (most recent) build by invoking a special make target. Here, we assume 0.1.8-5 is the current installed build on an Intel Haswell system:
```
$ make uninstall-old
Removing libblis-0.1.8-1-haswell.a from /home/field/blis/lib/.
Removing libblis-0.1.8-2-haswell.a from /home/field/blis/lib/.
Removing libblis-0.1.8-3-haswell.a from /home/field/blis/lib/.
Removing libblis-0.1.8-4-haswell.a from /home/field/blis/lib/.
```
Similarly, you may remove *all* builds, even the current (most recent) build, via:
```
$ make uninstall-libs
```
As well as BLIS library symlinks and header files:
```
$ make uninstall-lib-symlinks
$ make uninstall-headers
```


## Conclusion

If you have feedback, please consider keeping in touch with the project maintainers, contributors, and other users by joining and posting to the [BLIS mailing lists](https://github.com/flame/blis#discussion).

Thanks for using BLIS!