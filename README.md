# Exploratory Data Analysis of McDonald's Menu Nutrition

## Project Description

This project performs an exploratory data analysis (EDA) on the McDonald's menu nutrition dataset. The goal is to uncover patterns and insights related to the nutritional content of menu items, such as calorie counts, fat, sugar, and sodium levels across different categories.

## Project Structure
- **/data**: Contains the raw dataset (`menu.csv`).
- **/notebooks**: Contains the Jupyter Notebook with the full analysis (`eda_mcdonalds_nutrition.ipynb`).
- `requirements.txt`: A list of Python libraries required to run the analysis.

## How to Run This Project

1.  **Clone the repository or set up the folder structure.**

2.  **Install the required libraries:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Launch Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```

4.  **Open the notebook file located in the `notebooks` folder and run the cells.**

## Summary of Findings

- **High-Calorie Categories:** The "Chicken & Fish" and "Breakfast" categories contain the items with the highest average calorie counts.
- **Sugar in Beverages:** Smoothies and Shakes are extremely high in sugar, often containing more than dessert items.
- **Strong Correlations:** There is a strong positive correlation between Calories, Total Fat, and Protein, indicating that high-protein items are often also high in fat and calories.
- **Healthier Options:** Healthier options (lower calories, fat, sodium) are typically found in the "Salads" and "Snacks & Sides" categories (e.g., grilled chicken options).