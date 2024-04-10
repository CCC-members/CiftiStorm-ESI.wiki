## Table of Contents

* [Prerequisities](https://github.com/CCC-members/CiftiStorm/wiki/Installation-and-Usage-Instructions#prerequisites)
* [Installation](https://github.com/CCC-members/CiftiStorm/wiki/Installation-and-Usage-Instructions#installation)
* [Getting example data](https://github.com/CCC-members/CiftiStorm/wiki/Installation-and-Usage-Instructions#getting-example-data)
* [Running the HCP Pipelines on example data](https://github.com/CCC-members/CiftiStorm/wiki/Installation-and-Usage-Instructions#running-the-hcp-pipelines-on-example-data)
* [Structural Preprocessing](https://github.com/CCC-members/CiftiStorm/wiki/Installation-and-Usage-Instructions#structural-preprocessing)
* [Functional Preprocessing](https://github.com/CCC-members/CiftiStorm/wiki/Installation-and-Usage-Instructions#functional-preprocessing)


## Prerequisites

### Structural Preprocessing
1. Linux Operation System
2. [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/rel6downloads) 6
3. [Ciftify](https://edickie.github.io/ciftify/#/) toolbox
4. [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation) 6 or higher
5. [/plugins/HCP_CompProc](https://github.com/CCC-members/CiftiStorm-ESI/tree/master/tools/HCP_CompProc) OR [HCP_Compliant_processor](https://github.com/CCC-members/HCP_compliant_processor)

### MEEG EEGLAB preprocessing
1. Mac/Windows/Linux Operating System
2. [MATLAB](https://www.mathworks.com/products/matlab.html) >= R2018a
3. [EEGLAB](https://sccn.ucsd.edu/eeglab/download.php)
4. [MEEGprep](https://github.com/CCC-members/CiftiStorm-ESI/tree/master/plugins/MEEGprep) OR [MEEGprep](https://github.com/CCC-members/MEEGprep)

### CiftiStorm-ESI processing (Structural and Functional integration)
1. Mac/Windows/Linux Operating System
2. [MATLAB](https://www.mathworks.com/products/matlab.html) >= R2018a
3. [Brainstorm](https://neuroimage.usc.edu/brainstorm/Introduction) Toolbox
4. [CiftiStrom-ESI](https://github.com/CCC-members/CiftiStorm)
#### CiftiStorm data inputs
1. Ciftify outputs (Structurals segmentation)
2. FSL_bet outputs (Non-brain tissue)
3. EEGLAB outputs (MEEG preprocessed)

### ESI processing (BC-VARETA Toolbox)
1. Mac/Windows/Linux Operating System
2. [MATLAB](https://www.mathworks.com/products/matlab.html) >= R2018a
3. [BC-VARETA](https://github.com/CCC-members/CiftiStorm-ESI/tree/master/plugins/BC-VARETA) OR [BC-VARETA Toolbox](https://github.com/CCC-members/BC-VARETA_Toolbox)

## Installation
### Download [CiftiStorm-ESI](https://github.com/CCC-members/CiftiStorm) pipeline

### MEEGprep configuration
* Check the full parameters description [Here]()
1. General process [[File]](https://github.com/CCC-members/CiftiStorm-ESI/blob/master/plugins/MEEGprep/config_properties/general_params.json)
2. Functional data [[File]](https://github.com/CCC-members/CiftiStorm-ESI/blob/master/plugins/MEEGprep/config_properties/preproc_params.json)

### CiftiStorm configuration
* Check the full parameters description [Here](https://github.com/CCC-members/CiftiStorm/wiki/Parameters-configuration)
1. General process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/general_params.json)
2. Import anatomy process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_import_anat.json)
3. Import channel process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_import_channel.json)
4. Compute Headmodel process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_comp_headmodel.json)
5. Structural and Functional integration [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_integration.json)

### BC-VARETA configuration
* Check the full parameters description [Here]()
1. General parameters [[File]](https://github.com/CCC-members/CiftiStorm-ESI/blob/master/tools/BC-VARETA/bcv_properties/general_params.json)
2. Sensor level parameters [[File]](https://github.com/CCC-members/CiftiStorm-ESI/blob/master/plugins/BC-VARETA/bcv_properties/sensor_params.json)
3. Activation level parameters [[File]](https://github.com/CCC-members/CiftiStorm-ESI/blob/master/plugins/BC-VARETA/bcv_properties/activation_params.json)
3. Connectivity level parameters [[File]](https://github.com/CCC-members/CiftiStorm-ESI/blob/master/plugins/BC-VARETA/bcv_properties/connectivity_params.json)

## Getting example data
Get the example data in this [link](https://lstneuro-my.sharepoint.com/:u:/g/personal/ariosky_neuroinformatics-collaboratory_org/EXsLuUZJ-T1Dlf8kuU73xXkBZR5ckPz8vQK0xFBZlacWAA?e=t7CfZ4) and check the [documentation](https://github.com/CCC-members/CiftiStorm/wiki/Getting-and-running-the-example-data)


