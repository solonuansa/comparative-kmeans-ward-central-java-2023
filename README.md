# Comparative Analysis of K-Means and Hierarchical Clustering (Ward) for Central Java Data 2023

This repository contains a clustering analysis of regencies/cities in Central Java based on socio-economic indicators using K-Means and Hierarchical Clustering (Ward) methods.

## Description

This project performs a comparative analysis between two clustering methods:
- **K-Means Clustering**
- **Hierarchical Clustering with Ward's method**

The analysis is conducted to group regencies/cities in Central Java based on poverty characteristics and socio-economic indicators.

## Variables Used

The analysis uses the following variables:
- **P1**: Poverty Severity Index (%)
- **P2**: Poverty Depth Index (%)
- **TPT**: Open Unemployment Rate (%)
- **Pengeluaran**: Expenditure per Capita
- **RLS**: Average Years of Schooling (Years)

## Methodology

1. **Descriptive Analysis**: Display basic statistics for each variable
2. **Data Standardization**: Normalize data before clustering
3. **Optimal Cluster Determination**:
   - Elbow Method
   - Silhouette Method
4. **Clustering**:
   - K-Means (k=3)
   - Hierarchical Clustering with Ward's method (k=3)
5. **Evaluation and Comparison**:
   - Silhouette Coefficient
   - Within-Cluster Sum of Squares (WCSS)

## Repository Files

- `project.Rmd`: R Markdown file containing the complete analysis code
- `data.xlsx`: Dataset of regencies/cities in Central Java (not included in repository)
- `kabupaten_kota_per_cluster.csv`: Results of regency/city grouping per cluster

## Requirements

Required R packages:
- tidyverse
- readxl
- cluster
- factoextra
- FactoMineR
- NbClust
- GGally
- caret
- ggpubr
- broom
- corrplot
- gridExtra
- ggfortify
- DT
- psych
- knitr
- car

## How to Use

1. Clone this repository
2. Ensure all required R packages are installed
3. Prepare the `data.xlsx` file with the appropriate format
4. Run the `project.Rmd` file in RStudio

## Results

The analysis produces:
- Dendrogram visualization for Hierarchical Clustering
- Cluster plots for K-Means
- Characteristics of each cluster
- Performance comparison between both methods
- List of regencies/cities per cluster

## Author

Author Name

## License

This project was created for the purpose of regional data analysis of Central Java in 2023.
