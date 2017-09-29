# Summary
We decided to take the analysis on the correlation between vegetable health index (VHI) and agricultural production with the country South Korea. We use a simple linear regression model to train the data and finally find that the health of the crops near Seoul and Busan could have greater impact on the yearly production value. 

# Introduction
The vegetable health index could definitely contribute the impact to the annual agricultural production. However, due to the complex environment, global market, ethnic culture and different regional government policies, it is quite difficult to simply discover the correlation between them. Thus, we decided to study this type of correlation with South Korea (SK) for the following reasons:

1.	SK government carries out relatively consistent polices on different regions in this country. This could help maximally decrease the impact of regional differences. 
2.	Most of the rice produced by SK feeds itself every year. This could help maximally decrease the impact of export / import market. 
3.	SK has only one nation in the country. This could help maximally decrease the impact of culture. 

With all the consideration above, we decided to study the correlation between the yearly VHI and the rice production for SK. Although we have weekly VHI data from the start to end of every year, we decided to use the VHI data from the 19th week to the 42th week because in this duration it is the time for growing the crops. 

# Approaches
We study the correlation based on the 2 hypothesis:
1.	All the locations’ VHI could explicitly contribute to the annual rice production in the linear composition way. We need to find the ranking list of these locations by their contributions to the production.
2.	The VHI data of the whole country is latently correlated with the production data. Using the past years’ both VHI data and production data could predict the future production data by future VHI data. 

Based on the two hypothesis, we designed the linear model for the analysis:
