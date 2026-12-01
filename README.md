# CIND-820-Capstone-Project
Toronto Police Motor vehicle collision analysis

Link to Motor Vehicle Collision dataset: https://data.tps.ca/datasets/TorontoPS::traffic-collisions-open-data-asr-t-tbl-001/about

The capstone project revolves around answer three research questions related to the Killed and Seriously Injured dataset and the Motor vehicle collision dataset both obtained from the Toronto Police Service open data portal.

My three research questions are:

Where are the motor vehicle collision crime hotspots for pedestrian fatalities in Toronto for the morning, afternoon and night-time periods? 
Do more motor vehicle collisions occur the day of the daylight-saving time shift compared to the average number of collisions on the corresponding day from the previous and following four weeks?
What combination of factors leads to pedestrian fatalities due to motor vehicle accidents? 

The first two questions are done utilizing the traffic collisions dataset and their code is under the traffic collisions and DST_Final IPYNB files respectively.
The last question uses the Killed and seriously injured dataset under the KSI_Final IPYNB file. 

The code first runs an initial analysis of the dataset and tackles any missing values that need to be replaced or any data constraints faced with the dataset.
After that the dataset is filtered so the relevant variables are selected to be analyzed to answer the research questions.

The traffic collisions file results in a geospatial heatmap marking showing where the pedestrian fatalities in Toronto have occurred.
The DST_Final file performs a hypothesis test to see if the collision numbers recorded on DST shift dates are significant different to the average collision numbers. The result is determined based on the p-value.

Finally the KSI file experimented between different feature selection methods and association rule tools to determine which combination would yield the most accurate and informative results.
The final model chosen was the feature selection being performed by using a variance threshold and the association rule method chosen was the apriori algorithm. 
