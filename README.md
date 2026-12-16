# UK Maternity Analysis
## Exploring Deprivation and Maternity Outcomes in England
## Project Overview

This project investigates associations between socioeconomic deprivation and selected maternity characteristics and outcomes in England during 2024–25, using publicly available NHS maternity statistics.

Using Python, the analysis explores patterns across deprivation deciles, examining maternal age, methods of delivery and recorded maternity complications.

The project combines data engineering, exploratory data analysis, statistical techniques and visualisation to investigate how maternity characteristics and outcomes vary across socioeconomic groups.

### Data Source

The project uses publicly available data from NHS England's NHS Maternity Statistics 2024-25: Hospital Episode Statistics.

## Understanding Socioeconomic Deprivation

Socioeconomic deprivation is measured using the Index of Multiple Deprivation (IMD), which ranks small geographical areas in England according to several dimensions of deprivation, including income, employment, education, health, crime, housing and the living environment.

For this analysis, deprivation is represented using ten groups known as IMD deciles:

- **IMD 1:** The 10% most deprived areas in England.
- **IMD 10:** The 10% least deprived areas in England.
- **IMD 2–9:** The groups between these two extremes, ordered from more deprived to less deprived.

Comparing maternity characteristics and outcomes across these deciles allows patterns to be examined across the socioeconomic gradient, rather than simply comparing the most and least deprived groups.

Importantly, IMD is an area-level measure. It describes the relative deprivation of the area associated with a maternity record, rather than the individual socioeconomic circumstances of the person receiving maternity care.

## Methodology

The investigation was conducted using Python in JupyterLab, following a structured data science workflow.

**1. Data Preparation and Engineering**

The original NHS maternity data was provided in Excel workbooks containing multiple worksheets, complex table structures and overlapping categories.

Python and pandas were used to extract, clean and transform the relevant data into structured datasets suitable for analysis.

Key preparation activities included:

- **Data extraction:** Identifying relevant worksheets and extracting the required records and variables.
- **Data type conversion:** Converting numerical values stored as text into appropriate numeric formats, including removing thousands separators.
- **Data quality validation:** Checking for missing values, duplicate records and inconsistencies between related measures.
- **Reconciliation:** Validating that component delivery categories, including elective and emergency caesareans, reconciled with their reported totals.
- **Data integration:** Combining five independently prepared NHS tables using a common deprivation-decile key, with one-to-one join validation to prevent duplicate records.
- **Feature engineering:** Converting raw counts into proportions and rates to support meaningful comparisons across deprivation groups with different population sizes.

The resulting analysis-ready datasets were validated before being used for exploratory and statistical analysis.

**2. Exploratory Data Analysis**

Exploratory data analysis (EDA) was undertaken to understand the structure, distribution and relationships within the prepared NHS maternity datasets.

The analysis focused on:

- **Maternal characteristics:** Comparing maternal age distributions across socioeconomic deprivation deciles.
- **Delivery methods:** Examining differences in spontaneous, instrumental, elective caesarean and emergency/other caesarean deliveries.
- **Recorded maternity outcomes:** Exploring birth and delivery complications, alongside recorded miscarriage and ectopic pregnancy measures.
- **Deprivation gradients:** Identifying patterns, differences and potential outliers across all ten IMD deciles.
- **Relationships between variables:** Investigating whether changes in maternal characteristics, particularly age, coincided with differences in recorded outcomes.

Proportions and rates were used to support comparisons between deprivation groups with different activity volumes.

The exploratory analysis informed the subsequent correlation and regression analyses, helping identify relationships that warranted further investigation.

**3. Statistical Analysis**

Statistical analysis was undertaken to investigate relationships between socioeconomic deprivation, maternal characteristics and maternity outcomes.

The analysis included:

- **Spearman's rank correlation:** Used to examine the strength and direction of relationships between IMD decile and selected maternity measures.
- **Linear regression:** Used to explore linear associations between deprivation decile and recorded complication rates, including assessment of model fit using R² and examination of residuals.
- **Comparative modelling:** Separate regression models were developed using deprivation decile and the proportion of maternities aged 30–39 to explore how each variable related to recorded complications.
- **Correlation analysis:** Relationships between multiple maternity measures were examined to identify patterns of association and potential confounding.

