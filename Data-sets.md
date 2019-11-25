**Data set :**

The data set that we used to create our shiny app was taken from kaggle. https://www.kaggle.com/adamschroeder/homelessness.

* **Who created it?**  
The data set was created by def love(x)

* **Why was it created**  
The data set was created to see the consequences of New York city policies on eliminating housing resources for homeless families. 

* **Where can you access it**  
The data set can be accessed [here](https://www.kaggle.com/adamschroeder/homelessness)

* **What represents an observation**  
An observation represents the number of homeless people on a specific day, in a specific place, and part of a type of homelessness present between 2007 and 2016.

* **What variables does each observation have**  
There were a total of 7 different columns. Each represented an observation's serial number, the date, the state they were in, the number of the location, the name of the location, the type of homelessness, and the count.

* **How big is the data set**  
The data set comprises of 7 columns and 86.5K rows of data presented from 1st Jan 2007 to 31st Dec 2016.
We had to reduce this data and create sub-datasets.

* **Who has been included and who has been excluded**
The original data set includes all homeless people accounted between 1st Jan 2007 and 31st Dec 2016.

* **Strengths and Weeknesses**
The strengths of our data set were that it is easily available for many people to see and form insights. The data set has variables that allow people to easily understand and search for a respective place, day or type. One weakness of the data set is that it has 86.5K rows, which is a lot and sometimes makes understanding a bit hard. That is why data cleaning was required in this data.

* **How was data cleaned**
We cleaned our data to form two new data sets that were used to create visualizations
   - To create the first data set, we first grouped our data by different states. We then summed the total count for each different type of homelessness. By doing this we found, for each state, how many people were part of which type of homelessness. Since there were 38 different types of homelessness categories, we reduced that number by taking only the 12 most important categories. We finally created a new data set with 14 different columns that were index, state, and the 12 types of homelessness. Each column had the summed number of homeless people with respect to the state they were in. Our original data did not have any missing values. The data set is called homelessness_type_by_state. For more information, please refer to **Appendix 1: Data Dictionary**.
   - To create the second data set, we first grouped data by every year. Then all count values present in a particular year were added to find the total number of homeless people in that given year, in the USA. The data was then stored in a new data set containing just two variables, Year and Number of homeless people. Our original data did not have any missing values. The data set is called number_homeless. For more information, please refer to **Appendix 1: Data Dictionary**.
