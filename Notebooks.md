# Running HidPy using Python notebooks

The pipeline consists of the following notebooks: 
+ 00-install-dependecies.ipynb: that is excuted only once to __verify if all the dependencies are installed__. If all the packages are installed sucessfully, you don't need to execute this notebook. However, we recommend executing this notebook at least once such that the Python interperter used in your Pythonnotebook environment has all dependencies required to run HiDPy. 

+ 01-hidpy-stage-1.ipynb: that executes the first stage of the pipeline that performs __the optical flow, trajectory and MSD computations__. 

+ 02-hidpy-stage-2.ipynb: that executes the second stage of the pipeline that applies __deconvolution into discrete subpopulations using a general mixture model (GMM)__. 

+ 03-hidpy-stage-3.ipynb: that executes the third stage of the pipeline that __compares between average statistics of Subpopulations from different biological conditions__. 


## Notes 
* The documentation of every stage and substage is available using the Markdonw language within the notbooks. 

* There are certain panels in the notebooks where users can set their own variables. These panels are editable, otherwise and particulary if you find the following note: __Note: Please do NOT edit this panel.__, these panels cannot be edited by the user.

* Each stage in the notebook has an identifier, for example: 1.1, 1.2, ... Therefore and in case you report an error, please send use this identifier to report the issue, and it would be better to attach a screenshot of the issue to let us help you easily. 