These techniques provided additional insight into the observed patterns while highlighting the limitations of analysing aggregated data.

The models were exploratory and were not intended to predict individual maternity outcomes or establish causal relationships.

**4. Data Visualisation**

Data visualisations were developed using Python, primarily Matplotlib and Seaborn, to explore and communicate patterns within the NHS maternity datasets.

Different visualisation techniques were selected according to the analytical purpose:

- **Line charts:** Used to examine changes in maternal age distributions, delivery methods and recorded complication rates across deprivation deciles.
- **Scatter plots:** Used to investigate relationships between socioeconomic deprivation, maternal characteristics and recorded maternity outcomes.
- **Regression plots:** Used to visualise linear relationships between deprivation decile and recorded complication burden, supporting interpretation of the statistical models.
- **Correlation heatmaps:** Used to examine relationships between multiple variables and identify strongly associated measures.

Visualisations were used throughout the investigation to identify patterns, investigate relationships and communicate analytical findings.

The visualisations support interpretation of the aggregated data but do not independently establish causal relationships.

## Key Findings

The analysis examines four aspects of maternity characteristics and recorded outcomes across socioeconomic deprivation deciles:

1. **Maternal age profiles:** How the distribution of maternal age varies across deprivation groups.
2. **Methods of delivery:** Differences in spontaneous, instrumental, elective caesarean and emergency/other caesarean deliveries.
3. **Recorded birth and delivery complications:** Patterns in recorded complications relative to birth and delivery activity.
4. **Miscarriage and ectopic pregnancy:** Patterns in recorded hospital episodes relative to delivery activity.

The following findings highlight differences across the deprivation gradient, supported by visualisations and statistical analysis of the data.

### 1. Maternal Age and Deprivation

Maternal age was examined to understand how the age profile of maternities varies across socioeconomic deprivation groups.

Figure 1 presents the proportion of maternities within four age categories across all ten IMD deciles.

**Key Findings**

The analysis identified substantial differences in maternal age distributions across deprivation groups.

- **Ages 20–29:** The proportion decreased from 48.75% in the most deprived decile (IMD 1) to 23.27% in the least deprived decile (IMD 10).
- **Ages 30–39:** The proportion increased from 43.08% in IMD 1 to 70.03% in IMD 10, showing a consistent upward pattern across deprivation deciles.
- **Under 20:** The proportion decreased from 4.46% in IMD 1 to 0.82% in IMD 10.
- **Ages 40+:** A smaller increase was observed, from 3.71% in IMD 1 to 5.88% in IMD 10.

The most pronounced difference was between the 20–29 and 30–39 age groups, which displayed contrasting patterns across deprivation deciles.

**Interpretation**

The findings indicate that younger maternities were proportionally more common in the most deprived areas, while maternities aged 30–39 were more prevalent in the least deprived areas.

Maternal age is an important consideration when interpreting the wider analysis because differences in age composition may be associated with variation in delivery methods and recorded complications.

However, the aggregated data cannot establish whether deprivation independently influences maternal age or subsequent maternity outcomes.

![Maternal age distribution across deprivation deciles](images/maternal_age_deprivation.png)

*Figure 1: Distribution of maternal age groups across deprivation deciles in England, 2024–25. IMD 1 represents the most deprived areas and IMD 10 the least deprived.*


### 2. Delivery Methods and Deprivation

Delivery methods were examined to investigate how the distribution of spontaneous, instrumental and caesarean deliveries varies across socioeconomic deprivation groups.

Figure 2 compares the proportions of four delivery categories across all ten IMD deciles.

**Key Findings**

The analysis identified differences in the distribution of delivery methods across deprivation groups.

- **Elective caesarean:** Increased from approximately 17% in IMD 1 to 23.5% in IMD 10.
- **Emergency/other caesarean:** Generally decreased from approximately 25.5% in IMD 1 to 22% in IMD 10.
- **Spontaneous delivery:** Showed a modest overall decrease across deprivation deciles.
- **Instrumental delivery:** Increased slightly towards the least deprived groups.

