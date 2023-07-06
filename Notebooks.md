# Running HidPy using Python notebooks

The pipeline consists of the following notebooks: 
+ 00-install-dependecies.ipynb: that is excuted only once to __verify if all the dependencies are installed__. If all the packages are installed sucessfully, you don't need to execute this notebook. However, we recommend executing this notebook at least once such that the Python interperter used in your Pythonnotebook environment has all dependencies required to run HiDPy. 

+ 01-hidpy-stage-1.ipynb: that executes the first stage of the pipeline that performs __the optical flow, trajectory and MSD computations__. 

+ 02-hidpy-stage-2.ipynb: that executes the second stage of the pipeline that applies __deconvolution into discrete subpopulations using a general mixture model (GMM)__. 

+ 03-hidpy-stage-3.ipynb: that executes the third stage of the pipeline that __compares between average statistics of Subpopulations from different biological conditions__. 

## Notebook 00-install-dependencies.ipynb
This notebook is composed of a single panel, where all the dependencies are listed in the ```packages``` list including the specific versions that were used to run the code. 

```
# Required packages 
packages = [['numpy', '1.22.3'],
            ['matplotlib', '3.5.1'],
            ['seaborn', '0.11.2'],
            ['tqdm', '4.63.0'],
            ['pomegranate', '0.14.8'] ,
            ['scipy', '1.8.0'],
            ['opencv-python', '4.6.0.66'] ,
            ['joblib', '1.1.0'],
            ['multiprocessing', '3.8.1']]

```

