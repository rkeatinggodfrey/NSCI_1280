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
touch # create a new file
nano # create a new file or edit existing file 
```

*Example*: ```mkdir sequences``` will make a new folder called "sequences"

*Example*: ```nano my_sequences.txt``` will open a blank text file called "my_sequences"
