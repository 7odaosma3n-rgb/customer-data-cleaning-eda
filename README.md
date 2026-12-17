# Customer Data Cleaning & EDA

## Dataset Source
- File: `fake_customer_data_with_errors.csv`
- Initial Sample: Inspected 6 random records (`df.sample(6)`) showing columns such as `CustomerID`, `Name`, `Age`, `Gender`, `Email`, `Phone`, `PurchaseAmount`, `PurchaseDate`, `ProductCategory`, `Rating`, `Unnamed`, and duplicate `Gender` column.

## Libraries Used
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

## Key Data Issues Observed in Sample
- Outlier values in `Age` (such as `200.0`).
- Inconsistent casing and formats in `Gender` (`Female`, `F`, `Male`, `NaN`, plus a duplicate `Gender` column).
- Missing values (`NaN`) across `ProductCategory`, `Rating`, `Phone`, and `Gender`.
- Extra `Unnamed` column and repeated placeholder phone numbers.
