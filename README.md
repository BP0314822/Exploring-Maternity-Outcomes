# UK Maternity Analysis
## Exploring Deprivation and Maternity Outcomes in England
## Project Overview

This project investigates associations between socioeconomic deprivation and selected maternity characteristics and outcomes in England during 2024–25, using publicly available NHS maternity statistics.

Using Python, the analysis explores patterns across deprivation deciles, examining maternal age, methods of delivery and recorded maternity complications.

The project combines data engineering, exploratory data analysis, statistical techniques and visualisation to investigate how maternity characteristics and outcomes vary across socioeconomic groups.

### Data Source

The project uses publicly available data from NHS England's NHS Maternity Statistics 2024-25: Hospital Episode Statistics.

### Methodology

The investigation was conducted using Python in JupyterLab, following a structured data science workflow.

**1. Data Preparation and Engineering**

Publicly available NHS maternity datasets were extracted, cleaned and transformed into analysis-ready datasets. This included validating data quality, preparing numerical measures and organising data for comparisons across deprivation deciles.

**2. Exploratory Data Analysis**

Exploratory analysis was used to investigate patterns in maternal age, delivery methods and recorded maternity complications across socioeconomic deprivation groups.

**3. Statistical Analysis**

Statistical techniques were applied to examine associations between deprivation and selected maternity measures, supporting interpretation of the observed patterns.

**4. Data Visualisation**

Charts were developed using Python to communicate differences across deprivation deciles, highlight patterns and compare selected maternity characteristics and outcomes.

## Understanding Socioeconomic Deprivation

Socioeconomic deprivation is measured using the Index of Multiple Deprivation (IMD), which ranks small geographical areas in England according to several dimensions of deprivation, including income, employment, education, health, crime, housing and the living environment.

For this analysis, deprivation is represented using ten groups known as IMD deciles:

- **IMD 1:** The 10% most deprived areas in England.
- **IMD 10:** The 10% least deprived areas in England.
- **IMD 2–9:** The groups between these two extremes, ordered from more deprived to less deprived.

Comparing maternity characteristics and outcomes across these deciles allows patterns to be examined across the socioeconomic gradient, rather than simply comparing the most and least deprived groups.

Importantly, IMD is an area-level measure. It describes the relative deprivation of the area associated with a maternity record, rather than the individual socioeconomic circumstances of the person receiving maternity care.

## Key Findings

The analysis examines three aspects of maternity care across deprivation deciles:

1. Maternal age profiles
2. Methods of delivery
3. Recorded birth and delivery complications

The following visualisations illustrate the patterns identified in the NHS maternity data for England in 2024–25.

### 1. Maternal Age and Deprivation

Maternal age was examined to understand how the age profile of maternities varies across socioeconomic deprivation groups.

Figure 1 presents the proportion of maternities within four age categories across all ten IMD deciles.

![Maternal Age Profile by IMD Decile](images/maternal_age_deprivation.png)

*Figure 1: Distribution of maternal age groups across deprivation deciles in England, 2024–25. IMD 1 represents the most deprived areas and IMD 10 the least deprived.*

### 2. Delivery Methods and Deprivation

The analysis identified differences in the distribution of delivery methods across socioeconomic deprivation deciles.

Elective caesarean deliveries increased from approximately 17% in the most deprived decile (IMD 1) to 23.5% in the least deprived decile (IMD 10).

Conversely, emergency/other caesarean deliveries generally decreased across deprivation deciles, from approximately 25.5% to 22%.

Spontaneous deliveries also showed a modest overall decrease, while instrumental deliveries increased slightly.

These patterns suggest that the distribution of delivery methods differs across deprivation groups. However, factors such as maternal age, clinical circumstances and healthcare provision may contribute to the observed differences.

The aggregated data cannot establish whether socioeconomic deprivation independently influences delivery method.

![Delivery methods across deprivation deciles](images/delivery_method_deprivation.png)

*Figure 2: Distribution of delivery methods across deprivation deciles in England, 2024–25. IMD 1 represents the most deprived areas and IMD 10 the least deprived.*
