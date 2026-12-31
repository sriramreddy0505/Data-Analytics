 1. Combining two tables in Power BI
Combining two tables means bringing information from two different tables into one table.
In Power BI, we mainly use two methods:
1. Merge Queries: Combines tables horizontally (side by side).
2. Append Queries: Combines tables vertically (one below another).
   2. What is Horizontal Join?
Definition: Horizontal Join means combining two tables side by side using a common column.
In Power BI, we use the Merge Queries option to perform horizontal joins.
For example, we combine the Students table and Marks table using ID.
 Why do we use Horizontal Join?
- To combine related information.
- To add student marks to student details.
- To combine employee details with salary information.
- To combine customer details with sales information.
   3. What is Inner Join?
Definition: Inner Join returns only the matching records available in both tables.
For example:
Students table has IDs 101, 102, 103 and 104.
Marks table has IDs 101, 102 and 105.
The matching IDs are 101 and 102.
Why do we use Inner Join?
- To find matching records.
- To combine data that exists in both tables.
- To analyse students who have marks records.
- To analyse customers who have placed orders.
Remember: Inner Join = Only matching records.
4. What is Full Outer Join?
Definition: Full Outer Join returns all records from both tables, including matching and non-matching records.
If a record is not available in one table, Power BI displays null in the missing columns.
Why do we use Full Outer Join?
- To get all data from both tables.
- To identify missing records.
- To compare two datasets.
- To find which records are available and unavailable.
  Remember: Full Outer Join = All records from both tables.
  5. What is Left Anti Join?
Definition: Left Anti Join returns only the records from the left table that do not have matching records in the right table.
Here, the Students table is the left table and the Marks table is the right table.
Students IDs: 101, 102, 103, 104.
Marks IDs: 101, 102, 105.
The unmatched IDs in the Students table are 103 and 104.
Why do we use Left Anti Join?
- To find students without marks.
- To identify customers who have not placed orders.
- To find missing employee records.
- To identify data that exists only in the first table.
Remember: Left Anti Join = Unmatched records from the left table only.
 6. What is Append Queries?
Definition: Append Queries means combining two or more tables by adding the rows of one table below the rows of another table.
Unlike Merge Queries, Append does not require a common ID column.
 Why do we use Append Queries?
- To combine monthly sales reports.
- To combine January, February and March data.
- To combine employee records from different branches.
- To combine data from multiple departments.
  7.Difference between all join types
Join type	Result
Inner Join	Only matching records
Left Outer Join	All left records + matching right
Right Outer Join	All right records + matching left
Full Outer Join	All records from both tables
Left Anti Join	Unmatched left records only
Right Anti Join	Unmatched right records only
Append	Adds rows vertically
