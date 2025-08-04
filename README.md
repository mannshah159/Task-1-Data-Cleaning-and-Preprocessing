# Task-1-Data-Cleaning-and-Preprocessing

1. The 'Sales' column was successfully converted to a numeric data type, with non-numeric values replaced by NaN.
2. Missing values in the 'Sales' column were filled with the calculated mean of the column.
3. The 'Date' column was converted to datetime objects, with invalid formats replaced by NaT.
4. The casing in the 'Region' column was standardized to lowercase.
5. The '%' sign was removed from the 'Discount%' column, and the column was converted to a numeric data type, with non-numeric values coerced to NaN.
6. Email formats in the 'Customer_Email' column were validated, with invalid entries replaced by "invalid_email" and missing values by None.
7. Duplicate rows were successfully removed from the DataFrame.
