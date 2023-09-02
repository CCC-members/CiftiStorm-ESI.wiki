# Follow the steps below to run the test data.
1. [Download the test data](https://github.com/CCC-members/CiftiStorm/wiki/Getting-and-runing-the-example-data#download-the-test-data)
2. [Configure the files](https://github.com/CCC-members/CiftiStorm/wiki/Getting-and-runing-the-example-data#configure-the-files)
3. [Run CiftiStorm pipeline](https://github.com/CCC-members/CiftiStorm/wiki/Getting-and-runing-the-example-data#run-ciftistorm-pipeline)

## Test data
Download the test data [here](https://lstneuro-my.sharepoint.com/:f:/g/personal/ariosky_neuroinformatics-collaboratory_org/EnvIZVoYfRFJkID1HAEPzMQBev2_EdBp6RisVPTId4gENQ?e=RUzONn)
## Configure the properties files
*  For the sample data, only modify the following parameters
*  To check the full parameters configuration see: 
1. CiftiStrom/config_properties/[general_params.json](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/general_params.json)
>     .....
>     "bst_config":{
>         .....
>         "bst_path":"/root/path/to/brainstorm3",
>         .....
>     }
>     "output_path":"/path/to/outputs",
>     .....   
2. CiftiStrom/config_properties/[process_import_anat.json](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_import_anat.json)

3. CiftiStrom/config_properties/[process_import_channel.json](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_import_channel.json)

4. CiftiStrom/config_properties/[process_comp_headmodel.json](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_comp_headmodel.json)

## Run CiftiStorm pipeline
