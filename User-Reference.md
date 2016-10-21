# User Reference

## Getting Started

### Basic Concepts


#### Terminology

MDAL draws a significant portion of it's terminology from tracker music. If you've never used a tracker before, you might want to familiarize yourself with the [tracker lingo](https://en.wikipedia.org/wiki/Music_tracker#Terminology) first.


Any statement in an MDAL file is a **command**. Commands are grouped into **blocks**, which in turn form a **module**:

Only a few fixed commands exist in MDAL. Most of the commands that will be available are specific to the music driver/player you are composing for. These custom commands are defined in a **configuration** file. To learn about custom commands, refer to the config's documentation (usually found in the /docs folder).

Blocks come in five different flavours - headers, sequences, patterns, tables, and samples. Some of these may be unavailable depending on the configuration you use.

The **header** block contains one or more [global commands](#global-commands), which set some general parameters affecting the entire module, such for example the configuration that should be used. 

The header block is usually followed by the **sequence** block, which contains the order of the module. The order is the main script of your song, the master plan, if you will.

The header block is followed by one or more user-defined blocks. These can be **pattern** blocks containing the actual music data, **table** blocks containing instrument-specific aspects such as volume envelopes or effect chains, and **sample** blocks containing raw sample data or references to external resources.


### Setting up the MDAL Compiler

The MDAL compiler does not require any installation. Simply unzip it to a directory of your choice.

#### Building the compiler from source

The compiler is written in pure C++ and has no further dependencies. Building the MDAL compiler from source is a matter of simply running `make` on a Linux/Unix system with GCC installed. On non-Linux/Unix systems, you can build the MDAL compiler using minGW. You'll need to adjust the makefile accordingly.


### Compiling MDAL Modules

The MDAL compiler is a command line tool. In order to compile your MDAL module, open a shell (cmd or powershell on Windows), navigate to the MDAL folder, and run

<pre>mdalc -i <i>filename.mdal</i></pre>

where *filename.mdal* is the name of the MDAL module you want to compile. This will output a file named "music.asm" which you can then use as input for your target music driver.

You can specify another name for the output file with <pre>-o <i>outfile</i></pre> and print some extra information with `-v`.