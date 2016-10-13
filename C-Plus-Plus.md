# Compiling
straw has been compiled with g++ 4.2.1; presumably higher versions of g++ are also supported, and lower versions may work as well.

straw must be compiled with the -lz flag to include the zlib.h library: `g++ -lz -o straw main.cpp straw.cpp`

Users have also reported needing to use this flag to compile: `-std=c++11`
This was not the case for us, but may depend on your system/version of g++.

# Running
Usage: 
   `straw <NONE/VC/VC_SQRT/KR> <hicFile> <chr1>[:x1:x2] <chr2>[:y1:y2] <BP/FRAG> <binsize>`

# Examples
* Extract all reads on chromosome X at 1MB resolution with no normalization in local file "HIC001.hic" 
   
   `straw NONE HIC001.hic X X BP 1000000`
* Extract reads between 1MB and 7.5MB on chromosome 1 at 25KB resolution with KR (balanced) normalization:

   `straw KR HIC001.hic 1:1000000:7400000 1:1000000:7400000 BP 25000`
* Extract all interchromosomal reads between chromosome 5 and chromosome 12 at 500 fragment resolution with VC (vanilla coverage) normalization:

   `straw VC ~/Downloads/HIC001.hic 5 12 FRAG 500`