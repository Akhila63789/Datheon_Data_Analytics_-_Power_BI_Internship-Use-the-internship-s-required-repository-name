# Superstore Retail Sales: Exploratory Data Analysis (EDA)

## Project overview
This project explores a Superstore retail sales dataset to understand customer purchasing behaviour, monthly sales seasonality, category-wise revenue and the relationship between discounts and profitability.

## Objectives
- Inspect and clean the retail sales data.
- Profile missing values and duplicate records.
- Analyze customer purchase volume.
- Explore monthly and calendar-month sales trends.
- Compare revenue and profit across product categories.
- Examine how discount levels relate to sales and profit.
- Present business-oriented executive takeaways.

## Tools and libraries
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Microsoft Excel

## Repository files
| File | Description |
|---|---|
| `Superstore_EDA.ipynb` | Main notebook containing the Python analysis and visualizations |
| `superstore_sales.csv` | Source dataset |
| `Superstore_EDA_Analysis.xlsx` | Excel workbook with cleaned data, summary sheets and charts |
| `README.md` | Project documentation |

## How to run
1. Download or clone this repository.
2. Make sure `Superstore_EDA.ipynb` and `superstore_sales.csv` are in the same folder.
3. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Superstore_EDA.ipynb` and run the cells from top to bottom.

You can also upload the notebook and CSV to Google Colab. If using Colab, upload `superstore_sales.csv` to the session or update the CSV path in the notebook.

## Analysis sections
1. Data loading and inspection
2. Data wrangling and missing-value profiling
3. Customer purchase volume
4. Monthly sales seasonality
5. Category-wise revenue and profit
6. Discount sensitivity
7. Executive takeaways and conclusion

## Important methodology note
The notebook excludes rows missing key transaction fields needed for the requested sales analysis, such as order date, sales, quantity, discount or profit. Missing postal codes are profiled separately because postal code is not required for the main analyses. Review the notebook's data-cleaning outputs before interpreting results.

Discount analysis is descriptive. A relationship between discount level and profit does not, by itself, prove that discounts caused a change in profit.

## Executive takeaways
The notebook generates data-backed takeaways about:
- Overall transaction coverage and customer/order counts.
- The leading revenue-generating product category.
- Strongest and weakest calendar months.
- The highest-sales individual month.
- Profit patterns across discount bands.
- Differences between category revenue and profitability.

## Author
Add your name, course, college or contact details here if you want to personalize this repository.
