##### Table of Contents
[Identifying your business goals](#Identifying-your-business-goals)  
[Gathering data](#Gathering-data) <br>
[Outline data requirements](#Outline-data-requirements)<br>
[Verify data availability](#Verify-data-availability)<br>
[Define selection criteria](#Define-selection-criteria)<br>
[Describing data](#Describing-data)<br>
[Exploring data](#Exploring-data)<br>
[Verifying data quality](#Verifying-data-quality)<br>

## Gathering data

### Outline data requirements

For this research we need to use a survey that was conducted in 2019 to have the results as accurate as possible because if we used a survey that was conducted for example in 2017 the results might not be as relevant today. To find what affects the job satisfaction the most and how we could improve it we need information about the job and the skill level of the person. Here is a list of features that are required before we can start with machine learning:
* Employment status
* Education level
* Years coded
* Years coded professionally
* Career satisfaction
* Job satisfaction
* Organisation size - approximately how many people are employed by the company or organization they work for?
* Developer type 
* Job factors
* Work hours in a week
* Work challenge - what are the createst challenged to productivity as a developer
* Working remotely - how ofter does a developer work remotely
* Working location
* Programming languages they have worked with
* Databases they have worked with
* Web frameworks they have worked with
* What development environments they use
<br>
For the salary model I intend to use only features that are about the respondent's skills and experience. Since the questions about skills were a multi-option questions, I have to make each answer a separate feature and then indicate whether the respondent has the skill or not with binomial value (0 if he/she does not have the skill and 1 if he/she has the skill). Regarding the developer's experience, I have a two choices. I can use the "Years coded" feature which indicates how long has the developer been coding or I can use the "Years coded pro" which indicates how long has the developer been coding professionally. I am going to opt for "Years coded pro" because coding professionally indicates a proficiency in the skill, meanwhile the "Years coded" might not indicate proficiency and therefore could not always be listed as a skill but a hobby. Since "Years coded pro" feature includes a non-numerical answer "Less than 1 year" then I have to convert that answer to 0 for the model.
I might also include features like what level of education does the respondent have and some of the behavioral features like the operating system preference. Behavioral features will not be included in the final result but rather would be used to get insight if there are some interesting notes about developer preferences affecting their salary somehow.

List of features to be used for the salary model:
* LanguageWorkedWith - Which of the following programming, scripting, and markup languages have you done extensive development work in over the past year, and which do you want to work in over the next year?  (If you both worked with the language and want to continue to do so, please check both boxes in that row.)
* DatabaseWorkedWith - Which of the following database environments have you done extensive development work in over the past year, and which do you want to work in over the next year?   (If you both worked with the database and want to continue to do so, please check both boxes in that row.)
* PlatformWorkedWith - Which of the following platforms have you done extensive development work for over the past year?   (If you both developed for the platform and want to continue to do so, please check both boxes in that row.)
* WebFrameWorkedWith - Which of the following web frameworks have you done extensive development work in over the past year, and which do you want to work in over the next year? (If you both worked with the framework and want to continue to do so, please check both boxes in that row.)
* MiscTechWorkedWith - Which of the following other frameworks, libraries, and tools have you done extensive development work in over the past year, and which do you want to work in over the next year? (If you both worked with the technology and want to continue to do so, please check both boxes in that row.)
* YearsCodePro - How many years have you coded professionally (as a part of your work)?


### Verify data availability

All the data needed for the salary model is not present in the Stack Overflow's survey data. Since each country's average salary is different, it would not be precise in predicting the salary for developers that are not from a country that has an average salary similar to some of the most popular countries in the survey (e.g. USA). For that reason, I need data about average salaries to calculate how do the respondents salaries correspond their respective country's average salary.

The data needed for job satisfaction analysis is available and there are no issues.

### Define selection criteria

For salary model, we are going to use [Stack Overflow's 2019 Annual Developer Survey](https://drive.google.com/file/d/1QOmVDpd8hcVYqqUXDXf68UMDWQZP0wQV/view) and the [average salary data](https://www.numbeo.com/cost-of-living/country_price_rankings?displayCurrency=USD&itemId=105). From the Stack Overflow's data set I will choose features that are about skills and experience. For example the feature LanguageWorkedWith shows which programming languages the developer has used for his/her work and the YearsCodePro field which shows how much professional experience does the developer have in his/her field.

For job satisfaction machine learning algorithm we are going to use [Stack Overflow's 2019 Annual Developer Survey](https://drive.google.com/file/d/1QOmVDpd8hcVYqqUXDXf68UMDWQZP0wQV/view) dataset called survey_results_public. From this dataset I am going to use most of the features that are presented but I am going to eliminate the features that can not be changed by a person or are not important for this algorithm (for example age, info about survey length, info about the difficulty of the survey etc.).

## Describing data
For this research we have [Stack Overflow's 2019 Annual Developer Survey](https://drive.google.com/file/d/1QOmVDpd8hcVYqqUXDXf68UMDWQZP0wQV/view) which contains two datasets - one dataset which has information about how the survey was conducted (what was asked from the people who participated in this survey) and another dataset which contains all of the answers of this survey. These datasets are csv type files and we are going to use Jupyter Notebook and pandas to work with this data. In the survey there were 85 questions and this survey got 88883 answers. This dataset contains information about the respondent employment status, education level, job, personal information (what sex are they, ethnicity, dependents etc), skill level (what programming languages they know or they have worked with etc), job and career satisfaction and there are also some other questions which describe how much they are into software developing in general (do they code as a hobby, do they contribute to open source projects). The data that is given to us in this survey is sufficient enough to use it for machine learning but the data needs some refactoring. For example the job satisfaction feature answers are "very satisfied", "slighly unsatisfied" etc so I would change those answers to numbers from 0-10 meaning 0 is very unsatisfied and 10 is very satisfied so we would get a better overview of the job satisfaction level.

TODO: võid siia lisada midagi enda teema kohta, aga see suht üldine vastus peaks sobima küll
## Exploring data

We have discovered that this survey was conducted as a multiple choice answers survey so analyzing data will be much easier because in most of the features there are 5 different answers and there can not be any typos. We need to put more attention to features like age where users were allowed to type their own answer. In this research we are only going to use the answers of the people who are currently actively working which means that we are going to use 77380 answers and not going to use 9761 answers. The amount of answers we are not going to use might be different for each research goal as we will clean the data independently to our best understanding. Overall we have enough data to conduct this research and the data we have is good enough but needs some refactoring.

## Verifying data quality

We have examined the data and came to a conclusion that this data is good enough to support our goals although it needs some refactoring. For example job satisfaction feature needs to be changed from answers like "very satisfied", "slightly unsatisfied" to numeric values so it would easier to analyze them. For the salary model creation we are going to use an alternative data resource since each countries average salary is different so it would not be precise to predict the salary for developers that are not from a country that has an average salary similar to some of the most popular countries in the survey (e.g. USA). For that reason we need data about average salaries to calculate how do the respondents salaries correspond their respective country's average salary.