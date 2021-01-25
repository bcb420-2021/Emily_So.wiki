> 1.1 Installing R

> 1.2 Setting up to work with R

> 1.3 Getting help for R

> 1.4 Basic R Syntax 

> 1.5 R Scalars and Vectors 

> 1.6 Data Frames 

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

## Objective
* introduce the inbuilt R help system and introduce alternatives;
* discuss how to write effective questions on technical forums and mailing lists.
## Time Duration 
Expected: 20 minutes 
Actual: 27 minutes 
## Procedure:  
### Activity 1
* Start RStudio and document the output of outlined functions 
### Activity 2
Read "How to write a reproducible example" and "How to make a great R reproducible example".
## Results 
### Activity 1
The following functions were run on RStudio:

`
help(rnorm)
`

This function resulted in a page documenting the definition and usage of the function `rnorm()` in the Help window of RStudio. The command `?rnorm` resulted in the same output 

`
??binom
`

This function resulted in the R manual being searched for any packages/functions containing the substring 'binom'

```
?"+"

?"~"

?"["

?"%in%"
```

These series of functions provided insight on usage of arithmetic operators in R.
### Activity 2
 The page "How to write a reproducible example" documented what consitutes a good example in R. This includes specifying packages at the top of the script, using `dput()` to import data

The post "How to make a great R reproducible example" on StackOverflow included input from the community on how to make a reproducible R example. This included using a **minimal dataset** (either using a built-in one or creating your own), **minimal runnable code** (without any extraneous info or errors) and only necessary info for the example (which packages it requires, the R version it runs on, and the OS it was tested on) 

## Conclusions 

This section in the R Basics outlines the Help viewer in RStudio, and how to make a reproducible R example. 

# 1.4 Basic R Syntax 
## Objective
* introduce basic operations of R syntax;
* provide examples for use of operators;
* discuss variable names.
## Time Duration 
Expected: 10 minutes 

Actual: 15 minutes

## Procedure: 
### Activity 1
Execute these commands and document the output: 
```
5
5 + 3
5 + 1 / 2 # Think first: is this 3 or 5.5
3 * 2 + 1
3 * (2 + 1)
2^3 # Exponentiation
8 ^ (1/3) # Third root via exponentiation
7 %% 2  # Modulo operation (remainder of integer division)
7 %/% 2 # Integer division

# Logical operators return TRUE or FALSE
#    Unary:
TRUE
FALSE
! TRUE  # read carefully: the "!" (meaning "not") is easily overlooked
! FALSE
 
#    Binary operators
 
1 == 2
1 != 2
1 < 2
1 > 2
 
1 > 1
1 >= 1
1 < 1
1 <= 1
 
#    & (means AND)
TRUE & TRUE
TRUE & FALSE
FALSE & FALSE
 
#    | (means OR)
TRUE | TRUE
TRUE | FALSE
FALSE | FALSE
 
# Predict what this will return
!(FALSE | (! FALSE))
```

```
numbers <- c(16, 20, 3, 5, 9)
numbers
 
lastNum <- tail(numbers, 1)    # explain what this does
lastNum
 
 
# Note: expressions in parentheses:
# when we assign, e.g. ...
numbers <- sample(1:20, 5)
# ... we can get the value of the vector "numbers" with ...
print(numbers)
# ... or just ...
numbers
 
# But we can also put the entire expression in parentheses, and when it is
# evaluated, which results in the assignment, the value is also printed.
(numbers <- sample(1:20, 5))
```
### Activity 2
Write R expressions for the following: 
* To check whether lastNum is less than 6 or greater than 10
* To check whether lastNum is in the interval [10, 20). (By the rules of mathematical notation this means 10 is included but 20 is not).
* To output TRUE if the following operation gives 2:
  * take lastNum
  * divide it by 7
  * subtract the integer part and the first digit after the decimal point
  * multiply by 100
  * integer divide by 1
  * take the third root 
