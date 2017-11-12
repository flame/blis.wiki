## Introduction

This wiki describes how to configure, compile, and install a BLIS library on your local system.

The BLIS build system was designed for use with GNU/Linux (or some other sane UNIX). Other requirements are:

  * GNU `bash` (2.0 or later)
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
CHANGELOG  INSTALL  Makefile   build      config     frame    mpi_test  testsuite  windows
CREDITS    LICENSE  README.md  common.mk  configure  kernels  test      version
```


## Step 1: Choose a framework configuration

The first step is to choose how to configure BLIS. Specifically, a user must decide which configuration to use, or whether to allow `configure` to automatically guess the best configuration for your hardware. (Note: This automatic configuration selection only applies to x86_64 systems.)

Configurations are described in detail in the [BLIS configuration guide](ConfigurationHowTo) wiki.

Generally speaking, a consists of several files that reside in a sub-directory of the `config` directory. To see a list of the available configurations, you may inspect this directory, or run `configure` with no arguments. Here are the current (as of this writing) contents of the `config` directory:
```
$ ls config
amd64      cortexa15  excavator  intel64  old         power7       template
bgq        cortexa57  generic    knc      penryn      sandybridge  zen
bulldozer  cortexa9   haswell    knl      piledriver  steamroller
```
There is one additional configuration available that is not present in the `config` directory, and that is `auto`.
By targeting the `auto` configuration (i.e., `./configure auto`), the user is requesting that `configure` select a configuration automatically based on the detected features of the processor.

Another special configuration (one that, unlike `auto`, _is_ present in `config` is the `generic` configuration. This configuration, like its name suggests, is architecture-agnostic and may be targeted in virtually any environment that supports the minimum build requirements of BLIS. The `generic` configuration uses a set of built-in, portable reference kernels (written in C99) that should work without modification on most, if not all, architectures. These reference kernels, however, should be expected to yield relatively low performance since they do not employ any architecture-specific (ie: instruction-level) optimizations. (Historical note: The `generic` configuration corresponds to the `reference` configuration of previous releases of BLIS.)

If you are a BLIS developer and wish to create your own configuration, either from scratch or using an existing configuration as a starting point, please read the [BLIS configuration guide](ConfigurationHowTo).

## Step 2: `make` configuration

This step should be somewhat familiar to many people who use open source software. To configure the build system, simply run:
```
  $ ./configure <configname>
```
where `<configname>` is the configuration sub-directory name you chose in [Step 1](BuildSystem#step-1-choose-a-framework-configuration) above. If `<configname>` is not given, a helpful message is printed reminding you to explicit specify a configuration name.

Alternatively, `configure` can automatically select a configuration based on your hardware:
```
  $ ./configure auto
```
However, as of this writing, only a limited number of architectures are detected. If the `configure` script is not able to detect your architecture, the `reference` configuration will be used. Thus, we recommend explicitly specifying your configuration, if at all possible.

Upon running configure, you will get output similar to the following. The exact output will depend on whether you cloned BLIS from a `git` repository or whether you obtained BLIS via a downloadable tarball from the [releases](https://github.com/flame/blis/releases) page.
```
  $ ./configure reference
  configure: checking whether we need to update the version file.
  configure: checking version file './version'.
  configure: found '.git' directory; assuming git clone.
  configure: executing git describe --tags.
  configure: got back 0.0.9-24-gda77e96.
  configure: truncating to 0.0.9-24.
  configure: updating version file './version'.
  configure: starting configuration of BLIS 0.0.9-24.
  configure: configuring with 'reference' configuration sub-directory.
  configure: no install prefix given; defaulting to '/u/field/blis'.
  configure: creating ./config.mk from build/config.mk.in
  configure: creating ./obj/reference
  configure: creating ./obj/reference/config
  configure: creating ./obj/reference/frame
  configure: creating ./lib/reference
  configure: mirroring ./config/reference to ./obj/reference/config
  configure: mirroring ./frame to ./obj/reference/frame
  configure: creating makefile fragment in ./config/reference
  configure: creating makefile fragment in ./frame
  configure: creating makefile fragment in ./frame/0
  configure: creating makefile fragment in ./frame/0/absqsc
  configure: creating makefile fragment in ./frame/0/addsc
  configure: creating makefile fragment in ./frame/0/copysc
  configure: creating makefile fragment in ./frame/0/divsc
  configure: creating makefile fragment in ./frame/0/fnormsc
  ...
