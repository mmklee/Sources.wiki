A short instruction how to build Singular with Flint2 
(which worked for me on Ubuntu 10.04 and 11.04)

* git clone https://mmklee@github.com/mmklee/Sources.git
* switch to branch SingularFlint
* run autoconf (>= 2.65) in directory /Singular and /factory
* install Flint2 (version >= 2.3) and mpir and mpfr all in the same directory
* do "export LD_LIBRARY_PATH=/path_to_flint/lib"
* run "./configure --with-flint=/path_to_flint --includedir=/path_to_flint/include"
* run "make install"
If you experience any kind of difficulty please let me know