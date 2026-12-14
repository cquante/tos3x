# About this repository

tos3x was created by **Thorsten Otto** (th-otto), who rebuilt the sources of
Atari TOS 2.06 and 3.06 (and the ST-Book version 2.08) so that they produce
the original ROM images byte for byte. Thorsten passed away.
This fork tries to keep his work available and to build on it.

- His original repository: [th-otto/tos3x](https://github.com/th-otto/tos3x)
- The last state of his master branch is kept as the tag
  [`th-otto-master`](../../tree/th-otto-master).
- His work on TOS 1.x is continued in the sister fork
  [cquante/tos1x](https://github.com/cquante/tos1x).

This fork is kept by Christian (cquante). Contributions are welcome.

# What is this?

These are the sources used to build orginal ROM versions of TOS 2.06/3.06,
the OS used by Atari STE and TT.

The goal of this project was to actually be able to
regenerate the original ROM images. 
The sources are not meant to be a base for serious further development, the Alcyon
compiler tools that were originally used are just too outdated and buggy.
They could be used to implement smaller patches/fixes.

It is therefor mainly intended to be used as reference.



# Directory Structure

- bin/tos:  
  Prebuild binaries of tools used in the build process. These are
  essentially identical to the ones from the developer kit, with 
  modifications as described in [alcyon/README](). Sources of almost
  all of these tools are found in the alcyon directory.

  It also contains a few tools that are not part of the developer-kit,
  but are now used in the build process (sed, rm, mv and bc). Those
  are taken from GNU packages.

- bin/linux:  
  Same tools as above, but compiled for linux-64bit. The cc68 executable
  in this directory is just a shell script that recognizes a few of
  the usual unix cc switches, and translates them to call the various
  alcyon executables.

- bin/win32:  
  Same tools as above, but compiled for windows-32bit.

- include:  
  Include files for the C compiler. Only a few of them are actually
  needed for TOS itself, most of them are only needed to build the
  tools.

- lib:  
  Prebuild libraries and startup files for the C runtime library.
  None of these is linked into a ROM image, they are only used for the tools.

- doc:  
  Some unsorted documentation.

- bios:  
  Source of the BIOS part of TOS.

- vdi:  
  Source of the VDI part of TOS.

- bdos:  
  Source of the GEMDOS part of TOS.

- aes:  
  Source of the AES part of TOS.

- desk:  
  Source of the desktop application.

- common:  
  Shared include files for the above components.

- tools:  
  Source of some small tools used in the build process,
  namely the one that glues the builtin resources and
  newdesk/desktop.inf files together. If you are cross-compiling,
  these must be compiled by your native host compiler.

- system:  
  Source of some small Atari tools.

- listings:  
  Disassembler listings of various TOS versions that were used while
  working on some parts of the system.

- glue:  
  The final ROM images will be build here. It also contains link maps
  for some ROM versions, for reference. The identifiers in those maps
  are truncated to 8 characters, though (a limitation of the DRI
  object file format).

- alcyon:  
  Source of the (modified) tools of the Alcyon C compiler & tools,
  as used to compile TOS.

- alcyon/orig:  
  Source of the tools of the Alcyon C compiler & tools, that compile to binary
  identical versions of the ones found in the developer kit.

(the contents of the alcyon directory are now available as a separate archive)


# Assembler sources

- Assembler sources are written in a format that is accepted
  both by as68 and by the GNU assembler with the --mri option.
  If you have to use a different assembler, they might need
  conversion.

- All comments in assembly files are in C-style. The makefile
  preprocesses them before passing them to the assembler. This
  avoids problems with different types of comment delimiters in
  different assemblers, and also works around some bugs of
  the conditional assembly directives of as68. It also allows
  using the same files defining some key constants to be
  used for both assembler and C.

- Don't put comments after constants that are used in assembler
  expressions. Since it is a K&R preprocessor, the spaces between
  the constant and the comment will make it to the source, and
  the assembler does not like spaces in operands.

- Assembling the assembler sources in the bios directory with
  the original as68 from the developer kit will not work, mostly
  because it does not support abs.w addressing mode, but also due
  to numerous bugs. Either use the fixed version from the bin
  directory or try some other assembler.


# Supported versions

BIOS, VDI, GEMDOS, AES, DESKTOP: 2.06, 2.08, 3.06
2.08 is 2.06 modified for ST-Book, it identifies itself as 2.06 though


# Supported language versions

- us - USA
- de - Germany
- fr - France
- uk - United Kingdom (uses US resources)
- es - Spain (no ROM yet found to verify)
- it - Italy (no ROM yet found to verify)
- se - Sweden
- fi - Finland (uses swedish keyboard and resources)
- no - Norway (uses swedish keyboard and resources)
- sf - Switzerland (French) (uses french keyboard and resources)
- sg - Switzerland (German) (uses german keyboard and resources)

- pl - Poland (only unofficial version 3.06 found on the net)
- cz - Czech (originally was a patched german version)


# How to compile

First off to clarify: the goal of this project was to actually be able to
regenerate the original ROM images. Most parts of the sources used herein were
already available before, but scattered around in several archives, and most
of the time incomplete so they could be used for illustratve purposes at best.
They are not meant to be a base for serious further development, the Alcyon
compiler tools that were originally used are just too outdated and buggy.

Having that said, if you still feeling adventurous and want to try to compile
it yourself:

- unpack the archive in some directory of your choice. All pathnames used
  in the makefiles are relative, so its name does not matter. Sources,
  object files and any built files will need ~13MB of disk space.

- install some shell. In my case i used GEMINI (unfortunately german only).
  bash might work, but some of the tools will have problems with MiNT which
  bash requires. Using command.tos from the bin directory should also work.

- cd to the toplevel directory

- make sure the bin directory from the archive is on your PATH:
  PATH=$PWD\bin,$PATH
  (for gemini/mupfel; other shells might use ';' as path separator)

- type "make"
  This should build the default configuration (german TOS 3.06).
  If the build succeeds, the final image will be found in the "glue" directory.

- for building other configurations, you can say e.g.
  make TOSVERSION=206 COUNTRY=us
  Alternatively, you can edit config.mak in the toplevel directory.
  See there also for a list of valid configurations.
  Also, when switching configurations, always make sure to run
  make clean
  first.
  If you pass the configuration via commandline, be sure to always
  use the same command when having to restart make.

- There might currently be some issues with \ vs / in pathnames. If
  that is the case, try to run it using some emulator. Hatari
  (https://www.hatari-emu.org/) is reported to work.

- There might be some more hints available on
  http://www.atari-forum.com/viewforum.php?f=16

- Be patient. On a STE, recompiling everything from scratch is reported
  to take ~2h, on a TT ~34 min. A Ramdisk might help, but note that the
  makefiles currently don't support to only put temporary files there.
  Without modifiying the makefiles you would need to put the sources there
  too, risking to loose any modifications you made if something goes awfully
  wrong.

# Hades ROMs

Hades ROMs can now also be built, by using

  make TOSVERSION=306 COUNTRY=uk HADES=1

Above example will build a hadesuk.img image in the glue directory.

The sources reproduce the Hades TOS of 14.04.1998 (bios/hades/tos455.s
and hadesfix.fil). All languages of 3.06 except pl and cz can be built
(us, de, fr, es, it, se, sf, sg, uk). The about dialog is patched for
all of them (desk/rsc/306/hadesXX.rsc).

Only the UK version could be checked against an original image, and
is binary exact. roms/hadesde.img is an older Hades TOS (13.08.1996),
so "make check" for COUNTRY=de reports differences; this is expected.
For the other languages no original image is available.

The original Hades ROMs were made by patching an original TOS 3.06
image, where parts of the ROM are moved by a language dependent offset
(lang_dif in tos455.s). Some errors of that process are reproduced when
building binary exact. Without an original image it cannot be verified
whether the original process would have produced the same result for
the other languages.

# TT060 ROMs

A TOS 3.06 that also runs on a TT with a 68040 or 68060 CPU can be
built by using

  make TOSVERSION=306 COUNTRY=de TT060=1

This builds a tt060de.img image in the glue directory. The same image
still runs on a 68030. It was tested with the atari-tt machine of QEMU
with 68030, 68040 and 68060. Such an image cannot be binary exact, so
TT060=1 implies BINEXACT=0.

Changes compared to the original TOS 3.06:

- At reset and on a cold boot, the MMU of a 68040/68060 is switched off
  with MOVEC (PMOVE is a line-F instruction on these CPUs).
- The CPU detection knows the 68040 and 68060 (_CPU cookie 40 and 60),
  and the _FPU cookie reports their internal FPU ($00080000 and
  $00100000).
- The 68030 PMMU tree is only set up on a 68030.
- MOVEP, which the 68060 does not implement, is replaced by single
  byte moves.

Not done yet: on a 68040/68060 the caches stay switched off, so DMA
needs no cache handling. Enabling them needs cache maintenance around
DMA. The support packages of Motorola are not installed: the 68040
lacks some FPU instructions (e.g. FSIN, FCOS, FETOX), the 68060 also
some integer instructions (64 bit MULU.L/DIVU.L, MOVEP, CAS2, CHK2).
User programs that use such instructions will crash on these CPUs.

Not tested on real hardware: right after reset, the CPU detection uses
a temporary stack at $7FC and a Line-F vector in RAM, before TOS has
configured the memory controller. This works in QEMU; whether ST RAM
is already usable at that point on a real TT is still to be checked.
