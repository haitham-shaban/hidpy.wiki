# Running HidPy using the command line interface 

## Overview 
The pipeline is composed of two stages. The first stage (hidpy_stage_1.py) is concerned with computing optical flow fields, trajectories and measn square displacement map or (MSD) and fitting the MSD models using Bayesien inference. The results of this stage are stored in [picke files](https://pythonnumericalmethods.berkeley.edu/notebooks/chapter11.03-Pickle-Files.html#:~:text=Pickle%20can%20be%20used%20to,back%20to%20a%20Python%20object.).  
The second stage (hidpy_stage_2.py) applies deconvolution, with which we can select the most suitable models for performing the deconvolution process. The results are generated in an HTML report file that summarisez and tabulates the resulting analysis.

## How to run the scripts? 

The scripts can be either run using a simple configuration file that gathers all the parameters or  by specifying the input parameters one-by-one using the command line arguments. 

## Using the configuration file

As stated earlier, the configuration file gathers all the parameters that are needed to run the first and second stages sucessfully. The details of these parameters are exaplined in this [page](Configuration.md). 

To run the first stage using the configuration file, run the following shell command:
```
python3 hidpy_stage_1.py --config-file CONFIG_FILE
```
where CONFIG_FILE is replaced by your specific configuration file. 

## Using the command line arguments 
If you prefer to enter each parameter individually, you can use the following command line to run the first stage: 

```
python3 hidpy_stage_1.py -h 
usage: hidpy_stage_1.py [-h] [--config-file CONFIG_FILE] [--input-sequence INPUT_SEQUENCE] [--output-directory OUTPUT_DIRECTORY] [--pixel-threshold PIXEL_THRESHOLD] [--pixel-size PIXEL_SIZE] [--n-cores N_CORES] [--dt DT] [--iterations ITERATIONS] [--d-model] [--da-model] [--v-model] [--dv-model] [--dav-model]
```

and the arguments are defined as follows:

```
optional arguments:
  -h, --help            show this help message and exit
  --config-file CONFIG_FILE
                        The input configuration file that contains all the data. If this file is provided the other parameters are not considered
  --input-sequence INPUT_SEQUENCE
                        The input stack or image sequence that will be processed to generate the output data
  --output-directory OUTPUT_DIRECTORY
                        Output directory, where the final results/artifacts will be stored
  --pixel-threshold PIXEL_THRESHOLD
                        The pixle threshold. (This value should be in microns, and should be known from the microscope camera)
  --pixel-size PIXEL_SIZE
                        The pixle size. This value should be tested with trial-and-error
  --n-cores N_CORES     Number of cores. If 0, it will use all the cores available in the system
  --dt DT               Video time step.
  --iterations ITERATIONS
                        Number of iterations, default 8
  --d-model
  --da-model
  --v-model
  --dv-model
  --dav-model
```

After the generation of the reesults from this stage, you can select the most convenient deconvolution model and run the second stage as follows:

```
python3 hidpy_stage_2.py -h
usage: hidpy_stage_2.py [-h] [--config-file CONFIG_FILE] [--input-sequence INPUT_SEQUENCE] [--output-directory OUTPUT_DIRECTORY] [--n-bins N_BINS] [--n-distributions N_DISTRIBUTIONS] [--deconvolve-d] [--deconvolve-a] [--deconvolve-v]

  -h, --help            show this help message and exit
  --config-file CONFIG_FILE
                        The input configuration file that contains all the data. If this file is provided the other parameters are not considered
  --input-sequence INPUT_SEQUENCE
                        The input stack or image sequence that will be processed to generate the output data
  --output-directory OUTPUT_DIRECTORY
                        Output directory, where the final results/artifacts will be stored
  --n-bins N_BINS       Histogram plotting number bins
  --n-distributions N_DISTRIBUTIONS
                        Maximum number of distributions
  --deconvolve-d
  --deconvolve-a
  --deconvolve-v
```

## Results

The analysis results are generated in two HTML reports for comparative analysis. 
