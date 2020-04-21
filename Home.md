# Data deposition

Follow these steps to deposit a new study to the BIOM-Mass site.

1. Create a new workspace in Terra (under the billing space `biom-mass-firecloud`).
  - Add as owner: `biom-mass-terra@biom-mass.iam.gserviceaccount.com` (service account for data uploads)
  - Add as user: `250496797473-compute@developer.gserviceaccount.com` (service account for Firecloud API queries)

2. Upload the fastq files (qced), gene families, and pathway abundance files (and any other sequencing data and data products).
  - `$ gsutil cp -r . $BUCKET` (replacing $BUCKET with the workspace google cloud bucket)
  - If downloading, converting to fastq, and renaming file from SRA the script `download_sra_rename_upload.py` can be used. This script was used for the HPFS workspace. 

3. Create a file of metadata for all of the files in the workspace bucket. 
  - The script `create_metadata_terra_file.py` was used to generate the metadata file for the HPFS workspace.

4. Load the two metadata files into the local database. One file is for the participant and the other is for the sample metadata. The file metadata will be queried from the Terra workspace using the Firecloud API.
  - The script `load_local_database.py` will add the new data into the databases from the local files by including the options `--file-participant <participant_file.tsv> --file-sample <sample_file.tsv>`. 
