# Follow the steps below to run the test data.
1. [Download the test data](https://github.com/CCC-members/CiftiStorm/wiki/Getting-and-runing-the-example-data#download-the-test-data)
2. [Configure the properties files](https://github.com/CCC-members/CiftiStorm/wiki/Getting-and-running-the-example-data#configure-the-properties-files)
3. [Run CiftiStorm pipeline](https://github.com/CCC-members/CiftiStorm/wiki/Getting-and-running-the-example-data#run-ciftistorm-pipeline)

## Test data
Download the test data [here](https://lstneuro-my.sharepoint.com/:u:/g/personal/ariosky_neuroinformatics-collaboratory_org/EWhImrl39pBIr7EW11sVR4MBe-ydmnG_DpqG0vOqoEWI0A?e=xesH0x)
### Test data structure
    CiftiStorm_test_data.zip
        - CiftiStorm_test_data
            - Ciftify   --> Ciftify outputs for the sample subjects
                - sub-CBM00001
                - sub-CBM00002
                - sub-CBM00008
                - sub-CBM00009
                - sub-CBM00010
            - Non_brain --> FSL Bet outputs for the sample subjects
                - sub-CBM00001
                - sub-CBM00002
                - sub-CBM00008
                - sub-CBM00009
                - sub-CBM00010
            - EEG --> CHBMP sample data in BiDS format
                - sub-CBM00001
                - sub-CBM00002
                - sub-CBM00008
                - sub-CBM00009
                - sub-CBM00010


## Run [plugins/MEEGprep](https://github.com/CCC-members/CiftiStorm-ESI/tree/master/tools/MEEGprep) (Structural and Functional integrator)

## Configure the properties files
*  For the sample data, only modify the following parameters and keep the default parameter's values
*  Check the full parameters configuration [Here](https://github.com/CCC-members/CiftiStorm/wiki/Parameters-configuration) 
1. CiftiStrom/cfs_properties/[general_params.json](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/general_params.json)
>     .....
>     "bst_config":{
>         .....
>         "bst_path":"/root/path/to/brainstorm3",
>         .....
>     }
>     "output_path":"/path/to/outputs",
>     .....   
2. CiftiStrom/cfs_properties/[process_import_anat.json](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_import_anat.json)
>     .....
>     "type_list":[
>         {
>             ......
>         },
>         {
>             .....
>         },
>         {
>             "id":3,
>             .....,
>             "base_path":"/root/path/to/Ciftify",
>             "T1w_file_name":"T1w.nii.gz",
>             "Atlas_file_name":"aparc+aseg.nii.gz"
>         }
>     ],
>     .....,
>     "non_brain_surfaces":{
>         .....
>         "base_path":"/root/path/to/Non-brain_Surfaces"
>     }
>     .....
3. CiftiStrom/cfs_properties/[process_import_channel.json](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_import_channel.json)
>     .....
>     Keep the default values for the example
>     .....
4. CiftiStrom/cfs_properties/[process_comp_headmodel.json](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_comp_headmodel.json)
>     .....
>     Keep the default values for the example
>     .....
5. CiftiStrom/cfs_properties/[process_integration.json](https://github.com/CCC-members/CiftiStorm/blob/master/cfs_properties/process_integration.json)
>{
>    .....
>    "preproc_data":{
>        "description":"Select the base path for the  preprocessed EEG or MEG",
>        "base_path":"/root/path/to/preprocessed/MEEG/data"
>    .....
>}

## Run CiftiStorm pipeline
1. Open MATLAB on the CiftiStorm pipeline folder
2. Run on Matlab console "Main nogui" command
>     Main nogui
## Output structure


## CiftiStorm Manual Quality Control
1. On the CiftiStorm output folder, find the "/BST/Reports" directory, then identify the current Subject and open the SubjectID.html file to check the quality of each processing step.
2. Open the current subject on Brainstorm and correct the possible issues.
3. Rerun CiftiStrom pipeline after change the parameter after_MaQC as true on [CiftiStorm](https://github.com/CCC-members/CiftiStorm/tree/master)/[config_properties](https://github.com/CCC-members/CiftiStorm/tree/master/config_properties)
/[general_params.json](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/general_params.json) 
>     "after_MaQC":{
>          "run":true
>      }
* Run
>     Main nogui


## Run [plugins/BC-VARETA](https://github.com/CCC-members/CiftiStorm-ESI/tree/master/tools/BC-VARETA) (ESI processing)