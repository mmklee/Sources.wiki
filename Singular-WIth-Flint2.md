A short instruction how to build Singular with Flint2 

* git clone https://mmklee@github.com/mmklee/Sources.git
* switch to branch SingularFlint
* run autoconf (>= 2.65) in directory /Singular and /factory
* install Flint2 (version >= 2.3) and mpir and mpfr all in the same directory
* paste this "#define FLINT_VERSION "2.2" #define FLINT_MAJOR_VERSION  2 #define FLINT_MINOR_VERSION  3"
  into flint.h (this will hopefully be obsolete soon)
* run "./configure --with-flint=/path_to_flint"
* run "make install"