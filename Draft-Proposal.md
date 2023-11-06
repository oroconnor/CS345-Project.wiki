Finished version at [this link.](https://docs.google.com/document/u/0/d/1v7UEfHn7u2HE2F6taCwvX-WIOtj8dVPOuuEg5OlcRR8/edit?usp=sharing&pli=1)

Draft versions below...

## Team Members:
* Owen O’Connor
* David Dilsuk

## Project Proposal:
Investigating the changines and possible causes in the Hudson River, based on the data accumulated over the past three years

_Predicting River Water Quality using Meteorological Data and Classification Algorithms._

## Responsibilities:
* Analyzing and Understanding how the data is split
* Combining and splitting the data by year
* Choosing the optimal classifier between SVC and kNN for classification
* Analyzing the final results
* Final Report


## Project Description:
Taking into consideration how the world is continuously changing in all aspects, our team decided that we would like to track first-hand how rapidly things are changing. Tackling multiple aspects of the changing world would be too ambitious given the amount of time available, so we decided to focus on an incredibly important component; our water sources.
For this project, our research will be centered around a prominent water source near one of our team members: The Hudson river. There are several datasets available for the Hudson River over the past few years, so we decided to look at the data over the past three years. The datasets can be found at https://hrnerr.org/research-monitoring/monitoring/ and the chosen ones are from 2019 to 2022. From the available data, we are given three types: The water data, the weather data, and the nutrient data. Each set has its own parameters, and will need to be organized by the team.

_For this project, our research will center around a prominent water source near one of our team members: The Hudson river. There are several datasets available for the Hudson River, but we decided to look at the data over the past twenty years at a particular monitoring station: Tivoli Bay South. The datasets can be found at https://hrnerr.org/research-monitoring/monitoring/ and our selected data sets are stored at our [Github Repo](https://github.com/oroconnor/CS345-Project). From the available data, we are given three types: The water data, the weather data, and the nutrient data. Each set has its own parameters, and will need to be organized and combined by the team._

_We are focused on trying to predict certain variables of interest using classification algorithms. Our first look will be at chlorophyll fluoresence, though there may not be enough historical data on that variable. Alternative target variables include turbidity or dissolved oxygen. The target variables are reported using continuous data, but will be converted to labels appropriate for classification. For example, is "chlorophyll fluoresence" over a certain threshold?_

_We will explore both kNN and SVM model options, and consider alternatives for hyperparameters, data transformation, and feature selection/compression to improve our prediction model's accuracy and precision._


## Timeline:
Our understanding is the final project will be due on Thursday or Friday of the last week of class, or December 7th or 8th. 
Assuming that we don't get major pushback on our project concept, that gives us 4 solid weeks to work on this project, plus a little buffer time in the last week of classes.

Week 1:
* Combining and cleaning dataset
* Exploratory Data Analysis and Visualization

Week 2:
* Trying out kNN and SVM models to predict classification of our target variables
* Trying out different hyperparameters or data data transformation 

Week 3:
* After settling on model and approach, prepare python notebook with the code for our final analysis
* Add any visualizations that we want to to illustrate the analysis

Week 4:
* Flesh out python notebook with text blocks to create final report
* Edit final report

We will have three primary notebooks that we will develop. The last one is what will turn in as our submission. 
1. Exploratory Data Analysis and Visualization
2. Exploring Prediction Options
3. Final Analysis and Report