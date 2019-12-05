# Age and Frequency of Heroin Usage in the United States
**Project code name: _Mongo_**
***


**Team Members**
- Jiaxian Xiang (Jessie)
- Christian Diangco
- Adriane Phi
- Jasmine Kennedy  

**Affiliation**  
Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019  

## 1.0 Introduction
###  Problem Statement:
The stakeholders that we are going to focus on is lawmakers. This is our main stakeholder because we would like to produce data that influences them to pass bills, which directly effects the heroin users, those around them, and caretakers of these addicts. The main setting which is affected is the community in which we live in where the values and tensions stem from the lives of the users, city budget and access to heroin. Some policies and ethic elements that will arise are concerns about safe injection sites and healthcare coverage.

### Problem:
The prevalent use of heroin in certain age groups links to many diseases and deaths. Heroin use has a great impact on young people’s health, therefore, we should spend time focusing on this epidemic. It is a problem that many communities face. For example, heroin use is very prevalent in the Seattle area among the homeless population. Heroin usage is not only physically harmful to their bodies, but also harmful to their mental health as they become addicted to it and actively seek it out.

### Why does the problem matter?
The United States has the largest rate of disease burden, with 1,695.55 drug related deaths per 100,000 individuals (Our World in Data). More and more Americans of various ages are becoming addicted to heroin. We would like to seek a better understanding of the ages and frequencies in which people are using the drug to pinpoint when people are most vulnerable in starting usage, when people often die from usage, and from this information can better understand how to go about solving this problem, who to help, the different ways in which different age groups need to be helped, etc. 

### How will you address the problem?
We will cross reference data gathered on United States heroin addiction usage, along with data on age of heroin use in order to gain insights as to the age groups of those using the most and the age of most frequent users. Using these insights, we can learn about what age groups to focus preventative measures on, who needs the most rehabilitation, and at what age most people are dying from this addiction. 

## 2.0 Research Questions
- What areas are in most need of help?
- What areas have the most overdoses for each age group?
- Which age group is most impacted by heroin use?
- How has the number of people dying due to heroin use changed over time?

## 3.0 The Data Sets
- Opiod Overdose Deaths by Age Group - Kaiser Family Foundation
    - https://www.kff.org/other/state-indicator/opioid-overdose-deaths-by-age-group/
    - Each observation is the number of overdose deaths for each age group in a certain state in 2017.
      Variables are each age group. There is also a location variable that stores all the states.
    - 51 observations, 7 variables
    - Strengths: includes people of all ages, easy to read/understand
    - Weaknesses: missing data for some states
    - Had to change state names to abbreviations in order to create the overdose map. States with missing data are colored gray
- Death rate change map - Heroin Overdose Death
    - https://www.cdc.gov/drugoverdose/data/heroin.html
    - The data set include the change rate and number of deaths from 2016 to 2017, each observation presents 
      different states.
    - 52 observations, 18 variables
    - Strengths: representing different change rate in different color and darkness , can address more attention 
      to states where the situation was getting worse
    - Weaknesses: only include data from 2016 to 2017 and missing data from some states
- Plot of drug related deaths from 1999-2015 by state - National Center for Health Statistics
   - https://www.cdc.gov/nchs/pressroom/sosmap/drug_poisoning_mortality/drug_poisoning.htm
   - 867 observations, 3 variables
   - Strengths: Able to see various data points from different states over the course of many different years. 
   - Weaknesses: Some states were missing data from certain years.

## 4.0 Information Visualizations
- In our __Overdose Map__, we chose to use a heatmap because it allows us to easily see the number of overdoses for each state as well as which area is the most problematic with each age group.
- For our __Deaths Over Time__ graph, we chose to use a trendline/scatter plot because it was easier for us to see the change overtime and the significance of each year. 
- Our __Death Rate Change Map__ allows us to see the rate of change and the number of death of each state by putting the mouse on the map. According to the different change of rate, users can see the situations of a different state. We chose this plot because it can address attention to those states which are most in need of help.

## 5.0 Technical description of Shiny application
Our Shiny application was built in R Studio and contains the major components used to create the variety of visualizations used to help us answer our research questions. To begin, we used a heat map to show the extent of heroin overdoses in different states, with color to show the amount of people, frequency, and age. This is particularly useful because it gives a visual aid as to where and what groups of people are in most need of help. Secondly, the next visualization we used was a bar chart. This varied from the heat map because it highlights the various ages of heroin users across the nation. Being able to change the view based on specific age groups allows the user to see the true and unobscured data, whereas the heat map shows the depth and severity of the problem. Lastly, the other map that we used highlights the change in deaths from 2016 until now. This is useful because it highlights the severity and growing issue that needs attention and changes to legislation.

(1) How did you load your data (e.g., .csv file, API, etc.)?

We loaded our data via a csv file for each data set used.

(2) What major libraries did you use?  

Some of the major libraries that we used to finish our shiny application include: Plotly, GGmap2, and Dplyr.

(3) How did you organize your code (directories and code files)? 
 
We each worked on individual elements of the project (one person working on the bar graph, one person working on the interactive map, etc.) and then at the end combined all of these small separate elements into the main shiny application file that we have. The goal of this was to prevent merge conflicts and constant pushing and pulling. In addition, it was much easier to work individually, delegate tasks, and test to make sure each individual piece was working correctly.

