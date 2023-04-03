Welcome to the official documentation of the hidpy package. 

# What is HiDPy?
HidPy is a pythonic implementation of the HI-D technique that was preseneted earlier by Shaban et al., 2020. 
Compared to the original implementation that was done in MATLAB, this implementation uses Python and a list of open source libraries that provide similar functionality, nevertheless with improved performance.  

# Installation 

HidPy can be easilly installed using ```pip``` based on the following command:

```
pip install hidpy
```

# Dependencies
HidPy has the following dependencies:
+ Scientific computing package: OpenCV (opencv.org) and its Python bindings.
+ Python’s scientific computing package: Numpy (numpy.org).
+ Python’s scientific computing package: Scipy (scipy.org).
+ Python’s plotting package: Matplotlib (matplotlib.org).
+ Python’s plotting package: Seaborn (seaborn.pydata.org).
+ Python’s probabilistic models’ package: Pomegranate (pomegranate.readthedocs.io).
+ Python’s pipelining package: joblib (joblib.readthedocs.io).
+ Python’s concurrency package: multiprocessing (docs.python.org/3/library/multiprocessing.html).
+ Image processing application: Fiji (https://imagej.net/software/fiji). This is an optional package.
+ Jupyter notebook with Visual Studio Code (https://code.visualstudio.com).

## How to install dependencies?
If you prefer to use hidpy in your own python environemnt, you can install the dependencies by running the following command(using python 3.8 or later)

```
pip3 install -r requirements.txt 
```

# How to run HidPy?

This package can be used either based on an integrated set of python notebooks that are documented in a step-by-step fashion to interactively show the results, or used from a simple command line interface (CLI) that can be launched relying on configuration files or command line arguments. We provide a detailed example that demonstrates how to use both approaches. 

## Running HidPy using Python notebooks
This approach is detailed in this documentation [page](notebooks). 

## Running HidPy using the command line interface 
This approach is defailed in this documentation [page](cli). 


## Example: 

A step-by-step example is shown in this [page](example)
# Known Bugs or Feature Requests
Please refer to the Github issue tracker for reportinh any bugs and helping us to fix them. In case users are willing to request any features, we indeed would be happy to provide prompot help. 

# License
HidPy is available to download and use under the GNU General Public License, version 3 (GPL, or “free software”).

# Citation

If you use HidPy for your research, kindly use the following ${\mathrm{B{\scriptstyle{IB}} T_{\displaystyle E}X}}$ entry for citation until further notice:

```
@article{abdellah2022genome,
  title={Genome-wide analysis of the dynamic and biophysical properties of chromatin and nuclear proteins in living cells with Hi-D},
  author={Abdellah, Marwan and Valades-Cruz, Cesar Augusto and Barth, Roman and Shaban, Haitham A},
  journal={bioRxiv},
  pages={2022--11},
  year={2022},
  publisher={Cold Spring Harbor Laboratory}
}
```

# Contact

For more help, assistance or suggestions, please contact the principal author:

[__Dr. Haitham Shaban__](https://ch.linkedin.com/in/haitham-shaban-a249314a)  
