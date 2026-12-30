<h2 align = "center"> Middlebury College Winter Term Neurogenomics Course</h2>
<h3 align = "center"> NSCI 1280: Neurogenomics</h3>

### Instructor Information
R. Keating Godfrey (She/Her)

### Syllabus 
You can find the full course syllabus with details on assignments [here]()

### Course Description

Recent advances in genomics underlie profound shifts in our ability to identify and understand diseases of the nervous system. Genomics skillsets are therefore increasingly important in research and medicine. This hands-on course introduces students to core concepts and tools for genome assembly and annotation. It combines theoretical instruction with live coding sessions and student-centered, interactive activities. Students will learn the foundations of genome sequencing, explore bioinformatic tools for quality assessment and assembly, and gain practical experience annotating genes involved in nervous system development and disease. Students will use real-world datasets and perform their analyses in a high-performance computing environment. Evaluation will focus on successful development of coding skills, working knowledge of genomics, and practical application of tools. No prior coding skills necessary. (NSCI 251 or instructor permission)

### Course Objectives

1. Define and explain key genome assembly- and sequencing-related concepts using appropriate scientific vocabulary.
2. Navigate and utilize the UNIX command-line environment for genome data analysis.
3. Retrieve datasets from NCBI and perform initial quality control and preprocessing.
4. Assemble genomes and assess assembly quality.
5. Identify and remove potential contaminants from genomic datasets.
6. Understand the principles of genome annotation and apply basic annotation techniques to identify genome features.
7. Analyze and interpret results from annotation pipelines, including functional annotation and ortholog analysis.
8. Apply the concepts learned in class to identify genes involved in nociception and compare across species.
9. Collaborate in interactive exercises reinforcing theoretical concepts through creative problem-solving.
10. Critically evaluate the use of genomic datasets to apply different concepts and analyses.

### Overview of Genomics Workflow
We will be performing our analyses on [Ada, Middlebury's HPC](https://middlebury.github.io/MIDD-HPC-Admin/).

### Overview of Genomics Pipeline
<p align="center">
  <img src="images/pipeline_text.png" alt="genomics pipeline" width="500">
</p>


### Course Schedule

**MODULE I: INTRODUCTION TO (NEURO) GENOMICS**
| Date | Lecture | Topics & Skills | Softwares| Readings |
| -------- | -------- | -------- | -------- |-------- |
| Tue. Jan 5th | Computing for genomics | Introduction to genomics & HPCs; shell commands | VS Code, GitHub & Git | [Linux command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) |
| Wed. Jan 6th | Computing for genomics | Sequence data, SLURM | ```sra-toolkit``` ```longqc``` | reading |


**MODULE II: GENOME ASSEMBLY**
| Date | Lecture | Topics & Skills | Softwares| Readings |
| -------- | -------- | -------- | -------- |-------- |
| Thu. Jan 7th | Genome Assembly | Assembly methods | ```kmc``` ```hifiasm```     | [Cheng et al. 2021](https://doi.org/10.1038/s41592-020-01056-5) Main & Results sections|
| Tues. Jan 12th | Assembly Quality Assessment | Assembly statistics & blobplots|  ```busco``` ```blobtools``` | readings |
| Wed. Jan 13th | Repeat Masking | Repeated elements|  ```repeatmodeler``` ```repeatmasker``` | readings |


**MODULE III: GENOME ANNOTATION**
| Date | Lecture | Topics & Skills | Softwares| Readings |
| -------- | -------- | -------- | -------- |-------- |
| Thu. Jan 14th | Nociception | Evidence-guided and *Ab inito* methods|  ```Braker``` ```Helixer``` | readings |
| Tue. Jan 19th | Library Instruction: Research methods | Finding published genome for class project| NCBI | readings |
| Thu. Jan 20th | Structural Annotation | Evidence-guided and *Ab inito* methods|  ```Braker``` ```Helixer``` | readings |
| Wed. Jan 21th | Functional Annotation | BLAST-based methods|  ```eggNOGmapper``` | readings |
| Thu. Jan 21th | Novel genome annotation | structural & functional annotation |  ```Helixer``` ```eggNOGmapper``` | readings |


**MODULE IV: NOCICEPTION GENES GROUP PROJECTS**
| Date | Lecture | Topics & Skills | Softwares| Readings |
| -------- | -------- | -------- | -------- |-------- |
| Tue. Jan 26th | Comparative genomics | Find orthologs| ```Orthofinder``` | readings |
| Wed. Jan 27th | Comparative neurogenomics | Explore gene trees| ```R::ggtree``` | readings |
| Thu. Jan 28th | Presentations & class project summary | Discuss results & interpretation|  | readings |