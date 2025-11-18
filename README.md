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

## Results

The analysis produces:
- Dendrogram visualization for Hierarchical Clustering
- Cluster plots for K-Means
- Characteristics of each cluster
- Performance comparison between both methods
- List of regencies/cities per cluster

## Team Members

- Khrisna Putri Maharani
- Muhammad Aditya Wicaksono Setiawan
- Salsabila Arij Aula
- Solo Bening Nuansa Nanditya
- Tafana Zuhaida

## License

This project was created for the purpose of regional data analysis of Central Java in 2023.