### Note 
The multi-processing package cannot be installed in [Python 3.8](https://github.com/pytorch/pytorch/issues/36515) onwards. From [Python 3.8], it is a built-in module in Python, for further details, please consult this [page](https://docs.python.org/3/library/multiprocessing.html). 

## Notebook 01-hidpy-stage-1.ipynb

In this notebook, we load the input video sequence, compute the optical flow maps, compute the trajectories, compute the MSD and apply Bayesian inference to the MSD.

The parameters of the input data are updated in the input panel 1.2. The user can set the following parameters: 

```
# Input video sequence (single sequence)   
video_sequence = '%s/../data/h2b/h2b.tif' % os.getcwd()

# Output directory 
root_output_directory = '%s/../../hidpy.output/' % os.getcwd()

# Pixel threshold, this value should be tested with trial-and-error
pixel_threshold = 0.05 

# Pixel size (should be in microns, and should be known from the microscope camera)
pixel_size = 0.088

# Time step (should be in seconds)
dt = 0.200  

# The models. Users must either select all or some of them  
models_selected = ['D','DA','V','DV','DAV'] 

# Get the prefix, typically with the name of the video sequence  
prefix = '%s_pixel-%2.2f_dt-%2.2f_threshold_%s' % (pathlib.Path(video_sequence).stem, pixel_size, dt, pixel_threshold)
```

### Notes
+ The __pixel threshold__ value is selected based on trial and error. After loading the sequence, compute the trajectories and verify if the computed trajectories are acceptable to run the MSD step or not. 
+ The __pixel size__ and __dt__ values are obtained from the meta-data associated with the imaging sequence. 
+ The current implementation supports loading video sequences in __.tif__, __.tiff__, __.avi__ and __.mp4__ formats. 
+ The analysis results will be generated to the __root output directory__.  
+ Users are allowed to set the __prefix__ string, which will be used to label the output files.  
+ Make sure that the output directory is not created in the same directory of the repository. 

For Batch use: This cell should be marked as 'Parameters' for reference check: [page] (https://papermill.readthedocs.io/en/latest/usage-parameterize.html)

### Procedure 

Assuming that we will use the __single-cell__ dataset located in this [directory](https://github.com/haitham-shaban/hidpy/tree/main/data/single-cell/), the output prefix should be: __single-cell_pixel-0.07_dt-0.20_threshold_170__

1. After loading the video sequence (1.3), the frames are stored in the __frames__ list. 

2. We verify the sequence by plotting the first and last frames (1.4). The resulting frames will be displayed on the notebook, and will also be written to the output directory [__single-cell_pixel-0.07_dt-0.20_threshold_170.png__]

<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170.png" width=300>
</p>

3. The optical flow is then computed and the results are stored in the __u__ and __v__ matrices (1.5). 

4. The resulting optical flow is interpolated only once and the __u__ and __v__ matrices are updated (1.6). 

5. We then create a nuclear mask using Otsu threshold to verify the shape got processed (1.7). The threshold used to create this mask can be updated in the __threshold_size__ parameter. Note that the mask is flipped along the X-axis. 

6. The trajectories are then computed (1.8). We plot two images, a simple one on the initial frame, with which we can see the distribution of the trajectories (__single-cell_pixel-0.07_dt-0.20_threshold_170_trajectory.png__) and another one with quiver diagrams (__single-cell_pixel-0.07_dt-0.20_threshold_170_trajectory_quiver.png__) to verify the directions of the trajectories. Note that te quiver trajectory image is relatively larger in terms of resolution to be able to observe the directionality of the arrows. 

<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_trajectory.png" width=300>
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_trajectory_quiver.png" width=300>
</p>

7. The mean square displacement is then computed and fit to the models using Bayesian inference (1.9). This step will take a few minute to execute. It uses all the CPU cores in your machine. 

8. We then plot the different maps representing the model selection [__single-cell_pixel-0.07_dt-0.20_threshold_170_model_selection.png__], diffusion constant [__single-cell_pixel-0.07_dt-0.20_threshold_170_diffusion_constant_matrix.png__], anomalus exponent [__single-cell_pixel-0.07_dt-0.20_threshold_170_anomalous_matrix.png__] and the drift velocity [__single-cell_pixel-0.07_dt-0.20_threshold_170_drift_velocity_matrix.png__]. The resulting plots are also saved into png images and displayed on the notebooks. 

<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_model_selection.png" width=150>
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_diffusion_constant_matrix.png" width=150>

  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_diffusion_constant_matrix.png" width=150>
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_drift_velocity_matrix.png" width=150>
</p>

9. The intermediate results that will be used in the second notebook, will be then stored to __.pickle__ files (1.11).

## Notebook 02-hidpy-stage-2.ipynb

This stage loads the intermediate results (__.pickle files__) generated from the analysis of the first stage and applies user-defined deconvolution models and plots the analysis results to complete the workflow.

1. Adjust in the input panel that paths where the __.pickle files__ that are generated in the first stage are located (2.2). The user should choose the maximum number of distributions before executing the following panels. The other parameters (nbins and tick_count are only for display). 

2. The content of the picke files are loaded, and then ... CESAR

<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_d_a_v_multiple.png" width=800>
</p>

<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_d_a_v_constrained.png" width=800>
</p>

3. 

<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_Populations_D.png" width=600>
</p>
<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_Populations_A.png" width=600>
</p>
<p align="center">
  <img src="https://github.com/haitham-shaban/hidpy/wiki/images/single-cell_pixel-0.07_dt-0.20_threshold_170_Populations_V.png" width=600>
</p>

## Notebook 03-hidpy-stage-3.ipynb

This notebooks loads the statitics from stage 2, but only for different conditions.

1. CESAR

## General Notes 
* The documentation of every stage and substage is available using the Markdonw language within the notbooks. 
* There are certain panels in the notebooks where users can set their own variables. These panels are editable, otherwise and particulary if you find the following note: __Note: Please do NOT edit this panel.__, these panels cannot be edited by the user.

* Each stage in the notebook has an identifier, for example: 1.1, 1.2, ... Therefore and in case you report an error, please send use this identifier to report the issue, and it would be better to attach a screenshot of the issue to let us help you easily. 


