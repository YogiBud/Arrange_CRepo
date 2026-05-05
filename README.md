# Project Name
In this project, we aim to make a example repository for how to arrange analysis files and folder structure. This is a template repository for data analysis projects.

In vscode to keep from getting angry messages about your R version not matching your R version path in the settings, change your settings json for each project to specify which version of R to use for that project: .vscode/settings.json:
{
  "r.rterm.linux": "/export/apps/opt/R/4.5.0-foss-2020a/bin/R",
  "r.rpath.linux": "/export/apps/opt/R/4.5.0-foss-2020a/bin/R",
}
Making the .vscode/settings.json folder for each project is a way around this. The root cause seems to be the vscode has multiple processes running in the background for linting, languageserver, etc.. and they key off of the R version in the R extension settings.

## Folder Structure
Parent.qmd

.gitignore

rv init #initialise the rv and this will create the rv folder, rproject.toml file as shown below
rv/
    |── rv_functions.R

misc/
    |── rv_environment_setup.sh
    |── sample_metadata.tsv

input/
    ├── internal_datasets/
    ├── external_datasets/   # this is where the downloaded datasets will be for any reason

Analysis_modules/
    |── Global_helper_functions.R
    ├── Raw_process_qc
        |── Helper_functions.R
        |── 1_Internal_data.qmd   #load and process the internal datasets
        |── 2_External_data.qmd   #download and process the external datasets
        |── 3_Make_figures.qmd   #make figures for the raw process and qc step
    ├── Merge_and_integrate
        |── Helper_functions.R
        |── 1_merge_and_integrate.qmd   #merge and integrate the datasets
        |── 2_Make_figures.qmd   #make figures for the merge and integrate
    ├── Annotate_cell_types
        |── Helper_functions.R
        |── 1_Annotate_cell_types.qmd   #annotate cell types
        |── 2_Make_figures.qmd   #make figures for the annotate cell types step
    ├── DEGS_and_GSEA
        |── Helper_functions.R
        |── 1_DEGS_and_GSEA.qmd   #perform DEGS and GSEA analysis
        |── 2_Make_figures.qmd   #make figures for the DEGS and GSEA step
    ├── Regulon_analysis
        |── Helper_functions.R
        |── 1_Regulon_analysis.qmd   #perform regulon analysis
        |── 2_Make_figures.qmd   #make figures for the regulon analysis step
    ├── Cell_cell_communication  # analysis like nichenet, cellchat, etc.
        |── Helper_functions.R
        |── 1_Cell_cell_communication.qmd   #perform cell-cell communication analysis
        |── 2_Make_figures.qmd   #make figures for the cell-cell communication step
    ├── Trajectory_analysis   # analysis like monocle, slingshot, and scvelo, etc.
        |── Helper_functions.R
        |── 1_Trajectory_analysis.qmd   #perform trajectory analysis
        |── 2_Make_figures.qmd   #make figures for the trajectory analysis step
    ├── Spatial_analysis
        |── Helper_functions.R
        |── 1_Spatial_analysis.qmd   #perform spatial analysis
        |── 2_Make_figures.qmd   #make figures for the spatial analysis step
    ├── Collaboration_analysis
        |── Helper_functions.R
        |── 1_Collaboration_analysis.qmd   #perform collaboration analysis
        |── 2_Make_figures.qmd   #make figures for the collaboration analysis step
    ├── Ryan_wants_it_now    # source: trust me bro/sis, this will happen to you many times
        |── Helper_functions.R
        |── 1_Ryan_wants_it_now.qmd   #perform whatever analysis Ryan wants
        |── 2_Make_figures.qmd   #make figures for whatever analysis Ryan wants

# this needs to mirror the analysis modules, but with the results of each step
output/
    ├── Raw_process_qc
        |── figures/
        |── tables/
        |── R_objects/
    ├── Merge_and_integrate
        |── figures/
        |── tables/
        |── R_objects/
    ├── Annotate_cell_types
        |── figures/
        |── tables/
        |── R_objects/
    ├── DEGS_and_GSEA
        |── figures/
        |── tables/
        |── R_objects/
    ├── Regulon_analysis
        |── figures/
        |── tables/
        |── R_objects/
    ├── Cell_cell_communication
        |── figures/
        |── tables/
        |── R_objects/
    ├── Trajectory_analysis
        |── figures/
        |── tables/
        |── R_objects/
    ├── Spatial_analysis
        |── figures/
        |── tables/
        |── R_objects/
    ├── Collaboration_analysis # this is when
        |── figures/
        |── tables/
        |── R_objects/
    ├── Ryan_wants_it_now
        |── figures/
        |── tables/
        |── R_objects/

# Run this before you run rv sync
rv sync helps to install the packages specified in the rproject.toml file and also to run the rv_functions.R file to create any functions that are needed for the analysis. This is a good way to keep track of the packages that are needed for the analysis and to make sure that everyone is using the same versions of the packages.


ml purge

export PKG_CONFIG_PATH=/export/apps/opt/webp/1.6.0/lib/pkgconfig:${PKG_CONFIG_PATH}

ml load \
  GCC/9.3.0 \
  OpenMPI/4.0.3 \
  R/4.4.1 \
  CMake/3.16.4 \
  XZ/5.2.5 \
  NLopt/2.6.1 \
  webp \
  freetype/2.10.1 \
  libxml2/2.9.10 \
  HDF5

rv sync
