# NSCI 1280: Neurogenomics

## Middlebury HPC Workflow Set-up Instructions

These instructions walk you through the tools and processes we will use to access Middlebury's HPC, Ada, and to organize files for this course. You must be connected to the internet via Middlebury PantherNet wifi or the Global Protect VPN for this course.

In order perform analyses in this course, you will need to 
1. install the code editor, Visual Studio Code, on your laptop & add Remote-Tunnels extension
1. create (or know how to log into) your own github account & install git on your laptop
1. access Ada via SSH or Open on Demand & enable lmod on Ada
1. access Ada via VSCode Tunnel set up through Open on Demand

### (1) Install VSCode

Visit [this Visual Studio page](https://code.visualstudio.com/docs/setup/mac) page for instructions on how to install VSCode on MacOS


### (2) Create a GitHub account

Create a GitHub [here](github.com/signup) using a personal email address (one you manage and will not lose access to). Be sure to add your institutional email as a back up. 

### (3) Install Git 

To install Git locally on a Mac, open the terminal window and type
```git --version```
+ If Git is already install, this will show you the version and, if necessary, ask if you want to update it
+ If Git is not installed, this command will ask if you want to install it

To configure the Git application to your GitHub Acccount, run the following commands in your terminal where 

```git config --global user.name [Your GitHub User Name]```

```git config --global user.email [your-github-email@example.com]```


### (4) Log onto Ada 

#### (4a) SSH
"SSH-ing" into a computer means logging in remotely through a Secure Shell (SSH) protocol. To "ssh" into Ada, open the terminal application on your Mac and type in: 

```ssh {yourusername}@ada.middlebury.edu```

You will be asked to enter your password. When typing your password, you will not see a cursor moving or any text entered. This is normal. Type in your password carefully and hit enter. If you think you made a mistake, hit backspace at least as many times as the length of your password and try again before hitting enter.

### Enable lmod on Ada

Follow the instructions provided by [Middlebury HPC Documentation](https://middlebury.github.io/MIDD-HPC-Admin/documentation/software/modules.html#enabling-lmod)

#### (4b) Open on Demand

You can also log into Ada via a webportal provided by Open on Demand. Visit  https://ood.middlebury.edu while on the PantherNet Wifi and log in using your Midd credentials.

### (5) Tunnel into HPC using VS Code with Remote-Tunnels extension

Follow instructions in the [Middlebury HPC documentation](https://middlebury.github.io/MIDD-HPC-Admin/documentation/connecting/open-ondemand.html#vs-code-tunnel) to use Open on Demand and VS Code to tunnel in to Ada.