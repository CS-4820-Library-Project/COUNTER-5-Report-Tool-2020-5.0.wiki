The search page is connected to an SQLite database that stores all of the report data that has been fetched. Through the interface provided you can create an SQL query as simple or advanced as you need and it will retrieve the relevant data and return it as a TSV file. 

### Structuring an SQL query
Select a report type, and year range. This will inform the query what data to work with. 
From there select a **field** to search on. 
Then select the **comparison operator**, and finally enter your **value**. 

This will look something like: **_database LIKE 19th%_**

### OR, AND operators
Any additional queries added will work with the same dataset defined at the top of the page. 
The new OR row will have all of the same fields as the initial query. The two queries will be connected using OR logic, this means that the results will contain anything retrieved by the 1st query OR the 2nd query and save the data into the TSV file.

The new AND row has all the same fields as the initial query. These queries will be connected using AND logic, meaning that any results will be narrowed to things that fit both queries. Any results will be saved to the TSV file. 

These two operators can be combined in any manner of ways to create very specific SQL queries if needed. 

Once your query is configured press the "Search" button to save the data into a TSV file. 

### Saving your search 
**Export Search** lets the user export the search query currently entered into the Search screen as a JSON file. They can then re-use it later without having to re-enter all of the data. 

**Import Search** lets the user load a previously exported search into the program and run or modify it. 