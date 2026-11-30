# Mini-Project 1

## 1. Project Overview

This project consists of two questions involving data analysis, statistical methods, visualization, and validation using Python.

### Question 1: Modeling and Analyzing Neural Spike Patterns

We simulate and analyze three neuronal firing patterns: regular, irregular, and bursting. Our goal is to examine how these firing patterns differ in their temporal organization and statistical properties, even when their mean firing rates are similar.

### Question 2: Laptop Data Analysis

We explore a dataset of 1275 laptops (price, manufacturer, RAM, storage, operating system and other specifications). We audit the data, create a consistent representation of the operating systems and a new `Storage type` variable, investigate three questions (the price distribution, the relationship between RAM and price, and price differences between storage types), examine unusual observations, and summarise what the analysis supports and what it cannot conclude.

## 2. Project Structure

```text
MiniProject_1/
├── README.md
├── requirements.txt
├── Q1_neural_spikes.ipynb
├── Q2_laptop_analysis.ipynb
├── laptop-price-dataset.csv
├── AI_USAGE.md
└── figures/
```

1. `README.md` – Project overview and instructions for running the notebooks.
2. `requirements.txt` – Required Python libraries.
3. `Q1_neural_spikes.ipynb` – Simulation and analysis of neuronal firing patterns.
4. `Q2_laptop_analysis.ipynb` – Laptop data analysis.
5. `laptop-price-dataset.csv` – The laptop dataset used in Question 2.
6. `AI_USAGE.md` – Documentation of AI assistance throughout the project.
7. `figures/` – Figures generated during the analysis.

## 3. Requirements

This project requires Python 3 and the libraries listed in `requirements.txt`.

To install the required libraries, run the following command in the terminal:

```bash
pip install -r requirements.txt
```

## 4. How to Run

1. Download or clone the GitHub repository.
2. Install the required libraries using `requirements.txt`.
3. Keep `laptop-price-dataset.csv` in the main folder, next to the notebooks: `Q2_laptop_analysis.ipynb` loads it with a relative path.
4. Open the notebooks in Jupyter Notebook or Visual Studio Code.
5. Run all cells from beginning to end in each notebook (`Q1_neural_spikes.ipynb` and `Q2_laptop_analysis.ipynb`).
6. The results and visualizations will be generated during execution.

### Clean Environment Verification

We tested both notebooks in a new virtual environment (`.venv`) on Windows using Python 3.14.3. We installed the libraries from `requirements.txt` and ran `pip check`, which reported no broken requirements. We ran both notebooks from beginning to end and verified that they used the Python interpreter from the new environment. Both notebooks reached their final sections and regenerated all 12 figures (8 for Question 1 and 4 for Question 2).

## 5. Main Findings

### Question 1: Neural Spike Patterns

1. Similar mean firing rates can represent different neuronal firing patterns.
2. The temporal organization of spikes, ISI distributions, and coefficient of variation (CV) provide additional information for distinguishing regular, irregular, and bursting activity.
3. The main characteristics of each firing pattern remained consistent across the additional realizations under the selected model parameters.

### Question 2: Laptop Data Analysis

1. Prices are right-skewed: about half of the laptops cost less than 1000 € (median 989 €, mean 1135 €).
2. There is a clear positive relationship between RAM and price (Pearson r = 0.74, Spearman r = 0.764), and it remains when the outliers are removed.
3. Prices differ between storage types (SSD laptops are more expensive than HDD laptops), but part of this difference is related to RAM: when only laptops with 8 GB RAM are compared, the gap is smaller.
4. The 28 price outliers (above 2827.75 €) are mostly Gaming and Workstation laptops with more RAM. We found no evidence that they are errors, so we kept them.
5. These are correlations, not causal effects: other characteristics that we did not analyse may also be related to price.

## 6. AI Usage

The use of AI tools throughout this project, including examples of AI assistance, verification methods, and modifications to AI-generated suggestions, is documented in [AI_USAGE.md](AI_USAGE.md).