The most notable finding was the contrasting pattern between elective and emergency/other caesarean deliveries.

**Interpretation**

The results indicate that the distribution of delivery methods differs across deprivation groups, particularly for caesarean deliveries.

However, maternal age, clinical circumstances, healthcare provision and other factors may contribute to these differences.

The aggregated analysis cannot establish whether socioeconomic deprivation independently influences delivery method.

![Delivery methods across deprivation deciles](images/delivery_method_deprivation.png)

*Figure 2: Distribution of delivery methods across deprivation deciles in England, 2024–25. IMD 1 represents the most deprived areas and IMD 10 the least deprived.*


### 3. Recorded Maternity Complications and Deprivation

Recorded birth and delivery complications was examined to investigate whether patterns differed across socioeconomic deprivation groups.

Complications was measured using recorded complication codes per 1,000 births or deliveries, allowing comparisons between groups with different activity volumes.

Figure 3 presents both measures across the ten IMD deciles.

**Key Findings**

Both recorded complication measures showed a decreasing pattern from the most deprived to the least deprived groups.

- **Birth complications:** Recorded complication codes decreased from approximately 1,036 per 1,000 births in IMD 1 to 933 per 1,000 births in IMD 10. Spearman's rank correlation indicated a strong negative monotonic association (ρ = -0.976).

- **Delivery complications:** Recorded complication codes decreased from approximately 3,292 per 1,000 deliveries in IMD 1 to 3,075 per 1,000 deliveries in IMD 10. Spearman's rank correlation similarly indicated a strong negative monotonic association (ρ = -0.988).

These results demonstrate consistent deprivation gradients in recorded complication burden across the ten aggregated groups.

**Interpretation**

The findings indicate that recorded birth and delivery complication burden was generally higher in the more deprived groups.

However, the measures represent recorded complication codes rather than the number of individual patients experiencing complications. Multiple codes may be associated with a single birth or delivery.

Differences in maternal characteristics, clinical complexity and coding practices may also contribute to the observed patterns.

The analysis therefore cannot establish whether socioeconomic deprivation independently contributes to maternity complications or determine individual-level complication risk.

**Measurement Considerations**

NHS England notes that multiple complications may be recorded against a single birth or delivery episode, while other episodes may have no recorded complications.

Consequently, the summed complication counts per 1,000 episodes can exceed 1,000 and should not be interpreted as the proportion of births or deliveries experiencing complications.

Additionally, delivery complication records may include conditions originating earlier in pregnancy if they remain relevant to care during the delivery episode.

These measures therefore describe recorded complication burden relative to birth or delivery activity, rather than individual-level complication risk.

![Recorded maternity complication burden across deprivation deciles](images/recorded_complication_burden.png)

*Figure 3: Recorded birth and delivery complication codes per 1,000 births or deliveries across deprivation deciles in England, 2024–25. Spearman's rank correlation coefficients indicate strong negative associations across the ten aggregated deprivation groups.*


### 4. Miscarriage and Ectopic Pregnancy

Recorded miscarriage and ectopic pregnancy hospital episodes were examined to investigate whether these pregnancy-related measures demonstrated similar patterns across socioeconomic deprivation groups.

Figure 4 compares recorded episodes relative to delivery activity across all ten IMD deciles.

**Key Findings**

The two measures showed different patterns across the deprivation gradient.

- **Recorded miscarriages:** The ratio decreased from approximately 86 recorded episodes per 1,000 deliveries in IMD 1 to 58 per 1,000 deliveries in IMD 10. The largest reductions occurred among the more deprived groups, with the ratio becoming relatively stable towards the least deprived deciles.

- **Recorded ectopic pregnancies:** The ratio fluctuated between approximately 21 and 27 recorded episodes per 1,000 deliveries across the ten deciles, without the same pronounced gradient observed for miscarriage.

The contrast demonstrates that different recorded pregnancy-related measures do not necessarily follow the same deprivation pattern.

**Interpretation**

The miscarriage-to-delivery ratio showed a clear downward pattern across deprivation deciles, while the ectopic-pregnancy-to-delivery ratio varied less consistently.

However, these findings reflect recorded hospital activity rather than the underlying incidence of miscarriage or ectopic pregnancy.

