## Install and setup the Oracle OCI library

Oracle deploys the required **OIC** library as part of their instantclient package. 

1. Download `basic`, `sdk` and `sqlplus` packages for your operating system from [http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html](http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html).
2. Extract these files into a directory of your choice.
3. Setup your environment to work with **OCI**

### Setup environment and configure OCI lib

This library requires a few tweaks to work that depend on whether you run on Linux or Mac OS X. 

#### Linux

+ Move the extracted files to a directory of your choice. E.g., `$HOME/instantclient`. Now change to this directory and create  symbolic links for the libraries. You should see several `.so.XX.Y` files in the directory where `XX.Y` is the oracle version. 

+ You need to create links `libclntsh.so` and `libocci.so` in this directory that link to the files `libclntsh.so.XX.Y` and `libocci.so.XX.Y`:

```sh
ln -s libclntsh.so.XX.Y libclntsh.so
ln -s libocci.so.XX.Y libocci.so
```

You need to tell your system where to find these libraries. There are several ways how to do this.

One option is to set the `LD_LIBRARY_PATH` path variable in your shell profile (e.g., `.bashrc`). Add your oracle instantclient path, e.g., `$HOME/instantclient`. Add the following line to the end of your `.bashrc` file:

```sh
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/instantclient
```

Alternatively you can add the path to `/etc/ld.so.conf` and then run `/sbin/ldconfig`

Run `sqlplus` to test whether your **OCI** setup is operational.

#### Max OS X

On Mac OS X you have to use `DYLD_LIBRARY_PATH` instead of `LD_LIBRARY_PATH`. Furthermore, dynamic link libraries use the `.dylib` extension instead of `.so` on Linux. Thus, to create the symbolic links on Mac OS X use:

```sh
ln -s libclntsh.dylib.XX.Y libclntsh.dylib
ln -s libocci.dylib.XX.Y libocci.dylib
```

## Install the OCILIB library (OPTIONAL)

**OCILIB** is an open-source library that provides a more convenient wrapper around **OCI**.

+ Download the source from [http://orclib.sourceforge.net/](http://orclib.sourceforge.net/)

Installation instruction can be found at [http://orclib.sourceforge.net/doc/html/group__g__install.html](http://orclib.sourceforge.net/doc/html/group__g__install.html)

+ Run `configure`:

Two important options are `--with-oracle-headers-path` (location of the Oracle OCI header files) and
`--with-oracle-lib-path` (location of the Oracle OCI shared libraries)

The header files (`.h`) files are usually installed in the `sdk/include/` subdirectory of your instantclient installation. The `.so` respective `.dylib` shared library files should be in the main folder of your instantclient installation. Thus, if you have installed the instantclient into `$HOME/instantclient` then you should call configure like this:

```sh
./configure --with-oracle-headers-path=$HOME/instantclient/sdk/include --with-oracle-lib-path=$HOME/instantclient
```

If you want to install the library in a non-standard location then use the `prefix` option of configure. E.g.:

```sh
./configure --with-oracle-headers-path=$HOME/instantclient/sdk/include --with-oracle-lib-path=$HOME/instantclient --prefix=$HOME/ocilib
```

+ Run make:

```sh
make
```

+ Run make install

```sh
sudo make install
```

If you do not have access to an Oracle database to be used with GProM, consider installing one. Some versions of the database are available for download here [http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html](http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html).



## Install and setup the PostgreSQL libpq (OPTIONAL)

The steps in this section have to be followed if you plan to install with PostgreSQL backend support. On most systems you can use the package manager to install **libpq**. For example, on Ubuntu or Debian

```sh
sudo apt-get install libpq-dev
```
Unless you plan to connect to an existing Postgres database server, you may also want to install PostgreSQL itself:

```sh
sudo apt-get install postgresql
```

On Mac OS X you can use a package manager like `fink`, `homebrew`, or `macports`. Alternatively, you can build PostgreSQL from source or install one of the prepackaged binaries: [https://www.postgresql.org/download/](https://www.postgresql.org/download/).

## Install and setup SQLite (OPTIONAL)

If you want to install with SQLite backend support, then you need to install the sqlite3 development version. Using a package manager install **sqlite3-dev**

For example, on Ubuntu or Debian

```sh
sudo apt-get install sqlite3-dev
```

On Mac OS X you can use a package manager like `fink`, `homebrew`, or `macports`. Alternatively, build SQLite from source: [https://sqlite.org/download.html](https://sqlite.org/download.html).

## Install and setup MonetDB (OPTIONAL)

Please have a look at [https://www.monetdb.org/Downloads](https://www.monetdb.org/Downloads) to see how to install and setup MonetDB. 