(4) What questions, if any, will you be answering with statistical analysis?  

Some of the questions that we will be answering through statistical analysis include: The rate of heroin usage by age, and the frequency of use, across states Rate of heroin related deaths by age group Change in heroin related deaths across the country from 2016 until 2018

## 6.0 Conclusion

## References

## Appendix 1: Data Dictionary
- overdose_age_groups_state(2015, 2016, 2017)  

| Variable Name    | Description    | Data Type    | Measurement Type |  
| --- | --- | --- | --- |  
| Location | A U.S. state | string | nominal |
| 0-24 | Number of overdoses for people aged 0-24 | integer | ratio
| 25-34 | Number of overdoses for people aged 25-34 | integer | ratio
| 35-44 | Number of overdoses for people aged 35-44 | integer | ratio
| 45-54 | Number of overdoses for people aged 45-54 | integer | ratio
| 55+ | Number of overdoses for people aged 55+ | integer | ratio
| Total | Number of overdoses considering all age groups | integer | ratio
***


- drug_overdose_death_rates

| Variable Name    | Description    | Data Type    | Measurement Type | 
| --- | --- | --- | --- |  
| Location | A U.S. state | string | nominal |
| category | A conclusion for each state of their change rate | string | nominal | 
| change | Change rate of number of overdose death from 2016-2017 | double | ratio
| 2016number | Number of overdose death in 2016 | integer | ratio
| 2016rate | The rate of death from every 100,000 Americans in 2016 | double | ratio
| 2017number | Number of overdose death in 2017 | integer | ratio
| 2017rate | The rate of death from every 100,000 Americans in 2017 | double | ratio
***
- drug_induced_deaths_1999-2015

| Variable Name    | Description    | Data Type    | Measurement Type |
| --- | --- | --- | --- |  
| State| A U.S. state | string | nominal |
| Year | Each year from 1999-2015 | integer | ratio
| Deaths | Number of overdoses that specific year| integer | ratio

## Appendix 2: Reflections
Adriane: 
I learned how to make interactive visuals based on data sets that I wanted to evaluate and draw conclusions from. Something that I found frustrating was trying to merge all of our work together in the end without accidentally over writing and deleting files. However, it was satisfying was the seeing all of our work together in the end in the final Shiny app and how well it all flowed together. Something that I would do differently in the future is to try to communicate better how we want to tackle a large research project like this and plan accordingly.

Jasmine:

Jessie:
I learned how to use interactive data visualization with shiny and choose appropriate type of chart and map to work on the visualization. I am satisfied that I could finish my part successfully, at first, I am afraid to take on an individual visualization by myself. when I encounter another project in the future, I will give myself confidence and seek for help as much as I can. Moreover, we will plan ahead and do I more perfect project. Through the process of working on the project, I think R is much more helpful for practical use to people’s daily life and I indeed learn a lot about how to do a project.

Christian:  
Working on this project, I learned how to create Shiny apps and how to make interactive data visualizations within them. I also learned how to work on a project collaboratively with others through GitHub. One of the challenges associated with learning how to do this was that we encountered some merge conflicts while working. I haven't worked with GitHub before this class, so this took a bit to figure out. Another thing that I thought was challenging was finding datasets to use for our project. We couldn't answer one of our original research questions because we just could not find any data that would help us to answer that question. This could be due to heroin usage not having that much data due to confidentiality reasons. If we were to do anything differently, I think it would have been better if we did more of our work in person together, as most of the coding was done while we were each at home. I think this would have made the process of creating the application much smoother.

## Appendix 3: Use of Envisioning Cards
Throughout this project we have made strong efforts to ensure that the people and lives affected by this drug epidemic are not devalued and simply treated as data. From the first document we created with our project plan, we created a diverse group of stakeholders that really grasp the big picture of the problem we are trying to gather data to solve. We thought that including various age groups and states helped to create a very real picture for our intended audience (politicians who need to see the scale of this epidemic). 

**“Stages of Life”** Envisioning Card:
We also used different age groups to fully encapsulate the range of people affected by this drug epidemic. We think that having the visualization for different age groups makes the data more personal and impactful to the viewer, and preserves the fact that these are real people and real lives being affected. 

**“Political Realities” & “Widespread Use”** Envisioning Cards:
	We began this project with the goal of creating these visualizations to help persuade politicians to make change, and help the areas that need it the most. With this in mind, we also wanted the visualizations to be clear and concise so that they could be more widely used and understood outside of the realm of urging politicians to elicit change. We also made a large effort to create different types of visualizations that are interactive. The goal of this was to keep the user engaged, and to give them options on the various perspectives they can view this issue through (age, location, overdoses, etc.)

**“One Person, Multiple Roles”** Envisioning Card:
	When deciding what data set we wanted to use, we wanted to use a data set with multiple years of data to show the increasing trend of drug use and overdoses. After talking as a team, we decided that if we were to use that much data, paired with grouping by age, we could have a long term addict that has been using heroin since a young age, who would be counted in multiple categories and therefore skew the data. We thought it would be more impactful to leave age as a factor, so we decided to use data from 2018 alone. This would result in more accurate results, and a clearer approach to our problem (showing the scale of this issue versus showing the increasing number of addicts). 

