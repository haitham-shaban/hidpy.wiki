# Running HidPy using Python notebooks

The pipeline consists of three notebooks: 
+ 01-install-dependecies.ipynb: that is excuted only once to __verify if all the dependencies are installed__. 
+ 02-hidpy-stage-1.ipynb: that executes the first stage of the pipeline that performs __the optical flow, trajectory and MSD computations__. 
+ 03-hidpy-stage-2.ipynb: that executes the second stage of the pipeline that applies __deconvolution into discrete subpopulations using a general mixture model (GMM)__. 
+ 04-hidpy-stage-3.ipynb: that executes the third stage of the pipeline that __compares between average statistics of Subpopulations from different biological conditions__. 


The documentation of every stage and substage is available using the Markdonw language within the notbooks.  