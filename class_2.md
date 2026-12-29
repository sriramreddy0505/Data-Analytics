1. What are Power BI Transformations?
Power BI Transformations are the operations used to clean, modify, organize, and prepare raw data for analysis and reporting.
In real-world companies, data is collected from different sources such as:
- Excel files
- SQL databases
- CSV files
- Websites
- Business applications
Sometimes this data contains duplicate records, missing values, incorrect formats, and unnecessary columns.
Power BI provides a tool called Power Query Editor to clean and transform this data.
  How to open Power Query Editor:
1. Open Power BI Desktop.
2. Go to the Home tab.
3. Click Transform Data.
4. Power Query Editor will open.
5. Select the required table or column.
6. Apply the required transformations.
    2. What is a Delimiter?
A delimiter is a special character or symbol used to separate information within a single column.
For example, consider the following data:
Full Name
Ram-Reddy
Ravi-Kumar
Sita-Sharma
Here, the hyphen (-) is the delimiter.
We can use this delimiter to divide the Full Name column into two separate columns.
 Why do we use delimiters?
- To separate combined information.
- To organize data into different columns.
- To make data easier to analyse.
- To prepare data for reporting.

    3. What are Left-most and Right-most Delimiters?
Left-most and Right-most delimiters are splitting options in Power Query. They determine where Power BI should split the text when the same delimiter appears multiple times.
Let's understand with an example.
Suppose we have:
Ram-IT-25000
Here, the hyphen appears twice.
A. Left-most delimiter
Left-most delimiter means splitting the text at the first occurrence of the selected delimiter, starting from the left side.
Example:
Original data:
Ram-IT-25000
after splitting
Explanation:
- Ram is separated.
- IT-25000 remains in the second column.
  B. Right-most delimiter
Right-most delimiter means splitting the text at the last occurrence of the selected delimiter.
 after splitting
Explanation:
- Ram-IT remains in the first column.
- 25000 is separated into the second column.
   Steps to perform this operation
1. Open Power Query Editor.
2. Select the required column.
3. Click the Transform tab.
4. Select Split Column.
5. Choose By Delimiter.
6. Select your delimiter, such as a hyphen.
7. Select Left-most delimiter or Right-most delimiter.
8. Click OK.
   4. What is Remove Duplicates?
Remove Duplicates is a data-cleaning operation used to remove repeated rows or values from a dataset.
Sometimes the same customer, employee, or transaction may appear multiple times. These repeated records can affect the accuracy of reports.
 Steps to remove duplicates
1. Open Power Query Editor.
2. Select the required column or columns.
3. Go to the Home tab.
4. Click Remove Rows.
5. Select Remove Duplicates.
    Why do we use Remove Duplicates?
- To eliminate repeated records.
- To maintain data quality.
- To avoid incorrect counting.
- To prepare accurate business reports.
Important: Power BI checks duplicates based on the selected columns. If you select Employee ID, it checks that column. If you select all columns, it checks the entire row combination.
   5. What is Add Rows?
Add Rows means combining records from two or more tables vertically.
In Power BI, this operation is called Append Queries.
Let's understand with an example.
Suppose a company maintains employee information for two months.
   Steps to add rows
1. Open Power Query Editor.
2. Go to the Home tab.
3. Select Append Queries.
4. Choose Append Queries as New if you want a separate combined table.
5. Select the first table.
6. Select the second table.
7. Click OK.
    Why do we use Add Rows?
- To combine monthly sales data.
- To combine employee records from different branches.
- To combine yearly business data.
- To prepare one complete dataset for reporting.
Important: Append combines data vertically and matches columns by their column names.
   6.What is Split Column by Characters?
Split Column by Characters means dividing a single column into multiple columns based on a selected character or symbol.
 before splitting:
sri-ram
after splitting
sri                              ram
Steps to split columns
1. Open Power Query Editor.
2. Select the Product Code column.
3. Go to Transform.
4. Select Split Column.
5. Click By Delimiter.
6. Select Custom.
7. Enter the hyphen (-).
8. Select Each occurrence of the delimiter.
9. Click OK.

     7. What is Group By Column?
Group By is a Power Query transformation used to group similar records based on a selected column and calculate summary information for each group.
It is commonly used for business analysis, sales reports, employee reports, and financial reports.
 Before Group By
Department	Sales
IT	10000
HR	15000
IT	20000
HR	10000
IT	15000
Department	Total Sales after group by
IT	45000
HR	25000
Steps to perform Group By
1. Open Power Query Editor.
2. Select the Department column.
3. Go to the Home tab.
4. Click Group By.
5. Select the grouping column: Department.
6. Enter the new column name: Total Sales.
7. Select the operation: Sum.
8. Select the column: Sales.
9. Click OK.
    
