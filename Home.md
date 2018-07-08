Welcome to the blis wiki!

The following documents are present within the `docs` directory of the BLIS source distribution. We link to them here for your markdown-rendering convenience.

**Documents for everyone:**
- **[Build System](https://github.com/flame/blis/blob/master/docs/BuildSystem.md).** This document covers the basics of configuring and building BLIS libraries. Other topics such as installing and linking against BLIS, running basic checks/tests, and uninstalling are also covered.
- **[Testsuite](https://github.com/flame/blis/blob/master/docs/Testsuite.md).** This document describes how to run BLIS's highly parameterized and configurable test suite, walks through all of its options (general and operation-specific), and how to interpret the results. A brief explanation of the BLIS's netlib BLAS test drivers is also included.
- **[BLIS Typed API Reference](https://github.com/flame/blis/blob/master/docs/BLISTypedAPI.md).** Here we document the so-called "typed" (or BLAS-like) API. This is the API that many users who are already familiar with the BLAS will likely want to use. The other main API in BLIS, the object API, is not yet documented. However, you may find lots of example code for both the typed and object APIs in the [examples](https://github.com/flame/blis/tree/master/examples) directory included in the BLIS source distribution.
- **[Hardware Support](https://github.com/flame/blis/blob/master/docs/HardwareSupport.md).** This document maintains a table of supported microarchitectures, which includes the corresponding sub-configurations as well as the specific kernels supported for each type of hardware.
- **[Multithreading](https://github.com/flame/blis/blob/master/docs/Multithreading.md).** This document describes how to use the multithreading features of BLIS, the methods of requesting parallelism, and the underlying way that BLIS expresses parallelism within level-3 operations.
- **[Release Notes](https://github.com/flame/blis/blob/master/docs/ReleaseNotes.md).** This document tracks a summary of changes included with each new version of BLIS, along with contributor credits for key features.
- **[Frequently Asked Questions](https://github.com/flame/blis/blob/master/docs/FAQ.md).** If you have general questions about BLIS, please read this FAQ. If you can't find the answer to your question, please feel free to join the [blis-devel](http://groups.google.com/group/blis-devel) mailing list and post a question. We also have a [blis-discuss](http://groups.google.com/group/blis-discuss) mailing list that anyone can post to (even without joining). 

**Documents for github contributors:**
- **[Coding Conventions](https://github.com/flame/blis/blob/master/docs/CodingConventions.md).** Interested in contributing to BLIS? Please read this document before getting started so that you can format your code in accordance with BLIS's standards. (We won't turn away code contributions that are not 100% in compliance with these standards, but following these guidelines as much as possible will be sincerely appreciated by the project maintainers.)

**Documents for developers:**
- **[Kernels Guide](https://github.com/flame/blis/blob/master/docs/KernelsHowTo.md).** If you would like to learn more about the types of kernels that BLIS exposes, their semantics, the operations that each kernel accelerates, and various implementation issues, please read this guide. (It currently focuses on level-3 microkernels, though in the future the details of level-1v and -1f kernels will be filled in. In the meantime, if you would like to learn more about level-1v/-1f kernels, please find and study an existing implementation in the [kernels](https://github.com/flame/blis/blob/master/kernels) directory).
- **[Configuration Guide](https://github.com/flame/blis/blob/master/docs/ConfigurationHowTo.md).** If you would like to learn how to add new sub-configurations or configuration families, or are simply interested in learning how BLIS organizes its configurations and kernel sets, please read this thorough walkthrough of the configuration system. (NOTE: "configuration" in this context is not the same as the options given to the `configure` script, though the configuration is indeed specified/selected at the time that `configure` is run.




