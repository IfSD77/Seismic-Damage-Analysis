# Predicting Seismic Building Damage in the 2015 Gorkha Earthquake

A Data Science analysis of structural vulnerability and regional ground motion intensity using post-earthquake survey data from Nepal.

## Project Overview

This project investigates the relationship between building characteristics and observed damage grades from the 2015 Gorkha earthquake (M7.8). It combines building-level structural data with ward-level seismic intensity estimates to identify factors associated with severe damage.

## Data Sources

The analysis uses two independent data sources. **Large data files are not included in this repository.**

### 1. Building Structure and Damage Data
- **Source**: Nepal Earthquake Open Data Portal / Central Bureau of Statistics & Kathmandu Living Labs
- **Download**: [Kaggle - Earthquake Magnitude, Damage and Impact](https://www.kaggle.com/datasets/arashnic/earthquake-magnitude-damage-and-impact)  
  or the original portal: https://eq2015.npc.gov.np/
- Place the file `csv_building_structure.csv` inside the `data/building/` folder.

### 2. Ward-Level Seismic Intensity
- **Source**: Predicted seismic intensity at ward level
- **Download**: [Kaggle - Nepal 2015: Building Damage & Seismic Intensity](https://www.kaggle.com/datasets/sirorororo/nepal-earthquake-ward-level-intensities-and-impact)
- Place the file `ward_level_pred_intensity.csv` inside the `data/intensity/` folder.

### Expected folder structure
```
data/
├── building/
│   └── csv_building_structure.csv
└── intensity/
    └── ward_level_pred_intensity.csv
```
## How to Run

1. Clone the repository
2. Download the two datasets and place them in the folders as described above
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open and run seismic_damage_analysis.ipynb

## Main Findings

- Construction material and foundation type are strongly associated with severe (Grade 5) damage.
- Mud mortar stone buildings show substantially higher rates of Grade 5 damage compared to RC engineered structures.
- Regional seismic intensity has a significant additional effect within vulnerable building groups.
- A baseline logistic regression model achieves reasonable predictive performance using these features.

## Repository Structure

- `seismic_damage_analysis.ipynb` — main analysis notebook
- `requirements.txt` — Python dependencies
- `README.md` — this file