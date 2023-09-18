Welcome to the bangkok_hotel_data wiki!

# Table of Contents
1. Introduction
2. Repo Structure
3. Bangkok Hotel Data Analysis Procedure
4. Deployment

# 1. Introduction

bangkok_hotel_data This repository presents a comprehensive analysis of hotels in Bangkok, with a primary emphasis on examining the correlation between a hotel's usable area and its energy consumption. While direct data on a hotel's usable area and energy consumption isn't available, we have derived these values based on certain assumptions. Specifically, we posit that the hotel's usable area is influenced by both its occupancy rate and the total number of amenities offered. The usable area is computed by multiplying the area of each room with its occupancy. After formulating the analytical model, we further enhance our analysis by categorizing hotels based on their size and class. To aid in visualization and facilitate interactive exploration, we have also developed a Dash application showcasing the Bangkok hotel data.

# 2. Repo Structure

├── py_module `#python module for running the Dash app`  
│ ├── ExtractInput.py `#extract the relevant column`  
│ ├── CalAssumption.py `#calculate energy consumption and usable area`  
│ ├── Visualization.py `#plot between energy consumption and usable area`  
│ ├── Criterion.py `#calculate the criterion for data clustering on the dash app`  
│ └── App.py `#create dash app`  
├── README.md  
├── bangkok_hotel_data.csv `#input data`  
├── bangkok_hotel_data_analyze.ipynb `#jupyter notebook`  
├── refined_data.csv `#preprocessed dataset derived from relevant_data.csv`  
├── relevant_data.csv `#dataset containing relevant columns extracted for the analysis`  
└── requirements.txt `#package install requirements`  

# 3. Bangkok Hotel Data Analysis Procedure

1. **Data Inspection and Selection:** Begin by examining the input file bangkok_hotel_data.csv. Extract only the pertinent columns necessary for the computation of energy consumption and hotel usage. The relevant columns include the hotel's name, longitude, latitude, total number of amenities, and hotel class.
2. **Assumptions and Calculations:** The provided input data does not explicitly offer columns for energy consumption and usable area. Based on our analytical framework:

* Energy consumption is derived by multiplying the occupancy rate with the total number of amenities.
* The usable area is determined by multiplying the occupancy rate with the room area specific to each class.

3. **Data Visualization:** After finalizing the computations for energy consumption and usable area, we showcase these outcomes using a graph. This graph delineates the relationship between energy consumption and usable area based on the raw data. The graph's inverse slope highlights the efficiency in terms of usable area per unit of energy consumption.


![newplot (10)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/e93e6758-c326-42c6-82ab-e310bdd1caaa)



After visualizing the data, it becomes evident that there are outliers present. To address this, we have opted to employ the Interquartile Range (IQR) method to eliminate these outliers.


![newplot (11)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/a22faefd-b3e7-46ca-a0e8-6b72bf031a83)


Within the visualization, I have incorporated a benchmark line to represent the average energy consumption and a dash line to denote the average carbon emission. This really helped me to cluster the data in 4 groups.  
*  Hotel with high efficiency, high carbon emission  
*  Hotel with high efficiency, low carbon emission  
*  Hotel with low efficiency, high carbon emission  
*  Hotel with low efficiency, low carbon emission  

Furthermore, I have segmented the data based on the hotel size and class to facilitate a more detailed analysis.


![newplot (1)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/aa62620d-b7cd-47a7-98b0-869ea940b718)



We employed the K-means clustering method to segment the data into three distinct groups. The results indicate a clear clustering based on hotel size, which aligns with expectations; larger hotels typically have greater energy consumption. This observation corroborates with the raw data classifications which categorize establishments into three categories: hotels, lodgings, and bed & breakfasts.



![newplot](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/5639f5b4-9fd3-4cf0-9ffc-10bcf6f09b15)

For a more deep-dive analysis, I segmented the hotel data based on its classification. The visualization clearly indicates a predominance of 3-star hotels. Given the disparities across hotel classes, it's not equitable to apply a uniform efficiency and carbon emission baseline to all. Consequently, I've chosen to display energy consumption and usage separately for each hotel class.

![newplot (4)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/ecfab666-34bd-4199-8fb1-be1e5ccc56cc)
![newplot (5)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/bdcf2428-a36e-4a46-8cd6-bf9108debc0f)
![newplot (6)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/d032af72-e5fb-4e6b-bfbf-5c1f9c9eb86f)
![newplot (7)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/937cf078-c8ee-4d0e-bf72-ae6ae63f0f82)
![newplot (8)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/21b4b096-a91f-4b7b-aab2-97cb60a2a26e)
![newplot (9)](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/5d0af52e-fba5-41e5-bf06-65f0f6206971)

This visualization provides valuable insights into the performance of each hotel, allowing for a detailed assessment of energy consumption, usable area, efficiency, and carbon emissions across different hotel classes.

# 4. Deployment

I decided to deploy my Dash app on [Render Dashboard Web Service](https://dashboard.render.com/select-repo?type=web) because it's free and beginner-friendly. Here is the procedure to deploy the dash app on Render  

1. Ensure that the necessary packages are listed in the requirements.txt file, which can be found in the same directory as the Dash app on your Git Repository

2. Modified App.py by adding the server = app.server after initialize the Dash app  
![image](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/8a1c5b3a-2173-488c-8f60-2e63ce26b816)


3. Go to [Render Dashboard Web Service](https://dashboard.render.com/select-repo?type=web), Paste your Public Git Repository, and Continue   
![image](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/441152af-789e-451b-a50d-914e1abe0887)

4. Begin the app deployment using the following configurations  
![image](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/e81e353b-59c0-456a-ad59-95abd6c940d7)

## [Here is the result!](https://bangkok-hotel-data-app-2.onrender.com/) 






