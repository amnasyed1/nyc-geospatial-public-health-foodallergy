# A Geospatial Analysis of Restaurant Health Violations and Food Allergy Safety in Manhattan

Geospatial analysis of NYC Open Data investigating Manhattan restaurant health violations to isolate food allergy risks, evaluate SDoH-informed safety outcomes, and apply geographic bias-mitigation strategies.

# Project Objective
This analysis investigates the geospatial distribution of New York City Department of Health and Mental Hygiene (NYCDOHMH) restaurant health violations across Manhattan, isolating specific variables related to food allergy safety and cross-contamination risks.

By looking past high-level summary scores, this project extracts keyword-specific metrics alongside allergy-specific regulatory compliance (such as **Violation Code 20-01**: *Missing Food Allergy Posters*). It utilizes statistical normalization and geospatial mapping to identify objective, neighborhood-level public health risk assessments.

## Data Ethics & Bias Mitigation
In alignment with modern data ethics frameworks, the localized violation hotspots identified in this study must **not** be used to stigmatize specific neighborhoods, cuisines, or food cultures. It is vital to interpret these findings with deliberate, empathetic care:

- **Decentering Neighborhood Bias:** Higher violation rates in specific ZIP codes do not reflect the character of the community or its dining culture. Instead, they serve as structural indicators of **Social Determinants of Health (SDoH)**.
- **SDoH-Rooted Disparities:** Established by guidelines set by the CDC and *Healthy People 2030*, these hotspots highlight systemic disparities—such as varying socioeconomic factors, language barriers, or uneven access to regulatory and educational resources—which can lead to adverse health outcomes.
- **Advocacy Goal:** The objective of this project is strictly to advocate for public health and food allergy awareness, identifying exactly where city resources, multi-lingual materials, and educational outreach are most needed to protect vulnerable individuals.

# Dataset Description
This dataset captures active restaurant inspection records in Manhattan spanning a full 12-month window.

- **Data Source:** [NYC Open Data - NYCDOHMH New York City Restaurant Inspection Results](https://data.cityofnewyork.us/Health/DOHMH-New-York-City-Restaurant-Inspection-Results/43nn-pn8j/about_data)
- **Time Period Scope:** April 7, 2025 – April 7, 2026


# Tech Stack
- **Data Processing:** Python, Pandas
- **Geospatial Analysis:** Kernel Density Estimation (KDE) Heat Maps
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** Normalization 



# Key Findings & Insights

- **Restaurant Volume Density vs. Risk Rates (Decentering Volume from Risks):** Geospatial layering proved that high violation counts do not automatically equate to systemic non-compliance. High density areas (e.g., Lower East Side - 10002) naturally produce larger volumes of total violations due to the overall restaurant count, but display lower normalized risk rates. Comparatively, under-resourced neighborhoods with fewer total restaurants displayed disproportionately higher normalized violation rates per restaurant, showing that other SDoH factors must also be evaluated when looking at the data.

- **Compliance Intersections (Safety & Awareness Overlaps):** Through the overlay of geospatial and compliance metrics, ZIP Codes **10030 (Central Harlem)** and **10040 (Washington Heights)** emerged as the leaders for the highest priority focus areas. These neighborhoods simultaneously suffer from an elevated frequency of critical sanitary failures (**CRITICAL_RATE > 3.4**) and notable informational gaps, with up to **7.6% of establishments completely lacking mandatory food allergy posters**. This intersection indicates that general operational health violations directly correlate with the gaps in allergy-awareness protocols.

## Top 10 ZIP Codes with Highest Allergy Poster Violation Rates
1. **10030** - Central Harlem
2. **10039** - Harlem
3. **10040** - Washington Heights & Inwood
4. **10280** - Battery Park City
5. **10007** - Tribeca & Civic Center
6. **10031** - Hamilton Heights
7. **10012** - SoHo & Greenwich Village
8. **10034** - Inwood
9. **10017** - Midtown East & Turtle Bay
10. **10021** - Upper East Side


# References & Literature
- **Social Determinants of Health Framework:** U.S. Department of Health and Human Services, Office of Disease Prevention and Health Promotion. *Healthy People 2030*. [health.gov/healthypeople](https://health.gov/healthypeople).
- **Public Health Impact:** Centers for Disease Control and Prevention (CDC). *Why Addressing Social Determinants of Health is Important for Public Health*. [cdc.gov/about/priorities](https://www.cdc.gov/about/priorities/why-is-addressing-sdoh-important.html).
