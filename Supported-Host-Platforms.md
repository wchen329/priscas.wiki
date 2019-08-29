# Base System Requirements
The base PRISCAS should be able to be ran easily through the PRISCAS Shell on modern Microsoft Windows systems and most UNIX-like systems. simUI requires Qt support.

## PRISCAS Core and Shell
* x86 Personal Computer
* If Compiling from Source:
   * GCC 4.x
   * MSVC 2010 or newer
   * for the time being Clang is not support (but will be in the feature)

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
| FreeBSD* | 11.x, 12.x | - |
| Microsoft Windows | NT 5.1, 5.2, 6.x, 10.x | XP, XP x64 and 2003, Vista, 7, 8, 8.1, 10 |

\* simUI is not yet supported

## Macintosh Support
Mac OS X is a certified UNIX operating system and has native Qt Widgets support, so both simUI and the Shell will probably build and run without issue on said operating system. Nothing intentional has been done to prevent Macintosh system builds. However the (sole) developer is unable to test this, so as a result, it's not on the **official** host operating system.