# Technical Report

### How to reduce the exponential growth of Homelessness in the USA

 **Project Code name :** Team#1

 **Working Title :** Homelessness in the US

 **Team Member names :** Destiny Broughton (brougd@uw.edu), Mehul Goel (mehulg8@uw.edu), Salma Mohamed(salmam6@uw.edu)    

 **Affiliation Info-201 :**     
Technical Foundations of Informatics   
The Information School  
University of Washington  
Autumn 2019

**Problem situation :**
 The stakeholders in our problem are society and more directly the economy (indirect stakeholder) and those who are currently homeless (direct stakeholder). The setting of our problem is cities and societies across the United States, plagued with homelessness. Values and tensions in play when addressing this problem include lack of affordable low-income housing, unemployment, unexpected changes in life (bankruptcy, loss of job). Policy and ethical elements exist within this problem in that the government plays a role in regulating institutions and creating policies that may be alleviating or perpetuating the problem of homelessness. On an ethical side, we see that many veterans are currently homeless and the government isn’t providing resources to help them, as well as the apathetic nature of society towards the homeless population. Work done in this area include efforts to increase access to homeless shelters, food banks, etc. We are building on this work in that we want to find the most highly affected areas so we can better address this problem and increase efforts in these areas. We chose and care about this problem because we live in Seattle- a city that has one of the highest rates of homelessness in the U.S. We can see on a daily basis how this affects people's lives, which motivates us to address this issue further.

**What is the problem?** The problem is that homelessness is increasing exponentially due to unemployment, lack of low-income housing, substance abuse problems, healthcare, etc. The effects of homelessness are devastating in that many homeless people are without basic necessities, including food security, and lack the resources to achieve upward mobility (i.e. higher education, employment opportunities).

**Why does it matter?** It matters because this problem is causing homeless people to have physical and mental health problems, children are suffering from hunger and malnutrition, as well as the fact that many homeless people are an easy target for criminals to exploit. This matters because homelessness is usually caused by unexpected life events or unemployment and there aren't many or any resources to help people rebuild their lives after facing such tragedies.

**How it will be addressed?** Our goal in addressing this problem is to find the most problematic areas (highest rates of homelessness) we see in the US and analyze why these areas potentially have the highest homeless rates. After analyzing this data, we hope to address and alleviate the problem by providing this data to organizations that seek to help the homeless so they can make the largest impact possible. In addition, we could use this data to provide resources to homeless populations so that they could have access to amenities to help themselves (for example: employment opportunities, food banks, shelters).

**Research Questions :**
* RQ #1 Why do we see higher rates of homelessness in certain states and cities and what could potentially be perpetuating these high rates?

* RQ #2 What are the different causes of homelessness and how can our solutions address these causes? Are there already existing solutions in place/ how can we maximize these efforts?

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

**Information Visualizations :**

* Specifically related to our data set about different types of homelessness across 2007-2016, we decided to do one visualization showing the total number of homeless individuals per state. We made the visualization interactive in that the user will be able to select (using a drop-down menu) their interest by type of homelessness (chronically, homeless, sheltered, unsheltered, total, etc) and see a count for each by state. This visualization can help us understand more about our research question 1 and think of reasons why some states like California, have a higher number of homeless people in comparison to other states. 

