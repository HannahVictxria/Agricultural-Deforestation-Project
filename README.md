# Agricultural-Deforestation-Project

## Overview

This project explores spatial and temporal patterns in agricultural commodity linked deforestation between 2001 and 2015. The analysis uses Global Forest Watch data to examine how commodities such as oil palm, soy, pasture, cocoa and coffee are associated with forest loss across countries and regions.

The project was developed as part of my MSc Environmental Data Science and Analytics. It demonstrates a full Python based analysis workflow, including data wrangling, exploratory analysis, spatial visualisation, statistical modelling, clustering and interpretation.

Agricultural expansion is a major driver of forest loss, with implications for biodiversity, carbon storage, climate resilience, land governance and communities who depend on forest landscapes. The purpose of this project was not only to identify where forest loss occurs, but to examine whether different commodities have different spatial signatures. This matters because environmental interventions are more useful when they are targeted to the places and drivers where they can have the greatest impact.

## Research questions

1. What spatial and temporal trends characterise commodity linked deforestation between 2001 and 2015?
2. How do patterns differ across commodities and producing countries?
3. Can spatial modelling explain forest loss more effectively than a single global regression model?
4. Which regions show locally distinctive commodity related deforestation pressures?

## Data

The analysis uses the Global Forest Watch agriculture linked deforestation dataset.

The dataset includes spatial information, commodity categories, country and regional identifiers and annual forest loss variables. The data required cleaning and restructuring before analysis because some variables contained missing values, annual loss data needed to be prepared for temporal analysis and commodity related patterns needed to be summarised across space.

## Methods

The workflow includes:

1. Data import and quality checks  
2. Missing value assessment  
3. Data cleaning and reshaping  
4. Exploratory data analysis  
5. Spatial mapping of forest loss  
6. OLS regression as a transparent baseline model  
7. Geographically Weighted Regression to assess spatial variation  
8. K means clustering to group countries by commodity loss profiles  
9. Interpretation of results and limitations  

## Why these methods were used

I used exploratory analysis first because the dataset was spatially and temporally complex. Before modelling, I needed to understand missingness, distributions, commodity categories and regional patterns.

OLS regression was used as a baseline because it is interpretable and gives a clear starting point for assessing relationships between commodity variables and forest loss. Its limitation is that it assumes relationships are consistent across space.

Geographically Weighted Regression was then used because deforestation is a spatially uneven process. The relationship between commodity expansion and forest loss is likely to differ by region due to land governance, commodity markets, infrastructure, ecology and historical land use. GWR allowed local variation to be examined more directly.

K means clustering was used to group countries by commodity linked forest loss profiles. This helped translate complex results into clearer categories, although the clusters should be interpreted as a pattern recognition tool rather than a final policy classification.

## Key findings

The global OLS model explained only a limited share of variation in forest loss, suggesting that a single global relationship was not sufficient.

Geographically Weighted Regression showed stronger local explanatory power and highlighted spatial heterogeneity in commodity linked forest loss.

Oil palm, soy and pasture showed distinct spatial patterns, with important hotspots in Southeast Asia and South America.

The clustering analysis grouped countries into different commodity loss profiles, helping show that deforestation pressures are not uniform across regions.

## Skills demonstrated

This repository demonstrates:

- Python programming in a Jupyter Notebook
- Data cleaning and restructuring
- Missing data assessment
- Exploratory data analysis
- Spatial visualisation
- Regression modelling
- Geographically Weighted Regression
- K means clustering
- Interpretation of model strengths and limitations

## Limitations

This project is exploratory and should not be interpreted as a causal assessment of commodity driven deforestation. The dataset has missing values and spatial inconsistencies, and the models cannot fully account for governance, tenure, supply chain complexity or local socioeconomic conditions.

Future work could combine this dataset with land tenure, protected area, Indigenous land, supply chain and socioeconomic indicators to better understand the human and governance context of forest loss.

## How to view the project

Open the notebook:

`Agri_Deforest.ipynb`

The notebook contains the full workflow, including code, outputs and written interpretation.
