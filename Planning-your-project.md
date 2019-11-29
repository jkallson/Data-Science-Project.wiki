* Make a detailed plan of your project with a list of tasks. There should be at least 5 tasks. Specify how many hours each team member is going to contribute to each task.
* List the methods and tools that you plan to use. Add any comments about the tasks that you think are important to clarify.

For this project, we plan to use Github to store jupyter notebooks and the Github Wiki will contain the documentation of the project. Business understanding and data understanding will each have their own wiki page and the process of work will be documented either on wiki or inside the notebooks.

## Tasks of salary based on skills and experience

To complete step number one, the initial plan is to find a data set with average salaries of each country. Since there are about 170 unique countries in the answers, it might be difficult to find such one certain data set that has all of these 170 countries. Since I do not think it would be good to combine different average salary data sets because of the different methodologies, I think I would have to drop some of the respondents answers because of the insufficient data about their country's average salary. An initial acceptable amount of answers to lose due to insufficient data would be about 4000. 

Testing the model would consist of two methodologies. The first one would be testing on test data and the second one would be testing on real job offers which have specified required skills, experience and offered salary.

| Nr | Task | Estimated time |
|----|------|----------------|
| 1 | Find the average salary data & calculate new salaries based on respondents country's average salary | 4 hours |
| 2 | Choose the features on which basis to train the model | 2 hours | 
| 3 | Cleaning data | 5 hours |
| 4 | Analyzing and trying different models and choosing the right model for the job | 10 hours |
| 5 | Training the model | 1 hour |
| 6 | Analyzing results | 3 hours |
| 7 | If necessary, repeat steps 2-6 to achieve better results | 0-10 hours |
| 8 | Testing the model | 5 hours |
| | **Total** | **30 hours** |


## Tasks for finding the model to predict job satisfaction

As this topic is not really affected by the country that the survey participant lives in I am only going to use the [Stack Overflow's 2019 Annual Developer Survey](https://drive.google.com/file/d/1QOmVDpd8hcVYqqUXDXf68UMDWQZP0wQV/view) survey_results_public dataset. My plan is to first make myself familiar with the data and then start working with the data. I am going to train different models and test these models to find out which work best with this dataset. My initial plan is to use the machine learning algorithms that were taught to us during the course (for example KNN, Decision Tree etc). After I have finished creating these models I will analyze them and figure out which ones are working the best and then try to improve them. All of this work will be done in Jupyter Notebook.

| Nr | Task | Estimated time |
|----|------|----------------|
| 1 |Reading in the dataset and making myself familiar with it | 1-2  hours |
| 2 |Choose the features on which basis to train the model| 3 hours | 
| 3 |Cleaning data| 6 hours |
| 4 |Dividing the dataset into train and test datasets|1 hour |
| 5 |Using different models and classifiers with train data| 5 hours |
| 6 |Analyzing the results and selecting the best model| 1 hour |
| 7 |Improving the selected model/classifier| 5 hours |
| 8 |Testing the model/classifier even further| 5 hours |
| 9 |Analyzing test results| 2 hours |
| | **Total** | **30 hours** |
