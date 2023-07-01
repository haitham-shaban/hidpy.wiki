Welcome to the official documentation of the HiDPy package. 

# What is HiDPy?
HiDPy is a pythonic implementation of the HI-D technique that was preseneted earlier by Shaban et al., 2020. 
Compared to the original implementation that was done in MATLAB, this implementation uses Python and a list of open source libraries that provide similar functionality, nevertheless with improved performance. The tools is composed of a set of documents Python notebooks that can be executed by users having limited programming experienc.    

# Dependencies
## Main Dependencies 
HiDPy has the following dependencies:
+ Scientific computing package: OpenCV (opencv.org) and its Python bindings.
+ Python’s scientific computing package: Numpy (numpy.org).
+ Python’s scientific computing package: Scipy (scipy.org).
+ Python’s plotting package: Matplotlib (matplotlib.org).
+ Python’s plotting package: Seaborn (seaborn.pydata.org).
+ Python’s probabilistic models’ package: Pomegranate (pomegranate.readthedocs.io).
+ Python’s pipelining package: joblib (joblib.readthedocs.io).
+ Python’s concurrency package: multiprocessing (docs.python.org/3/library/multiprocessing.html).

## Optional Software 
We recommend having the following software applications installed on your machine: 
+ Image processing application: Fiji (https://imagej.net/software/fiji). 
+ Jupyter notebook with Visual Studio Code (https://code.visualstudio.com).

## How to install dependencies?
If you prefer to use HiDPy in your own python environemnt, you can install the dependencies by running the following command(using python 3.8 or later)

```
pip3 install -r requirements.txt 
```

# How to run HiDPy?
HidPy can be used from an integrated set of Python notebooks that are documented in a step-by-step fashion to interactively show the results. An easy guide can is available in this documentation [page](Notebooks). 


## Sample datasets
A few datasets, with which users can run and test HidPy are available in this [page](https://github.com/haitham-shaban/hidpy/tree/main/data/protocol)


## Batch Analysis
Batch execution of 01-hidpy-stage-1.ipynb can be performed using the Python library Papermill, as shown in notebooks/batchAnalysis.py

# Known Bugs or Feature Requests
Please refer to the [Github issue tracker](https://github.com/haitham-shaban/hidpy/issues) for reporting any bugs and helping us to fix them. In case users are willing to request any features, we indeed would be happy to provide prompot help. 

# License
HiDPy is available to download and use under the GNU General Public License, version 3 (GPL, or “free software”).

# Citation

If you use HiDPy for your research, kindly use the following ${\mathrm{B{\scriptstyle{IB}} T_{\displaystyle E}X}}$ entry for citation until further notice:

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

* For general help, assistance or suggestions, please contact the principal author: [__Haitham Shaban, PhD__](https://ch.linkedin.com/in/haitham-shaban-a249314a)  

* For technical assistance, please contact: [__Cesar Augusto Valades-Cruz, PhD__](https://cessvala.github.io/)