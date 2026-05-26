# datavisualization2025
**Relationship Between Energy Type and State Fragility Index (FSI) Over Time**

**Overview**
This project investigates how a country's energy profile — including consumption per capita, energy mix (renewables vs. fossil fuels), and year-over-year volatility — relates to its level of state fragility as measured by the Fragile States Index (FSI). Using interactive, chart-based visualizations, the project enables policymakers, researchers, and journalists to explore these dynamics across countries and over time (2006–2023).
At its core, the project asks: How does the growth of modern data centers interact with the stability or fragility of states, given their energy systems? Rather than predicting FSI scores, the goal is to construct an early-warning lens that reveals which combinations of fragility, energy access, and data-center footprint appear stable — and which may amplify stress as global data-center construction accelerates.

**Hypotheses**
Hypothesis 1 – Energy per capita and state fragility over time
Countries with higher delivered energy per capita tend to be less fragile. Energy access is treated as a structural condition for stability: states with very low energy per capita are expected to cluster in high-FSI (more fragile) regions.
Hypothesis 2 – Volatile energy change and stress on fragile states
Countries that experience large swings in total energy consumption are more likely to be fragile, especially if they are already lower-capacity states.
Hypothesis 3 – Energy mix and the quality of stability
For a given level of development, countries with a higher share of renewables in their energy mix are generally less fragile than countries that rely heavily on fossil fuels.

**Data Sources**
DatasetFileSourceGlobal energy production, consumption, and emissionsenergy-data.csvOur World in DataState vulnerability indicators (2006–2023)FSI_Data_2006_2023.csvKaggle – Fragile State IndexData center locations and capacitydatacenter.csvKaggle – Data Center DatasetGDP, employment, energy, demographics, and morecia_*.csv (multiple files)Kaggle – CIA Global Statistical Database

**Visualizations**
Task 1 — Energy Per Capita & State Fragility Over Time
An interactive multi-panel dashboard with a year slider to explore how energy consumption and FSI scores co-evolve. Includes:

Top 20 most fragile states by average FSI score (per selected year)
Top 20 countries by energy consumption per capita (per selected year)
Year-over-year changes in global average FSI and energy use

Task 2 — Global Bubble Map
A geographic bubble map where bubble size encodes energy per capita and bubble color encodes fragility tier (green = stable, orange = warning, red = alert). A year slider animates the global picture over time, revealing regional shifts in energy access and state stability.
Task 3 — Stacked Bar Chart & FSI Trend Chart
An interactive stacked bar chart showing countries' energy mixes (renewables vs. fossil fuels) sorted by FSI, filterable by region and year. Clickable bars and detailed tooltips support cross-regional comparison.
Task 4 — Dual-Axis Energy & FSI Dashboard
Users select an energy metric, region, and year to compare countries' energy profiles against their FSI scores. Energy values are shown as bars; FSI is overlaid as a red dot-line on a separate axis, enabling direct visual comparison.

**Intended Audience**

Policymakers assessing the relationship between energy infrastructure and governance stability
Researchers studying energy transitions, development economics, or conflict risk
Journalists looking for data-driven narratives on fragile states and energy access


