# MIPS-Tools
MIPS Tools intends to serve as a useful computer simulator suitable for architecture research and study. This serves as documentation of features as well as platform support aimed to be included in the first stable release of the MIPS-Tools project.

Despite its name MIPS-Tools is intended to serve not only as a MIPS simulator but eventually as a full personal computer simulator.

# Basic Features
The following is a list of planned features for the simulator:

* Basic architecture support for simulating a CPU and a single memory system
* MIPS raw assembler (with no executable formatting)
* Latency and cycle verbosity support
* Default single cycle CPU and five stage pipeline support and pipeline diagrams in ASCII
* SMT emulation support
* R10k processor simulation support
* Custom processor and ISA (x86?) support through dynamic linking


# Development Roadmap
Development will be divided into several milestone with a set of targeted features. The milestones correspond as follows:

## Milestone 1 (0.1) [mid June 2019]
#### ✔ Single cycle and five stage pipeline MIPS-32 simulation
#### ✔ Interactive shell, batching, unattended, and assembling modes
#### ✔ Breakpointing on symbols / labels
#### ✔ Basic .NET based GUI written in C#

## Milestone 2 (0.2) [mid July 2019]
- R10k support
- x86 Architecture recognition, and 8086 support
- CPU-specific simulation Options
- SMT emulation
- Pipelining diagrams

## Further Development
TBD