Priscas is a rather simple project to build. The exact tools required depend on the target platform but overall there aren't many tools involved.

Here are just some simple ways to build the project.

# Windows
Tools:
- Microsoft Visual C++ (10.0 a.k.a. 2010 or newer is guaranteed to work, but older versions may work with some redefinition)
- Qt Creator (5.3.2 or newer)

## Build Instructions
Now, assuming all paths are relative to the repository root folder:
- Navigate to `\PRISCAS`
- Open PRISCAS.sln in Microsoft visual C++ and under "Debug" at the top toolbar click on "Build Solution"
- Now, to build simUI, go open *Qt Creator*
- Go to File > Open File or Project...
- Open `\simUI\simUI.pro`
- In *Qt Creator* go to Build > Build All

# UNIX 
Tools:
- A Standard UNIX Make Tool. Some of these include **GNU make** or **BSD Make**. FreeBSD has BSD make included and most Linux/GNU distributions have GNU make in their repositories if it's not already installed (usually has package name gmake).
- qmake (for simUI), this is bundled with Qt Creator (5.3.2 or newer is required)

## Build Instructions
- Now with the repository root as the working directory just type `make`
- To build simUI with the makefile, it is necessary to specify the location of qmake by specifying macro `QMAKE=/path/to/qmake` or by exporting it as an environment variable to specify as a macro type `make "QMAKE=/path/to/qmake"`.