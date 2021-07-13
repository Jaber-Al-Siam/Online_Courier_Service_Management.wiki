# Sphinx

We choose Sphinx as our documentation tool.

## Overview

Sphinx is written in Python and supports Python 3.6+. It builds upon the shoulders of many third-party libraries such as Docutils and Jinja, which are installed when Sphinx is installed.

## Installation

### Linux

#### Debian/Ubuntu

Install either python3-sphinx using apt-get:

```Python
apt-get install python3-sphinx
```

If it not already present, this will install Python for you.

#### RHEL, CentOS

Install python-sphinx using yum:

```Python
yum install python-sphinx
```
If it not already present, this will install Python for you.

#### Other distributions

Most Linux distributions have Sphinx in their package repositories. Usually, the package is called python3-sphinx, python-sphinx, or sphinx. Be aware that there are at least two packages with a sphinx in their name: a speech recognition toolkit (CMU Sphinx) and a full-text search database (Sphinx search).

### macOS

Sphinx can be installed using Homebrew, MacPorts, or as part of a Python distribution such as Anaconda.

#### Homebrew

```Python
brew install sphinx-doc
```

For more information, refer to the [package overview](https://formulae.brew.sh/formula/sphinx-doc).

#### MacPorts

Install either python3x-sphinx using port:

```Python
sudo port install py38-sphinx
```

To set up the executable paths, use the port select command:

```Python
sudo port select --set python python38
sudo port select --set sphinx py38-sphinx
```

For more information, refer to the [package overview](https://ports.macports.org/?search=py38-sphinx&search_by=name).

#### Anaconda

```Python
conda install sphinx
```

### Windows

Sphinx can be installed using Chocolatey or installed manually.

#### Chocolatey

```Python
choco install sphinx
```

You would need to install Chocolatey before running this. For more information, refer to the [chocolatey page](https://community.chocolatey.org/packages/sphinx/).

### Installation from PyPI

On Linux or macOS, or Windows, you should open your terminal and run the following command.

```Python
pip install -U sphinx
```

After installation, type **sphinx-build --version** on the command prompt. If everything worked fine, you would see the version number for the Sphinx package you just installed.

#### Using virtual environments

When installing Sphinx using pip, it is highly recommended to use virtual environments, isolating the installed packages from the system packages, thus removing the need to use administrator privileges. To create a virtual environment in the .venv directory, use the following command.

```Python
python -m venv .venv
```

### Installation from source

You can install Sphinx directly from a clone of the Git repository. This can be done by cloning the repo and installing it from the local clone on simply installing directly via git.

```Python
git clone https://github.com/sphinx-doc/sphinx
cd sphinx
pip install
```

or

```Python
pip install git+https://github.com/sphinx-doc/sphinx
```

You can also download a snapshot of the Git repo in either tar.gz or zip format. Once downloaded and extracted, these can be installed with pip as above.