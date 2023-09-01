## General process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/general_params.json)
### Parameters
    - modality     --> Electrophysiology data modality (EEG or MEG)
    - name         --> Processing name
    - bst_config   --> Configuration structure for Brainstorm processing
        - protocol_name  --> Brainstorm protocol name
        - protocol_reset --> Reset the protocol information if the protocol already exists in the Brainstorm database (true|false)
        - bst_path       --> Brainstorm Toolbox root directory
        - db_path        --> Path to create the Brainstorm database. (local) Will create it in the user's home directory. Define a real path in another case.
        - after_MaQC     --> Define as false to the first processing and true after channel correction to recompute the Headmodel and the Leadfield.
    - output_path   --> Path directory for the analysis outputs.
    - tmp_path      --> Path directory for temporary files. (local) as default. Define a real directory in another case. 
## Import anatomy process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_import_anat.json)
### Anatomy's type parameters
    - anatomy_type:type --> Select the anatomy type to run in the (type_list) structure
    - type_list         --> List of different anatomy configurations.
        1. default_anatomy
            - template_name    --> Brainstorm's Anatomy template name. See **bst_templates/bst_default_anatomy.json** file as reference 
            - default_atlas    --> Brainstorm's default atlas to use in the analysis See
        2. hcp_anat_template
            - base_path        --> Path directory for the anatomy template in HCP format
            - T1w_file_name    --> T1w file name in the HCP structure
            - Atlas_file_name  --> Alas file name in the  HCP Structure
        3. hcp_anat_individual 
            - base_path        --> Path directory for the anatomy template in HCP format
            - T1w_file_name    --> T1w file name in the HCP structure
            - Atlas_file_name  --> Alas file name in the  HCP Structure
    - common_params (Independent parameters for all anatomy types)
        - mri_transformation  --> (Optional)(Transformation file to apply in the MRI)
            - use_transformation  --> (true|false) in case you want to use MRI transformation.
            - base_path           --> Base path directory. Subject's parent directory
            - file_name           --> Refence file path after Subject's directory
        - non_brain_surfaces --> FSL Bet command output
              - base_path           --> FSL Bet root directory
        - layer_desc         --> Layer descriptor structure
            - desc                --> Options <<white>> OR <<midthickness>> OR <<pial>> OR <<bigbrain>> multilayer like bigbrain OR <<fs_LR>> like HCP FSAve (three layers).
        - surfaces_resolution --> Numbers of vertices for downsampling each surface
            - nverthead     --> Scalp's number of vertices. Default: 8000
            - nvertskull    --> Skull's number of vertices. Default: 8000
            - nvertcortex   --> Cortex's number of vertices. Default: 8000        

## Import channel process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_import_channel.json)
    - channel_type    -->  Select the type of import channel process to be used. <<1>> Use raw data. <<2>> Use BST default template
        - raw_data    -->  Configuration for Raw data processing
            - base_path     --> Root directory of the raw data
            - file_location --> Reference path for the raw data (after the subject folder)
            - data_format   --> Standart format for the data
            - isfile        --> Define true if the data is a file or false if a folder.
        - import_channel -->    Select the group and name of the sensor layout. See bst_templates/bst_layout_default.json file.
            - group_layout_name    --> 
            - channel_layout_name  -->

## Compute Headmodel process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_comp_headmodel.json)
    ### Default parameter configuration  
    - radii
    - conductivity
    - BemNames
    - BemCond
    - BemSelect
    - Method      --> Recommended options EEG=<<openmeeg>> MEG=<<os_meg>>. Others options <<meg_sphere>> <<eeg_3sphereberg>> <<duneuro>> 
        - value
    - method_type
        - openmeeg
            - EEGMethod
            - isAdjoint
            - isAdaptative
            - isSplit
            - SplitLength
        - os_meg
            - MEGMethod
        - duneuro
            - FemCond
            - FemSelect
            - Isotropic
            - UseTensor
            - FemMesh
                - Method
                    - value
                - MeshType
                    - value
                - MaxVol
                    - value
                - KeepRatio
                    - value
                - MergeMethod
                    - value
                - VertexDensity
                    - value
                - NbVertices
                    - value
                - NodeShift
                    - value
                - Downsample
                    - value
                - Zneck
                    - value



