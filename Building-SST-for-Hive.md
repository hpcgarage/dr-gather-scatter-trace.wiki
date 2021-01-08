
Jeff used Spack 0.16 to install sst-core 10.1.0. We decided to build SST elements from scratch.

Caveats:
* Load the module for python 3.7.x from the 
* You need to install perl and libtool first

1) Install Pin 2.14
http://sst-simulator.org/SSTPages/SSTBuildAndInstall10dot1dot0SeriesAdditionalExternalComponents/

Patrick's SST build guide:
https://github.com/plavin/sst-core-hive/blob/master/util.patrick/building_sst_on_hive.md

Detailed build install for SST (we skipped some of this with SST).

### Errors
Missing `-lintl` library when compiling SST Elements library is from missing an appropriate version of this library for localization which can be loaded via spack with the gettext package (a dependency of sst-core Spack build).

`relocation R_X86_64_PC32 against undefined hidden symbol` - seems to be from using Intel MPICXX to compile SST elements. Fixed by using OMPI.


