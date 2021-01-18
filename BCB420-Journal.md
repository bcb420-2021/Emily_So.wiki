# 1.1 Plagiarism

* a procedure in the methods section of a journal article, as you would cite it in a technical report

     ``` 
     <section of paper referencing procedure> (1)

     References

    1.Author, I. N. (Year). Title of the article. Title of the Journal, volume number(issue number), page numbers.

* a piece of code you found in a StackOverflow article, as you would put it as a comment into computer code 

```
#Title: <title of program/source code>
#Author: <author(s) names>
#Date: <date>
#Code version: <code version>
#Availability: <where it's located>

<Cited Code>
```

* some contents from a classmate’s journal that you incorporate into your own journal

     ``` 
     <section of paper referencing Journal > (1)

     References

    1.<Student name>, <Journal Name> . Retrieved <date> from <journal link>.

# 1.2 Account Set Up 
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

# 1.3 General Course Prep 

Please refer to this link for documentation/tasks:

[General Course Prep](https://github.com/bcb420-2021/Emily_So/wiki/Basic-Course-Prep-Tasks)