## Results 
### Activity 1
The output of the first code block was as follows: 
```
> 5
[1] 5
> 5 + 3
[1] 8
> 5 + 1 / 2 # Think first: is this 3 or 5.5
[1] 5.5
> 3 * 2 + 1
[1] 7
> 3 * (2 + 1)
[1] 9
> 2^3 # Exponentiation
[1] 8
> 8 ^ (1/3) # Third root via exponentiation
[1] 2
> 7 %% 2  # Modulo operation (remainder of integer division)
[1] 1
> 7 %/% 2 # Integer division
[1] 3
> 
> # Logical operators return TRUE or FALSE
> #    Unary:
> TRUE
[1] TRUE
> FALSE
[1] FALSE
> ! TRUE  # read carefully: the "!" (meaning "not") is easily overlooked
[1] FALSE
> ! FALSE
[1] TRUE
> 
> #    Binary operators
> 
> 1 == 2
[1] FALSE
> 1 != 2
[1] TRUE
> 1 < 2
[1] TRUE
> 1 > 2
[1] FALSE
> 
> 1 > 1
[1] FALSE
> 1 >= 1
[1] TRUE
> 1 < 1
[1] FALSE
> 1 <= 1
[1] TRUE
> 
> #    & (means AND)
> TRUE & TRUE
[1] TRUE
> TRUE & FALSE
[1] FALSE
> FALSE & FALSE
[1] FALSE
> 
> #    | (means OR)
> TRUE | TRUE
[1] TRUE
> TRUE | FALSE
[1] TRUE
> FALSE | FALSE
[1] FALSE
> 
> # Predict what this will return
> !(FALSE | (! FALSE))
[1] FALSE
```

The second block of code returned the following:

```
> numbers <- c(16, 20, 3, 5, 9)
> numbers
[1] 16 20  3  5  9
> 
> lastNum <- tail(numbers, 1)    # returns the 1st element of numbers, counting from the end 
> lastNum
[1] 9
> 
> 
> # Note: expressions in parentheses:
> # when we assign, e.g. ...
> numbers <- sample(1:20, 5)
> # ... we can get the value of the vector "numbers" with ...
> print(numbers)
[1] 19  3  6  5 20
> # ... or just ...
> numbers
[1] 19  3  6  5 20
```

###Activity 2
* To check whether lastNum is less than 6 or greater than 10
> `lastNum < 6 | lastNum > 10`
* To check whether lastNum is in the interval [10, 20). (By the rules of mathematical notation this means 10 is included but 20 is not).
> `lastNum >= 10 & lastNum < 20`
* To output TRUE if the following operation gives 2:
  * take lastNum
  * divide it by 7
  > `quotient <- lastNum / 7`
  * subtract the integer part and the first digit after the decimal point
  > `quotient <- quotient - (((9/7) * 10) %/% 1 )/10)`
  * multiply by 100
  > `quotient <- quotient * 100`
  * integer divide by 1
  > `quotient <- quotient %/% 1`
  * take the third root 
  > `quotient <- quotient ^ (1/3)`
  > `2 == quotient`

## Conclusions 

This section of R Basics demonstrated basic R syntax and the output of various operators as well as the assignment of variables 

# 1.5 R Scalars and Vectors 

## Objective
* introduce scalars, vectors and matrices;
* demonstrate vectorized operations;
* teach various ways of subsetting;
## Time Duration 
Expected Time: 20 minutes 

Actual Time: 37 minutes 

## Procedure: 
### Activity 1

