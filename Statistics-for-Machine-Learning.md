# Contains the introduction and details of topics from Statistics that are used for Machine Learning

## Definition:
As per the definition from Merriam-Webster Dictionary, Statistics is, a branch of mathematics dealing with the collection, analysis, interpretation, and presentation of masses of numerical data. [1]


## Statistics vs Machine-Learning: 
The approach of Statistics is to move from the problem statement and determine the data. The cost associated with determining the question is less as compared to cost of acquiring the data related to the question, while in Machine Learning the approach is to move from data to solution. For Machine Learning, the cost associated with the data is less expensive as compared to the solution. 

## Types of Statistics:
![Types of Statistics](https://github.com/RaghurajSawant/MachineLearning/blob/master/Images/Statistics/Statistics%20Types.png)

## Exploring Descriptive Statistics:
Descriptive Statistics considers two aspects of the data, namely "**Measures of Central Tendency**" and "**Measures of Variance**". 

Measures of Central Tendency, help to summarize the data using a single data point. When we have several rows of data around a single subject, measures of central tendency help to determine what is the common most point within the data. Following are the measures of Central Tendency:
![Measures Of Central Tendancy](https://github.com/RaghurajSawant/MachineLearning/blob/master/Images/Statistics/Measures_Of_central_tendancy.png)

1. **Mode**, is the most occurring data point. It is used primarily on string-data types (categorical data). As an example, we have a dataset containing the names of the students, overall marks, gender and subject they have chosen. Using 'Mode' as the measure of central tendency, we would like to determine the most commonly chosen subject amongst students. 

`
# Import the library
import pandas as pd

`


`
# Load the dataset and preview the first five rows
data = pd.read_csv(r"D:\Raghuraj\Courses\Analytics Vidya\Applied ML\AppliedMLHandouts\Applied ML Handouts\Module 6_ Statistics for Data Science\Descriptive\mode.csv")
data.head(5)

`


`
# Use the mode function on the 'Subject' column of the dataset
data["Subject"].mode()

`







References:
[1] https://www.merriam-webster.com/dictionary/statistics#h1
