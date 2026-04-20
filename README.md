# Flight Price Data Set — Data Cleaning & Feature Engineering

## Overview

## This project presents an end-to-end Data Cleaning and Feature Engineering Pipeline on real Flight Data Set

## Dataset

- **Source:** [kaggle – Flight Price Prediction DataSet](https://www.kaggle.com/datasets/jillanisofttech/flight-price-prediction-dataset)

### Attribute Information

Dataset contains information about flight booking options from the website Easemytrip for flight travel between India's top 6 metro cities. There are 300261 datapoints and 11 features in the cleaned dataset.

FEATURES
The various features of the cleaned dataset are explained below:

1. Airline: The name of the airline company is stored in the airline column. It is a categorical feature having 6 different airlines.
2. Flight: Flight stores information regarding the plane's flight code. It is a categorical feature.
3. Source City: City from which the flight takes off. It is a categorical feature having 6 unique cities.
4. Departure Time: This is a derived categorical feature obtained created by grouping time periods into bins. It stores information about the departure time and have 6 unique time labels.
5. Stops: A categorical feature with 3 distinct values that stores the number of stops between the source and destination cities.
6. Arrival Time: This is a derived categorical feature created by grouping time intervals into bins. It has six distinct time labels and keeps information about the arrival time.
7. Destination City: City where the flight will land. It is a categorical feature having 6 unique cities.
8. Class: A categorical feature that contains information on seat class; it has two distinct values: Business and Economy.
9. Duration: A continuous feature that displays the overall amount of time it takes to travel between cities in hours.
10. Days Left: This is a derived characteristic that is calculated by subtracting the trip date by the booking date.

## Objectives

- Understand the structure and statistical summary of the dataset
- Convert Categorical Data to Numerical Data
- Clean and Organize Data
- Feature Engineering

---

## Setup & Usage

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone https://github.com/your-username/wine-eda.git
cd wine-eda
pip install -r requirements.txt
```

### Run the Notebook

```bash
jupyter notebook notebooks/main.ipynb
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scipy
jupyter
```

---

## Acknowledgements

- Dataset sourced from kaggle
