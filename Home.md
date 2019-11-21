# Age and Frequency of Heroin Usage in the United States
#### Project Code Name: *Mongo* 
 


### Team Members
* Jiaxian Xiang (Jessie)
* Christian Diangco
* Adriane Phi
* Jasmine Kennedy


### Affiliation
Info-201:
Technical Foundations of Informatics,
The Information School,
University of Washington,
Autumn 2019

###  Problem Statement:
The stakeholders that we are going to focus on is lawmakers. This is our main stakeholder because we would like to produce data that influences them to pass bills, which directly effects the heroin users, those around them, and caretakers of these addicts. The main setting which is affected is the community in which we live in where the values and tensions stem from the lives of the users, city budget and access to heroin. Some policies and ethic elements that will arise are concerns about safe injection sites and healthcare coverage.

### Problem:
The prevalent use of heroin in certain age groups links to many diseases and deaths. Heroin use has a great impact on young people’s health, therefore, we should spend time focusing on this epidemic. It is a problem that many communities face. For example, heroin use is very prevalent in the Seattle area among the homeless population. Heroin usage is not only physically harmful to their bodies, but also harmful to their mental health as they become addicted to it and actively seek it out.

## Why does the problem matter?
The United States has the largest rate of disease burden, with 1,695.55 drug related deaths per 100,000 individuals. (Our World in Data). More and more Americans of various ages are becoming addicted to heroin. We would like to seek a better understanding of the ages and frequencies in which people are using the drug to pinpoint when people are most vulnerable in starting usage, when people often die from usage, and from this information can better understand how to go about solving this problem, who to help, the different ways in which different age groups need to be helped, etc. 

## How will you address the problem?
We will cross reference data gathered on United States heroin addiction usage, along with data on age of heroin use in order to gain insights as to the age groups of those using the most and the age of most frequent users. Using these insights, we can learn about what age groups to focus preventative measures on, who needs the most rehabilitation, and at what age most people are dying from this addiction. 

## Research Questions:
* Do those who start using at an earlier age correlate to a higher frequency in use at an older age?
* How do location and socio economic factors play into the age and frequency of heroin use? 
* What areas and age groups are in most need of help?

## Possible Data sets:
#### Drug Use By Age
* https://github.com/fivethirtyeight/data/blob/master/drug-use-by-age/drug-use-by-age.csv  
* Contains data on the use of 13 different drugs across 17 age groups. Ages range from 12 to 65 and up. Includes both use and frequency for each drug. Use refers to those who have used the drug in the past 12 months. Frequency refers to the median number of times a person used the drug in the past 12 months (Our World in Data)
* **Observations: 55268, Attributes: 28**

#### Prevalence of Drug use Disorders
* https://ourworldindata.org/drug-use#prevalence-of-drug-use-disorders
* In the chart, overdose rates from various substances in the United States since the late 1990s are shown. Heroin, in addition to subscribed opioid pain relievers show a steep rise. Since the late 1990s, overdose rates have more than tripled.
* **Observations: 17, Attributes: 6**


## Possible Info Visualizations

![line](https://github.com/27jasmine27/health_care/blob/master/images/bar_graph.jpg)
Use a line graph to represent frequencies of use of different age groups, and also to possibly illustrate locations of use (small towns, cities, etc.), rates of narcan usage, creation of safe injection sites, and relationships between different age groups using.


![map](https://github.com/27jasmine27/health_care/blob/master/images/map.jpg)
We would like to use a map similar to this, but of the United States, where the highest frequencies of use are darkly colored, and possibly a seperate map with coloring to show the different ages and frequencies of heroin usage in various cities. When highlighting or hovering over different colors on the map, we would like it to display socioeconomic factors such as median income.


### Team Work Commitments
* Weekly times we can get together: Saturday 10:30am, Monday 7:30pm in Ode 

#### Individual goals:
* Jasmine: better my data analysis and research skills by asking team members questions, being strategic in how we approach the problem, and not being too high level in terms of details. I will be an active and responsible team member and respond positively to any feedback and learn from my mistakes and what I can do better to support the team
* Adriane: Draw more attention to the epidemic in America and especially Seattle in order to provide more understanding of these groups of people who need help. To be a team member who provides continuous support and help where needed.
* Jessie: Try to understand the meanings behind data sets and connect them with life, gain knowledge by using data visualization. 
* Christian: To gain experience working as part of a team, To gain experience working with and analyzing data, gain new insights on the heroin epidemic in America


## Project Questions
* How do we account for the fact that as age increases, the data may be skewed because older heroin users are more likely to have died by overdose at that point in their life 
* How do we determine what else to use with these insights? Is expanding to socioeconomic status and region of usage too much for the data set? Is that too much or too many data sets to compare?

### References
* https://ourworldindata.org/drug-use#prevalence-of-drug-use-disorders
* https://github.com/fivethirtyeight/data/blob/master/drug-use-by-age/drug-use-by-age.csv


5.0 Technical description of Shiny application of Shiny application You describe how your Shiny application is built. 

Our Shiny application was built in R Studio and contains the major components used to create the variety of visualizations used to help us answer our research questions. 
To begin, we used a heat map to show the extent of heroin overdoses in different states, with color to show the amount of people, frequency, and age. This is particularly useful because it gives a visual aid as to where and what groups of people are in most need of help.
	Secondly, the next visualization we used was a bar chart. This varied from the heat map because it highlights the various ages of heroin users across the nation. Being able to change the view based on specific age groups allows the user to see the true and unobscured data, whereas the heat map shows the depth and severity of the problem. 
	Lastly, the other map that we used highlights the change in deaths from 2016 until now. This is useful because it highlights the severity and growing issue that needs attention and changes to legislation. 

(1) How did you load your data (e.g., .csv file, API, etc.)? 

We loaded our data via a csv file for each data set used. 

(2) What major libraries did you use? 
Some of the major libraries that we used to finish our shiny application include: 
Plotly
GGmap2
Dplyr

(3) How did you organize your code (directories and code files)?
We each worked on individual elements of the project (one person working on the bar graph, one person working on the interactive map, etc.) and then at the end combined all of these small separate elements into the main shiny application file that we have. The goal of this was to prevent merge conflicts and constant pushing and pulling. In addition, it was much easier to work individually, delegate tasks, and test to make sure each individual piece was working correctly. 

(4) What questions, if any, will you be answering with statistical analysis?i
Some of the questions that we will be answering through statistical analysis include:
The rate of heroin usage by age, and the frequency of use, across states
Rate of heroin related deaths by age group
Change in heroin related deaths across the country from 2016 until 2018