Miscarriages occurring before clinical recognition, managed outside hospital or not generating a qualifying hospital episode may be absent from the dataset.

Differences in healthcare access, clinical management and recording practices could therefore influence the observed patterns.

The extent of under-recording, and whether it differs between deprivation groups, cannot be established from these data.

**Important Note on Measurement**

The measures represent recorded hospital episodes resulting in a stay per 1,000 delivery episodes.

NHS England notes that miscarriages and ectopic pregnancies are not included in the total delivery episodes used as the denominator.

Consequently, these measures represent ratios rather than conventional incidence rates.

They should not be interpreted as the proportion of pregnancies ending in miscarriage or ectopic pregnancy, or as estimates of individual pregnancy risk.

![Recorded miscarriage and ectopic pregnancy episodes across deprivation deciles](images/miscarriage_ectopic_deprivation.png)

*Figure 4: Recorded miscarriage and ectopic pregnancy hospital episodes per 1,000 deliveries across deprivation deciles in England, 2024–25. These measures represent ratios rather than conventional incidence rates.*

## Statistical Analysis

### Spearman Correlation Analysis

Spearman's rank correlation was used to examine the strength and direction of associations between socioeconomic deprivation, maternal characteristics, delivery methods and recorded maternity complications.

The original analysis examined 21 variables. A simplified correlation heatmap was subsequently developed using six variables selected to represent the key dimensions of the investigation and improve the clarity of the visualisation.

![Spearman correlation heatmap](images/correlation_heatmap.png)
*Figure 5: Spearman correlation heatmap showing associations between deprivation decile, maternal age, delivery methods and recorded complication burden.*

### Interpretation

The analysis identified several strong associations across deprivation deciles:

- **Maternal age 30–39:** A perfect positive rank correlation with IMD decile (ρ = +1.00).
- **Elective caesarean deliveries:** A perfect positive rank correlation with IMD decile (ρ = +1.00).
- **Emergency/other caesarean deliveries:** A strong negative correlation with IMD decile (ρ = -0.92).
- **Recorded birth complications:** A strong negative correlation with IMD decile (ρ = -0.98).
- **Recorded delivery complications:** A strong negative correlation with IMD decile (ρ = -0.99).

The perfect rank correlations indicate that maternal age 30–39, elective caesarean deliveries and IMD decile follow the same ordering across the ten deprivation groups. They do not indicate identical values or causal relationships.

Importantly, maternal age and delivery methods are also strongly associated with recorded complication burden.

This makes it difficult to distinguish the individual contributions of deprivation and maternal characteristics using the aggregated data alone.

The correlations describe relationships across ten deprivation groups and should not be interpreted as evidence of individual-level associations or causation.

*Figure 4: Recorded miscarriage and ectopic pregnancy hospital episodes per 1,000 deliveries across deprivation deciles in England, 2024–25. These measures represent ratios rather than conventional incidence rates.*

### Linear Regression and Model Evaluation

Linear regression was used to investigate the relationship between socioeconomic deprivation, maternal age and recorded maternity complication burden.

Four separate models were developed, comparing recorded birth and delivery complications against two explanatory variables:

- IMD decile
- The proportion of maternities aged 30–39

The models were evaluated using regression coefficients, R², p-values and residual analysis.

#### Regression Results

| Outcome | Predictor | Slope | R² | p-value | Standard Error |
|---|---|---:|---:|---:|---:|
| Birth complications | IMD decile | -9.85 | 0.825 | 0.0003 | 1.60 |
| Birth complications | Maternal age 30–39 | -360.34 | 0.868 | 0.0001 | 49.58 |
| Delivery complications | IMD decile | -24.87 | 0.942 | <0.0001 | 2.18 |
| Delivery complications | Maternal age 30–39 | -876.57 | 0.920 | <0.0001 | 91.22 |

*The maternal-age slopes represent a change across the full 0–1 proportion scale. A 10-percentage-point increase corresponds to approximately 36 fewer recorded birth-complication codes or 88 fewer delivery-complication codes per 1,000.*

#### Interpretation

All four models identified negative linear associations between their respective predictors and recorded complication burden across the ten deprivation deciles.

