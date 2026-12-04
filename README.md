# AoU_start_new_workspace
Instructions for starting a new workspace in All of Us (AoU)

1. Log into the AoU verily workbench
2. On the homepage, select "+ New workspace"
3. Add workspace details
4. On workspaces tab, go into your new workspace. Go to the Resources tab and add click "+ Data from catalog". Add AoU registered or controlled tier data for cdrv9.
\setlength{\leftskip}{2cm}
* C2025Q4R6 is the controlled tier cdrv9 big query data. You want to add this data as it contains the electronic health records and survey information.
* vwb-aou-datasets-controlled-v9 contains the genomics data
\setlength{\leftskip}{0pt}
6. Once your desired resources are loaded, start up a new app. Select the third option, AoU Jupyter. Begin with default parameters. You can increase the CPUs and memory as projects require it.
7. Once in the new app, upload the Workspace_start_up.ipynb and app_start_up.ipynb files from this Github.
  * Workspace_start_up.ipynb only needs to be ran once in a new workspace. This sets up cloud storage buckets
  * 

