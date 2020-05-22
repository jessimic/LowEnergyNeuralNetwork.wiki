Note: Currently only have explanation and examples for running network on Illume (using HTCondor). No information on using processing scripts, though only the first step requires IceTray, which can be loaded using cvmfs. See running on HPCC for cvmfs steps--not repeated here since it has not been tested on Illume.

### Environments

- CNN Training and Testing:
	- Need tensorflow, keras, and python!
	- Option 1: anaconda
		- Install anaconda
		- Create a virtual env `conda create -n tfgpu`
		- Go into virtual env `conda activate tfgpu`
		- Add necessary libraries:
			- `pip install tensorflow`
			- `pip install keras`
			- `pip install matplotlib`
		- Advantage of this option: easier to update, not a "static container"
		- Disadvantage of option: Tensorflow's GPU interaction has been known to stop working suddenly on HPCC, and the only solution found so far is to reinstall anaconda and then recreate virtual env

### Submitting Jobs
- Example job submission scripts in `make_jobs_condor`
- Run CNN: Training the CNN
	- Use tensorflow virtual env to run CNN
	- Kill and recall tensorflow script every handful of epochs (memory leak that adds ~2min per epoch otherwise)
		- STEPS should correspond to the number of files in your data set
	- Assumes there is a folder called `output_plots` in your main directory
	- Should request GPU and about 27G