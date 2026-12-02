# Clean Sales Data

This project cleans and standardizes a messy 2024 sales dataset. It converts inconsistent dates, text values, currencies, numeric fields, categories, and profit margins into analysis-ready formats, then exports the result to CSV.

## Project Contents

| File | Description |
|---|---|
| `messy_sales - Sheet1.csv` | Original sales data with inconsistent formatting and missing values |
| `clean_sales.csv` | Cleaned and standardized 200-row output |
| `clean_sales.ipynb` | Main pandas cleaning notebook with lowercase, snake-case column names |
| `clean.ipynb` | Alternate cleaning notebook with the original-style column names |

## Dataset

The source dataset contains 200 records and eight fields:

- Date
- Region
- Product
- Category
- Units Sold
- Unit Price
- Total Sales
- Profit Margin (%)

The cleaned CSV contains `date`, `region`, `product`, `category`, `units_sold`, `unit_price`, `total_sales`, and `profit_margin`. It also includes an `Unnamed: 0` index column written by pandas. Missing values remain as `NaN` where units or derived sales values cannot be determined.

## Cleaning Performed

The notebooks perform the following transformations:

- Normalize column names
- Parse multiple date formats and convert dates to a consistent representation
- Trim whitespace and standardize text capitalization
- Correct category inconsistencies
- Convert written quantities such as `twenty` and `thirty` to numbers
- Remove currency symbols and `USD` prefixes
- Convert numeric columns to appropriate numeric types
- Normalize profit margin values to decimal form
- Recalculate total sales as units sold multiplied by unit price

Invalid or unavailable values are converted to missing values rather than guessed.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- NumPy

Install the Python packages with:

```bash
pip install pandas numpy jupyter
```

## Usage

1. Clone or download this repository.
2. Place the source dataset in the project directory.
3. Open `clean_sales.ipynb` in Jupyter:

```bash
jupyter notebook clean_sales.ipynb
```

4. Run the notebook cells from top to bottom.
5. The cleaned data is written to `clean_sales.csv`.

Update the input and output paths in the notebook if the dataset is stored outside the project directory.

## Notes

- Missing units sold values are preserved rather than replaced or interpolated.
- Missing total sales values are recalculated only when both units sold and unit price are available.
- Profit margins are stored as decimals in `clean_sales.csv`; for example, `10%` is represented as `0.10`.
