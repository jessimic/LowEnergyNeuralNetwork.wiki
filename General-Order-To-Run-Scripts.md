For generating a dataset from i3 simulation to training and testing the CNN, the main components of the code are listed below in order. They will link to other pages with more in depth descriptions about the code components and how to run them.

1. [Create hdf5 files from i3 files](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Processing-Scripts-(Getting-Data-into-Training-Testing-Format)) (`create_training_file_perDOM_nocut.py`)
2. [Flatten energy distribution](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Processing-Scripts-(Getting-Data-into-Training-Testing-Format)) (optional, for training) (`flatten_energy_distribution.py`)
3. [Cut, concatenate, and transform data for easier training](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Processing-Scripts-(Getting-Data-into-Training-Testing-Format)) (`cut_concat_transform_separate_files.py`)
4. [Train the CNN](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Training-and-Testing-Scripts) (`CNN_LoadMultipleFiles.py`)
5. [Make testonly file](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Training-and-Testing-Scripts) (`make_test_file.py`)
5. [Test the CNN](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Training-and-Testing-Scripts) (`CNN_TestOnly.py`)