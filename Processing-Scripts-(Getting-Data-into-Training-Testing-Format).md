## Example Processing Flat Training Sample
- Generate hdf5 files with `create_training_file_perDOM_nocut.py`
	- Best performance is running in parallel (give script one infile)
	- Use setup in `/make_jobs/create_hdf5/` to generate many job scripts
	- `create_job_files_single_training.sh` makes a job script for every file in the specified folder
	- `job_template...` should have all the flags/args you want for `create_training` code 
	- You can submit all these as jobs or run them locally with bash
- To flatten energy distribution, use `flatten_energy_distribution.py`
	- Use `check_energybins.py` ([code description](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Scripts-to-Evaluate-Check-Data)) to apply cuts and find optimal input for "max_per_bins" arg
	- Concatenating is the time bottleneck, so suggest to run in segments
	- Don't forget to cut! Beware of the defaults
		- Energy max
		- Energy min
		- Event type (CC, NC, track, cascade, etc.)
		- Vertex start position
		- Containment cut (i.e. end position)
	- MAKE SURE TO SHUFFLE BEFORE SEPARATING INTO VARIOUS OUTFILES
	- Separating into outfiles will speed up the transform processing (next step), so it is suggested to do here (AFTER SHUFFLING)
	- Example scripts in `/make_jobs/make_even/`
	- Example for batches of submission scripts (one for each sim number): 
```
python $INDIR/flatten_energy_distribution.py -i NuMu_140000_000???_level2_sim2.zst_lt200_NOvertex_IC19.hdf5 
-o NuMu_140000_level2_sim2_IC19 --emax 100 --emin 5 --max_per_bin 36034 
--cuts CC --shuffle False --num_out 1 --start "old_start_DC" --end "all_end"
```
	- Example for final level submission script (put 7 intermediate files together):
```
python $INDIR/flatten_energy_distribution.py -i NuMu_140000_level2_sim?_IC19lt150_CC_start_IC7_all_end_flat_145bins_46240evtperbin.hdf5
-o NuMu_140000_level2_IC19_ --emax 100 --emin 5 --max_per_bin 36034
--cuts CC --start old_start_DC --shuffle True --num_out 7
```
	- Scripts for HPCC in `make_jobs/
- Cut, concatenate, and transform data with `cut_concat_transform_separate_files.py`
	- If you already cut and concatenated with the `flatten_energy_distribution`, then you won't need to use that functionality here
	- You can use the cut and concat features if skipped flattening (like for a testing sample)
	-  Don't forget to cut! Not as important if already cut during flatten, but beware of the defaults
		- Energy max
		- Energy min
		- Event type (CC, NC, track, cascade, etc.)
		- Vertex start position
		- Containment cut (i.e. end position)
	- MAKE SURE TO SHUFFLE BEFORE SEPARATING INTO VARIOUS OUTFILES
		- You don't need to shuffle again, if you already did in the last step
	- Example scripts in `/make_jobs/make_even/transform` and `/make_jobs/concat`
	- Example for transforming one file
```
python $INDIR/cut_concat_transform_separate_files.py -i NuMu_140000_level2_IC19_lt150_CC_start_IC7_all_end_flat_145bins_46240evtperbin_file00.hdf5
-o NuMu_140000_level2_IC19_lt150_CC_start_IC7_all_end_flat_145bins_46240evtperbin_file00
-c CC --emax 100 --emin 5 --shuffle False --trans_output True --tmax 200.0 --num_out 1
```

## Description of Scripts
- `create_training_file_perDOM_nocut.py` - data from i3 to output hdf5
	- Takes in one or many i3 files
	- Extracts pulses, summarizes pulses per DOM, discards pulses not passing cuts
		- Only keep events with ONE DeepCore SMT3 trigger
		- Only keep pulses in [-500, 4000] ns of trigger
		- Event has SRTTWOfflinePulsesDC frame (cleaned pulses)
		- Event header has InIceSplit
		- First particle in the MCTree must be a neutrino
	- Shifts all pulses by trigger time (all null hits at -20000, moved to more reasonable position during transform)
	- Functionality:
		- Can do any number of IC strings (put numbers in IC_near_DC_strings list)
		- Cleaned (SRTTWOfflinePulsesDC) or uncleaned (SplitInIcePulses) pulses, parser arg
		- Output reco labels array from pegleg or retro reco, parser arg
		- Emax cut (cut any event above specified energy max)
	- REQUIRES THE ICECUBE SOFTWARE (see `make_jobs/create_hdf5/` for example on hpcc)
	- Outputs the input features [evt # x 8 x 60 x 5] for DC and [evt # x 19 x 60 x 5] for IC and the output features [evt # x 12] for truth labels
		- Output labels: [nu energy, nu zenith, nu azimuth, nu time, nu x, nu y, nu z, track length (0 for cascade), isTrack, flavor, type (anti = 1), isCC]
		- Input feature summary variables: [sum charges, time first pulse, Time of last pulse, Charge weighted mean time of pulses, Charge weighted standard deviation of pulse times]
Can also put out a [evt # x 7] labels for old reco
		- Reco labels: [nu energy, nu zenith, nu azimuth, nu time, nu x, nu y, nu z, track length]

- `create_training_single_file_perDOM.py` - data from i3 to output hdf5 WITH MORE CUTS
	- Same information as for `create_training_file_perDOM_nocut.py`
	- Additional cuts:
		- Always has a starting vertex cut, can be DC or IC7
		- Optional ending position cut, parser arg
		- Fraction drop of cascade or track (automatically off)
	- Downside: may need to rerun if the vertex or ending position isn't set, can make these cuts later if you use `create_training_file_perDOM_nocut.py`

- `flatten_energy_distribution.py` - reads in multiple files and saves events only if that current energy bin has not reached its maximum
	- Throws away any event that is "superfluous" after maximum reached per bin
	- User specifies maximum per bin (use `check_energybins.py` to determine -- see [code description](https://github.com/jessimic/LowEnergyNeuralNetwork/wiki/Scripts-to-Evaluate-Check-Data)) and GeV size of bins
	- Cuts can be applied to get accurate number of events in sample:
		- Vertex cut start, parser arg
		- Ending position cut, parser arg
		- Energy maximum, parser arg
		- Energy minimum, parser arg
	- Can output more than 1 file, to split events between (so files are not so large)
	- MUST shuffle if using NUM_OUT > 1
	- Outputs `features_DC`, `features_IC`, `labels`, `num_pulses_per_dom`, `trigger_time`, and optional `reco_labels` to use for statitics/comparisons later

- `cut_concat_transform_separate.py`

- `cut_concat_separate_files.py`

- `make_test_file.py` - Concatenates arrays in file(s) and outputs one "testonly" file
	- Use to create large, many file, flat datasets into one testing file
		- Only pulls from the testing sets in this case (unused during training)
		- Give multiple files to pull from, puts together the training sets from these files
	- Use to create large, single file with all the data for testing in the Old Reco sets
		- Old samples like DRAGON or newly generated OscNext are not flat so we use them ONLY for training
		- Instead of writing a different pipeline to create these sets, they go through the regular pipeline
		- This last step takes all "Training", "Validation" and "Testing" arrays and makes them into one large "Testing" array
		- USE THE FLAG `--old_reco` to have the script put all train, test, validate into one
