# COVID-19 Data Analysis

A data analysis project exploring global COVID-19 trends using the
Our World in Data dataset.

## What this project does
- Cleans and processes COVID-19 case, death, and vaccination data
- Filters out non-country aggregate entries (e.g. "World", continents)
- Visualizes case trends over time for individual countries
- Compares total cases across multiple countries
- Analyzes vaccination rollout progress globally

## Tools used
- Python
- pandas
- matplotlib / seaborn
- Jupyter Notebook (in VS Code)

## Dataset
[Our World in Data COVID-19 Dataset](https://ourworldindata.org/covid-deaths)
(compact CSV export)

## How to run
1. Clone this repo
2. Create a virtual environment and install requirements:
python -m venv venv
venv\Scripts\Activate.ps1
 # Windows PowerShell
pip install -r requirements.txt

3. Open `notebook.ipynb` in VS Code and run all cells