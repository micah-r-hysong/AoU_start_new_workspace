# AoU_start_new_workspace
Instructions for starting a new workspace in All of Us (AoU)

1. Log into the AoU verily workbench
2. On the homepage, select "+ New workspace"
3. Add workspace details
4. On workspaces tab, go into your new workspace. Go to the Resources tab and add click "+ Data from catalog". Add AoU registered or controlled tier data for cdrv9.
     * C2025Q4R6 is the controlled tier cdrv9 big query data. You want to add this data as it contains the electronic health records and survey information.
     * vwb-aou-datasets-controlled-v9 contains the genomics data
6. Once your desired resources are loaded, start up a new app. Select the third option, AoU Jupyter. Begin with default parameters. You can increase the CPUs and memory as projects require it.
7. Once in the new app, upload the Workspace_start_up.ipynb and App_start_up.ipynb files from this Github.
     * Workspace_start_up.ipynb only needs to be ran once in a new workspace. This sets up cloud storage buckets
     * App_start_up.ipynb needs to be ran each time a new app is used. Assigns GOOGLE_CLOUD_PROJECT, WORKSPACE_BUCKET, WORKSPACE_TEMP_BUCKET, and WORKSPACE_CDR as environmental variables. These variables will allow you to load in data in a reproducible way.
8. Perform your first BigQuery.
    1. Go to the resources tab.
    2. Click + New resoruce
    3. Click New cohort
    4. Click on the AoU controlled or registered tier data. Click next twice. 
    5. Add cohort name. I prefer to just extract the data on everyone and apply any participant filtering downstream so I named my cohort "Full AoU v9 cohort"
    6. Click Save data snapshot
    7. Select data of interest. Click apply
    8. Copy Queries for the cohort with Jupyter or R
    9. Paste into notebook
9. In the new notebook, at the top, load in environmental variables.
    1. project_id = os.environ.get('GOOGLE_CLOUD_PROJECT')
    2. print(project_id)
    3. dataset_id='C2024Q3R9'#Manually set to match 
    4. dataset=!wb resolve --id {dataset_id}
    5. dataset_str = dataset[0]
    6. print(dataset_str)
    7. workspace_bucket = f"gs://cloned-mybucket{project_id}"
    8. os.environ["WORKSPACE_BUCKET"] = workspace_bucket
    9. # Set environment variable
    10. os.environ['WORKSPACE_CDR'] = dataset_str
    11. CDR_version = os.getenv("WORKSPACE_CDR")
    12. dataset = %env WORKSPACE_CDR
 

