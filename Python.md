# Bootstrap version (complete)
Straw can be called from Python by using Boost <http://www.boost.org/>

The files [Jamroot](Jamroot), [straw.py](straw.py), and 
[main-python.cpp](main-python.cpp) are used to hook the C++ to Python. 
[main-python.cpp](main-python.cpp) is essentially the same as 
[main.cpp](main.cpp)

1. Get Boost:  
  http://www.boost.org/doc/libs/1_61_0/more/getting_started/unix-variants.html#get-boost
2. Compile bjam:  
  http://www.boost.org/doc/libs/1_49_0/more/getting_started/unix-variants.html#prepare-to-use-a-boost-library-binary
(just do --with-libraries python)
3. Type "bjam" in the directory with the files (assuming you've put boost and bjam in your path).

# Pure Python (incomplete)
We're working on a Python-only API for reading .hic files.  For now, see the file [read_hic_header.py](python/read_hic_header.py) for a Python script that reads the header of a hic file.