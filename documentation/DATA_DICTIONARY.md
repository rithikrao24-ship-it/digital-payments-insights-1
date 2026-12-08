# Data dictionary

| File | Grain | Measures | Main dimensions |
|---|---|---|---|
| FactTransactionsByDistrict.csv | State, district, year, quarter | `trans_counts`, `amount` | StateName, DistrictName, year, quarter |
| FactUsersByDistrict.csv | State, district, year, quarter | `registered_user_counts` | StateName, DistrictName, year, quarter |
| FactTransactionsByType.csv | State, transaction type, year, quarter | `trans_counts`, `amount` | StateName, trans_type, year, quarter |
| FactUsersByBrand.csv | State, brand, year, quarter | `user_counts`, `percentage` | StateName, brand, year, quarter |
| FactTopTransactions.csv | State, district, year, quarter (top-transaction extract) | `trans_counts`, `amount` | StateName, DistrictName, year, quarter |

`Period`, `QuarterLabel`, and `YearQuarter` are convenience fields added during preparation. Original metric fields are retained. The original exported index column has been removed.
