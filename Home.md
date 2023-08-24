Welcome to the bangkok_hotel_data wiki!

# Table of Contents
1. \Introduction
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


![image](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/fdeaa928-bb3c-4ca7-8bab-0947e2239223)

After visualizing the data, it becomes evident that there are outliers present. To address this, we have opted to employ the Interquartile Range (IQR) method to eliminate these outliers.

![image](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/d4fca455-537a-45ee-9448-199e68cc76e4)

Within the visualization, I have incorporated a benchmark line to represent the average energy consumption and a dash line to denote the average carbon emission. This really helped me to cluster the data in 4 groups.  
*  Hotel with high efficiency, high carbon emission  
*  Hotel with high efficiency, low carbon emission  
*  Hotel with low efficiency, high carbon emission  
*  Hotel with low efficiency, low carbon emission  

Furthermore, I have segmented the data based on the hotel size and class to facilitate a more detailed analysis.

![image](https://github.com/munggorn/bangkok_hotel_data/assets/128501902/540a3a1f-42c8-4914-940a-14e9947335a1)


We employed the K-means clustering method to segment the data into three distinct groups. The results indicate a clear clustering based on hotel size, which aligns with expectations; larger hotels typically have greater energy consumption. This observation corroborates with the raw data classifications which categorize establishments into three categories: hotels, lodgings, and bed & breakfasts.
