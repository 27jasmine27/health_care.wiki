# Age and Frequency of Heroin Usage in the United States
**Project code name: _Mongo_**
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