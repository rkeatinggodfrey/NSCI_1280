<h1 align = "center"> Module I Introduction to computing for genomics</h1>
<h2 align = "center"> Resources</h2>

*Information to accompany NSCI 1280 W27 Module 1 lectures*

### **Introduction**

<p align="center">
  <img src="../images/lecture_01_how_genomics.png" alt="intro to computing vocabulary" width="800">
</p>


Performing ‘omics analyses does not begin by installing Linux to your local machine. 
Instead, it begins by learning to *remote access into* (SSH) an institutional server, cloud instance, or **H**igh **P**erformance computing **C**luster. In this first module we will learn to navigate Middlebury's HPC, Ada, using shell commands and SLURM job submission scripts. 

<p align="center">
  <img src="../images/lecture_01_vocabulary.png" alt="intro to computing vocabulary" width="800">
</p>


### Accessing Ada

You are expected to follow Middlebury's Code of Conduct for information technology and best practices for HPC use. Review Community Guidelines [here](https://middlebury.github.io/MIDD-HPC-Admin/guidelines.html)

For details on how to log into Ada, please see the [Getting Started Doc](module1/getting_started.md)


### Shell Commands

#### (1) Core Navigation Commands

```bash
pwd # print working directory
ls # list directory contents
ls -lh # list directory contents in human-readable long-format
cd # change directory (move from one foler to another)
```
*Example*: ```cd /storage/courses/nsci1280w27/``` will put you in our course folder on Ada"

*Example*: ```ls -lh /storage/courses/nsci1280w27/``` will list the contents of our course folder on Ada"


#### (2) Creating, Copying, Moving, and Deleting Files

```bash
mkdir # make a new directory
touch # creates an empty file
nano # opens file or in editor or opens a new file if name does not exist

cp FILE DESTINATION # copies a file to a new directory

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

*Example*: ```mv -i my_sequences.txt your_sequences.txt``` will rename a file called "my_sequences" to "your_sequences" and will ask you to confirm

#### (3) SLURM-relevant commands
```bash
sbatch  script.sh # submit a job
squeue  # check on a job that has been submitted
scancel JOBID # cancel a submitted job using the job identification number
sinfo # see which HPC partitions are available
```


#### (X) Common Options (Flags)

Most shell commands (in Bash, Zsh, etc.) follow standard conventions for options (flags), which begin with a single hyphen (-) for short single-letter options or a double hyphen (--) for long word options


```-i / -- ```  Interactive: asks for confirmation before executing command

```-f / --force```  Force: forces command to run even if it means overwriting or ignoring non-existent files

```-h / --help``` Help: shows help menu for a command

```-v / --verbose``` Verbose: outputs progress of a command 