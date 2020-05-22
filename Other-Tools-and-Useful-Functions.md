- `PlottingFunctions.py` - long script containing most of the plotting functions and stastics used for testing
	- `get_RMS`
	- `get_FWHM`
	- `find_countours_2D`
	- `plot_history`
	- `plot_history_from_list`
	- `plot_history_from_list_split`
	- `plot_distributions_CCNC`
	- `plot_distributions`
	- `plot_2D_prediction`
	- `plot_2D_prediction_fraction`
	- `plot_resolution_CCNC`
	- `plot_single_resolution`
	- `plot_compare_resolution`
	- `plot_systematic_slices`
	- `plot_bin_slices`

- `handle_data.py` - Functions to handle data processing
	- `Shuffler`
	- `CutMask`
	- `VertexCut`
	- `SplitTrainTest`

- `scaler_transformations.py` - Functions that apply specific transformations to prerpare data for quicker training

- `apply_containment.py` - Cuts out events that don't end in the containment region, should be applied to a file already gone through final level processing
	- Will make a "not flat" dataset
	- Will reduce the number of events in dataset
	- Can be applied to any final level dataset

- `get_statistics.py` - Functions that find statistics (max, min, quartiles) to apply transformations on training data
	- No longer used, typically use static near-maximum values now