# Dataframes
## Filter rows by substring
### Python
```python
sub_df= df[df['col1'].str.contains('search_string', case=False)]
```
### R
```r
sub_df <- df %>%
  filter(str_detect(col1, "search_string", ignore_case = TRUE))
```
### SQL
```swl
SELECT * from df WHERE lower(col1) like lower(%Search_string%)
```
## Sort df by column
### Python
```python
sorted_df = df.sort_values(by='col1', ascending=True)
```
### R
```r
sub_df <- df %>%
sorted_df <- df %>%
  arrange(col1)
```
### SQL
```swl
SELECT * FROM df
ORDER BY col1 ASC;
```
## Drop a column
### Python
```python
df = df.drop("col1", axis = 1)
```
### R
```r
df = df |> select(-col1)
df$col1 <- NA
```
## Choose rows by index
### Python
```python
# Choose 100th to -100th row
df = df.iloc[100:-100]
```
### R
```r
df <- df %>%
  slice(101:(n() - 100))
```
## Get unique values
### Python
```python
uniques_col1 = df['col1'].drop_duplicates()
```
### SQL
```sql
select distinct col1 from df
```
## Count unique values
### Python
```python
amount = df['col1'].nunique()
```
### SQL
```sql
SELECT COUNT(DISTINCT col1) AS amount FROM df
```
## Get distinct values of col2 after filtering out in col1
### Python
```python
data = df.loc[~df['col1'].str.contains('search_string', case=False, regex=True), 'col2'].drop_duplicates()
```
### R
```r
to be completed
```
### SQL
```sql
SELECT DISTINCT col2 FROM df WHERE lower(col2) IS NOT LIKE '%search_string%
```
# Strings / Regex
## Searching a String using Regex
### Python
```python
string1 = "Hello please find me a number with 0123456789 ten elements
pattern = r'\b\d{10}\b'
match= re.search(pattern, string_to_search)
match = match.group()
```
## Open dataframe in Excel
### Python
```python
excel_file = 'data.xlsx'
df.to_excel(excel_file, index=False)
os.system(f'start excel {excel_file}')

# Delete the temporary Excel file after use
# os.remove(excel_file)
```
### R
```r
library(DescTools)
XLView(df)
```
# Dates
## Add timedelta
### Python
```python
new_date = old_date + pd.Timedelta(hours=3)
```
# Lists
## List comprehension
Pro: Provides a concise and readable way to create lists from existing iterables. List comprehensions are typically more efficient, as they are implemented in C under the hood and avoid the overhead of function calls

Con: It may become less readable and harder to understand for complex operations or when used excessively in a single line of code.
### Python
```python
class Solution:
    def maximumWealth(self, accounts: List[List[int]]) -> int:
        sumlist = [sum(element) for element in accounts]
        return max(sumlist)

#Equivalent to:
class Solution:
    def maximumWealth(self, accounts: List[List[int]]) -> int:
        sumlist = []
        for element in accounts:
            sumList.append(sum(element))
        return max(sumlist)
```