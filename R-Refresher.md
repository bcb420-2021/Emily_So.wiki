> 1.1 Installing R
> 1.2 Setting up to work with R
> 1.3 Getting help for R
# 1.1 Installing R 
## Objective
* install R and R Studio on your own computer; and
* install and use R and R Studio through docker; and
* introduce the concept of "packages" to extend R's functionality;
## Time Duration 
Expected time: 20 minutes 

Actual time: 30 minutes 
## Procedure: 
### Activity 1
1. Download a precompiled binary (or build) of the R framework to your computer and follow the instructions for installing it.
2. Launch to ensure R is running correctly 
### Activity 2
1. Navigate to RStudio
2. Find the console pane, to get the current working directory 
### Activity 3
1. Download and install docker desktop.
2. Follow slightly different instructions for Windows or MacOS/Linux
### Activity 4
1. Read the synopsis of available packages on CRAN. 
2. Follow the exercise outlined in the course book 
## Results 
### Activity 1
1. R was previously downloaded on my local machine, and up-to-date (4.0.3)
###Activity 2
2. Upon opening RStudio in the home directory and running the command `getwd()` in the console pane, the following was returned:
 
`` /Users/emilyso`` 

### Activity 3
Docker was installed using the link for the BCB420 course homepage, and the instructions were followed for MacOS. The full setup progress was documented in the [course journal ](https://github.com/bcb420-2021/Emily_So/wiki/BCB420-Journal) 

### Activity 4 
The packages listed on the link for [CRAN Genetics ](https://cran.r-project.org/web/views/Genetics.html) was followed. The following packages were available: adegenet,ape,Biodem,bqtl,gap (core),genetics(core), hapassoc,HardyWeinberg,hierfstat,hwde,ibdreg,ouch,pbatR,phangorn,qtl,rmetasim,seqinr,snp.plotter,SNPassoc,SNPmaxsel,tdthap,untb,wgaim
Various commands in RStudio were outlined in [this R notebook](https://github.com/bcb420-2021/Emily_So/blob/main/Commands.pdf)

## Conclusions 
in this section, I installed R and R Studio on your own computer and through docker with no faults. I was also introduced to the concept of "packages" and ran example commands through the RStudio console. 

# 1.2 Setting up to work with R
## Objective
* introduce R projects;
* start working with git version control via RStudio;
* discuss the history mechanism and why not to use it;
* mention .Rprofile to customize startup behaviour; and
* teach you to define the Working Directory of an R session.
## Time Duration 

Expected time: 20 minutes 

Actual time: 40 minutes 
## Procedure: 
### Activity 1
* install git on your computer.
* open RStudo
* Select File  NewProject → Version Control → Git
* Enter https://github.com/hyginn/R_Exercise-BasicSetup as the Repository URL.
* Type a character, the Project directory name field should then autofill to read R_Exercise-BasicSetup
* Click on Browse... to find your Course Folder and open
* Click Create Project; the project files should be downloaded and the console should prompt you to type init() to begin.
* Type init() into the console pane.
* An R script should load.
* Explore the script and follow its instructions.
### Activity 2
* Figure out the path to its parent directory - i.e. the course- or workshop directory you created at the beginning.
* Use setwd("") to set the Working Directory to the Course Folder.
* Confirm that this has worked by typing getwd() and list.files().
* The Working Directory functions can also be accessed through the Menu, under Misc.

## Results 
### Activity 1
 The script retrieved from the BCB420 Github summarized the following, also by providing examples :
* Typing code
* Editing code in the Console, using the arrow keys
* Retrieving code via the History tab
* Selecting code in the Script Pane and executing it with Cmd-Enter
  * e.g. executing `cat("\n  /\\_/\\\n ( o.o )\n  > ^ <\n\n")` with Cmd-Enter shows a picture of a cat in the console 
* analyzing R expressions by selecting and executing parts
* Setting the Working Directory
* Editing code in the script and saving the change
* Quitting RStudio and restarting a recent project.
* Some amazingly useful typing and selecting shortcuts
  * e.g. Typing a newline inside a comment automatically prefixes the line with a comment character.
### Activity 2
 After starting RStudio on docker, running the command `setwd("")`, the command `getwd()` returns the output `/home/rstudio/projects/Documents/FourthYear/BCB420`
## Conclusions 

This section taught me how to set up an R project using version control, how to set the correct working director, how to access the .Rproject file and how to work with global environments

# 1.3 Getting help for R 