For recorded birth complications, the maternal-age model produced a slightly higher R² (0.868) than the IMD model (0.825).

For recorded delivery complications, the IMD model produced a slightly higher R² (0.942) than the maternal-age model (0.920).

These results indicate that both variables describe substantial variation in recorded complication burden across the aggregated deprivation groups.

However, differences in model fit do not establish that either variable independently explains the observed outcomes.

#### Model Evaluation

Residual plots were examined to assess how well the linear models represented the observed relationships.

The birth-complication models displayed some curvature in their residuals, suggesting that a straight-line relationship may not fully capture the observed pattern.

The delivery-complication models also showed residual variation, particularly towards the extremes of the fitted values.

Although the models produced relatively high R² values, these diagnostic findings suggest that the linear relationships should be interpreted cautiously.

#### Limitations of the Regression Analysis

The models were fitted using ten aggregated deprivation groups rather than individual maternity records.

Furthermore, IMD decile and the proportion of maternities aged 30–39 were themselves strongly associated.

The separate regression models therefore cannot establish the independent contributions of deprivation and maternal age.

The results should be interpreted as exploratory associations rather than evidence of causation or individual-level risk.

#### Regression Visualisations

The following figures illustrate the observed complication burden across deprivation deciles alongside the fitted linear regression models.

![Birth complication regression](images/birth_complications_regression.png)

*Figure 6: Linear regression showing recorded birth-complication codes per 1,000 births across IMD deciles.*

![Delivery complication regression](images/delivery_complications_regression.png)

## Discussion and Limitations

The analysis identified several consistent associations between socioeconomic deprivation, maternal characteristics and recorded maternity outcomes in England during 2024–25.

Maternal age distributions and delivery methods varied across deprivation deciles, while recorded birth and delivery complication burden generally decreased from the most deprived to the least deprived groups.

Spearman correlation and exploratory linear regression supported these observed patterns. However, several methodological limitations must be considered when interpreting the findings.

### Aggregated Data

The analysis uses ten aggregated IMD deprivation groups rather than individual maternity records.

Consequently, relationships observed between deprivation groups cannot be assumed to apply to individual patients. The findings are descriptive and exploratory rather than evidence of individual-level risk.

### Potential Confounding Factors

Maternal age, delivery methods and deprivation were strongly associated across the ten groups.

In particular, the proportion of maternities aged 30–39 and IMD decile followed the same rank ordering.

This makes it difficult to distinguish their independent relationships with recorded complications.

Other potentially relevant factors, including clinical complexity, pre-existing health conditions and healthcare provision, were not controlled for in the analysis.

### Interpretation of Recorded Complications

The complication measures represent recorded complication codes relative to birth or delivery activity.

Multiple complication codes may be recorded for a single episode, meaning these measures should not be interpreted as the proportion of patients experiencing complications.

Differences in clinical coding and recording practices may also influence the observed patterns.

Additionally, NHS England notes that conditions originating earlier in pregnancy may be recorded during a delivery episode if they remain relevant to the patient's care. Consequently, the delivery complication measure should not be interpreted as representing only complications arising during childbirth.

### Statistical Limitations

The correlation and regression analyses were based on ten aggregated observations.

Although several relationships were statistically strong, the small number of groups limits the conclusions that can be drawn.

Residual analysis also suggested that some relationships may not be adequately represented by simple linear models.

The regression results should therefore be interpreted as exploratory descriptions of the observed patterns, rather than predictive models or evidence of causation.

### Miscarriage and Ectopic Pregnancy Measures

The recorded miscarriage and ectopic pregnancy measures use total deliveries as their denominator.

Because these pregnancy-related episodes are excluded from the delivery denominator, the resulting figures represent ratios rather than conventional incidence rates.

They should not be interpreted as estimates of individual pregnancy risk.

*Figure 7: Linear regression showing recorded delivery-complication codes per 1,000 deliveries across IMD deciles.*

### Potential Under-Recording of Pregnancy Loss

The Hospital Episode Statistics data used in this analysis may not capture all miscarriages occurring in England.

Pregnancy losses that occur before clinical recognition, are managed outside hospital, or do not generate a qualifying hospital episode may be absent from the dataset.

