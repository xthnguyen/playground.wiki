# Compile Flags
**Project: Chromium**

`#if defined(OS_POSIX)`

`#define BUILDFLAG_INTERNAL_IS_POSIX() (1)`

`#else`

`#define BUILDFLAG_INTERNAL_IS_POSIX() (0)`

`#endif`

Then in https://chromium.googlesource.com/chromium/src/build/+/refs/heads/main/buildflag.h

`#define BUILDFLAG_CAT_INDIRECT(a, b) a ## b`

`#define BUILDFLAG_CAT(a, b) BUILDFLAG_CAT_INDIRECT(a, b)`

`#define BUILDFLAG(flag) (BUILDFLAG_CAT(BUILDFLAG_INTERNAL_, flag)())`


Now a check can go like

`#if BUILDFLAG(ENABLE_FOO)`

     `...`

`#endif`
