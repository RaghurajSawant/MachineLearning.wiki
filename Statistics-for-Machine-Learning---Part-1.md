# Contains the introduction and details of topics from Statistics that are used for Machine Learning

## Definition:
As per the definition from Merriam-Webster Dictionary, Statistics is, a branch of mathematics dealing with the collection, analysis, interpretation, and presentation of masses of numerical data. [1]


## Statistics vs Machine-Learning: 
The approach of Statistics is to move from the problem statement and determine the data. The cost associated with determining the question is less as compared to cost of acquiring the data related to the question, while in Machine Learning the approach is to move from data to solution. For Machine Learning, the cost associated with the data is less expensive as compared to the solution. 

## Types of Statistics:
![Types of Statistics](https://github.com/RaghurajSawant/MachineLearning/blob/master/Images/Statistics/Statistics%20Types.png)

## Exploring Descriptive Statistics:
Descriptive Statistics considers two aspects of the data, namely "**Measures of Central Tendency**" and "**Measures of Variance**". 

## Measures of Central Tendency 
It help to summarize the data using a single data point. When we have several rows of data around a single subject, measures of central tendency help to determine what is the common most point within the data. Following are the measures of Central Tendency:
![Measures Of Central Tendancy](https://github.com/RaghurajSawant/MachineLearning/blob/master/Images/Statistics/Measures_Of_central_tendancy.png)

1. **Mode**, is the most occurring data point. It is used primarily on string-data types (categorical data). As an example, we have a dataset containing the names of the students, overall marks, gender and subject they have chosen. Using 'Mode' as the measure of central tendency, we would like to determine the most commonly chosen subject amongst students. 

Check the link for code: https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures_Of_Central_Tendency/Mode/mode.py
Check the link for data: https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures_Of_Central_Tendency/Mode/mode.csv

2. **Mean**, is the average value occurring across all data points. It is used on numerical data. Continuing on the same dataset, the mean can be obtained on the marks across all students to understand the average score for the classroom. The mean as a central tendency can be greatly influenced by the addition of new data points.

Check the link for code: https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures_Of_Central_Tendency/Mode/mean.py
Check the link for data: https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures_Of_Central_Tendency/Mode/mode.csv


3. **Median**, is the central most data point for a sorted dataset. For a dataset with odd number of data points, the exact middle point of the sorted dataset is the median. In case of even number of data points, the average of the two most middle points in sorted dataset is considered as median. The median as measure of central tendency works on numerical data.

Check the link for code: https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures_Of_Central_Tendency/Mode/median.py
Check the link for data: https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures_Of_Central_Tendency/Mode/mode.csv

**Note**: Incase of outliers, consider median to be the best measure of central tendency.

## Measures of spread 
It helps to determine how spread out the data is within the given dataset.  Two different measures to calculate the spread of the data are "**Range**" and "**Inter-quartile range**".

Range is the value calculated by taking the difference of the maximum value and minimum value of the dataset in consideration. While, Inter-quartile range is calculated by taking the difference of the third quartile and first quartile. The Range as a metric is highly volatile when outliers are added, however, the inter-quartile range is pretty robust even after inclusion of the outliers

Check the link for code: https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures%20of%20Spread/SpreadOfData.py
Check the link for data: https://raw.githubusercontent.com/RaghurajSawant/MachineLearning/master/Statistics/Measures%20of%20Spread/Spread%20of%20Data.csv

Measure of spread, is also determined with respect to the measure of central tendency, example variance and standard deviation. 
Variance is a measure calculated as the sum of square of the difference between the each data point and the mean, and dividing thus obtained number by number of data points.

![Variance Formula](https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures%20of%20Spread/Variance_Formula.JPG)

Check the link for code:https://github.com/RaghurajSawant/MachineLearning/blob/master/Statistics/Measures%20of%20Spread/Variance_Std_dev.py
Check the link for data: https://raw.githubusercontent.com/RaghurajSawant/MachineLearning/master/Statistics/Measures%20of%20Spread/Spread%20of%20Data.csv

Standard Deviation helps to understand the spread of the data on the same metric, while the variance measures the spread of the data on squared scale.

References:
[1] https://www.merriam-webster.com/dictionary/statistics#h1
