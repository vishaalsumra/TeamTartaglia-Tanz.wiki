# Using the afni_reface_run command to deface or reface high-res anatomical T1w MRI data

The purpose of running the script is to anonymize and de-identify data for upload to high-power computing clusters or sharing data.

## Code:
[run_afni_refacer.sh](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/run_afni_refacer.sh)

## Steps:
1.	Download AFNI following these instructions: https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/background_install/install_instructs/index.html
You will need to select the correct download for your OS and then make sure prerequisites are installed. 

2.	Open a terminal at your bids data directory parent folder and `source /path_to/run_afni_refacer.sh`

It is expecting the following directory structure:

![](https://github.com/vishaalsumra/TeamTartaglia-Tanz/blob/main/images/AFNI_screenshot.png)

3.	It will take approx. 5 minutes to run per subject (50 subjects will take just over 4 hours).  The output will be 5 different nii.gz volumes:

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

Volume | Description
-- | --
Defaced volume | 0s in face and ears region
Refaced volume | Smoothed generic face in face and ears region
Refaced plus volume | Smoothed generic face in face, ear and skull region
Face replacing volume | Face and ears used to replace
Face replacing volume | Face, ears and skull used to replace

</html>
