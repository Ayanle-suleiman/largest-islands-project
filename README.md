# World's Largest Islands Project

## Overview

This project analyzes and visualizes data about the **world's 100 largest islands**. The analysis uncovers striking disparities in global landmasses, highlighting the "Greenland Gap" and other interesting geographical patterns.

## Dataset

The dataset contains information about 100 of the world's largest islands across 8 regions:

- **Columns:**
  - `region` — Geographical region (Africa, Antarctica, Asia, Eurasia, Europe, North America, Oceania, South America)
  - `island` — Island name
  - `area` — Area in km²
  - `countries` — Country/countries that govern the island
  - `climate` — Climate type (tropics, temperate, polar)
  - `rank` — Global ranking by size

- **Total Records:** 100 islands

### Data Source

Based on research from:
- *"Visualizing the World's 100 Biggest Islands"* by Iman Ghosh, Visual Capitalist (August 19, 2021)
- Map by David Garcia
- Island areas from Britannica and Wikipedia

## Key Findings

### Top 10 Largest Islands
1. **Greenland** — 2,166,086 km² (polar climate)
2. **New Guinea** — 821,400 km² (shared by Papua New Guinea & Indonesia)
3. **Borneo** — 755,000 km² (shared by Indonesia, Malaysia & Brunei)
4. **Madagascar** — 591,896 km² (tropics)
5. **Baffin Island** — 507,451 km² (polar, Canada)
6. **Sumatra** — 480,793 km² (tropics, Indonesia)
7. **Honshu** — 227,898 km² (temperate, Japan)
8. **Victoria Island** — 217,291 km² (polar, Canada)
9. **Great Britain** — 209,331 km² (temperate, UK)
10. **Ellesmere Island** — 196,236 km² (polar, Canada)

### Regional Distribution
- **North America** — 32 islands (most in dataset)
- **Asia** — 28 islands
- **Europe** — 14 islands
- **Oceania** — 12 islands
- **Eurasia** — 8 islands
- **Antarctica** — 1 island
- **Africa** — 1 island
- **South America** — 4 islands

### Climate Insights
The 10 largest tropical islands include:
- New Guinea, Borneo, Madagascar, Sumatra, Sulawesi, Java, Cuba, Luzon, Mindanao, and Hispaniola

## Analysis Files

- **`largest-islands.csv`** — Raw dataset in CSV format
- **`largest-islands.ipynb`** — Jupyter notebook with:
  - Data exploration and summary statistics
  - Grouping analysis by region and country
  - Climate-based filtering and analysis
  - Visualizations and ranking comparisons

## How to Use

1. **Load the data:**
   ```python
   import pandas as pd
   df = pd.read_csv('largest-islands.csv')
