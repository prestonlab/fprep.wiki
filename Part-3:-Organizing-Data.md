There are two parts involved in organizing data. The first part is the same for each study, and involves renaming some files to standard names. The second part has to be customized for each study; for two-day studies, this part should also merge together the separate days so there is just one directory for each subject.

Test out rename_nifti.py to see what will be run:

```bash
rename_nifti.py bender_03 --dry-run
```

Then remove the --dry-run run option to actually run it. It will rename some files to make them more standardized. Run the same command on the other subject directories.

Once rename_nifti.py has been run, you can archive the raw files on Ranch. See [Archiving data](https://github.com/prestonlab/fat/wiki/Archiving-Data) for details.

Next, run bender_clean_subj.py to merge images from the two days into one subject directory:

```bash
bender_clean_subj.py bender_03
```

This does a lot of things, but some highlights:
* renames high-res anatomical scans to highres1, highres2, etc.
* renames coronal scans to coronal1, coronal2, etc.
* renames fieldmaps to identify the magnitude and phase images (fieldmap_magX and fieldmap_phaseX), and assigns a number (X=1,2,etc.) to each fieldmap scan
* renames functional scans directories to a shorter name (e.g. study_1, study_2 for runs 1 and 2 of the study task)
* places all images under bender_03, and deletes the bender_03a directory

This process varies somewhat for each study, but if you follow the guidelines above you should be ready for the rest of the pipeline.

Run bender_clean_subj.py for bender_04 also. See `/corral-repl/utexas/prestonlab/preproc/part3` to see how your $STUDYDIR should look after the data reorganization steps.