![Total Homelessness in different States picture](https://github.com/goel-mehul/INFO-201-Group-Project/blob/master/Images/visualization_created_1.png)

* With our second visualization, we made a visualization depicting the total number of homeless people by year (2008-2016). Through our second visualization, we want people to see how much homelessness has gone up over the years and bring awareness to this cause. Through the graph, we can motivate people and agencies, to look for viable solutions in solving the problem of increasing homelessness in the USA. 

![Number of homeless people by state picture](https://github.com/goel-mehul/INFO-201-Group-Project/blob/master/Images/visualization_created_2.png)


**Technical description of shiny app :**
We loaded our data using a .csv file. In addition, the major libraries we used included dplyr, shiny, and plotpy 
and organized our code using code files. Using statistical analysis, we will be answering questions related to trends we see throughout the past few years, the prominence of certain types of homelessness and how it affects particular U.S. states. In our app, we created 5 different pages for a person to go through. We will further improve our UI/UX design.

**Conclusion :**
To summarize our strengths of our project, we would say that the overall concept of our project was very useful and worthwhile, given the prevalence of the issue of homelessness and how it impacts many people. In addition, we hope that this project will help bring awareness to this issue and hopefully contribute to creating solutions for this problem. The weakness of our project would be that there was not as much time dedication to make it very high-functioning, given that we had to overcome many obstacles within our group (meeting time, having a teammate drop the class, etc). We learned through this project how wide spread homelessness is across our globe and even in societies nearest us. Through this work, we hope in the future to pursue more accommodating solutions and resources for the homeless population.

**Team Coordination :**
Our weekly meeting times will vary week to week depending on everyone’s changing schedule, but for right now, Friday seems to be the most ideal time for everyone to meet.   
Destiny’s individual goal for the project is to delve deeper into the problem of homelessness and create viable solutions.   
 Salma’s individual goal is to find the trends in homeless in the U.S and what the leading cause is from state to state.                   
 Mehul’s individual goal is to understand the trends that take place in homelessness and create ideas for solutions that can reduce homelessness.   
 Our current form of communication is a group text that we will use to get in contact, which is also the way we can give each other feedback and address challenges that may arise, in addition to in-person verbal communication.

**References :**

Homelessness
Def Love(X): - https://www.kaggle.com/adamschroeder/homelessness

Family and Support Services Delegate Agencies
https://catalog.data.gov/dataset/family-and-support-services-delegate-agencies

Total homeless count by state https://www.thoughtspot.com/sites/default/files/Homelessness1.png

Number Of Homeless People, By Shelter Status
https://ourworldindata.org/grapher/number-of-homeless-people-by-shelter-status

**Appendix 1 :**

Data Set 1

| Variable Name                           | Description                                                | Data Type |
|-----------------------------------------|------------------------------------------------------------|-----------|
| Reference                               | Referencenumber                                            | Double    |
| State                                   | Name of State                                              | String    |
| Homeless_Individuals                    | Number of homeless individuals                             | Double    |
| Homeless_People_in_Families             | Number of homeless people in families                      | Double    |
| Homeless_Vetrans                        | Number of homeless veterans                                | Double    |
| Total_Homeless                          | Total number of homeless people                            | Double    |
| Sheltered_Homeless_Individuals          | Number of homeless individuals that  are sheltered         | Double    |
| Sheltered_Homeless_People_in_Families   | Number of homeless people in families  that are sheltered  | Double    |
| Sheltered_Homeless_Veterans             | Number of homless veterans that are  sheltered             | Double    |
| Total_Sheltered_Homeless                | Total number of homeless people that  are sheltered        | Double    |
| Unsheltered_Homeless_Individuals        | Number of homeless individuals that  are unsheltered       | Double    |
| Unsheltered_Homeless_People_in_Families | Number of homeless people in families that are unsheltered | Double    |
| Unsheltered_Homeless_Veterans           | Number of homeless veterans that are unsheltered           | Double    |
| Total_Unsheltered_Homeless              | Total number of homeless people that are unsheltered       | Double    |

Data Set 2

| Variable Name   | Description                                   | Data Type |
|-----------------|-----------------------------------------------|-----------|
| Year            | Year                                          | Double    |
| Number_homeless | Number of homeless people present in one year | Double    |


**Appendix 2: Reflections**

Destiny- I learned a lot through this project about homelessness. It was very eye-opening to see just how many people are affected by this problem and the different types of homelessness that occurs across the nation. It was both satisfying and frustrating doing this project in that the end goal was worth it, but trying to collaborate and figure out how to make the shiny app were frustrating. In the future, I would commit more time to this project, however, it was hard to do while balancing other classes and things in my life. This project made me realize my identity as more of a thinker in that I analyzed and thought about how this project would be implemented.

Salma- I learned how to create and use the shiny app, put pages together, and the importance of it. It was very frustrating at first when I was just learning how to do it but I found the book to be very satisfying and helpful because it made the project much easier. Next time I would definitely put more time into the project but overall this project developed my identity as a coder.

Mehul - I learned a lot about how to create a shiny app and form visualizations. In this project, I spent a very long time in making visualizations. I had read the book and gone through the lectures, so was confident that I'll be able to create a shiny app. Due to this reason I did not go through any shiny tutorials and rather started working on my part. However, after getting stuck on the same problem for more than a day, I changed my thinking and saw how shiny works in detail. Through this experience, I not only got to learn more about shiny and how to use it, but I also learned to properly understand a concept before trying it, as it makes the work easier and less frustrating.

**Appendix 3 :**
We used the envisioning cards mainly when analyzing the overall problem and who is involved in the problem. For example, the direct and indirect stakeholders. The envisioning cards also helped us decide how we wanted to go forth with our shiny app and what elements to include to make it informational and user friendly.