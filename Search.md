![Search Help Image](https://raw.githubusercontent.com/CS-4820-Library-Project/COUNTER-5-Report-Tool/master/images/SearchHelp.png)

## Database Functionality
The search page is connected to an SQLite database that stores all of the report data that has been fetched. Through the interface provided, you can create a query as simple or advanced as you need and it will retrieve the relevant data and return it as a TSV file. The queries in this tool are structured in Product of Sum (POS) form, more commonly known to librarians as using Boolean "OR", "AND" and with "%" (not asterisk) as a wildcard for text data.

## Structuring a query

Select a report type.

Select a year range (start year and end year).  Note that if some vendors do not have some of those years, there will be no error.

For each condition you must select a **field**, **comparison operator**, and **input**. For example, choosing "database", "LIKE", and "ERIC" would add the condition "database LIKE "ERIC"" to the SQL query sent to the database.

To add a condition at the **or** level, click the appropriate **Add "Or"** button. To add a set of conditions at the **and** level, click the **Add "And"** button.

The search structure is designed to assume top level ANDs with possibly multiple OR's within those, e.g.
((term1 OR term2) AND (term3 OR term4) AND (term5 OR term6 OR term7))

To remove a condition at the **or** level, click the appropriate **Remove "Or"** button. To remove a set of conditions at the **and** level, click the appropriate **Remove "And"** button.

The wildcard operator is % (not asterisk) for text fields, and can be used anywhere including the first character. Text searches are case insensitive. Do not put quotation marks around text input as they will be treated as characters to match on. Text searches are "exact phrase".

You can choose whether to open the results file immediately, open the folder the results are saved in, both, or neither, by selecting the appropriate radio button.

Once your query is configured press the **Search** button to save the data into a TSV file. This will open your Operating System's dialogue for selecting a folder AND filename to save it as.

A file will be created with appropriate columns whether or not any actual results matched your search criteria.

## Saving your search logic

**Export Search** lets you export the entire search query currently entered into the Search screen to a JSON file. You can then re-use it (including modifying it) later by importing it without having to re-enter the query manually.  You can also share query files with other users of the Tool.

**Import Search** lets the user load a previously exported search into the program and run or modify it.

## A few notes about the parameters of a condition

The comparison operator **<>** is the "not equal to" operator.

The **LIKE** and **\=** comparison operators can both be used on text but have some differences; the most important are that **LIKE** supports the wildcards **\_** (a single character) and **\%** (zero or more characters), and that **LIKE** is case insensitive on the ASCII character set. The same applies for the **<>** and **NOT LIKE** comparison operators.

The type of input allowed for a field is shown above the value parameter box. These can be **Text**, **Integer**, or **Real** (decimal values).

The special comparison operators **IS NULL** and **IS NOT NULL** disable the value parameter. They will check if the value in the database is null (missing), which is different from being 0 or the empty string.

## Tip for searching on Cost data

If you want to do a search for a cost below a number and want to count names (databases/items/platforms/titles) without costs entered as having zero for the cost, you have to add an **or** with the cost as the field and **is null** as the comparison operator.