Consequently, the recorded miscarriage figures may underestimate the total number of miscarriages occurring within the population.

Differences in healthcare access, clinical management and hospital recording practices could also influence how frequently miscarriages are represented across deprivation groups.

The observed deprivation gradient therefore reflects recorded hospital activity relative to deliveries, rather than the underlying incidence of miscarriage.

The extent of under-recording, and whether it varies systematically by deprivation, cannot be established from these aggregated data.

## Conclusion

This investigation explored associations between socioeconomic deprivation, maternal characteristics and recorded maternity outcomes in England during 2024–25.

The analysis identified several patterns across deprivation deciles:

- Maternal age profiles differed substantially, with a higher proportion of maternities aged 30–39 in less deprived groups.
- Delivery methods varied across deprivation groups, particularly elective and emergency/other caesarean deliveries.
- Recorded birth and delivery complication burden generally decreased from the most deprived to the least deprived deciles.
- Recorded miscarriage episodes relative to delivery activity showed a clearer deprivation gradient than ectopic pregnancy episodes.

Spearman correlation and exploratory linear regression provided further evidence of strong associations across the ten aggregated deprivation groups.

However, maternal age, delivery methods and deprivation were themselves strongly associated, making it difficult to distinguish their independent relationships with recorded outcomes.

**The central conclusion is that socioeconomic deprivation is associated with differences in recorded maternity characteristics and outcomes, but the aggregated data cannot establish causation or individual-level risk.**

## Future Research

Several opportunities exist to extend this investigation:

1. **More detailed data:** Analyse individual-level or more granular maternity data, where appropriately available, to investigate variation within deprivation groups.

2. **Multivariable analysis:** Explore models that account for maternal age, clinical characteristics and other potential confounding factors, subject to data availability and model suitability.

3. **Longitudinal analysis:** Incorporate maternity statistics from additional reporting years to investigate whether the observed patterns persist over time.

4. **Geographical analysis:** Explore regional variation alongside deprivation to identify whether associations differ across England.

5. **Data quality and measurement:** Investigate how clinical coding practices, missing information and differences in recording affect the interpretation of maternity outcomes.

These extensions could provide a more detailed understanding of the relationships identified while addressing some of the limitations of the current aggregated analysis.

## Technical Implementation and Project Resources

### Technologies Used

The analysis was conducted using Python in JupyterLab, with the following libraries:

- **pandas:** Data extraction, cleaning, transformation and integration.
- **NumPy:** Numerical operations and calculations.
- **Matplotlib:** Data visualisation and statistical plots.
- **Seaborn:** Correlation heatmaps and exploratory visualisations.
- **SciPy:** Statistical analysis, including Spearman correlation and linear regression.

### Data Source

This project uses publicly available data published by NHS England as part of the NHS Maternity Statistics, England 2024–25 publication.

The analysis focuses on Hospital Episode Statistics (HES), examining maternal characteristics, delivery methods, socioeconomic deprivation and recorded maternity outcomes.

**Official Publication**

[NHS Maternity Statistics, 2024–25 – NHS England](https://digital.nhs.uk/data-and-information/publications/statistical/nhs-maternity-statistics/2024-25)

**Source Dataset**

[Download the NHS Maternity Statistics 2024–25 HES National Tables (Excel)](https://files.digital.nhs.uk/A2/93F997/hosp-epis-stat-mat-hesnational-2024-25.xlsx)

The published Excel workbook was processed using Python and pandas to prepare structured datasets for exploratory and statistical analysis.

All findings relate to the 2024–25 reporting period.

### Reproducibility

The investigation followed a structured Python-based workflow:

1. Extract relevant data from the published NHS Excel workbooks.
2. Clean and standardise data types and deprivation categories.
3. Validate totals, check data quality and reconcile related measures.
4. Combine datasets using IMD decile as a common analytical key.
5. Calculate proportions and recorded-event measures using the appropriate denominators.
6. Perform exploratory analysis, Spearman correlation and linear regression.
7. Generate visualisations and interpret the results within the limitations of aggregated data.

The methodology, analytical results and selected visualisations are documented throughout this case study.

