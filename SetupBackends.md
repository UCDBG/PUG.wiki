## Install and setup the Oracle OCI and OCILIB library

Oracle deploys the required **OIC** library as part of their instantclient package. 

1. Download `basic`, `sdk` and `sqlplus` packages for your operating system from [http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html](http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html).
2. Extract these files into a directory of your choice.

### Setup environment and configure OCI lib

+ Move the extracted files to a directory of your choice, e.g., `$HOME/instantclient`. 
+ Change to this directory and create symbolic links for the libraries. You should see several `.so.XX.Y` (`dylib.XX.Y` for MAC OS) files in the directory where `XX.Y` is the oracle version.
    + Linux
        + Create links `libclntsh.so` and `libocci.so` in this directory that link to the files `libclntsh.so.XX.Y` and `libocci.so.XX.Y`:

        ```sh
        ln -s libclntsh.so.XX.Y libclntsh.so
        ln -s libocci.so.XX.Y libocci.so
        ```

    + Max OS X
        + Create links `libclntsh.dylib` and `libocci.dylib` in this directory that link to the files `libclntsh.dylib.XX.Y` and `libocci.dylib.XX.Y`:

        ```sh
        ln -s libclntsh.dylib.XX.Y libclntsh.dylib
        ln -s libocci.dylib.XX.Y libocci.dylib
        ```

+ Tell your system where to find these libraries
    + Option1
        + Set the `LD_LIBRARY_PATH` (`DYLD_LIBRARY_PATH` for MAC OS) path variable in your shell profile (e.g., `.bashrc`)
        + Add your oracle instantclient path, e.g., `$HOME/instantclient`
        + Add the following line to the end of your `.bashrc` file:

        ```sh
        export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/instantclient
        ```

    + Option2
        + Add the path to `/etc/ld.so.conf` and then run `/sbin/ldconfig`

+ Run `sqlplus` to test whether your **OCI** setup is operational.



### Install the OCILIB library

**OCILIB** is an open-source library that provides a more convenient wrapper around **OCI**.

+ Download the source from [http://orclib.sourceforge.net/](http://orclib.sourceforge.net/)
    + Installation instruction can be found at [http://orclib.sourceforge.net/doc/html/group__g__install.html](http://orclib.sourceforge.net/doc/html/group__g__install.html)

+ Run `configure`

    Two important options: 

    + `--with-oracle-headers-path`: location of the Oracle OCI header files
    + `--with-oracle-lib-path`: location of the Oracle OCI shared libraries

    The header files (`.h`) files are usually installed in the `sdk/include/` subdirectory of your instantclient installation. The `.so` (`.dylib` for MAC OS) shared library files should be in the main folder of your instantclient installation. Thus, if you have installed the instantclient into `$HOME/instantclient`, then you should call configure like this:

    ```sh
    ./configure --with-oracle-headers-path=$HOME/instantclient/sdk/include --with-oracle-lib-path=$HOME/instantclient
    ```

    If you want to install the library in a non-standard location, then use the `prefix` option of configure. E.g.:

    ```sh
    ./configure --with-oracle-headers-path=$HOME/instantclient/sdk/include --with-oracle-lib-path=$HOME/instantclient --prefix=$HOME/ocilib
    ```

+ Run make

```sh
make
```

+ Run make install

```sh
sudo make install
```

If you do not have access to an Oracle database to be used with GProM, consider installing one. Some versions of the database are available for download here [http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html](http://www.oracle.com/technetwork/database/enterprise-edition/downloads/index.html).



## Install and setup the PostgreSQL libpq

The steps in this section have to be followed if you plan to install with PostgreSQL backend support. On most systems you can use the package manager to install **libpq**. For example, on Ubuntu or Debian

```sh
sudo apt-get install libpq-dev
```
Unless you plan to connect to an existing Postgres database server, you may also want to install PostgreSQL itself:

```sh
sudo apt-get install postgresql
```

On Mac OS X you can use a package manager like `fink`, `homebrew`, or `macports`. Alternatively, you can build PostgreSQL from source or install one of the prepackaged binaries: [https://www.postgresql.org/download/](https://www.postgresql.org/download/).

## Install and setup SQLite

If you want to install with SQLite backend support, then you need to install the sqlite3 development version. Using a package manager install **sqlite3-dev**

For example, on Ubuntu or Debian

```sh
sudo apt-get install sqlite3-dev
```

On Mac OS X you can use a package manager like `fink`, `homebrew`, or `macports`. Alternatively, build SQLite from source: [https://sqlite.org/download.html](https://sqlite.org/download.html).

## Install and setup MonetDB

Please have a look at [https://www.monetdb.org/Downloads](https://www.monetdb.org/Downloads) to see how to install and setup MonetDB. 