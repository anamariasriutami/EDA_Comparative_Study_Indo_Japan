# Comparative EDA: Indonesia vs Japan Development Indicators (2010 to 2022)

Data Mining coursework, Informatics Engineering, ITN Malang. Individual project.

Exploratory data analysis (EDA) comparing **social, economic, health, technology, and environmental indicators** of Indonesia and Japan over 13 years, using trend charts, summary statistics, and correlation analysis (Pearson, Spearman, Kendall).

![Internet usage trend](output/trend_individuals_using_the_internet_of_population.png)

## Dataset

`INDO_JAPAN_MASTER_2010_2022_FINAL.csv`: 26 rows (13 years × 2 countries), compiled from the World Bank [World Development Indicators](https://data.worldbank.org).

| Indicator | Unit |
|---|---|
| GDP per capita | current US$ |
| Urban population | % of total population |
| Life expectancy at birth | years |
| Current health expenditure | % of GDP |
| Government expenditure on education | % of GDP |
| Individuals using the Internet | % of population |
| CO₂ emissions | metric tons per capita |

## Data quality notes

During the analysis, these issues were found in the compiled dataset:

1. **`Renewable Energy Consumption` is a copy of `CO2 Emissions per Capita`.** Both columns hold exactly the same values in all 26 rows, which points to an error during data integration. The notebook detects identical columns automatically and **excludes this indicator** from the analysis. It can be restored by replacing it with the World Bank indicator `EG.FEC.RNEW.ZS`.
2. **Indonesia's education expenditure drops sharply between 2015 (3.58%) and 2016 (1.21%)** and stays around 1% afterwards. A change this large in one year suggests the values may come from two different series and should be checked against the source.
3. Japan's education expenditure for 2022 is missing.

## How it works

1. Load the dataset and keep Indonesia and Japan for 2010 to 2022
2. Check data quality, including identical columns
3. Calculate summary statistics per country (mean, median, min, max, standard deviation)
4. Plot the yearly trend of each indicator for both countries
5. Calculate correlation matrices **separately for each country**
6. List strong correlations (|r| ≥ 0.6) with their direction

### Why correlation is calculated per country

If Indonesia and Japan are combined into one table, almost every pair of indicators shows a correlation near 1.0. That happens only because Japan is higher on almost every indicator, so the gap between the two countries dominates the calculation. It does not show that the indicators move together over time. Calculating correlation within each country avoids this problem.

## Key findings

| Indicator | Indonesia 2010 | Indonesia 2022 | Japan 2010 | Japan 2022 |
|---|---|---|---|---|
| GDP per capita (US$) | 3,066 | 4,731 | 44,968 | 34,066 |
| Internet users (%) | 10.9 | 66.5 | 78.2 | 84.9 |
| Life expectancy (years) | 68.4 | 70.9 | 82.8 | 84.0 |
| Urban population (%) | 49.9 | 57.9 | 90.8 | 92.0 |
| Health expenditure (% of GDP) | 2.8 | 2.7 | 9.1 | 11.4 |
| CO₂ per capita (t) | 1.81 | 2.64 | 9.48 | 8.26 |

- **Indonesia is catching up fast in digital adoption:** internet users rose from 10.9% to 66.5% of the population.
- **Japan's GDP per capita in current US$ fell** from about 45,000 to 34,000. This mostly reflects the weaker yen against the US dollar, not a fall in real output.
- **Japan spends four times more on health** (% of GDP) and has a life expectancy about 13 years higher.
- **CO₂ emissions per capita are rising in Indonesia but falling in Japan.**

### Strong correlations within each country (Pearson)

| Country | Indicator pair | r |
|---|---|---|
| Indonesia | Internet users ↔ Urban population | 0.97 |
| Indonesia | CO₂ per capita ↔ GDP per capita | 0.92 |
| Indonesia | GDP per capita ↔ Internet users | 0.89 |
| Japan | Life expectancy ↔ Urban population | 0.90 |
| Japan | Health expenditure ↔ Urban population | 0.85 |
| Japan | CO₂ per capita ↔ Urban population | −0.83 |

![Indonesia correlation](output/correlation_indonesia_pearson.png)
![Japan correlation](output/correlation_japan_pearson.png)

**How to read these:** with only 13 data points per country, indicators that simply rise (or fall) over time will correlate strongly even without a direct link between them. Correlation does not mean causation. The strong negative correlations involving Indonesia's education expenditure are mainly caused by the sudden drop in 2016 noted above.

## Tech stack

Python, pandas, NumPy, Matplotlib, Google Colab

## How to run

**Google Colab**
1. Upload `INDO_JAPAN_MASTER_2010_2022_FINAL.csv` to Google Drive
2. Open the notebook in Colab and change `DRIVE_BASE` in the first cell to your folder location
3. Run all cells

**Local**
```bash
pip install -r requirements.txt
jupyter notebook INDO_JAPAN_EDA_2010_2022.ipynb
```
Keep the CSV in the same folder as the notebook. All charts and tables are saved to `output/`.

## Author

Ana Maria Sri Utami
