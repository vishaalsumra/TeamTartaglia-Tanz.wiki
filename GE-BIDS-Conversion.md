# Instructions to make GE MRI data behave like BIDS-converted data

The purpose of running these scripts is to create a BIDS-compliant dataset out of GE MRI data, which BIDS conversion software does not work on.

## Code:
  [tar_extract.sh](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/tar_extract.sh)

 [dcm2niix_loop.sh](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/dcm2niix_loop.sh)

 [mkdir_bids.sh](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/mkdir_bids.sh)
 
 [rename_move_bids.sh](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/rename_move_bids.sh)

 [add_sub_prefix.sh](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/add_sub_prefix.sh)

## Steps:

1.	Create the following directory structure to start:

![](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/images/BIDS_con_directory_structure.png)


2.	Open a terminal at your original_scans directory and `source tar_extract.sh`

This script will create a subjects.txt file to loop over all your subject directories and extract all your compressed tar and tar.gz files 

3.	From the orginal_scans directory, `source dcm2niix_loop.sh`

This script will loop over all subjects and all extracted scan directories to convert the .MR files to nii and json sidecars.  It will pull identifying information to name the converted files after their scan type. 

>Note: Scan naming may be inconsistent subject to subject, make sure it consistently matches the scan names being copied in rename_move_bids.sh and all scans you want in your bids dataset are included in this script. It currently includes:
>* SAGITTAL_IR-SPGR
>* AX_T2_FRFSE
>* AX_T2_FLAIR
>* fMRI_RESTING
>* DTI_ASSET...
>* AX_DTI...
>* 3D_ASL_real
>* 3D_ASL_reala


4.	Navigate back to the project directory above orginal_scans and `source mkdir_bids.sh`

This script creates the empty directory structure for your bids converted data that you will populate in the next step.

![](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/images/mkdir_bids_image.png)


5.	Open terminal at project directory and `source rename_move_bids.sh`

This script is going to copy all the converted nii and json files from your original_scans directory to your new BIDS directories and populate the anat, dwi, func, and perf subdirectories.

Using the FTLD dataset as an example, here is what types of scans will populate which folders:

![](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/images/rename_move_bids.png)


6.	Finally, open a terminal at the BIDS_data directory and `source add_sub_prefix.sh`

This script simply adds the sub- prefix for each subject directory, following BIDS naming convention.