```

By default, BLIS is configured so that later on, when you run `make install`, the library and header files will be installed in `$(HOME)/blis`. If you want them to be installed somewhere else, use the `-p <PREFIX>` option, where
`<PREFIX>` is the path to which you want to install:
```
  $ ./configure -p /some/other/path <configname>
```
Note that `configure` will create `lib` and `include/blis` directories inside `<PREFIX>` if they do not already exist.

One last note: for a complete list of supported `configure` options and arguments, run `configure` with the `-h` option:
```
  $ ./configure -h
```
The output from this invocation of `configure` should give you an up-to-date list of options and their descriptions.


## Step 3: Compilation

Once `configure` is finished, you are ready to instantiate (compile) BLIS into a library by running `make`:
```
  $ make
```
Running `make` will result in output similar to:
```
  Compiling frame/0/absqsc/bli_absqsc.c
  Compiling frame/0/absqsc/bli_absqsc_check.c
  Compiling frame/0/absqsc/bli_absqsc_unb_var1.c
  Compiling frame/0/addsc/bli_addsc.c
  Compiling frame/0/addsc/bli_addsc_check.c
  Compiling frame/0/addsc/bli_addsc_unb_var1.c
  Compiling frame/0/copysc/bli_copysc.c
  Compiling frame/0/copysc/bli_copysc_check.c
  Compiling frame/0/copysc/bli_copysc_unb_var1.c
  Compiling frame/0/divsc/bli_divsc.c
  Compiling frame/0/divsc/bli_divsc_check.c
  Compiling frame/0/divsc/bli_divsc_unb_var1.c
  Compiling frame/0/fnormsc/bli_fnormsc.c
  Compiling frame/0/fnormsc/bli_fnormsc_check.c
  Compiling frame/0/fnormsc/bli_fnormsc_unb_var1.c
```
If you want to see the individual command line invocations of the compiler, edit your configuration's `make_defs.mk` to contain:
```
  BLIS_ENABLE_VERBOSE_MAKE_OUTPUT=yes
```
or, you can temporarily override that value from the command line. Users may also find it convenient to use the following shorthand in the process:
```
  $ make V=1
```
Also, if you are compiling on a multicore system, you can get parallelism via:
```
  $ make -j<n>
```
where `<n>` is the number of jobs `make` is allowed to run simultaneously. Generally, you should limit `<n>` to p+1, where p is the number of processor cores on your system.


## Step 4: Installation

Toward the end of compilation, you should get output similar to:
```
  Compiling frame/util/randv/bli_randv.c
  Compiling frame/util/randv/bli_randv_unb_var1.c
  Compiling frame/util/sets/bli_sets.c
  Compiling frame/base/noopt/bli_dlamch.c (NOTE: optimizations disabled)
  Compiling frame/base/noopt/bli_lsame.c (NOTE: optimizations disabled)
  Compiling frame/base/noopt/bli_slamch.c (NOTE: optimizations disabled)
  Archiving lib/reference/libblis.a
```
Now you have a BLIS library sitting in the `lib/<configname>/` directory. To install the library and the header files associated with it, simply execute:
```
  $ make install
```
This installs copies of the library and header files, and also creates a symbolic link of the library archive for convenience:
```
  Installing libblis-0.0.9-24-reference.a into /home/field/blis/lib/
  Installing C header files into /home/field/blis/include/blis/
  Installing symlink libblis.a into /home/field/blis/lib/
