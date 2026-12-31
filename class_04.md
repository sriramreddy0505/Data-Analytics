1. What are Vertical Joins in Power BI?
Vertical joining means combining two or more tables by placing their rows one below another.
In Power Query, this operation is generally called Append Queries.
 Why do we use vertical joining?
- To combine monthly sales data.
- To combine employee records from different branches.
- To combine multiple years of datasets.
- To create one consolidated table for reporting.
   2. What is UNION in Power BI?
UNION is a DAX function used to combine two tables by adding rows from one table to another.
 CombinedTable =
UNION(Table1, Table2)
 Important points:
- UNION combines rows from multiple tables.
- Duplicate rows are retained.
- Both tables must have the same number of columns.
- Columns are matched by their position, not their names.
- Corresponding columns should have compatible data types.
   3. What is Add Column in Power BI?
Add Column is a feature in Power Query that allows us to create new columns based on existing data.
We can use mathematical calculations, conditions, text operations and custom formulas.
 Why do we use Add Column?
- To calculate bonuses.
- To calculate total prices.
- To categorize employees.
- To create new columns using existing values.
   5. What is Column Logic in Power BI?
Column Logic means applying conditions and calculations to columns to produce meaningful results.
We commonly use conditional statements such as IF, AND and OR.
  power query:
  if [Salary] >= 30000
then "High Salary"
else "Low Salary"
    6. What are Text Functions in Power BI?
Text functions are used to manipulate, modify, extract and combine text values in columns.

They are useful when working with names, addresses, product details and customer information.
Important Text Functions
1. LEFT()
Extracts characters from the left side of a text value.
Text.Start([Name], 3)
Example: Sriram → Sri

2. RIGHT()
Extracts characters from the right side.
Text.End([Name], 3)
Example: Sriram → ram

3. Text.Length()
Returns the total number of characters.
Text.Length([Name])
Example: Sriram → 6

4. Text.Upper()
Converts text into uppercase.
Text.Upper([Name])
Example: ram → RAM

5. Text.Lower()
Converts text into lowercase.
Text.Lower([Name])
Example: RAM → ram

6. Text.Trim()
Removes unnecessary spaces at the beginning and end.
Text.Trim([Name])
Example: " Ram " → "Ram"

7. Text.Contains()
Checks whether a text value contains a particular word or character.
Text.Contains([Name], "Ram")
Example: Sriram → TRUE

8. Text.Replace()
Replaces one text value with another.
Text.Replace([Name], "Ram", "Ravi")
Example: Ram Kumar → Ravi Kumar

9. Text.Combine()
Combines multiple text values.
Text.Combine({[FirstName], [LastName]}, " ")
