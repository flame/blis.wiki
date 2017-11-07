## Introduction

**NOTE: This wiki is currently being rewritten. Please excuse the inconsistent/incomplete state. -FGVZ**

This wiki describes how to create, edit, and manage BLIS framework configurations. The target audience is primarily BLIS developers who write (or tinker with) BLIS kernels.

The [wiki](BuildSystem) for the BLIS build system introduces the concept of a BLIS [configuration](BuildSystem#Step_1:_Choose_a_framework_configuration). There are actually two types of configurations: sub-configuration and configuration families.

A _sub-configuration_ encapsulates all of the information needed to build BLIS for a particular microarchitecture. For example, the `haswell` configuration allows a user or developer to build a BLIS library that targets the Intel Haswell hardware. Such a sub-configuration typically includes optimized kernels as well as the corresponding cache and register blocksizes that allow those kernels to work well on the target hardware.

A _configuration family_ simply specifies a collection of other registered sub-configurations. For example, the `intel64` configuration allows a user or developer to build a BLIS library that includes several configurations, and hence supports multiple microarchitectures simultaneously. The appropriate configuration information (e.g. kernels and blocksizes) will be selected via some hardware detection heuristic (e.g. CPUID) at runtime. (Please be aware that as of this writing, support for configuration families is new. Please bear with us as we iron out any remaining kinks in the feature.)

Both of these configuration types are organized as directories of files, and then "registered" into a configuration registry file named `config_registry` in the top-level directory.

## Sub-configurations

A sub-configuration is represented by a sub-directory of the `config` directory in the top-level of the BLIS distribution:
```
$ ls config
amd64      cortexa15  excavator  intel64  old         power7       template
bgq        cortexa57  generic    knc      penryn      sandybridge  zen
bulldozer  cortexa9   haswell    knl      piledriver  steamroller
```
Let's inspect the `haswell` configuration as an example:
```
$ ls config/haswell
bli_cntx_init_haswell.c  bli_family_haswell.h  make_defs.mk
```
A sub-configuration usually contains just three files:
  * `bli_cntx_init_haswell.c`. This file contains the initialization function for a context targeting the hardware in question, in this case, Intel Haswell. A context, or `cntx_t` object, in BLIS encapsulates all of the hardware-specific information, including kernel function pointers and cache and register blocksizes, necessary to support all of the main computational operations in BLIS. The initialization function inside this file should be named the same as the filename (excluding `.c` suffix), which should begin with prefix `bli_cntx_init_` and end with the (lowercase) name of the sub-configuration. The context initialization function (in this case, `bli_cntx_init_haswell()`) is used internally by BLIS when setting up the global kernel structure--a mechanism for managing and supporting multiple microarchitectures simultaneously, so that the choice of which context to use can be deferred until the computational operation has begun execution. 
  * `bli_family_haswell.h`. This header file is `#included` only when the configuration in question, in this case `haswell`, was the target to `./configure`. This is where you would specify certain global parameters and settings. For example, if you wanted to specify custom implementations of `malloc()` and `free()`, this is where you would specify them. The file is oftentimes empty. (In the case of configuration families, the definitions in this file apply to the _entire_ build, and not any specific sub-configuration.) but for consistency, we support them for all configuration targets, whether they be singleton sub-configurations or configuration families.
  * `make_defs.mk`. This makefile fragment defines the compiler and compiler flags to use during compilation. Specifically, the values defined in this file are used whenever compiling source code specific to the sub-configuration (i.e., reference kernels and optimized kernels). If the sub-configuration is the target of `configure`, then these flags are also used to compile general framework code.

Providing these three components constitutes a complete sub-configuration. A more detailed walkthrough of each file will follow.

### bli_cntx_init_*.c

As mentioned above, the kernels used by a sub-configuration are specified in the `bli_cntx_init_` function. This function is flexible in that the context is typically initialized with a set of "reference" kernels. Then, the kernel developer overwrites the fields in the context that correspond to kernels that have optimized counterparts that should be used instead.

Let's use the following hypothetical function definition to guide our walkthrough.
```
#include "blis.h"

void bli_cntx_init_fooarch( cntx_t* cntx )
{
    blksz_t blkszs[ BLIS_NUM_BLKSZS ];

    // Set default kernel blocksizes and functions.
    bli_cntx_init_fooarch_ref( cntx );

    // -------------------------------------------------------------------------

    // Update the context with optimized native gemm micro-kernels and
    // their storage preferences.
    bli_cntx_set_l3_nat_ukrs
    (
      5,
      BLIS_GEMM_UKR,       BLIS_DCOMPLEX, bli_zgemm_fooarch_asm,       FALSE,
      BLIS_GEMMTRSM_L_UKR, BLIS_DCOMPLEX, bli_zgemmtrsm_l_fooarch_asm, FALSE,
      BLIS_GEMMTRSM_U_UKR, BLIS_DCOMPLEX, bli_zgemmtrsm_u_fooarch_asm, FALSE,
      BLIS_TRSM_L_UKR,     BLIS_DCOMPLEX, bli_ztrsm_l_fooarch_asm,     FALSE,
      BLIS_TRSM_U_UKR,     BLIS_DCOMPLEX, bli_ztrsm_u_fooarch_asm,     FALSE,
      cntx
    );

    // Update the context with optimized level-1f kernels.
    bli_cntx_set_l1f_kers
    (
      5,
      BLIS_AXPY2V_KER,    BLIS_DOUBLE, bli_daxpy2v_fooarch_asm,
      BLIS_DOTAXPYV_KER,  BLIS_DOUBLE, bli_ddotaxpyv_fooarch_asm,
      BLIS_AXPYF_KER,     BLIS_DOUBLE, bli_daxpyf_fooarch_asm,
      BLIS_DOTXF_KER,     BLIS_DOUBLE, bli_ddotxf_fooarch_asm,
      BLIS_DOTXAXPYF_KER, BLIS_DOUBLE, bli_ddotxaxpyf_fooarch_asm,
      cntx
    );

    // Update the context with optimized level-1v kernels.
    bli_cntx_set_l1v_kers
    (
      2,
      BLIS_AXPYV_KER, BLIS_DOUBLE, bli_daxpyv_fooarch_asm,
      BLIS_DOTV_KER,  BLIS_DOUBLE, bli_ddotv_fooarch_asm,
      cntx
    );

    // Initialize level-3 blocksize objects with architecture-specific values.
    //                                           s      d      c      z
    bli_blksz_init_easy( &blkszs[ BLIS_MR ],     8,     8,     8,     4 );
    bli_blksz_init_easy( &blkszs[ BLIS_NR ],     8,     4,     4,     4 );
    bli_blksz_init_easy( &blkszs[ BLIS_MC ],   128,   128,   128,   128 );
    bli_blksz_init_easy( &blkszs[ BLIS_KC ],   256,   256,   256,   256 );
    bli_blksz_init_easy( &blkszs[ BLIS_NC ],  4096,  4096,  4096,  4096 );

    // Update the context with the current architecture's register and cache
    // blocksizes (and multiples) for native execution.
    bli_cntx_set_blkszs
    (
      BLIS_NAT, 5,
      BLIS_NC, &blkszs[ BLIS_NC ], BLIS_NR,
      BLIS_KC, &blkszs[ BLIS_KC ], BLIS_KR,
      BLIS_MC, &blkszs[ BLIS_MC ], BLIS_MR,
      BLIS_NR, &blkszs[ BLIS_NR ], BLIS_NR,
      BLIS_MR, &blkszs[ BLIS_MR ], BLIS_MR,
      cntx
    );
}
```
_**Function name/signature.**_ This function always takes one argument, a pointer to a `cntx_t` object. As with the name of the file, it should be named with the prefix `bli_cntx_init_` followed by the lowercase name of the configuration--in this case, `fooarch`.

_**Blocksize object array.**_ The `blkszs` array definition is used later in the function and should generally be consistent (and unchanged) across all configurations.

_**Reference initialization.**_ The first function call, `bli_cntx_init_fooarch_ref()`, initializes the context `cntx` with function pointers to reference implementations of all of the kernels supported by BLIS. This function is automatically generated by BLIS for every sub-configuration enabled at configure-time. The function prototype is generated by a preprocessor macro in `frame/include/bli_arch_config.h`. (NOTE: This file needs to be updated when adding support for new configurations.)

_**Level-3 micro-kernels.**_ The second function call is to a variable argument function, `bli_cntx_set_l3_nat_ukrs()`, which updates `cntx` with five optimized double-precision complex level-3 micro-kernels. The first argument encodes the number of individual kernels being registered into the context. Every subsequent line, except for the last line, is associated with the registration of a single kernel, and each of these lines is independent of one another and can occur in any order, provided that the kernel parameters of each line occur in the same order--kernel ID, followed by datatype, followed by function name, followed by storage preference boolean (i.e., whether the micro-kernel prefers row storage). The last argument of the function call is the address of the context being updated, `cntx`. Notice that we are registering micro-kernels written for another type of hardware, `bararch`, because in our hypothetical universe `bararch` is very similar to `fooarch` and so we recycle the code between the two configurations. After the function returns, the context contains pointers to optimized double-precision complex micro-kernels. Note that the context will still contain reference micro-kernels for single-precision real and complex, and double-precision real computation, as those kernels were not updated. 

_Note:_ Currently, BLIS only allows the kernel developer to signal a preference (row or column) for `gemm` micro-kernels. The preference of the `gemmtrsm` and `trsm` micro-kernels can (and must) be set, but are ignored by the framework during execution.

_**Level-1f kernels.**_ The third function call is to another variable argument function, `bli_cntx_set_l1f_kers`. This function works very similar to `bli_cntx_set_l3_nat_ukrs()`, except that it expects a different set of kernel IDs (because now we are registering level-1f kernels) and it does not take a storage preference boolean. After this function returns, `cntx` contains function pointers to optimized double-precision real level-1f kernels. These kernels are written for `fooarch` specifically.

_**Level-1v kernels.**_ The fourth function call is to `bli_cntx_set_l1v_kers()`, which operates similarly to the `bli_cntx_set_l1f_kers()`, except here we are registering level-1v kernels. After the function returns, most kernels will continue to point to reference code, except double-precision real instances of `axpyv` and `dotv`.

For a complete list of kernel IDs, please see the definitions of `l3ukr_t`, `l1fkr_t`, `l1vkr_t` in [frame/include/bli_type_defs.h](https://github.com/flame/blis/blob/master/frame/include/bli_type_defs.h).

_**Setting blocksizes.**_ The next block of code initializes the `blkszs` array with register and cache blocksize values for each datatype. The values here are used by the level-3 operations that employ the level-3 micro-kernels we registered previously. We use `bli_blksz_init_easy()` when initializing only the primary value. If the auxiliary value needs to be set to a different value that the primary, `bli_blksz_init()` should be used instead, as in:
```
    bli_blksz_init_easy( &blkszs[ BLIS_MR ],     8,    24,     8,     4 );
    bli_blksz_init_easy( &blkszs[ BLIS_NR ],     8,     8,     4,     4 );
    bli_blksz_init     ( &blkszs[ BLIS_MC ],   128,   120,   128,   128,
                                               128,   160,   128,   128 );
    bli_blksz_init     ( &blkszs[ BLIS_KC ],   256,   336,   256,   256,
                                               256,   420,   256,   256 );
    bli_blksz_init_easy( &blkszs[ BLIS_NC ],  4096, 14400,  4096,  4096 );
```
Here, we use `bli_blksz_init()` to set different auxiliary (maximum) cache blocksizes for MC and KC.

_**Committing blocksizes.**_ Finally, we commit the values in `blkszs` to the context by calling the variable argument function `bli_cntx_set_blkszs`. This function call generally should be considered boilerplate and thus should not change.

_**Availability of kernels.**_ Note that any kernel made available to the `fooarch` configuration within `config_registry` may be referenced inside `bli_cntx_init_fooarch()`. In this example, we referenced `fooarch` kernels as well as kernels native to another configuration, `bararch`. Thus, the `config_registry` would contain a line such as:
```
fooarch: fooarch/fooarch/bararch
```
Interpreting the line left-to-right: the `fooarch` configuration family contains only itself, `fooarch`, but must be able to refer to kernels from its own kernel set (`fooarch`) as well as kernels belonging to the `bararch` kernel set.

### bli_family_*.h

This file is conditionally `#included` only for the configuration family targeted at configure-time. For example, if you run `./configure haswell`, `bli_family_haswell.h` will be `#included`, and if you run `./configure intel64`, `bli_family_intel64.h` will be `#included`. The header file is `#included` by [frame/include/bli_arch_config.h](https://github.com/flame/blis/blob/master/frame/include/bli_arch_config.h). (NOTE: This file needs to be updated when adding support for new configurations.)

This header file is oftentimes empty. This is because the parameters specified here usually work fine with their default values. However, there may be some configurations for which a kernel developer will wish to adjust some of these parameters. A description of these parameters follows.

_**Memory allocation functions.**_ BLIS allows the developer to customize the functions called for memory allocation for three different categories of memory: user, pool, and internal. The functions for user allocation are called any time the creation of a BLIS matrix or vector `obj_t` requires that a matrix buffer be allocated, such as via `bli_obj_create()`. The functions for pool allocation are called only when allocating/freeing blocks to the memory pools used to manage packed matrix buffers. The function for internal allocation are called by BLIS when allocating internal data structures, such as control trees. By default, the three pairs of parameters are defined via preprocessor macros as follows:
```
#define BLIS_MALLOC_USER   malloc
#define BLIS_FREE_USER     free

#define BLIS_MALLOC_POOL   malloc
#define BLIS_FREE_POOL     free

#define BLIS_MALLOC_INTL   malloc
#define BLIS_FREE_INTL     free
```
Any substitute for `malloc()` and `free()` defined by customizing these parameters must use the same function prototypes as the original functions. Namely:
```
void* malloc( size_t size );
void  free( void* p );
```
Furthermore, if a header file needs to be included, such as "my_malloc.h", it should be #included within the `bli_family_*.h` file (before `#defining` any of the `BLIS_MALLOC_` and `BLIS_FREE_` macros).

_**SIMD register file.**_ BLIS allows you to specify the number of SIMD registers available for use by your kernels, as well as the size (in bytes) of those registers. These values default to:
```
#define BLIS_SIMD_NUM_REGISTERS  16
#define BLIS_SIMD_SIZE           32
```
Currently, the only use of these values is to compute the maximum amount of temporary storage (typically allocated statically, on the function stack) that will be needed to hold a single micro-tile of any datatype (and for any induced method):
```
#define BLIS_STACK_BUF_MAX_SIZE  ( BLIS_SIMD_NUM_REGISTERS * BLIS_SIMD_SIZE * 2 )
```
These temporary buffers are used when handling edge cases (m % MR != 0 || n % NR != 0) within the macro-kernels, and also in the virtual kernels of various implementations of induced methods for complex matrix multiplication. It is **very important** that these values be set correctly; otherwise, you may experience undefined behavior as stack data is overwritten at run-time. A kernel developer may set `BLIS_SIMD_NUM_REGISTERS` and `BLIS_SIMD_SIZE`, which will indirectly affect `BLIS_STACK_BUF_MAX_SIZE`, or he may set `BLIS_STACK_BUF_MAX_SIZE` directly.

_**Memory alignment.**_ BLIS implements memory alignment internally, rather than rely on a function such as `posix_memalign()`, and thus it can provide aligned memory even with functions that adhere to the `malloc()` and `free()` API in the standard C library.
```
#define BLIS_SIMD_ALIGN_SIZE             BLIS_SIMD_SIZE
#define BLIS_PAGE_SIZE                   4096

#define BLIS_STACK_BUF_ALIGN_SIZE        BLIS_SIMD_ALIGN_SIZE
#define BLIS_HEAP_ADDR_ALIGN_SIZE        BLIS_SIMD_ALIGN_SIZE
#define BLIS_HEAP_STRIDE_ALIGN_SIZE      BLIS_SIMD_ALIGN_SIZE
#define BLIS_POOL_ADDR_ALIGN_SIZE        BLIS_PAGE_SIZE
```
The value `BLIS_STACK_BUF_ALIGN_SIZE` is used for temporary internal buffers, such as for output matrices to the micro-kernel when computing edge cases. (See [implementation notes](KernelsHowTo#implementation-notes-for-gemm) for the `gemm` micro-kernel for details.) This value defaults to `BLIS_SIMD_ALIGN_SIZE`, which defaults to `BLIS_SIMD_SIZE`.

The value `BLIS_HEAP_ADDR_ALIGN_SIZE` defines the alignment used when allocating memory via the `malloc()` function defined by `BLIS_MALLOC_USER`. Setting this value to `BLIS_SIMD_ALIGN_SIZE` may speed up certain level-1v and -1f kernels. 

The value `BLIS_HEAP_STRIDE_ALIGN_SIZE` defines the alignment used for so-called "leading dimensions" (i.e. column strides for column-stored matrices, and row strides for row-stored matrices) when creating BLIS matrices via the object-based API (e.g. `bli_obj_create()`). While setting `BLIS_HEAP_ADDR_ALIGN_SIZE` guarantees alignment for the first column (or row), creating a matrix with certain dimension values (_m_ and _n_) may cause subsequent columns (or rows) to be misaligned. Setting this value to `BLIS_SIMD_ALIGN_SIZE` may be desirable. Additional alignment may or may not be beneficial.

The value `BLIS_POOL_ADDR_ALIGN_SIZE` defines the alignment used when allocating blocks to the internal memory pools used to manage packing buffers. Any block of memory returned by the memory allocator is guaranteed to be aligned to this value. Aligning these blocks to the virtual memory page size (usually 4096 bytes) is standard practice.

### make_defs.mk

The `make_defs.mk` file primarily contains compiler and compiler flag definitions used by `make` when building a BLIS library. 

The format of the file is mostly self-explanatory. However, we will expound on the contents here, using the `make_defs.mk` file for the `haswell` configuration as an example:
```
# Declare the name of the current configuration and add it to the
# running list of configurations included by common.mk.
THIS_CONFIG    := haswell

ifeq ($(CC),)
CC             := gcc
CC_VENDOR      := gcc
endif

CPPROCFLAGS    := -D_POSIX_C_SOURCE=200112L
CMISCFLAGS     := -std=c99 -m64
CPICFLAGS      := -fPIC
CWARNFLAGS     := -Wall -Wno-unused-function -Wfatal-errors

ifneq ($(DEBUG_TYPE),off)
CDBGFLAGS      := -g
endif

ifeq ($(DEBUG_TYPE),noopt)
COPTFLAGS      := -O0
else
COPTFLAGS      := -O3
endif

CKOPTFLAGS     := $(COPTFLAGS)

ifeq ($(CC_VENDOR),gcc)
CVECFLAGS      := -mavx2 -mfma -mfpmath=sse -march=core-avx2
else
ifeq ($(CC_VENDOR),icc)
CVECFLAGS      := -xCORE-AVX2
else
ifeq ($(CC_VENDOR),clang)
CVECFLAGS      := -mavx2 -mfma -mfpmath=sse -march=core-avx2
else
$(error gcc, icc, or clang is required for this configuration.)
endif
endif
endif

# Store all of the variables here to new variables containing the
# configuration name.
$(eval $(call store-make-defs,$(THIS_CONFIG)))
```
_**Configuration name.**_ The first statement reaffirms the name of the configuration. The `THIS_CONFIG` variable is used later to attach the configuration name as a suffix to the remaining variables so that they can co-exist with variables read from other `make_defs.mk` files during multi-configuration builds. Note that if the configuration name defined here does not match the name of the directory in which `make_defs.mk` is stored, `make` will output an error when executing the top-level Makefile.

_**Compiler definitions.**_ Next, we set the values of `CC` and `CC_VENDOR`. The former is the name (or path) to the actual compiler executable to use during compilation. The latter is the compiler family. Currently, BLIS generally supports three compiler families: `gcc`, `clang`, and `icc`. `CC_VENDOR` is used when conditionally setting various variables based on the type of flags available--flags that might not vary across different versions or installations of the same compiler (e.g. `gcc-4.9` vs `gcc-5.0`, or `gcc` vs `/usr/local/bin/gcc`), but may vary across compiler families (e.g. `gcc` vs. `icc`). If the compiler you wish to use is in your `PATH` environment variable, `CC` and `CC_VENDOR` will usually contain the same value.

_**Basic compiler flags.**_ The variables `CPPROCFLAGS` and `CWARNFLAGS` should be assigned to C preprocessor flags and compiler warning flags, respectively, while `CPICFLAGS` should be assigned flags to enable position independent code (shared library) flags. Finally, `CMISCFLAGS` may be assigned any miscellaneous flags that do not neatly fit into any other category, such as language flags (BLIS requires at least partial compliance with C99) and 32-/64-bit flags. These four categories of flags are usually recognized across compiler families.

_**Debugging flags.**_ The `CDBGFLAGS` variable should be assigned flags needed to insert debugging symbols into the object code emitted by the compiler. Typically, this amounts to no more than the `-g` flag, but some compilers or situations may call for different (or additional) flags. This variable is set conditionally, only if `$(DEBUG_TYPE)`, which is set the by `configure` script, is not equal to `noopt`.

_**Optimization flags.**_ The `COPTFLAGS` variable should be assigned any flags relating to general compiler optimization. Usually this takes the form of `-O2` or `-O3`, but more specific optimization flags may be included as well, such as `-fomit-frame-pointer`. Note that, as with `CDBGFLAGS`, ``COPTFLAGS` is conditionally assigned based on the value of `$(DEBUG_TYPE)`. A separate `CKOPTFLAGS` variable tracks optimizations flags used when compiling kernels. For most configurations, `CKOPTFLAGS` is assigned as a copy of `COPTFLAGS`, but if the kernel developer needs different optimization flags to be applied when compiling kernel source code, `CKOPTFLAGS` should be set accordingly.

_**Vectorization flags.**_ The second-to-last block sets the `CVECFLAGS`, which should be assigned any flags that must be given to the compiler in order to enable use of vector instruction set needed or assumed by the kernel source code. Also, if you wish to enable automatic use of certain instruction sets (e.g. `-mfpmath=sse` for many Intel architectures), this is where you should set those flags. These flags often differ among compiler families, especially between `icc` and `gcc`/`clang`. 

_**Variable storage/renaming.**_ Finally, the last statement commits the variables defined in the file to "storage". That is, they are copied to variable names that contain `THIS_CONFIG` as a suffix. This allows the variables for one configuration to co-exist with variables of another configuration.


## Configuration families

A configuration family is represented similarly to that of a sub-configuration: a sub-directory of the `config` directory. Additionally, there are two types of families: singleton families and umbrella families.

A _singleton_ family simply refers to a sub-configuration. Every sub-configuration is a valid configuration family, and therefore every sub-configuration is a valid configuration target. (The `configure` script only targets configuration families.) 

An _umbrella_ family is the more interesting type of configuration family. These families are defined as collections of architecturally related sub-configurations. (Also, an umbrella family should always be named something different than any of its constituent sub-configurations.) BLIS provides a mechanism to define umbrella families so that users and developers can build a single instance of BLIS that supports multiple configurations, where some heuristic is used at runtime to choose among the configurations. For example, you may wish to deploy a BLIS library on a storage device that is shared among several computers, each of which is based on a different x86_64 microarchitecture.

For simplicity, throughout the remainder of this document we will refer to "umbrella families" as simply "families" while continuing to refer to "singleton families" as such. To the extent that any ambiguity may remain, context should clarify which type of family is germane to the discussion.

Let's inspect the `amd64` configuration family as an example:
```
$ ls config/amd64
bli_family_amd64.h  make_defs.mk
```
A configuration family contains a subset of the files contained within a sub-configuration: A `bli_family_*.h` header file and a `make_defs.mk` makefile fragment:
  * `bli_family_amd64.h`. This header file is `#included` only when the configuration family in question, in this case `amd64`, was the target to `./configure`. The file serves a similar purpose as with sub-configurations--a place to define various parameters, such as those relating to memory allocation and alignment. However, in the context of configuration families, the uniqueness of this file makes a bit more sense. Importantly, the definitions in this file will be affect **all** sub-configurations within the family. Thus, it is useful to think of these as "global" parameters. For example, if custom implementations of `malloc()` and `free()` are specified in the `bli_family_amd64.h` file, these implementations will be used for every sub-configuration member of the `amd64` family. (The configuration registry, `config_registry`, specifies each configuration family's membership.) As with sub-configurations, this file may be empty, in which case reasonable defaults are selected by the framework.
  * `make_defs.mk`. This makefile fragment defines the compiler and compiler flags in a manner identical to that of sub-configurations. However, these configuration flags are used when compiling source code that is not specific to any one particular sub-configuration. (The build system compiles a set of reference kernels and optimized kernels for each sub-configuration, during which it uses flags read from the individual sub-configurations' `make_defs.mk` files. By contrast, the general framework code is compiled once--using the flags read from the family's `make_defs.mk` file--and executed by all sub-configurations.)

With these two files defined and present, the configuration family is properly constituted and ready to be registered within the configuration registry.

## Configuration registry

The configuration registry is the official place for declaring a sub-configuration or configuration family. Unless a configuration (singleton or family) is declared within the registry, `configure` will not accept it as a valid configuration target at configure-time.

Before describing the syntax and semantics of the registry, we'll first briefly describe three types of information we wish to encode into the registry:

_**Configuration list.**_ First and foremost, the registry needs to enumerate the registered sub-configurations. That is, it needs to list the sub-configurations that are available to be targeted by `configure`. The registry also needs to specify configuration family membership--that is, the families to which those sub-configurations belong.

_**Kernel list.**_ Next, the registry needs to specify the list of kernel sets that will be needed by each sub-configuration, and by proxy, each configuration family. It's easy to think of different configurations as corresponding to different microarchitectures, and that generally holds true. It might also be tempting to think of each microarchitecture as having its own set of kernels. However, in practice, we find that many microarchitectures' kernels are identical to those of a previous microarchitectural revision. Thus, sometimes a sub-configuration will wish to simply use a kernel set that is native to a different configuration. In these cases, there is not a one-to-one mapping of sub-configuration names to kernel set names, and therefore the configuration registry must separately specify the kernel sets needed by any sub-configuration or configuration family.

_**Kernel-to-configuration map.**_ Lastly, and most subtly, for each kernel set in the kernel list, the registry needs to specify the sub-configuration(s) that depend on the kernel set. Notice that the kernel list can be obtained by mapping sub-configurations to kernel sets they require. This kernel-to-configuration map tracks the reverse dependency and helps us answer: for any given kernel set, which sub-configurations caused the kernel set to be pulled into the build? This mapping is needed when determining which sub-configuration's compiler flags (as defined in its `make_defs.mk` file) to use when compiling that kernel set. The most obvious solution to this problem would have been to associate compiler flags with the individual kernel sets. However, given the desire to share kernel sets among sub-configurations, we needed the flexibility of applying different compiler flags to any given kernel set based on the sub-configuration that would be utilizing the kernel set. In the case that multiple sub-configurations pull in the same kernel set, a set of heuristics is used to choose between the sub-configurations so that a single set of compiler flags can be chosen.

### Walkthrough

The configuration registry exists as a human-readable file, `config_registry`, located at the top-level of the BLIS distribution. What follows is an example of a `config_registry` file that is based on actual contents in a BLIS commit recent as of this writing. Note that lines containing only whitespace are ignored. Furthermore, any characters that appear after (and including) a `#` are treated as comments and also ignored.
```
#
# config_registry
#

# Processor families.
intel64:     haswell sandybridge penryn
amd64:       zen excavator steamroller piledriver bulldozer
arm32:       cortexa9 cortexa15

# Intel architectures.
haswell:     haswell
sandybridge: sandybridge
penryn:      penryn
knl:         knl

# AMD architectures.
zen:         zen/haswell/sandybridge
excavator:   excavator/piledriver
steamroller: steamroller/piledriver
piledriver:  piledriver
bulldozer:   bulldozer

# ARM architectures.
cortexa9:    cortexa9/armv7a
cortexa15:   cortexa15/armv7a
cortexa57:   cortexa57/armv8a

# Generic architectures.
generic:     generic
```
Generally speaking, the registry can be thought of as defining a very simple grammar. (However, as you'll soon see, there are nuances that are un-grammar-like.) The registry can contain two kinds of lines. The first type defines a singleton configuration family. For example, the line
```
haswell:     haswell
```
defines a configuration family `haswell` (the left side of the `:`) as containing only itself: the sub-configuration by the same name, `haswell` (the right side of the `:`). When singleton families are defined in this way, it implicitly pulls in the kernel set by the same name as the sub-configuration (in this case, `haswell`). More specifically, it depends on the kernels residing in the `kernels/haswell` subdirectory.

The second type of line defines an umbrella configuration family. For example, the line
```
intel64:     haswell sandybridge penryn
```
defines the configuration family `intel64` as containing the `haswell`, `sandybridge`, and `penryn` sub-configurations as members (technically speaking, it is more accurate to think of the family as containing singleton families rather than their corresponding sub-configurations). Thus, if the user runs `./configure intel64`, the library will be built to support all sub-configurations within the family.

Some sub-configurations, for various reasons, do not rely on their own set of kernels and instead use the kernel set that is native to another sub-configuration. For example, the `excavator` and `steamroller` configurations each correspond to hardware that is very similar to the hardware targeted by the `piledriver` configuration, and thus the the former two configurations rely on kernels written for the latter configuration. We denote this kernel dependency with a `/` character:
```
excavator:   excavator/piledriver
steamroller: steamroller/piledriver
```
Here, the first line (reading from left-to-right) defines the `excavator` singleton family as containing only itself, the `excavator` sub-configuration, and that this sub-configuration must have access to the `piledriver` kernel set. The second line defines the `steamroller` singleton family in a similar manner. 

**NOTE:** Specifying non-native kernel sets via the `/` character is only allowed when defining singleton configuration families. They may NOT appear in the definitions of umbrella families! If an umbrella family includes a sub-configuration that requires non-native kernels, this will be accounted for during the parsing of the `config_registry` file by first searching for and processing all singleton family definitions.

Sometimes, a sub-configuration may need access to more than one kernel set. If additional kernel sets are needed, they should be listed with additional `/` characters:
```
zen:         zen/haswell/sandybridge
```
The line above defines the zen singleton family as containing only itself, the `zen` sub-configuration, and that this sub-configuration must have access to the `haswell` kernel set as well as the `sandybridge` kernel set. What if the `zen` sub-configuration has a few native kernels that it must access as well? In this case, it would need to be annotated explicitly as:
```
zen:         zen/zen/haswell/sandybridge
```  
This line (which is hypothetical and does not appear in the above example) defines the zen singleton family in terms of only the `zen` sub-configuration, and provides that sub-configuration access to `zen`, `haswell`, and `sandybridge` kernel sets.

Notice that while kernel sets usually correspond to a sub-configuration, they do not always. For example, while the `armv7a` and `armv8a` kernel sets are referenced in the example, there do not exist any registered sub-configurations by those names. However, the kernel directories exist and the kernel sets appear in the definitions of a few `cortex` singleton families.


### Printing the configuration registry lists

The configuration list, kernel list, and kernel-to-configuration map are constructed internally by `configure`, but these structures can be inspected by running `configure` with the `-c` (which is the short form of `--show-config-lists`) option. This can be useful as a sanity check to make sure `configure` is properly parsing and interpreting the `config_registry` file.

The first thing printed is the configuration list:
```
$ ./configure -c amd64
configure: reading configuration registry...done.
...
configure: configuration list:
configure:   amd64: zen excavator steamroller piledriver bulldozer
configure:   arm32: cortexa9 cortexa15
configure:   bulldozer: bulldozer
configure:   cortexa15: cortexa15
configure:   cortexa57: cortexa57
configure:   cortexa9: cortexa9
configure:   excavator: excavator
configure:   generic: generic
configure:   haswell: haswell
configure:   intel64: haswell sandybridge penryn
configure:   knl: knl
configure:   penryn: penryn
configure:   piledriver: piledriver
configure:   sandybridge: sandybridge
configure:   steamroller: steamroller
configure:   zen: zen
```
This simply lists the sub-configurations associated with each defined configuration family (singleton or umbrella). 

Next, the kernel list is printed:
```
configure: kernel list:
configure:   amd64: haswell sandybridge piledriver bulldozer 
configure:   arm32: armv7a 
configure:   bulldozer: bulldozer
configure:   cortexa15: armv7a
configure:   cortexa57: armv8a
configure:   cortexa9: armv7a
configure:   excavator: piledriver
configure:   generic: generic
configure:   haswell: haswell
configure:   intel64: haswell sandybridge penryn
configure:   knl: knl
configure:   penryn: penryn
configure:   piledriver: piledriver
configure:   sandybridge: sandybridge
configure:   steamroller: piledriver
configure:   zen: haswell sandybridge
```
This shows the kernel sets that are pulled in by each configuration family. For singleton families, this is specified in a straightforward manner via the `/` character described [in the previous section](ConfigurationHowTo#Walkthrough). For umbrella families, this is determined indirectly by looking up the definitions of the singleton families that are members of the umbrella family.

Next, the full kernel-to-config map is printed:
```
configure: kernel-to-config map:
configure:   bulldozer: bulldozer
configure:   haswell: zen
configure:   piledriver: excavator steamroller piledriver
configure:   sandybridge: zen
```
For each of the kernel sets required of the selected configuration family above, the kernel-to-config map shows the sub-configurations that required that kernel set. Notice that sometimes a single kernel set may be pulled in by more than one sub-configuration, as with the `piledriver` kernel set.

Lastly, we print a version of the kernel-to-config map in which we've used a  selected a single sub-configuration for each kernel set in the map:
```
configure: kernel-to-config map (chosen pairs):
configure:   bulldozer:bulldozer
configure:   haswell:zen
configure:   piledriver:piledriver
configure:   sandybridge:zen
```
This variant of the kernel-to-config map is formatted as a series of "sub-configuration:kernel-set" pairs. These pairs are used during the processing of the top-level `Makefile` to determine which sub-configuration's compiler flags should be used when compiling the source code within each kernel set.






***
***
***


Different configurations were authored by different developers. To look up who contributed each BLIS configuration (and/or its associated kernels) please see the `CREDITS` file in the top-level directory. You may contact these and other developers via the [blis-devel](http://groups.google.com/group/blis-devel) mailing list. Although you may also contact these individuals directly if you have their contact info, we encourage you to use the mailing list to foster discussion and keep everyone in the loop.

## Creating a framework configuration

For the remainder of this document, we will assume you are creating a new configuration, which will allow us the opportunity to explain all aspects of the configuration. However, you also find this document useful even if you are using or modifying an existing configuration.

Creating a basic BLIS configuration is easy: simply make a copy of an existing configuration. Which directory you make a copy of depends on what kind of configuration you want to create:
  * If you want to tweak or experiment with an existing optimized configuration (for example, the `sandybridge` configuration), start with a copy of that configuration.
  * If you want to create a new configuration, we recommend starting with a copy of the `template` configuration.

Let's begin by creating a new configuration named `mynewconfig`:

```
  $ cp -r template mynewconfig
  $ ls
  bgq         loongson3a  mynewconfig  power7     sandybridge
  dunnington  mic         piledriver   reference  template
```

So, we now have a new configuration directory, `mynewconfig`. Let's inspect the contents:

```
  $ cd mynewconfig
  $ ls
  bli_config.h  bli_kernel.h  kernels  make_defs.mk
```

### `template` configuration and kernels

Before we continue, let us briefly discuss the `template` configuration. The `template` configuration is similar to the `reference` configuration in that it contains basic default settings that should work on most systems. However, unlike the `reference` configuration, the `template` configuration contains a subdirectory of ready-to-edit kernel implementations (located in `kernels`, shown above), written portably in C99. For each kernel operation, one datatype flavor (usually double-precision real or complex) is explicitly implemented to serve as a basic example of how to write the kernel in question. (The other datatype flavors simply call the corresponding reference kernel.) Also, for your convenience, each of the chosen explicitly coded kernel functions contains extensive in-code comments and documentation. However, for the most up-to-date documentation, please refer to the [BLIS Kernels guide](KernelsHowTo).

The idea now is to edit each of the three files shown above (`bli_config.h`, `bli_kernel.h`, and `make_defs.mk`) so that they encode the desired characteristics of our BLIS library.

## Configuration components

We will not walk through each of the three configuration files to discuss its contents and role in defining the BLIS configuration.





### `bli_kernel.h`

This file defines C preprocessor macros associated with the various kernels and micro-kernels. Specifically, the primary function of this file is to define:
  * the cache and register blocksizes used to partition (block) through and pack (reformat) the matrix operands of level-3 operations;
  * the names of the kernel functions.

**IMPORTANT**: Any definition that is not `#define`d in `bli_kernel.h` will be set to a default value by the framework. For example, if you look at the `bli_kernel.h` in the `reference` configuration, the file is empty because that configuration uses only default values.

The `template` configuration defines its kernels in terms of `template` kernel implementations, most of which simply call built-in reference kernels (while the rest are defined as reference-like implementations that serve as examples). If you end up writing your own optimized kernels for some operation(s), be sure to enable their use by specifying their names within the appropriate section of the `bli_kernel.h` file.

As with the previous section on `bli_config.h`, we will describe the main sections here.

_**Level-3 register blocksizes.**_ The `bli_kernel.h` header file defines a pair of register blocksizes, _MR_ and _NR_, for each datatype. For example, the register blocksizes for double-precision real computation may be defined as:
```
    #define BLIS_DEFAULT_MR_D              8
    #define BLIS_DEFAULT_NR_D              4
```
These values are specific to the level-3 micro-kernels that are used by the configuration and are chosen when the micro-kernels are written. The header file also defines _packing_ register blocksize:
```
    #define BLIS_PACKDIM_MR_D              8
    #define BLIS_PACKDIM_NR_D              4
```
These values determine _PACKMR_ and _PACKNR_, which serve as "leading dimensions" of the packed micro-panels that are passed into the micro-kernel. Oftentimes, _PACKMR = MR_ and _PACKNR = NR_, and thus the developer does not typically need to set these values manually. (See the [implementation notes for gemm](KernelsHowTo#Implementation_Notes_for_gemm) in the BLIS Kernel guide for more details on these topics.)

A third value, _KR_, is also defined for each datatype:
```
    #define BLIS_DEFAULT_KR_D              1
```
_KR_ is used by BLIS only when determining how much zero-padded space is needed in the _k_ dimension when packing blocks of matrices `A` and `B`. If _KR_ > 1, then the packing function will insert _k % KR_ columns or rows of zeros in these packed matrices. When _KR = 1_, as is typically the case, no zero-padding is inserted in the _k_ dimension. The reason zero-padding is usually not needed in the _k_ dimension is that most `gemm` micro-kernels handle micro-panels of arbitrary length. If instead the micro-kernel were written such that it could only be used with micro-panels whose lengths were multiples of, say, the micro-kernel's loop unrolling factor _u_, then the developer would need to set _KR = u_. This tells the packing function to insert zeros at the far edges of the micro-panels when _k_ is not a whole multiple of _u_.


_**Level-3 cache blocksizes.**_ The configuration's cache blocksizes, _MC_, _NC_, and _KC_, are defined for each datatype. For example, the cache blocksizes for double-precision real computation may be defined as:
```
    #define BLIS_DEFAULT_MC_D              64
    #define BLIS_DEFAULT_KC_D              128
    #define BLIS_DEFAULT_NC_D              4096
```
Each cache blocksize has a corresponding maximum value:
```
    #define BLIS_MAXIMUM_MC_D              (BLIS_DEFAULT_MC_D + BLIS_DEFAULT_MC_D/4)
    #define BLIS_MAXIMUM_KC_D              (BLIS_DEFAULT_KC_D + BLIS_DEFAULT_KC_D/4)
    #define BLIS_MAXIMUM_NC_D              (BLIS_DEFAULT_NC_D + BLIS_DEFAULT_NC_D/4)
```
The maximum cache blocksizes are a convenient and portable way of smoothing performance of the level-3 operations when computing with a matrix operand that is just slightly larger than a multiple of the default cache blocksize in that dimension. For example, suppose we are going to execute BLIS's `gemm` operation (in double-precision real arithmetic) using the cache blocksizes shown above, and suppose that the _m_ dimension is 200. The optimal blocksize of 64 would be used three times, leaving a very small remainder (edge case) of 8. Since 8 is much smaller than the optimal value of 64, we may observe a degradation in performance for problem sizes of _m = 200_. We can solve this problem by merging the "edge case" iteration into the second-to-last iteration, such that the cache blocksizes used are 64, 64, and finally 72. The maximum cache blocksizes allow the developer to specify the _maximum_ size of the edge case such that it may still be merged with the neighboring iteration; if the edge case exceeds this maximum, then the edge case is _not_ merged and instead it is computed upon in separate iteration. In the code we show above, we have commented out expressions that would allow up to a 25% increase in all of the default cache blocksizes.

_**Level-2 cache blocksizes.**_ Similar to the level-3 cache blocksizes, BLIS also allows the developer to specify cache blocksizes for level-2 operations. For example, the cache blocksizes for double-precision real computation may be defined as:
```
    #define BLIS_DEFAULT_M2_D           1000
    #define BLIS_DEFAULT_N2_D           1000
```
These values induce matrix and vector blocking for level-2 operations when the problem size exceeds the specified certain value(s).

**NOTE**: Cache blocking is temporarily disabled in BLIS. If you really need this feature for level-2 operations, please contact us on the [blis-devel](https://groups.google.com/d/forum/blis-devel) mailing list and tell us about your application.


_**Level-1f fusing factors.**_ [Several level-2 operations](KernelsHowTo#level-1v-1f-dependencies-for-level-2-operations) may be implemented in terms of level-1f (fused) operations. These fused operations are characterized by sequences of level-1v operations that are fused at the register-level to avoid certain redundant memory operations. For three of the level-1f kernels--`axpyf`, `dotxf`, and `dotxaxpyf`--the number of level-1v operations fused together is implementation-dependent, and called the _fusing factor_. The fusing factors are usually directly related to the number of registers available, and specified on a per datatype basis.
```
    #define BLIS_DEFAULT_AF_D          4   // axpyf fusing factor
    #define BLIS_DEFAULT_DF_D          4   // dotxf fusing factor
    #define BLIS_DEFAULT_XF_D          2   // dotxaxpyf fusing factor
```


_**Level-3 micro-kernel definitions.**_ There are five sets of function names for the level-3 micro-kernels, one for each type of kernel. Here, we show the double-precision real flavor of each kernel being set to optimized function names.
```
    #define BLIS_DGEMM_UKERNEL         bli_dgemm_opt_mxn
    #define BLIS_DGEMMTRSM_L_UKERNEL   bli_dgemmtrsm_l_opt_mxn
    #define BLIS_DGEMMTRSM_U_UKERNEL   bli_dgemmtrsm_u_opt_mxn
    #define BLIS_DTRSM_L_UKERNEL       bli_dtrsm_l_opt_mxn
    #define BLIS_DTRSM_U_UKERNEL       bli_dtrsm_u_opt_mxn
```

_Note:_ As discussed previously in the [template configuration and kernels](ConfigurationHowTo#template_configuration_and_kernels) section, the `template` configuration defines all kernels to use template kernel implementations. Despite the "`opt`" substring in their names, these kernel implementations simply call built-in reference (or reference-like) kernels. As you gradually transform these template implementations into optimized codes, you may decide to change their default function names from `<operation>_opt_mxn` to something else. If you do decide to use a different name for one or more of your micro-kernel functions, don't forget to change the corresponding definitions above (e.g. `BLIS_DGEMM_UKERNEL`) to enable use of your optimized micro-kernels.

_Note:_ Some developers name micro-kernel functions according to their corresponding values of _MR_ and _NR_ so they easily remember which register blocksizes are assumed by each micro-kernel:
```
    void bli_sgemm_opt_8x4( ... );
    void bli_dgemm_opt_4x4( ... );
    void bli_cgemm_opt_4x2( ... );
    void bli_zgemm_opt_2x2( ... );
```

The framework assumes by default that the `gemm` micro-kernels prefer to access elements of matrix C by contiguous columns. That is to say, the framework assumes that the `gemm` micro-kernels are able to more efficiently update C when the matrix is stored such that column elements are contiguous. If any or all of the `gemm` micro-kernels perform better when C is stored by contiguous rows, you can set a macro to indiciate this preference. For example, if you have a double-precision real `gemm` micro-kernel with a contiguous row preference, you would simply add the line:
```
    #define BLIS_DGEMM_UKERNEL_PREFERS_CONTIG_ROWS
```
If, on the other hand, your `gemm` micro-kernel prefers contiguous columns, no additional macro is needed (since this preference is assumed by default). By informing the framework of your micro-kernels' preferred storage format of C, it can perform a minor optimization at run-time that will ensure the micro-kernel preference is honored, if at all possible.

_Note:_ Currently, the framework only allows the kernel developer to signal a preference (row or column) for `gemm` micro-kernels. The preference of the `gemmtrsm` and `trsm` micro-kernels may not be indicated at this time.

_**Level-1m kernel definitions.**_ In BLIS, the `packm` operation packs a submatrix to contiguous storage in preparation for computation with the micro-kernel. The BLIS framework isolates kernels to `packm` operation, such that kernel is called on time for each micro-panel that is packed as part of a larger packed matrix. The function names for these micro-kernels are defined in this section.
```
    #define BLIS_DPACKM_2XK_KERNEL     bli_dpackm_ref_2xk
    #define BLIS_DPACKM_4XK_KERNEL     bli_dpackm_ref_4xk
    #define BLIS_DPACKM_6XK_KERNEL     bli_dpackm_ref_6xk
    #define BLIS_DPACKM_8XK_KERNEL     bli_dpackm_ref_8xk
    ...
```
Most developers will not need to provide custom definitions for packm micro-kernels, even when optimizing level-3 micro-kernels for high performance.


_**Level-1f kernel definitions.**_ Similar to the section on level-3 micro-kernel definitions discussed previously, this section defines function names for the level-1f fused kernels:
```
    #define BLIS_DAXPY2V_KERNEL        bli_daxpy2v_opt
    #define BLIS_DDOTAXPYV_KERNEL      bli_ddotaxpyv_opt
    #define BLIS_DAXPYF_KERNEL         bli_daxpyf_opt
    #define BLIS_DDOTXF_KERNEL         bli_ddotxf_opt
    #define BLIS_DDOTXAXPYF_KERNEL     bli_ddotxaxpyf_opt
```
The `template` configuration's level-1f kernels are each implemented either as simple C99, or as a call to the reference implementation (which is also implemented in C99). If you choose to optimize `axpyf`, `dotxf`, and/or `dotxaxpyf`, don't forget to specify their fusing factors (as previously discussed).

_**Level-1v kernel definitions.**_ While they are often not utilized, BLIS also defines kernels for level-1v operations. The base names for such kernels are defined in this section:
```
    #define BLIS_DADDV_KERNEL          bli_daddv_opt
    #define BLIS_DAXPYV_KERNEL         bli_daxpyv_opt
    #define BLIS_DCOPYV_KERNEL         bli_dcopyv_opt
    #define BLIS_DDOTV_KERNEL          bli_ddotv_opt
    #define BLIS_DDOTXV_KERNEL         bli_ddotxv_opt
    #define BLIS_DINVERTV_KERNEL       bli_dinvertv_opt
    #define BLIS_DSCALV_KERNEL         bli_dscalv_opt
    #define BLIS_DSCAL2V_KERNEL        bli_dscal2v_opt
    #define BLIS_DSETV_KERNEL          bli_dsetv_opt
    #define BLIS_DSUBV_KERNEL          bli_dsubv_opt
    #define BLIS_DSWAPV_KERNEL         bli_dswapv_opt
```
Most developers leave these definitions undefined; the only exception would perhaps be `axpyv` and `dotv`/`dotxv`, since they are used in [some level-2 operations](KernelsHowTo#level-1v-1f-dependencies-for-level-2-operations) and thus their optimization may be desirable to some (though definitely not all) users.


### `make_defs.mk`


### Configuration checklist

Before running the `configure` script with your new configuration, make sure that the following tasks have been completed:
  * `config/<configname>` exists and is a directory, where `<configname>` is the name of the configuration you wish to use when building a BLIS library.
  * `config/<configname>/bli_config.h` exists and contains the appropriate definitions (to override defaults).
  * `config/<configname>/bli_kernel.h` exists and contains the appropriate kernel definitions, including cache and register blocksizes.
  * `config/<configname>/make_defs.mk` exists and contains the required build definitions, such as your choice of compiler and compiler flags.
  * `config/<configname>/<kernel_dir>` exists and is either a symbolic link to a directory **or** an actual directory of kernels and kernel headers. If you are just compiling a reference implementation of BLIS, this symbolic link is not needed.

Once the configuration sub-directory exists and is complete, you are ready to run the `configure` script, as described in [Step 2 of the BLIS build system wiki](BuildSystem#step-2-make-configuration).


## Further Development Topics

### Switching configurations

The BLIS build system was designed to allow a developer to work with multiple framework configurations simultaneously. For example, the build system allows you to create a configuration that is oriented towards debugging and then another similar configuration that requests various kinds of compiler optimizations. Or, you might have yet another configuration to test out a new kernel that you just wrote. All of these configurations can co-exist together in the `config` directory. (The BLIS build system will **never** delete any of these directories, not even when executing a full clean via `make distclean`.) And switching between these configurations is easy; simply run `./configure <configname>`, where `<configname>` is the configuration you want to switch to. The script will prepare the build system for compiling for that configuration. If you are ever unsure which configuration is "active", simply run:

```
  $ make showconfig
  Current configuration is 'reference', located in './config/reference'
```

This will tell you the current configuration, which is stored in the `config.mk` file.

Another benefit to configuration switching is that a previous configuration's object files are saved from the previous build. For example, suppose you configure a configuration named `debug`. You run 'make' followed by `make install`. You use that debug-enabled library for a while and then you create a configuration named `opt`, which is the same configuration in optimized form. You compile, install, and test that library. But then you want to return to developing with the `debug` configuration. Simply run `./configure debug` again to switch to the `debug` configuration. If you haven't run any of the `clean` targets in the interim, the previously created object files for the `debug` configuration will still be there (inside `./obj/debug`). If you change a `.c` source file (not a header file; see [header dependencies](ConfigurationHowTo#header-dependencies) section below), you won't have to recompile the whole library. Rather, only the source files that changed since the previous configuration and compilation will need to be recompiled.

### Header dependencies

Due to the way the BLIS framework handles header files, **any** change to **any** header file will result in the entire library being rebuilt. This policy is in place mostly out of an abundance of caution. If two or more files use definitions in a header that is modified, and one or more of those files somehow does not get recompiled to reflect the updated definitions, you could end up sinking hours of time trying to track down a bug that didn't ever need to be an issue to begin with. Thus, to prevent developers (including the framework developer(s)) from shooting themselves in the foot with this problem, the BLIS build system recompiles **all** object files if any header file is touched. We apologize for the inconvenience this may cause.

### Still have questions?

If you have further questions about BLIS configurations, please do not hesitate to contact the BLIS developer community. To do so, simply join and post to the [blis-devel](http://groups.google.com/group/blis-devel) mailing list.
***
