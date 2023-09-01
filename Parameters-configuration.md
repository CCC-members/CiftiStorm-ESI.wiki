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
### Anatomy type parameters


## Import channel process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_import_channel.json)

## Compute Headmodel process [[File]](https://github.com/CCC-members/CiftiStorm/blob/master/config_properties/process_comp_headmodel.json)


