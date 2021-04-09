# Journal Entry 1: Account Set Up 
## Objective 
To Correctly Install Docker and set up image/container on local machine 
## Time Duration

Estimate: 30 minutes 

Actual Duration: 1 hour
## Procedure
### Docker Setup 
1. submit issue to be admitted to the bcb420 github organization 
2. Set up Wiki on assigned repository
3. Add links for wiki and repo to the Student Wiki Page
4. Download and install Docker through link provided through BCB420 coursepage 
5. create new image and container using command: 

> `docker run -e PASSWORD=changeit --rm -v${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2021`

## Results 
* when running command outlined through Terminal on local machine, no issues in process. Had to first allocate sufficient space for all components to be downloaded, but no runtime or structural errors 
* observed that through the link localhost:8787, RStudio was able to run correctly 

## Conclusions 
* Docker is running correctly on my local machine
* Will be able to continuously update coursework through journals on Student Wiki

# References 

1. Main author: Boris Steipe; Modified: Ruth Isserlin. (n.d.). BCB420 - Computational System Biology. Retrieved January 18, 2021, from https://bcb420-2021.github.io/General_course_prep/wiki.html#overview

