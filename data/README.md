# Data

The dataset used in this project is **Our World in Data — CO₂ and Greenhouse Gas Emissions**.

---

## Download Instructions

1. Go to the official repository: [https://github.com/owid/co2-data](https://github.com/owid/co2-data)
2. Download the file named `owid-co2-data.csv`
3. Place it in this `data/` folder

Or download it directly via command line:

```bash
wget https://raw.githubusercontent.com/owid/co2-data/master/owid-co2-data.csv -P data/
```

---

## Why the file is not included here

The CSV file is approximately 8MB and updates frequently as new data is released by Our World in Data. Including it in the repository would bloat the repo size and risk serving stale data. Always download the latest version from the source.

---

## About the Dataset

| Property | Detail |
|---|---|
| Source | [Our World in Data](https://ourworldindata.org/co2-and-greenhouse-gas-emissions) |
| Maintained by | Hannah Ritchie, Max Roser, Pablo Rosado |
| Coverage | 200+ countries, 1750–present |
| Update frequency | Annual |
| License | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

---

## Key Columns Used in This Project

| Column | Description |
|---|---|
| `country` | Country name |
| `year` | Year of observation |
| `iso_code` | ISO 3166-1 alpha-3 country code |
| `co2_per_capita` | CO₂ emissions per person (tonnes) — **target variable** |
| `gdp` | Gross domestic product (international $) |
| `population` | Total population |
| `energy_per_capita` | Primary energy consumption per person (kWh) |
| `coal_co2_per_capita` | CO₂ from coal per capita (used in leakage analysis only) |
| `oil_co2_per_capita` | CO₂ from oil per capita (used in leakage analysis only) |
| `gas_co2_per_capita` | CO₂ from gas per capita (used in leakage analysis only) |

---

## Preprocessing Applied

- Filtered to countries with valid ISO alpha-3 codes (excludes aggregated regions like "World", "Asia" etc.)
- Filtered to years 2000 onwards
- Dropped columns with more than 50% missing values
- Forward-filled missing values within each country group chronologically
- Remaining missing values filled with column median
- Log transformation applied to `co2_per_capita` to address right skew