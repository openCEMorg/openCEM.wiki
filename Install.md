# Installation
**openCEM** runs on Python 3 using Pyomo and an optimisation solver. The following instructions apply in general terms to most systems. Operating System specific instructions coming soon.

## Requirements

- A computer with at least 8 GB of RAM (16 GB or more recommended)
- Windows or Linux OS
- At least 2 GB of storage (hard drive) space available for results.
- An active internet connection for the duration of the run
- Database configuration


## Python 3 dependencies

openCEM runs on Python 3, refer to your OS on how to install it in your computer. In addition you will need the following Python packages:

- NumPy
- SciPy
- pandas
- pymysql
- si_prefix
- pytest
- matplotlib
- Pyomo (version 5.6.1 or later)

All these packages can be installed using the `pip` command which is bundled as standard with Python 3. Alternative, users that prefer Anaconda (a Python 3 bundle for scientific computing) can find all these dependencies in either the standard channels or `conda-forge`.

## Solver

Thanks to Pyomo, openCEM supports a range of open source and commercial solvers. By default, openCEM uses the COIN-OR Cbc solver. Visit <https://projects.coin-or.org/Cbc> to obtain a copy of Cbc.

Note: [Click here](https://www.coin-or.org/download/binary/OptimizationSuite/COIN-OR-1.7.4-win32-msvc9.exe) to download the recommended windows installer

Note 2: Users experiencing issues with the windows installer can replace the file `cbc.exe` in their systems with that found in [this binary](https://bintray.com/coin-or/download/download_file?file_path=Cbc-2.9-win32-msvc14.zip)

Note 3: Anaconda binaries exist for Linux and macOS via the `conda-forge` project `coincbc`

Other solvers supported by openCEM:

- cbc (open source, no binary constraints)
- Gurobi (commercial)
- CPLEX (commercial)

## openCEM
To obtain a copy of openCEM you have to either download this repository or clone it using git. Clone openCEM from this repository

```bash
git clone https://bitbucket.org/itpanalyitics/opencem-beta.git
```
Note: Pip package for openCEM coming soon.


## Test your Installation

In a python console run the command `pytest` from the openCEM installation directory. If all tests execute correctly and pass, your machine is ready to run openCEM. Here is an example of a successful test message:

```sh
~/opencem $ pytest
................................................................   [100%]
64 passed in 7.38 seconds
```

If the suite is to be run with a solver different than the default, this must be passed as an option to pytest. For example, using GLPK:

```sh
~/opencem $ pytest --solver=glpk
................................................................   [100%]
64 passed in 7.38 seconds
```

Return to the [home page](Home.md), or to the [Technical documentation page](Docs.md) for usage instructions and more.
