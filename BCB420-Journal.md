# 1.1 Plagiarism
## Objective 
* identify proper techniques for correct citations of material, to avoid plagiarism offences 
## Time Estimate 

Estimated time: 10 minutes

Actual Time: 30 minutes

## Procedure
Complete the following three models of citations:
### Activity 1
a procedure in the methods section of a journal article, as you would cite it in a technical report
### Activity 2
a piece of code you found in a StackOverflow article, as you would put it as a comment into computer code
### Activity 3
some contents from a classmate’s journal that you incorporate into your own journal.
# Results 
### Activity 1
* In-text:
     ``` 
     <section of paper referencing procedure> (1)
* At the end of the paper:

`
1.Author, I. N. (Year). Title of the article. Title of the Journal, volume number(issue number), page numbers.
`

### Activity 2

The following would be placed in the code file:
```
#Title: <title of program/source code>
#Author: <author(s) names>
#Date: <date>
#Code version: <code version>
#Availability: <where it's located>

<Cited Code>
```

### Activity 3
Within my journal:

     
     <section of paper referencing Journal > (1)

At the end of the journal, under the References section:


    1.<Student name>, <Journal Name> . Retrieved <date> from <journal link>.

## Results 

During this section, I learned how to correctly cite information from various different sources, which will be incredibly beneficial as I progress through the course and will ensure I can avoid plagiarism.

## Conclusion

Plagiarism, now with learning being entirely virtual, has become more apparent and it is important for one to educate themselves on proper citation standards. 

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

# References 

1. Main author: Boris Steipe; Modified: Ruth Isserlin. (n.d.). BCB420 - Computational System Biology. Retrieved January 18, 2021, from https://bcb420-2021.github.io/General_course_prep/wiki.html#overview

