We'll use the script convert_dicom.py to convert the DICOM files and create a standard directory structure for each subject. To see how to run convert_dicom.py, look at the help comments:

```bash
convert_dicom.py -h
```

Some notes on the options:
* There is only one required input, subject. This is the name of the subject directory that you want to process (e.g. bender_03 or bender_03a).
* Many of the python scripts include a --study-dir option. If the STUDYDIR environment variable has been defined, it will be used, and you don't need to specify that option.
* Many scripts include a --dry-run option. If you specify that, the script will print out the commands that will be run, so you can double-check them before actually running anything.
* The scripts will generally write a log file with output from the script. There will be a new log file (with a time stamp in the filename) each time you run the script. To remove old log files, use --clean-logs.

Let's see what commands the script would run for one subject, without running them yet:

```bash
convert_dicom.py bender_03 --dry-run
```

You should see a series of commands starting with dcm2nii. They are calling the dcm2nii program to do the actual conversions.

Take out the --dry-run flag to actually run the conversions:

```bash
convert_dicom.py bender_03
```

Use ls to look at the new directories and files that were created:

```bash
ls bender_03/*
```

This will show the contents of each directory under bender_03. Look at the log file that was created:

```bash
less bender_03/logs/dcm2nii*.log
```

less is a program for looking at text files. Hit the spacebar to go down a page, and backspace to go up a page. You can also search for text; type "/", then a search term (try searching for "dicom"). Type "q" to quit.

Repeat running convert_dicom.py for the other subject directories (bender_03a, bender_04, bender_04a), or look at the results on Corral under `/corral-repl/utexas/prestonlab/preproc/part2`.

## Getting Image information

You can use the `lsvol` utility to quickly get information about a set of image files:
```bash
lsvol bender_03/anatomy
```

outputs:
```bash
256x256x192x001 1.00x1.00x1.00x1.90  11M mprages002a1001.nii.gz
192x256x256x001 1.00x1.00x1.00x1.90  11M omprages002a1001.nii.gz
167x205x200x001 1.00x1.00x1.00x1.90 7.1M comprages002a1001.nii.gz
```

Each rows displays information about one image, with the dimensions, resolution, and disk space used for each.

## Viewing Images

Take a look at the files using fslview. On the virtual login, type: `fslview &` to run fslview in the background (i.e. without tying up your terminal). Choose File>Open, then navigate to `bender_03/anatomy/comprages002a1001.nii.gz`. This high-resolution MPRAGE scan is used for registering functional scans to anatomy. Note there are three versions of the MPRAGE; the first is the raw image, the one with an "o" prefix has been changed to standard orientation, and the one with a "co" prefix has also been cropped.

Close the MPRAGE scan, and open the functional scan under `bender_03/BOLD/functionalprexs009a001.nii.gz`. Note how the prefrontal cortex is distorted due to proximity to the sinuses. Press the filmstrip button on the toolbar to play through the scan like a movie.

Look at the images under `bender_03/fieldmap`. There should be three images. The first two are called magnitude images, and the third is a phase image. Look at them using fslview (when you have multiple images in the same space, you can overlay them using File>Add). We'll use these images to unwarp the functional data.