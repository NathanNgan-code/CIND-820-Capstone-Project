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
The next step is to evaluate how effective the baseline model is and if any modifications can be made. 
