##### Table of Contents
[Identifying your business goals](#Identifying-your-business-goals)  
[Background](#Background)  
[Business goals](#business-goals)  
[Business success criteria](#Business-success-criteria)  
[Assessing your situation](#Assessing-your-situation) <br>
[Inventory of resources](#Inventory-of-resources) <br>
[Requirements, assumptions, and constraints](#Requirements-assumptions-and-constraints) <br>
[Risks and contingencies](#Risks-and-contingencies) <br>
[Terminology](#Terminology) <br>
[Costs and benefits](#Costs-and-benefits) <br>
[Defining your data-mining goals](#Defining-your-data-mining-goals) <br>
[Data-mining goals](#Data-mining-goals) <br>
[Data-mining success criteria](#Data-mining-success-criteria) <br>

## Identifying your business goals

### Background

Since talking about salary is still a bit taboo subject and as a result, some people, especially the ones just entering the job market, have no idea how much they are worth. Therefore it is quite hard to spot whether you are underpaid or not. Another reason for this project is to learn which IT skills are the most beneficial (for salary) to learn. This helps the developers to choose which language, framework or library to learn.

Most of the IT students that are entering the job market are making assumptions about different positions that IT job market has to offer and they might make an assumption that it does not matter what kind of skills I possess at the moment, working in IT sector is always going to be satisfying. That is not always the case. The reason behind this research is to find out what factors are impacting job satisfaction the most and if there are certain combinations which will improve the probability of high job satisfaction.

### Business goals

Our goal is to find out how are certain skills affecting developers paycheck. With this knowledge we can help developers, and especially junior developers entering the job market, by predicting their worth based on their skills and experience. We also want to  help the developer community to get insight what are the most required skills in the market right now. By granting this knowledge, this could also be beneficial for the businesses by stabilizing the demand and supply for certain skills.

Our goal is to find out how certain skills and traits are affecting the job satisfaction so that developers who are currently looking for a job can see if the skills they possess and the traits they have are going to make them satisfied with their work in their future or not. Also developers would be able to see if learning something or improving something is going to raise their job satisfaction in the future. This research would also be beneficial for businesses as they can see what is making their recruits unhappy and maybe they could fix those problems.

### Business success criteria

Our business success criteria would be to gain insight on which skills are most beneficial to earning a good salary and also based on the previous insight, recommend developers what to learn.

Our business success criteria would be to figure out what skills and traits are impacting job satisfaction the most so that we could recommend developers what to learn and what is not that important to have a high job satisfaction.


## Assessing your situation

### Inventory of resources

To achieve our goals, we are using [Stack Overflow's 2019 Annual Developer Survey](https://drive.google.com/file/d/1QOmVDpd8hcVYqqUXDXf68UMDWQZP0wQV/view) with nearly 90,000 respondents and up to 84 questions (number of questions depends on how the respondent answers to questions). To find more precise result of how certain skills are affecting salary, we are using the [average salary data](https://www.numbeo.com/cost-of-living/country_price_rankings?displayCurrency=USD&itemId=105) of 94 countries to find how does the respondents salary relate to their corresponding country's average salary.

TODO: Add average salary data set link

### Requirements, assumptions, and constraints

Project must be completed on x date. The poster must be finished by y date. By the end of the project, the acceptable finished work consists of a model which can predict the approximate salary on the basis of given skills and experience, ranking of how does adding an additional skill to developer's skill-set affect his/her salary, and the secret towards being satisfied with the job that certain developer is working as and the main things that a developer can improve/learn to improve their job satisfaction.

### Risks and contingencies

Risks for this project are the lack of time and there might also occur lack of motivation on some days. Contingencies for these risks are continuous hard working and not leaving most of the work on the day before deadline.

### Terminology

Developer - Software developer

### Costs and benefits

There are no monetary costs for the project but there is a time cost which is at least 30 man-hours per team member so in total of at least 60 man-hours. The benefit of the project upon success would hopefully be a passing grade.

## Defining your data-mining goals

### Data-mining goals

Regarding salary predicting based on skills and experience, the goal is to train a model which can predict the annual salary with the precision of plus-minus 2500$.

The goal for job satisfaction is to train a model which can predict the job satisfaction with the precision of plus-minus 1 (as in this dataset the job satisfaction is reported as "very satisfied", "slighty unsatisfied" etc i will have to convert these answers into numerical answers so they might not be as accurate as I would had liked)

### Data-mining success criteria

The initial success criteria for predicting the annual salary based on skills would be predictions with a maximum error of 5000$. This can be judged by comparing the results with job offers which have the salary displayed and has about the same requirements as the inputted skills.

The initial success criteria for predicting the job satisfaction would be predictions with a maximum error of 2. This can be judged by comparing the test dataset we created earlier.

<br>
<br>
<br>
<br>

https://courses.cs.ut.ee/MTAT.03.183/2017_fall/uploads/Main/crisp_dm.pdf

* Identifying your business goals
    * Background
        * Explain the business situation that drives the project. This
          item, like many that follow, amounts only to a few paragraphs.
    * Business goals
        * Define what your organization intends to accomplish with
          the project. This is usually a broader goal than you, as a data miner, can
          accomplish independently. For example, the business goal might be to
          increase sales from a holiday ad campaign by 10 percent year over year.
    * Business success criteria
        * Define how the results will be measured.
          Try to get clearly defined quantitative success criteria. If you must use
          subjective criteria (hint: terms like gain insight or get a handle on imply
          subjective criteria), at least get agreement on exactly who will judge
          whether or not those criteria have been fulfilled.
* Assessing your situation
    * Inventory of resources
    * Requirements, assumptions, and constraints
    * Risks and contingencies
    * Terminology
    * Costs and benefits
* Defining your data-mining goals
    * Data-mining goals
    * Data-mining success criteria


