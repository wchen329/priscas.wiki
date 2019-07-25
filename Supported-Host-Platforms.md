# Base System Requirements
The base MIPS Tools should be able to be ran easily through the MIPS Tools shell on modern Microsoft Windows systems and most UNIX-like systems. MIPS Tools will also have a GUI called MIPS Tools SIMui and this would run officially only on Microsoft Windows systems. However, it may be possible to run on UNIX systems through WINE or perhaps compilation through Mono.
## MIPS Tools Core and Shell
* x86 Personal Computer
* If Compiling from Source:
   * GCC 4.x
   * MSVC 2010 or newer
   * for the time being Clang is not support (but will be in the the feature)

## simUI Additional Requirements
* Qt5 Runtime Libraries (the Windows installer includes these)
* If Compiling from Source:
   * Qt toolchain (qmake, etc.)
   * For UNIX use a *-gcc spec.

# Operating Systems
The following table shows a list of **official** host operating system platforms being targeted.

| Operating System Name | Version(s) | Release Name |
| --- | --- | --- |
| Debian | 10.x | Buster | 
| openSUSE | Leap 15.x | - |
| FreeBSD | 11.x, 12.x | - |
| Microsoft Windows | NT 5.1, 5.2, 6.x, 10.x | XP, XP x64 and 2003, Vista, 7, 8, 8.1, 10 |