# Part 1: Getting Data

If you haven't already, follow the [Installation Instructions](https://github.com/prestonlab/fat/wiki/Installation) to set up your account on Lonestar and install necessary software. **Remember, there are things that you will have needed to add to your .bash directory that are FAT specific before continuing onward to this tutorial; so check the Installation page again, especially the 'Editing the PATH' section!  **

ssh into the virtual login node on Lonestar (replace $username with your TACC username):

```bash
ssh -Y $username@vlogin03.ls5.tacc.utexas.edu
```

If you don't have access to the virtual login node, you can also use an idev session. idev is a program to claim a compute node for a fixed amount of time, and then ssh into that node. It allows you to test out code or run more computationally intensive programs like fslview. If you try to run something like fslview on a login node (accessed at `ls5.tacc.utexas.edu`), the process may be killed, and you might be temporarily banned from Lonestar. Be careful, and when in doubt, use the virtual login node or idev. If you just run `idev` with no arguments, you will be a job that will last up to 30 minutes, and that will run on one of the development nodes. You can use the -t option to request more time. For example, to get two hours: `idev -t 02:00:00`.

If you have already saved your participant data in Corral, for effective use of space move your data into your WORK directory. 
Copy the data from Corral to your WORK directory:

```bash
cp -r /corral-repl/utexas/prestonlab/preproc/part1 $WORK/preproc
cd $WORK/preproc
```

Take a look at the data using ls:

```bash
ls bender_03
ls bender_03/raw/bender_03
ls bender_03/raw/bender_03/2
```

Each subject was run over two days. For bender_03, the day one data are in the bender_03 directory, and day 2 is in the bender_03a directory. The raw data for each day are placed in a $subject/raw/$subject directory within the main study directory. The raw data for each subject are placed in multiple directories. Each directory corresponds to one scan, which includes many DICOM (.dcm) files. DICOM files have a lot of information, but the format isn't very standardized. Most neuroimaging software packages work with NIfTI files, so our first step is to convert the DICOM files to NIfTI format.

## Setting up a Study
Many scripts in the pipeline use some environment variables so you don't have to keep specifying the same things over and over again. These variables are set up in your .bashrc script. The .bashrc script is a hidden script in your $HOME directory. 

The most important variable you'll edit in your .bashrc is $STUDYDIR. This is a base directory with one directory for each subject:

```bash
$STUDYDIR/
  $subject1
  $subject2
  ...
  $subjectN
```

To define the study directory, run this:

```bash
export STUDYDIR=$WORK/preproc
```

As long as this is run before running a given script, it will work. If you put the above line in your $HOME/.bashrc file, it will run as soon as you log into Lonestar, so you won't have to think about it. You can edit your .bashrc file by navigating to your $HOME directory and then using a program like emacs; i.e. in the command line from your home directory you would write:
emacs .bahsrc