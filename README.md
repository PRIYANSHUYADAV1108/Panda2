This project demonstrates data transformation techniques using Python's Pandas library, focusing on apply(), replace(), map(), and assign() to modify, clean, and manipulate datasets efficiently.
Writing DataFrames to CSV using to_csv().
Exporting data to JSON using to_json().
Grouping data using groupby().
Performing aggregations using agg().
# Pandas: Melt, Pivot, Visualization & Merge

- Explored data visualization using Histogram and Scatter Plot.
- Practiced combining datasets using `pd.merge()`.
- Learned data reshaping techniques using Melt and Pivot in Pandas.
- Worked with customer and order datasets to understand data relationships.
## Pandas Concatenation (`concat()`)

- `pd.concat()` combines multiple DataFrames.
- `axis=0`: Row-wise concatenation.
- `axis=1`: Column-wise concatenation.
- `ignore_index=True`: Resets index.
pd.concat([df1, df2], ignore_index=True)
```
