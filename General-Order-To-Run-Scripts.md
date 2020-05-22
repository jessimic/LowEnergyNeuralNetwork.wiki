For generating a dataset from i3 simulation to training and testing the CNN, the main components of the code are listed below in order. They will link to other pages with more in depth descriptions about the code components and how to run them.

1. Create hdf5 files from i3 files (`create_training_file_perDOM_nocut.py`)
2. Flatten energy distribution (optional, for training) (`flatten_energy_distribution.py`)
3. Cut, concatenate, and transform data for easier training (`cut_concat_transform_separate_files.py`)
4. Train the CNN (`CNN_LoadMultipleFiles.py`)
5. Make testonly file (`make_test_file.py`)
5. Test the CNN (`CNN_TestOnly.py`)