```
This results in your `<PREFIX>` directory looking like:
```
  # Check the contents of '<PREFIX>'.
  $ ls -l /home/field/blis
  drwxr-xr-x 2 field dept 32768 Dec  6 14:19 include
  drwxr-xr-x 2 field dept  4096 Dec  6 14:19 lib
  # Check the contents of '<PREFIX>/include'.
  $ ls -l /home/field/blis/include
  drwxr-xr-x 2 field dept 45056 Dec  6 14:19 blis
  # Check the contents of '<PREFIX>/lib'.
  $ ls -l /home/field/blis/lib
  -rw-r--r-- 1 field dept 3919726 Dec  6 14:19 libblis-0.0.9-24-reference.a
  lrwxrwxrwx 1 field dept      31 Dec  6 14:19 libblis.a -> libblis-0.0.9-24-reference.a
```
If you were to build and install a new configuration or version of BLIS, `make` would update your `libblis.a` symbolic link automatically. This means that you don't need to use unwieldy names such as `libblis-0.0.9-24-reference.a` in your application's makefile. Rather, you can simply link to `libblis.a`. That way, you will always pull in the BLIS library that was most recently installed.

Note that BLIS header files are _always_ installed to `<PREFIX>/include/blis/` and thus will overwrite header files from a previous installation.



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
The above example assumes you will want to include BLIS definitions and function prototypes into your application via `#include blis.h`. (If you are only using the BLIS via the BLAS compatibility layer, including `blis.h` is not necessary.) Since BLIS headers are installed into a `blis` subdirectory of `<PREFIX>/include`, you must make sure that the compiler knows where to find the `blis.h` header file. This can be accomplished one of two ways:
  * Insert `#include "blis.h"` into your source code files and compile with `-I<PREFIX>/include/blis`. (This is the method assumed in the makefile example above.)
  * Insert `#include "blis/blis.h"` into your source code files and compile with `-I<PREFIX>/include`.

The makefile shown above a very simple example. If you need help linking your application to your BLIS library, please contact us through the [BLIS mailing lists](https://github.com/flame/blis#discussion).


### Cleaning out build products

If you want to remove various build products, you can use one of the `make` targets already defined for you in the BLIS Makefile:
```
  $ make clean
  Removing .o files from ./obj/reference.
  Removing .a files from ./lib/reference.
```
Executing the `clean` target will remove all binary object files and library builds from the `obj` and `lib` directories, respectively. Notice, though, that only object files for the current configuration are removed. Any other configurations' build products are left untouched.
```
  $ make cleanmk
  Removing makefile fragments from ./config/reference.
  Removing makefile fragments from ./frame.
```
The `cleanmk` target results in removal of all makefile fragments from the framework source tree. (Makefile fragments are named `.fragment.mk` and are generated at configure-time.) Makefile fragments are also removed from the configuration sub-directory, since the build system also compiles any source code residing there.
```
  $ make distclean
  Removing makefile fragments from ./config/reference.
  Removing makefile fragments from ./frame.
  Removing .o files from ./obj/reference.
  Removing .a files from ./lib/reference.
  Removing ./config.mk.
  Removing ./obj.
  Removing ./lib.
```
Running the `distclean` target is like saying, "Remove anything ever created by the build system." In addition to invoking `clean` and `cleanmk`, the `distclean` target removes the `config.mk` file as well as the top-level `obj` and `lib` directories.


## Uninstalling

Suppose you've been pulling in commits and rebuilding BLIS on a regular basis. You probably have accumulated many old library archives. You can conveniently remove all library archives in `<PREFIX>/lib` that do not match the current (most recent) build by invoking a special make target. Here, we assume 0.1.8-5 is the current installed build on an Intel Haswell system:
```
$ make uninstall-old
Removing libblis-0.1.8-1-haswell.a from /u/field/blis/lib/.
Removing libblis-0.1.8-2-haswell.a from /u/field/blis/lib/.
Removing libblis-0.1.8-3-haswell.a from /u/field/blis/lib/.
Removing libblis-0.1.8-4-haswell.a from /u/field/blis/lib/.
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