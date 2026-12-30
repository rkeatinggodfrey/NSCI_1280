### Shell Commands Reference 

There are many online guides that may also be useful:
+ [Linux Command Line for Beginners](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) 
+ [Fabian Tutorial](https://docs.fab.lse.ac.uk/docs/linux-commands/)
+ 

#### (1) Navigation Commands

```bash
pwd # print working directory
ls # list directory contents
ls -lh # list directory contents in human-readable long-format
cd # change directory (move from one foler to another)
```
*Example*: ```cd /storage/courses/nsci1280w27/``` will put you in our course folder on Ada"

*Example*: ```ls -lh /storage/courses/nsci1280w27/``` will list the contents of our course folder on Ada"


#### (2) Creating, Editing, Copying, Moving, and Deleting Files

```bash
mkdir # make a new directory
touch # creates an empty file
nano # opens file or in editor or opens a new file if name does not exist
```

```bash
cp FILE DESTINATION # copies a file to a new directory
```

*Example*: 

```cp /storage/courses/nsci1280/instructor/scripts/longqc.sh /storage/courses/nsci1280/group1/scripts``` 

This will copy the longqc script from the instructor scripts folder to the group1 scripts folder

```bash
mv # moves a file to a new location OR renames a file
mv [OPTIONS] SOURCE DESTINATION
mv [OPTIONS] CURRENT_NAME NEW_NAME

# **DANGER these commands delete without recovery DANGER**
rm # delete a file
rmdir # delete an empty directory 
rm -r # delete a directory and all of its contents 
# **DANGER these commands delete without recovery DANGER**
```

*Example*: ```mkdir sequences``` will make a new folder called "sequences"

*Example*: ```nano my_sequences.txt``` will open a blank text file called "my_sequences"

*Example*: ```mv my_sequences.txt your_sequences.txt``` will *rename* a file called "my_sequences" to "your_sequences"

#### (3) SLURM-relevant commands
```bash
sbatch  script.sh # submit a job
squeue  # check on a job that has been submitted
scancel JOBID # cancel a submitted job using the job identification number
sinfo # see which HPC partitions are available
```

#### (4) Copying files to or from Ada in the command line

To copy a file from your local computer to a directory on Ada, use:
```bash
scp local_file username@ada.middlebury.edu:remote_destination 
```
*Example*: running ```scp /Documents/my_lab_notebook.txt username@ada.middlebury.edu:/storage/courses/nsci1280/group1``` will copy your lab notebook text file into the group1 folder on Ada


To copy a file from Ada to your local computer, simply reverse the order of the file paths

```bash
scp username@ada.middlebury.edu:remote_destination local_file
```

*Example*: running ```scp username@ada.middlebury.edu:/storage/courses/nsci1280/group1/my_lab_notebook.txt /Documents/``` will copy your lab notebook text file from the group1 folder into your local Documents folder

#### (5) Changing file permissions (chmod)


#### Common Options (Flags)

Most shell commands (in Bash, Zsh, etc.) follow standard conventions for options (flags), which begin with a single hyphen (-) for short single-letter options or a double hyphen (--) for long word options


```-i / -- ```  Interactive: asks for confirmation before executing command

```-f / --force```  Force: forces command to run even if it means overwriting or ignoring non-existent files

```-h / --help``` Help: shows help menu for a command

```-v / --verbose``` Verbose: outputs progress of a command 

