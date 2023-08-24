Welcome to the bangkok_hotel_data wiki!

# Table of Contents
1. \Introduction
2. Repo Structure
3. Bangkok Hotel Data Analysis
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

