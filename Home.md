The projects listed below are part of the data analysis initiative at the Electronic Research Institute for the Tehran Traffic Control Company. Due to the confidentiality agreement, only limited aspects and results of these projects will be discussed.

# 1) Impact of Traffic Equipment on Accidents
The dataset used for this analysis includes the following features, as shown in the image below:

![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/39ee4527-89b8-42f9-bd69-6ca8bf6959fa)


Please note that some terms used in this table should be translated into English, such as:
Hooshmand: Adaptive traffic controller, Barnameh Pazir: Pretimed traffic controller, Cheshmakzan: Flasher, etc.


## Correlation Analysis
To determine the linear correlation between the dataset features, we need to calculate the correlation coefficients for each pair of features. The correlation coefficient, typically represented by Pearson's 'r', measures the strength and direction of a linear relationship between two variables.

![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/57d3dbd2-06e3-4910-9925-48d5fdb37ea3)

This results in a selected number of features for the rest of the analysis.

As part of the design in Knime, the structure of the data analyzer is depicted in the images below:
![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/ff3e4864-da62-4ae0-b366-7b788f19bde0)

The primary accuracy of the model is 81.8%.

![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/48253f53-1c1c-4e40-9aa2-77aff0900c63)


Another model is developed as shown in this image:

![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/eb244a59-78c7-4322-958b-38e3280cfc68)



## Results:
While the details may not be presented, the analysis shows that the traffic accident rates are influenced by the ratio of adaptive to fixed-time traffic signal controllers, the number of red light violations, and the coverage of the area by the adaptive system. 



# 2) Traffic Accident Estimation Based on Temporal and Dynamic Factors

This research topic aims to develop a predictive model for estimating the number of traffic accidents in a given region. The model considers two main types of factors:

- Constant Factors: These are attributes of the region that remain relatively stable over time, such as the presence of traffic control equipment, road infrastructure, and safety measures.

- Dynamic Factors: These are variables that can change over short periods, such as weather conditions (e.g., rain, fog, snow) and momentary traffic volume (e.g., congestion, fluctuations in vehicle flow).

By analyzing both constant and dynamic factors, the goal is to create a comprehensive model that captures the multifaceted nature of traffic accident occurrence. 

We integrated the features mentioned in the first table with data obtained from the Traffic Accident Commission. This additional data includes information such as location, time of day, light conditions, road type, type of vehicle, type of driver's license, and more. The purpose of this project is to understand how constant and temporal parameters affect the number of accidents.

The models used for the analysis include Naive-Bayes, ANN, and decision tree. Below is an example of one of the models used for the analysis.

![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/6618dfac-9040-4273-baf0-01cff860a2fc)

In the regions mentioned, the number of accidents can be categorized into one of the following three states:
- Blue: The actual number of accidents matches the software's estimate.
- Red: The actual number of accidents is higher than the software's estimate.
- Green: The actual number of accidents is lower than the software's estimate.

These categorizations help in evaluating the accuracy of the software's predictions and understanding the effectiveness of traffic management strategies in different regions. If the actual accident rates are consistently higher or lower than the estimates, it may indicate areas where further investigation and intervention are needed.
![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/7c3c5813-5d7d-4e3f-9e4c-f5f530400a90)
![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/86e5f690-4f99-4c02-85d9-9a3aad0106dd)

# 3) Predicting Future Accidents: Integrating Constant and Dynamic Factors
In another project, we integrated the features mentioned in the first table with data obtained from the Traffic Accident Commission. This additional data includes information such as location, time of day, light conditions, road type, type of vehicle, type of driver's license, and more.

The purpose of this project is to understand how spatial and temporal parameters affect the number of accidents.

The models used for the analysis include Naive-Bayes, ANN, and decision tree. Below is an example of one of the models used for the analysis. 

![_Accidents_RealFull](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/f49bab11-b2bf-46a1-bb91-f465a5e5c25d)

![image](https://github.com/parineh/ERI_DataAanalysis/assets/88362316/b0f25ae4-1644-4174-8170-2cb9d9327537)


