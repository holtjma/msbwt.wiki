## Installation

The following instructions describe how to install the _msbwt_ package.  This will install both the _msbwt_ command line tool and the libraries necessary to access the Python API.

### Easy installation

The easiest way to install _msbwt_ is to use an automated installer to compile the files and set up all executables to be used from the command line.  To install universally on a Mac or Linux machine:

    easy_install msbwt

OR:

    pip install msbwt

If for some reason, you do not have admin privileges on your machine, then using the "--user" option will perform a local installation of _msbwt_:

    pip install --user msbwt

Run the following command to verify the _msbwt_ command line interface is accessible:

    msbwt -h

### Download and install

The releases of _msbwt_ can be downloaded at [https://github.com/holtjma/msbwt/releases](https://github.com/holtjma/msbwt/releases).  For version 0.2.9, use the following commands to download and install _msbwt_:

    wget https://github.com/holtjma/msbwt/archive/0.2.9.tar.gz
    tar -xzvf 0.2.9.tar.gz
    cd msbwt-0.2.9
    python setup.py install

The above will install the _msbwt_ universally.  To do a local (user) install, replace the last command with:

    python setup.py install --user
