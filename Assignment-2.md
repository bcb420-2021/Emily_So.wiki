# Assignment 2

## Objective
Reflect on completing Assignment 2, detailing information that might not have been outlined in the notebook.
## Time Duration 
Expected Time: 10 minutes 
Actual Time: 12 minutes
## Procedure: 
### Activity 1
Complete Assignment 2 and attach link to html notebook
### Activity 2
Outline any accessory information or thoughts that were not outlined in html notebook
## Results 
### Activity 1
I was able to successfully perform differential expression and over-representation analysis on the chosen dataset. The link is the following:

[Assignment 2 html notebook](https://github.com/bcb420-2021/Emily_So/blob/main/Assignment-3.html)

### Activity 2

My thoughts about the Assignment and any information that did not make it into the final result: 

* One of the biggest things I struggled with the was the computation of the intitial differential expression> I originally followed the material that was presented in the lecture, of creating a linear model, fitting it with the design matrix, and using empirical Bayes to compute differential expression. The results seemed ok at first, however when I went to go perform the over-representation analysis, no terms at all were returning for the upregulated and downregulated genes. Obviosuly this was alarming, so I reached out to Prof. Isserlin to ask what I should do. After her suggestions, I referred back to the corresponding paper and realized they used DESeq2 which I then implemented. The main that I realized was that I should have reviewed the paper first before starting that assignment, as it could have saved me a lot of time.

## Conclusions 

I was able to complete this Assignment with little issues. However, my course of action turned out to be pretty rocky, and I realized how important it is to consult the corresponding paper each time before performing new analysis on the dataset I am using. 