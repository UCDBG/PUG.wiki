# Overview

PUG is written in C and is build using the GNU suite of build tools. PUG can be compiled with support for different database backends and is linked against the C client libraries of these database backends. The system can be build on *Linux* and *Mac OS X*. 


# Detailed guide

## Step1: Install dependencies
Use your package manager to install the necessary build-tools (e.g., `apt-get`).


+ Required build-tools and libraries
    + A C compiler: e.g., **gcc**
    + **GNU autotools**
    + **libtool**
    + **flex** and **bison** (2.7 or higher)

+ Optional tools for development:
    + A debugger: e.g., **gdb**
    + A profiler: e.g., **gprof** or **google performance tools**
    + **valgrind**
    + **readline**: to have a command history in the PUG shell
    + **ant**: to build the Java bindings (currently not fully operational)


## Step2: Install and set-up dependencies for backends
To build with **Oracle** support you need to install:
+ Oracle **OCI** library
+ **OCILIB** library (open source library wrapping OCI)

To build with **PostgreSQL** support you need to install:
+ PostgreSQL's **libpq** client library

To build with **SQLite** support you need to install
+ SQLite3, install the development version as package  **sqlite3-dev** 

To build with **MonetDB** support you need the Mapi library

For detailed guide, go to [here](https://github.com/UCDBG/PUG/wiki/SetupBackends)



## Step3: Build PUG

+ Clone the repository from github and get into the directory you cloned the repository, e.g.,

```sh
cd $HOME/PUG
```

+ Run autotools (provided):

```sh
./autogen.sh
```

+ Run configure
We support several configuration options (all supported options are shown at this end of this page). The most important ones are the options that tell our system where to find the OCI and OCILIB libraries and options that determine which backends should be supported.
    + `--with-oci-lib=X` - set location of Oracle OCI library shared library files
    + `--with-oci-headers=X` - set location of Oracle OCI library header files
    + `--with-ocilib=X` - set location of OCILIB library
    + `--with-libpq=X` - set location of PostgreSQL libpq library
    + `--disable-oracle` - do not build with support for Oracle backends
    + `--disable-postgres` - do not build with support for Postgres backends
    + `--disable-sqlite` - do not build with support for SQLite backends
    + `--disable-monetdb` - do not build with support for MonetDB backends

Assuming you have installed OCILIB into `$HOME/ocilib` and OCI into `$HOME/instantclient` (refer step 2 above for how to install it), you would run configure as follows:

```sh
./configure --with-oci-lib=$HOME/instantclient --with-oci-headers=$HOME/instantclient/sdk/include --with-ocilib=$HOME/ocilib
```

If you are building with Oracle backend support and `configure` does not find either OCI or OCILIB, then there will be an error message. In this case, you need to make sure that the paths you provide are correct and the your environment is set up correctly (e.g., `LD_LIBRARY_PATH` respective `DYLD_LIBRARY_PATH`). Same applies for `libpq` (PostgreSQL backends) and `sqlite3-dev` (SQLite backends).

+ Build the system by calling

```sh
make
```

+ Run make install to install the binary and manual file

```sh
sudo make install
```


You should be able to run PUG by now. The directory `./scripts` has several convenience scripts for running PUG.


# All Configure Options

+ `--disable-assert` - Turn off assertions
+ `--disable-oracle` - Disable compilation with support for Oracle backends
+ `--disable-postgres` - Disable compilation with support for Postgres backends
+ `--disable-sqlite` - Disable compilation with support for SQLite backends
+ `--disable-monetdb` - Disable compilation with support for MonetDB backends
+ `--disable-java` - Disable building of Java bindings
+ `--disable-readline` - Disable compilation with support for readline library in the client
+ `--disable-logging` - Disable logging
+ `--enable-link-perftools` - Link against google perftools library
+ `--enable-gprof` - Activate profiling with gprof
+ `--disable-assert` - Disable assertions
+ `--disable-debug` - Disable compilation with debugging symbols
+ `--disable-timing` - Disable compilation with timing instrumentation
+ `--with-oci-lib=X` - set location of Oracle OCI library shared library files
+ `--with-oci-headers=X` - set location of Oracle OCI library header files
+ `--with-ocilib=X` - set location of OCILIB library
+ `--with-libpq=X` - set location of PostgreSQL libpq library
+ `--with-mapi=X` - set location of MonetDB mapi library