Execute the following: 
```
# Various objects:
 
#Scalars:
objectInfo( 3.0 )    # Double precision floating point number
objectInfo( 3.0e0 )  # Same value, exponential notation
 
objectInfo( 3 )   # Note: integers are double precision floats by default.
objectInfo( 3L )  # If we really want an integer, we must use R's
                  # special integer notation ...
objectInfo( as.integer(3) )  # or explicitly "coerce" to type integer...
 
# Coercions: For each of these, first think what result you would expect:
objectInfo( as.character(3) )  # Forcing the number to be interpreted as a character.
objectInfo( as.numeric("3") )   # character as numeric
objectInfo( as.numeric("3.141592653") )  # string as numeric. Where do the
                                         # non-zero digits at the end come from?
objectInfo( as.numeric(pi) )    # not a string, but a predefined constant
objectInfo( as.numeric("pi") )  # another string as numeric ... Ooops -
                                # why the warning?
objectInfo( as.complex(1) )
 
objectInfo( as.logical(0) )
objectInfo( as.logical(1) )
objectInfo( as.logical(-1) )
objectInfo( as.logical(pi) )      # any non-zero number is TRUE ...
objectInfo( as.logical("pie") )   # ... but not non-numeric types.
                                  # NA means "Not Available".
objectInfo( as.character(pi) )    # Interesting: the conversion eats digits.
 
objectInfo( Inf )                # Larger than the largest representable number
objectInfo( -Inf )               # ... or smaller
objectInfo( NaN )                # "Not a Number" is numeric
objectInfo( NA )                 # "Not Available" - i.e. missing value is
                                 # logical by default
 
# NULL
objectInfo( NULL )  # NULL is nothing. Not 0, not NaN,
                    # not FALSE - nothing. NULL is the value that is returned
                    # by expressions or functions when the result is
                    # undefined and nothing more can be said about it.
 
objectInfo( as.factor("M") )     # factor
objectInfo( Sys.time() )         # time
objectInfo( letters )            # inbuilt character vector
objectInfo( LETTERS )            # same
objectInfo( 1:4 )                # numeric vector
objectInfo( matrix(1:4, nrow=2)) # numeric matrix
objectInfo( data.frame(arabic = 1:3,                           # data frame
                       roman = c("I", "II", "III"),
                       stringsAsFactors = FALSE))
objectInfo( list(arabic = 1:7,
                 roman = c("I", "II", "III"),
                 chinese = c("一", "二", "三", "四")))   # list
 
# Expressions:
objectInfo( 3 > 5 ) # Note: any combination of two variables via the logical
                    # operators ! == != > < >= <= | || & and && is a
                    # logical expression, and evaluates to TRUE or FALSE.
objectInfo( 3 < 5 )
objectInfo( 1:6 > 4 ) # these are "vectorized" operators
 
objectInfo( a ~ b )              # a formula
objectInfo( objectInfo )         # the function itself
```

### Activity 2

Think of the following line:

`( myVec <- c(myVec, myVec[length(myVec)-1] + myVec[length(myVec)]) )`

and its output: 

`##  [1]   1   1   3   5   8  13  21  34  55  89 144`

How does this work? What numbers are we adding here and why does the result end up in the vector?

## Results 
### Activity 1

The function `objectInfo(x)` returns the contents of the object, its structure, including its type, its mode, typeof,and class. 

###Activity 2
 When performing the command `( myVec <- c(myVec, myVec[length(myVec)-1] + myVec[length(myVec)]) )`, we are concatenating the original vector, plus the sum of the last two elements of the original vector. This creates a new vector, which replaces the value of myVec with the new vector.

## Conclusions 
In this section of R Basics, scalars and vectors were introduced, as well as basic commands to execute operations on that data type 

# 1.6 Data Frames 

## Objective
* introduce R data frames;
* cover a number of basic operations.
## Time Duration 
Expected: 10 minutes

Actual: 18 minutes 
## Procedure: 
### Activity 1
In the R-Exercise-BasicSetup project files, inspect and execute commands on the file plasmidData.tsv
### Activity 2
The rowname of the new row of plasmidData is now "1". It should be "pMAL-p5x". Fix this.
## Results 
### Activity 1
I first, as per the instructions, loaded plasmidData.tsv into a dataframe
```
( plasmidData <- read.table(
                    file.path("plasmidData.tsv"),
                    sep="\t",
                    header=TRUE,
                    stringsAsFactors = FALSE) )
```

Make column 1 the rownames 
```
rownames(plasmidData) <- plasmidData[ , 1]  

###Activity 2

## Conclusions 
# References 

1. Main author: Boris Steipe; Modified: Ruth Isserlin. (n.d.). BCB420 - Computational System Biology. Retrieved January 21, 2021, from 
https://bcb420-2021.github.io/R_basics/