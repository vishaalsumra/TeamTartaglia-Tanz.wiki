# Instructions to make GE MRI data behave like BIDS-converted data

The purpose of running these scripts is to create a BIDS-compliant dataset out of GE MRI data, which BIDS conversion software does not work on.

## Code:
tar_extract.sh
dcm2niix_loop.sh
mkdir_bids.sh
rename_move_bids.sh
add_sub_prefix.sh

## Steps:

1.	Create the following directory structure to start:


2.	Open a terminal at your original_scans directory and source tar_extract.sh
This script will create a subjects.txt file to loop over all your subject directories and extract all your compressed tar and tar.gz files 

3.	From the orginal_scans directory, source dcm2niix_loop.sh
This script will loop over all subjects and all extracted scan directories to convert the .MR files to nii and json sidecars.  It will pull identifying information to name the converted files after their scan type. 
