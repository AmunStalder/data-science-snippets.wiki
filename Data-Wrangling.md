# Drop a column
## Python
```python
df = df.drop("col1", axis = 1)
```
## R
```R
df = df |> select(-col1)
df$col1 <- NA
```
# Choose rows
```python
# choose 100th to -100th row
df = df.iloc[100:-100]
```